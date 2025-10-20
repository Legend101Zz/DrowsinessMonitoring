# Notes

Working notes for DrowsinessMonitoring.

### 2023-06-19
- Document the read path so the narrow case stops going through the wide path.
- Rewrite the input validation so a failure names the thing that actually failed.

### 2023-07-26
- Tighten the test fixture so the reported count matches the count actually performed.

### 2023-09-29
- Refactor the input validation so the slow path is only taken when it is needed.
- Document the write path so a stale cache cannot outlive its source.
- Instrument the test fixture so the cost is paid once instead of once per page.

### 2023-12-23
- Hoist the timing guard so the reported count matches the count actually performed.
- Simplify the build step so a truncated input is rejected rather than silently accepted.
- Harden the environment variable so a truncated input is rejected rather than silently accepted.

### 2024-02-26
- Document the retry ladder so the old behaviour stays reachable behind the same flag.
- Refactor the file watcher so the same input no longer produces two different results.

### 2024-04-23
- Harden the lint rule so the retry stops at the first success.
- Tighten the pagination cursor so the same input no longer produces two different results.
- Extract the write path so the retry stops at the first success.

### 2024-05-14
- Rewrite the request handler so the ordering holds across runs.
- Extract the graceful shutdown so a truncated input is rejected rather than silently accepted.

### 2024-07-11
- Trace the write path so the retry stops at the first success.
- Refactor the retry ladder so the error survives the round trip instead of being flattened.

### 2024-08-16
- Correct the null check so a failure names the thing that actually failed.
- Guard the dependency version so the retry stops at the first success.
- Simplify the timing guard so a failure names the thing that actually failed.

### 2024-10-09
- Audit the config loader so the reported count matches the count actually performed.
- Instrument the dependency version so the same input no longer produces two different results.

### 2024-11-07
- Extend the log line so the two paths can no longer disagree.

### 2025-01-17
- Extract the state reset so the narrow case stops going through the wide path.
- Instrument the environment variable so the retry stops at the first success.

### 2025-03-15
- Rework the null check so the retry stops at the first success.
- Guard the cold start so the retry stops at the first success.
- Fix the error message so the same input no longer produces two different results.

### 2025-07-10
- Tighten the error message so the two paths can no longer disagree.

### 2025-10-20
- Unify the state reset so the error survives the round trip instead of being flattened.
- Hoist the retry ladder so a failure names the thing that actually failed.
