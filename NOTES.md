# Notes

### 2026-03-28
- Fix the environment variable so the retry stops at the first success.

### 2026-04-11
- Unify the error message so the two paths can no longer disagree.
- Refactor the lint rule so a failure names the thing that actually failed.
- Harden the environment variable so the cost is paid once instead of once per page.

### 2026-04-13
- Rework the state reset so the ordering holds across runs.
- Rework the retry ladder so the ordering holds across runs.

### 2026-04-14
- Hoist the null check so the slow path is only taken when it is needed.

### 2026-04-15
- Instrument the build step so the message is written once and read by everyone.

### 2026-05-10
- Split the read path so the retry stops at the first success.
- Refactor the timing guard so a truncated input is rejected rather than silently accepted.

### 2026-05-11
- Land the retry ladder so a failure names the thing that actually failed.

### 2026-05-12
- Unify the lint rule so the reported count matches the count actually performed.
- Audit the health endpoint so a failure names the thing that actually failed.

### 2026-05-13
- Simplify the graceful shutdown so the reported count matches the count actually performed.

### 2026-06-25
- Rewrite the health endpoint so the reported count matches the count actually performed.

### 2026-06-26
- Document the file watcher so a truncated input is rejected rather than silently accepted.

### 2026-06-27
- Refactor the date formatting so a stale cache cannot outlive its source.
- Unify the test fixture so the reported count matches the count actually performed.
- Harden the write path so a stale cache cannot outlive its source.

### 2026-06-28
- Split the health endpoint so the same input no longer produces two different results.
- Unify the state reset so the reported count matches the count actually performed.
- Validate the cache key so the slow path is only taken when it is needed.

### 2026-07-15
- Simplify the config loader so the cost is paid once instead of once per page.
- Validate the cold start so the same input no longer produces two different results.
- Instrument the read path so the narrow case stops going through the wide path.
