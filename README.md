# Dynatrace Pattern Language (DPL) — Architect Reference Guide

> **Source:** [Dynatrace Pattern Language](https://docs.dynatrace.com/docs/platform/grail/dynatrace-pattern-language) · [DPL Architect](https://docs.dynatrace.com/docs/platform/grail/dynatrace-pattern-language/dpl-architect) · [DPL Grammar](https://docs.dynatrace.com/docs/platform/grail/dynatrace-pattern-language/log-processing-grammar)
> **Audience:** Customer Success Engineers, Services Consultants, Solution Architects

> **Note:** All DQL examples in this guide have been validated against a live Dynatrace Sprint tenant.

---

## What is DPL?

Dynatrace Pattern Language (DPL) is a schema-based pattern language for describing and extracting structured data from unstructured text — primarily log records. Instead of raw regex, DPL uses **typed matchers** that understand common data types (IP addresses, timestamps, integers, JSON) and return them as properly typed fields.

DPL is the backbone of three key Dynatrace capabilities:

| Where | How DPL is Used |
|-------|----------------|
| **DPL Architect** | Visual tool for building and testing patterns interactively |
| **DQL `parse` command** | Schema-on-read field extraction in ad-hoc queries |
| **OpenPipeline** | Real-time field extraction and PII masking at ingest time |

---

## DPL vs Regex

| Feature | DPL | Regex |
|---------|-----|-------|
| Typed output | Yes — fields are typed (timestamp, int, IP) | No — always raw strings |
| Built-in matchers | Yes — `IPADDR`, `HTTPDATE`, `INT`, `JSON`, etc. | No — must write every pattern manually |
| Readability | High — patterns read like structured descriptions | Low — dense syntax |
| Lookahead / lookbehind | `>>` and `<<` modifiers | `(?=...)` / `(?<=...)` |
| Schema-on-read | Yes — extract fields at query time without reindex | No |
| PII masking | Native via `replacePattern()` with DPL | Possible but complex |

---

## DPL Architect — Tool Walkthrough

DPL Architect is a visual pattern builder embedded in **Notebooks** and **Investigations**.

### How to Access

1. Open **Notebooks** or **Investigations** in your Dynatrace tenant
2. Run a DQL query that returns log records
3. Click on a record in the results table
4. Select **Extract fields** from the pop-up menu
5. DPL Architect opens as an overlay

### UI Panels

| Panel | Purpose |
|-------|---------|
| **Expression Editor** | Write and edit your DPL pattern with syntax highlighting and autocomplete |
| **Match Preview** | Shows records from your query; highlights the portion matched by the pattern |
| **Results** | Displays extracted fields as new columns for matched records |
| **Saved Patterns** | Library of reusable patterns — includes Dynatrace preset patterns for common technologies |

### Workflow

```
1. Run query in Notebook
       ↓
2. Open DPL Architect (Extract fields)
       ↓
3. Write pattern in Expression Editor
       ↓
4. Check Match Preview — green highlights = matched, grey = unmatched
       ↓
5. Add unmatched records to preview to refine pattern
       ↓
6. Confirm "Pattern is valid" + verify Results columns
       ↓
7. Save pattern → reuse in OpenPipeline or DQL
```

### Key Features

- **Instant feedback** — coverage and match percentage update as you type, no re-query needed
- **Preset patterns** — ready-made patterns for Apache, Kubernetes, AWS, and more
- **Multiple tabs** — test several pattern variants side by side
- **Custom records** — paste in sample log lines to test edge cases without needing live data
- **Insert to query** — one-click to add the validated pattern as a `parse` command in your notebook DQL

---

## Pattern Syntax

### Field Naming

Append `:field_name` to any matcher to export the matched value as a named field:

```
IPADDR:client_ip
INT:status_code
LD:username
```

### Literals

Wrap exact text in single quotes to match it literally:

```
'level=' LD:level
'[' HTTPDATE:ts ']'
```

### Quantifiers

| Quantifier | Meaning |
|-----------|---------|
| *(none)* | Match exactly once |
| `?` | Optional — match zero or one time; outputs `null` if absent |
| `*` | Zero or more times |
| `+` | One or more times |

```
(INT:port)?        // port is optional
[A-Z]+:code        // one or more uppercase letters
DIGIT*             // zero or more digits
```

### Character Classes

```
[A-Z]              // uppercase letters A through Z
[a-z]              // lowercase letters
[0-9]              // digits
[A-Za-z0-9]        // alphanumeric
[!/.\\]            // literal characters: !, /, ., \
```

Negate with `!`:
```
[!/.\\]*           // any character except /, ., \
```

### Grouping — Sequence (AND)

Use `(expr, expr, ...)` to require all elements to match in sequence:

```
(INT:major '.' INT:minor '.' INT:patch):version
```

### Grouping — Alternatives (OR)

Use `(expr | expr | ...)` to match the first successful option:

```
('ERROR' | 'WARN' | 'INFO' | 'DEBUG'):level
(IPADDR | LD):source_host
```

### Lookahead and Lookbehind

These are **boundary modifiers** — they define what must come before or after the captured value without consuming it:

| Modifier | Description |
|---------|-------------|
| `>>` | Positive lookahead — next token must follow but is not captured |
| `<<` | Positive lookbehind — previous token must precede but is not captured |
| `!>>` | Negative lookahead |
| `!<<` | Negative lookbehind |

```
// Capture username up to (but not including) the @ sign
LD:username >> '@'

// Capture only after "userId="
<< 'userId=' LD:user_id
```

---

## Built-in Matchers Reference

### Timestamps

| Matcher | Format Matched |
|---------|---------------|
| `TIMESTAMP('format')` | Custom format string (e.g. `'dd/MMM/yyyy:HH:mm:ss Z'`) |
| `HTTPDATE` | `dd/MMM/yyyy:HH:mm:ss Z` — Apache / Nginx access log format |
| `ISO8601` | `yyyy-MM-ddTHH:mm:ssZ` — no milliseconds |
| `JSONTIMESTAMP` | `yyyy-MM-ddTHH:mm:ss.SSSZ` — includes milliseconds |

> **Gotcha:** `ISO8601` does **not** match timestamps with milliseconds. Use `JSONTIMESTAMP` for formats like `2023-08-28T10:27:10.000Z`.

### Numbers

| Matcher | Matches |
|---------|---------|
| `INT` / `INTEGER` | Integer numbers |
| `LONG` | Long integers |
| `FLOAT` | Floating-point numbers |
| `DOUBLE` | Double-precision floats |
| `CFLOAT` | Float with comma separator (e.g. `1,234.56`) |
| `HEXINT` | Hex integers (e.g. `0xFF`) |
| `HEXLONG` | Hex longs |

### Network

| Matcher | Matches |
|---------|---------|
| `IPADDR` | IPv4 or IPv6 address |
| `IPV4` / `IPV4ADDR` | IPv4 only |
| `IPV6` / `IPV6ADDR` | IPv6 only |

### Text

| Matcher | Matches |
|---------|---------|
| `LD` / `LDATA` | Any single-line text (lazy — stops at next token) |
| `DATA` | Multiline text (use for multi-line log blocks) |
| `WORD` | A single word (no spaces) |
| `NSPACE` | Any non-whitespace characters |
| `STRING` | Single or double-quoted string |
| `DQS` | Double-quoted string |
| `SQS` | Single-quoted string |
| `CSVDQS` | Double-quoted string with CSV escaping |
| `CSVSQS` | Single-quoted string with CSV escaping |

### Character Classes

| Matcher | Matches |
|---------|---------|
| `ALPHA` | `a-z`, `A-Z` |
| `DIGIT` | `0-9` |
| `ALNUM` | `a-z`, `A-Z`, `0-9` |
| `UPPER` | Uppercase letters |
| `LOWER` | Lowercase letters |
| `XDIGIT` | Hex digits `0-9a-fA-F` |
| `SPACE` | Whitespace characters |
| `BLANK` | Space and tab only |
| `PUNCT` | Punctuation and symbols |
| `GRAPH` | Visible (non-whitespace) characters |
| `PRINT` | Printable characters |
| `ASCII` | All ASCII characters |

### Structured Data

| Matcher | Matches |
|---------|---------|
| `JSON` | Any JSON structure |
| `JSON{field, ...}(flat=true)` | JSON object — extracts named fields directly |
| `JSON_OBJECT{...}` | JSON object with specified fields |
| `JSON_ARRAY{type}` | JSON array |
| `KVP{...}` | Key-value pairs |
| `ARRAY{...}` | Repeated elements |
| `STRUCTURE{...}` | Composite types |

### Other

| Matcher | Matches |
|---------|---------|
| `BOOLEAN` / `BOOL` | `true` or `false` (case-insensitive) |
| `CREDITCARD` | Valid credit card numbers |
| `SMARTSCAPEID` | Dynatrace Smartscape entity IDs |
| `ENUM{str=int,...}` | Maps string values to integers |
| `EOL` / `LF` | Line feed |
| `EOLWIN` / `WINEOL` | Windows CRLF line endings |
| `CR` | Carriage return |

---

## Validated Examples

All examples below were tested against a live Dynatrace tenant using `fieldsAdd` to inject sample data.

---

### Example 1: Apache / Nginx Access Log

**Sample log:**
```
192.168.1.1 - - [28/Aug/2023:10:27:10 +0000] "GET /index.php HTTP/1.1" 200 3395
```

**DQL:**
```dql
fetch logs
| parse content, "IPADDR:client_ip ' - - [' HTTPDATE:ts '] \"' LD:method ' ' LD:uri ' ' LD:protocol '\" ' INT:status_code ' ' INT:bytes"
| fields client_ip, ts, method, uri, protocol, status_code, bytes
```

**Extracted fields:**

| Field | Value |
|-------|-------|
| `client_ip` | `192.168.1.1` |
| `ts` | `2023-08-28T10:27:10.000000000Z` |
| `method` | `GET` |
| `uri` | `/index.php` |
| `protocol` | `HTTP/1.1` |
| `status_code` | `200` |
| `bytes` | `3395` |

---

### Example 2: Structured Log with Timestamp and Quoted Message

**Sample log:**
```
2023-08-28T10:27:10.000Z level=ERROR service=payment-api message="connection refused" duration=523
```

**DQL:**
```dql
fetch logs
| parse content, "JSONTIMESTAMP:ts ' level=' LD:level ' service=' LD:service ' message=' DQS:message ' duration=' INT:duration_ms"
| fields ts, level, service, message, duration_ms
```

**Extracted fields:**

| Field | Value |
|-------|-------|
| `ts` | `2023-08-28T10:27:10.000000000Z` |
| `level` | `ERROR` |
| `service` | `payment-api` |
| `message` | `connection refused` |
| `duration_ms` | `523` |

> **Note:** Use `JSONTIMESTAMP` (not `ISO8601`) when the timestamp includes milliseconds. Use `DQS` for double-quoted message strings.

---

### Example 3: JSON Log Parsing

**Sample log:**
```json
{"username":"james","result":0,"action":"login"}
```

**DQL:**
```dql
fetch logs
| parse content, "JSON{STRING+:username, INT:result, STRING:action}(flat=true)"
| fields username, result, action
```

**Extracted fields:**

| Field | Value |
|-------|-------|
| `username` | `james` |
| `result` | `0` |
| `action` | `login` |

> **Note:** `flat=true` exports fields directly to the record rather than nesting them under a JSON object field.

---

### Example 4: Alternatives (OR) for Log Level

**Sample log:**
```
WARN 2023-08-28T10:27:10.000Z payment-api Request failed for user john.doe
```

**DQL:**
```dql
fetch logs
| parse content, "('ERROR' | 'WARN' | 'INFO' | 'DEBUG'):level ' ' JSONTIMESTAMP:ts ' ' LD:service ' ' LD:message"
| fields level, ts, service, message
```

**Extracted fields:**

| Field | Value |
|-------|-------|
| `level` | `WARN` |
| `ts` | `2023-08-28T10:27:10.000000000Z` |
| `service` | `payment-api` |
| `message` | `Request failed for user john.doe` |

---

### Example 5: Inline Key=Value Fields

**Sample log:**
```
status=200 method=GET path=/api/checkout latency=142ms
```

**DQL:**
```dql
fetch logs
| parse content, "'status=' INT:status ' method=' LD:method ' path=' LD:path ' latency=' INT:latency 'ms'"
| fields status, method, path, latency
```

**Extracted fields:**

| Field | Value |
|-------|-------|
| `status` | `200` |
| `method` | `GET` |
| `path` | `/api/checkout` |
| `latency` | `142` |

---

### Example 6: Chained Parse Commands

Use a second `parse` to extract fields from a field extracted by the first `parse`.

**Sample log:**
```
192.168.1.1 - - [28/Aug/2023:10:27:10 +0000] "GET /api/payments/checkout HTTP/1.1" 200 3395
```

**DQL:**
```dql
fetch logs
| parse content, "IPADDR:client_ip ' - - [' HTTPDATE:ts '] \"' LD:method ' ' LD:uri ' ' LD:protocol '\" ' INT:status_code ' ' INT:bytes"
| parse uri, "('/api/' LD:api_path)"
| fields client_ip, method, api_path, status_code, bytes
```

**Extracted fields:**

| Field | Value |
|-------|-------|
| `client_ip` | `192.168.1.1` |
| `method` | `GET` |
| `api_path` | `payments/checkout` |
| `status_code` | `200` |
| `bytes` | `3395` |

---

### Example 7: PII Masking with `replacePattern`

Use lookahead (`>>`) to match the local part of an email and replace it before storage.

**Sample log:**
```
user=john.doe@example.com action=login status=success
```

**DQL:**
```dql
fetch logs
| fieldsAdd masked_content = replacePattern(content, "LD:user >> '@'", "REDACTED")
| fields content, masked_content
```

**Result:**

| Field | Value |
|-------|-------|
| `content` | `user=john.doe@example.com action=login status=success` |
| `masked_content` | `user=REDACTED@example.com action=login status=success` |

> **Note:** The `>>` lookahead tells the pattern to stop capturing before the `@` sign, so only the local part (`john.doe`) is replaced. Use `fieldsAdd content = replacePattern(...)` in OpenPipeline to overwrite the field at ingest time.

---

## DQL `parse` Command Reference

### Basic Syntax

```dql
| parse <field>, "<DPL pattern>"
```

### Optional Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `preserveFieldsOnFailure` | `boolean` | If `true`, keeps existing field values when parsing fails instead of setting them to `null` |
| `parsingPrerequisite` | `expression` | Boolean expression — parse only runs on records where this evaluates to `true` |

### Examples

**Parse only matching records:**
```dql
fetch logs
| parse content, "IPADDR:client_ip LD INT:status_code", parsingPrerequisite: contains(content, "HTTP")
```

**Preserve fields on parse failure:**
```dql
fetch logs
| parse content, "IPADDR:client_ip LD INT:status_code", preserveFieldsOnFailure: true
```

**Chain to drill into an extracted field:**
```dql
fetch logs
| parse content, "IPADDR:client_ip LD LD:uri LD INT:status_code"
| parse uri, "('/api/' LD:api_endpoint)"
| summarize count(), by: {api_endpoint, status_code}
```

---

## OpenPipeline Integration

DPL patterns applied at ingest time via OpenPipeline are the most efficient approach — fields are extracted once on the way in, making every downstream query faster and cheaper.

### How to Add a DPL Processor

1. Go to **OpenPipeline** → **Logs** → **Pipelines**
2. Open or create a pipeline
3. In the **Processing** stage → **Add Processor** → choose **DQL**
4. Configure the processor:

| Setting | Description |
|---------|-------------|
| **Name** | Descriptive label (e.g. `Parse Apache access logs`) |
| **Matching condition** | Filter to scope which records this processor runs on (e.g. `matchesValue(log.source, "apache")`) |
| **Processor definition** | Your DQL `parse` or `fieldsAdd` statement |

### Field Extraction at Ingest

```dql
parse content, "IPADDR:client_ip ' - - [' HTTPDATE:ts '] \"' LD:method ' ' LD:uri ' ' LD:protocol '\" ' INT:status_code ' ' INT:bytes"
```

### PII Masking at Ingest

To permanently mask data before it reaches Grail storage, overwrite the `content` field in the processor definition:

```dql
fieldsAdd content = replacePattern(content, "LD:email >> '@'", "REDACTED")
```

> **Important:** In OpenPipeline, the processor definition is a DQL expression — not a full query. You do not write `fetch logs | ...`. Just the processing command (e.g. `parse content, "..."` or `fieldsAdd ...`).

### Testing in OpenPipeline

- Use **Run Sample Data** in the processor UI to validate your pattern before saving
- Paste in representative log lines to confirm field extraction and masking
- Check that unintended records are excluded by your matching condition

---

## Gotchas & Common Pitfalls

### 1. `ISO8601` does not match timestamps with milliseconds
`ISO8601` matches `yyyy-MM-ddTHH:mm:ssZ` only. For timestamps like `2023-08-28T10:27:10.000Z`, use `JSONTIMESTAMP`.

```
// Wrong — will silently fail to match
ISO8601:ts

// Correct
JSONTIMESTAMP:ts
```

---

### 2. `LD` is greedy to the end of the line unless bounded
`LD` matches everything up to the next token in the pattern. If it's the last element, it consumes the rest of the line.

```
// Extracts everything after "user=" to end of line
'user=' LD:username

// Extracts only up to the next space
'user=' LD:username ' '
```

---

### 3. Double spaces break literal matching
A single `' '` in your pattern matches exactly one space. If the log has two spaces, the pattern will fail silently.

```
// Fails if log has "WARN  2023-..." (two spaces)
LD:level ' ' JSONTIMESTAMP:ts

// Use SPACE+ to match one or more whitespace characters
LD:level SPACE+ JSONTIMESTAMP:ts
```

---

### 4. `makeFields` is not a valid DQL command
When testing parse patterns in DQL, use `fieldsAdd` to inject sample data — not `makeFields`.

```dql
// Wrong
| makeFields content = "sample log line"

// Correct
| fieldsAdd content = "sample log line"
```

---

### 5. `JSON{...}` requires `flat=true` to export fields directly
Without `flat=true`, extracted JSON fields are nested under the field name. With `flat=true`, they are promoted to top-level record fields.

```
// Fields accessible as top-level record fields
JSON{STRING+:username, INT:result}(flat=true)
```

---

### 6. Alternatives must be exhaustive
The `(A | B | C)` group matches the **first** option that succeeds. If none match, the entire parse fails for that record. Make sure your alternatives cover all expected values.

---

### 7. OpenPipeline processor definition is not a full DQL query
In OpenPipeline, you write only the processing expression — no `fetch logs`, no pipes at the start.

```
// Wrong in OpenPipeline
fetch logs | parse content, "IPADDR:client_ip LD INT:status_code"

// Correct in OpenPipeline
parse content, "IPADDR:client_ip LD INT:status_code"
```

---

### 8. Parse failures return `null` fields, not errors
If a pattern doesn't match a record, no error is thrown — the extracted fields are simply `null` for that record. Use `isNotNull(field_name)` in a downstream `filter` to isolate successful matches.

```dql
fetch logs
| parse content, "IPADDR:client_ip LD INT:status_code"
| filter isNotNull(client_ip)
```

---

## Quick Reference — Pattern Cheat Sheet

```
// Timestamp formats
HTTPDATE:ts              → dd/MMM/yyyy:HH:mm:ss Z
ISO8601:ts               → yyyy-MM-ddTHH:mm:ssZ  (no ms)
JSONTIMESTAMP:ts         → yyyy-MM-ddTHH:mm:ss.SSSZ  (with ms)
TIMESTAMP('format'):ts   → custom format

// Common extractions
IPADDR:ip                → any IPv4 or IPv6
INT:count                → integer
FLOAT:ratio              → float
LD:field                 → lazy single-line text
WORD:token               → single word
DQS:msg                  → double-quoted string
BOOL:flag                → true / false

// Grouping
('A' | 'B' | 'C'):level  → alternatives (OR)
(INT:maj '.' INT:min):v  → sequence (AND)
(INT:port)?              → optional

// Lookahead / lookbehind
LD:user >> '@'           → capture up to @ (not including it)
<< 'key=' LD:value       → capture after key= (not including it)

// PII masking
fieldsAdd content = replacePattern(content, "LD:pii >> '@'", "REDACTED")

// Chained parse
| parse content, "... LD:uri ..."
| parse uri, "('/api/' LD:endpoint)"
```

---

## Useful Links

| Resource | Link |
|----------|------|
| DPL Documentation | [docs.dynatrace.com](https://docs.dynatrace.com/docs/platform/grail/dynatrace-pattern-language) |
| DPL Architect | [docs.dynatrace.com](https://docs.dynatrace.com/docs/platform/grail/dynatrace-pattern-language/dpl-architect) |
| DPL Grammar | [docs.dynatrace.com](https://docs.dynatrace.com/docs/platform/grail/dynatrace-pattern-language/log-processing-grammar) |
| DQL Extraction & Parsing Commands | [docs.dynatrace.com](https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/commands/extraction-and-parsing-commands) |
| OpenPipeline Log Processing | [docs.dynatrace.com](https://docs.dynatrace.com/docs/analyze-explore-automate/logs/lma-log-processing/lma-openpipeline) |
| OpenPipeline Processing Examples | [docs.dynatrace.com](https://docs.dynatrace.com/docs/platform/openpipeline/use-cases/processing-examples) |
| PII Masking Blog Post | [dynatrace.com/news](https://www.dynatrace.com/news/blog/how-to-mask-pii-like-email-addresses-appearing-in-logs-with-dynatrace-an-advanced-use-case/) |
| Security Investigations with DPL | [dynatrace.com/news](https://www.dynatrace.com/news/blog/speed-up-your-security-investigations-with-dpl-architect/) |

---

> **Disclaimer:** This guide is AI-assisted and intended for reference and learning purposes only. It may contain inaccuracies, incomplete information, or content that has drifted from current product behavior — always consult the [official Dynatrace documentation](https://docs.dynatrace.com) for authoritative guidance. This is not an official Dynatrace resource.
