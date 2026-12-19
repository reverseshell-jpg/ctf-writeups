# Login Page

**Category:** Web Exploitation  
**Vulnerability:** Blind SQL Injection (Time-based / Conditional Error-based)

# Analysis
+ **Blacklist:**
  ```python
  'update', 'extract', 'lpad', 'rpad', 'insert', 'values', '~', ':', '+',
  'union', 'end', 'schema', 'table', 'drop', 'delete', 'sleep', 'substring',
  'database', 'declare', 'count', 'exists', 'collate', 'like', '!', '"',
  '$', '%', '&', '+', '.', ':', '<', '>', 'delay', 'wait', 'order', 'alter'

    ```

* Overall, the challenge's application logic is quite straightforward. Here are the key takeaways:
* Accessing `/login` requires a valid session.
* A session is initialized by sending a `POST` request to `/`.
* Each session allows at most 5 failed login attempts; on the 6th failed attempt, the target password is automatically rotated/reset.
* Submitting a `POST` request to `/login` requires both `username` and `password` fields to be non-empty.
* User input from the login request is concatenated directly into a `SELECT` statement without parameterization or escaping, relying solely on the initial blacklist filter.
* After executing the `SELECT` query, the application performs a secondary application-level check comparing the returned record against the submitted `username` and `password`.



# Exploitation

## Time-based SQLi

* Because the application enforces a secondary credential verification (double-check) in code after the SQL query executes, standard authentication bypass payloads (`' OR 1=1-- -`) will fail. Our only viable path is to exfiltrate the actual password.
* The backend runs MySQL. While `substring` is blacklisted, alternative string-slicing functions such as `mid()` remain available.
* Explicit time-delay functions (`sleep`, `wait`, `delay`) are strictly filtered. However, we can induce a measurable response delay via a CPU-intensive (heavy) query—for instance, using MySQL's `BENCHMARK()` function.

-> **Payload template:**

```sql
' OR IF(MID(password, <char_position>, 1) = '<guessed_char>', BENCHMARK(5000000, MD5('hello')), 0)-- -

```

> **Note:** Since `<` and `>` are blacklisted, we can combine `ASCII()` with `BETWEEN ... AND ...` to exfiltrate the password much faster using binary search (given the 5-attempt limit per session!). Make sure to structure the condition so that a matching branch triggers the time delay, keeping non-matching checks fast.

## Conditional Error-based SQLi

* Relying on response timing—especially via heavy queries like `BENCHMARK()`—is often noisy and prone to network jitter or false positives. A much cleaner and faster oracle is to force a database error on a true condition, triggering an HTTP `500 Internal Server Error` response to leak the password bit-by-bit.
* However, functions like `CAST()` or `CONVERT()` (commonly misused with invalid target types) or malformed expressions often fail during MySQL's **parse/optimization phase**, causing an unconditional `500` error regardless of which branch of `IF()` is taken. Instead, we need syntactically valid functions that only throw an exception at **runtime** (e.g., arithmetic overflow or domain errors), such as `EXP()`, `POW()`, `COT()`, or `JSON_KEYS('a')` (applicable on MySQL >= 5.7).

-> **Payload template:**

```sql
' OR IF(MID(password, <char_position>, 1) = '<guessed_char>', EXP(999), 0)-- -
```
