# Cost Tracking Reference

Tracking data stored at: `~/.banana/costs.json` (auto-initialized on first use)

## Pricing Table

| Model | 512 | 1K | 2K | 4K |
|-------|-----|-----|-----|-----|
| Nano Banana 2 (3.1-flash) | $0.020 | $0.067 | $0.134 | $0.268 |
| Nano Banana Original (2.5-flash) | — | $0.039 | — | — |
| Batch API | 50% of above |

Verify current pricing: https://ai.google.dev/gemini-api/docs/pricing

## Free Tier Limits
- ~10 RPM (requests per minute)
- ~500 RPD (requests per day)
- Resets at midnight Pacific time

## Commands

```
/banana cost log             — Record a generation event
/banana cost summary         — Total costs + last 7 days
/banana cost today           — Current day usage
/banana cost estimate N      — Project cost for N generations
/banana cost reset           — Clear ledger (with confirmation)
```

## Cost Estimation Examples

| Scenario | Calculation |
|----------|-------------|
| 10 × 1K images, Nano Banana 2 | 10 × $0.067 = $0.67 |
| 5 × 4K hero images | 5 × $0.268 = $1.34 |
| 100-image batch (2K, 50% discount) | 100 × $0.067 = $6.70 |
| Free tier daily limit (1K) | ~500 × $0 = $0 |
