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
