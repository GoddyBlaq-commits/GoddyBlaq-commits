# Investigating repeated login failures

**Practice case · simulated login records**

| Time | User | Source | Result |
| --- | --- | --- | --- |
| 08:15:00 | guest | 10.0.0.100 | Failed |
| 08:15:05 | guest | 10.0.0.100 | Failed |
| 08:15:10 | guest | 10.0.0.100 | Failed |

SentinelLog flagged the third attempt as high severity. The default rule counts failures for the same account and source IP over five minutes. The three attempts occurred within ten seconds.

## What I would check next

1. Identify the device using the source address at that time.
2. Check for a successful login afterward and attempts against other accounts.
3. Verify whether a scheduled task or saved password could explain the pattern.
4. If the activity appears unauthorized, follow the escalation policy and include the timestamps, source address and affected accounts.

The records alone do not establish a compromise. A high rating sets a review priority.

## Reproduce the test

Download [SentinelLog](SentinelLog.html) and open it locally. Save the following as a CSV file and select **Import a log**.

```csv
timestamp,user,source_ip,status
2025-07-30 08:15:00,guest,10.0.0.100,Failed
2025-07-30 08:15:05,guest,10.0.0.100,Failed
2025-07-30 08:15:10,guest,10.0.0.100,Failed
```
