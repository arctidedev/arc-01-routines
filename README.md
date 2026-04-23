# ARC-01 · Claude Code Routines Starter Pack

Eight production Claude Code Routines for indie developers. Scheduled, API-triggered, and webhook-driven automations. Built on the stack Arctide runs in production.

## Get the pack

$49 lifetime, single seat, 30-day refund.

- Purchase: https://arctide.dev/products/arc-01
- LemonSqueezy: https://arctide.lemonsqueezy.com/checkout/buy/91b679b2-051a-4116-91db-51234b46a009
- Gumroad: https://arctide.gumroad.com/l/arc-01-claude-code-routines-starter

## What's inside

1. daily-standup
2. revenue-monitor
3. ci-repair-dispatch
4. backlog-blitz
5. trend-scout
6. review-miner
7. launch-amplifier
8. self-improver

Each ships with a JSON routine definition, a TypeScript reference implementation against `@anthropic-ai/sdk`, a config example, and a README.

## GitHub Actions wrapper

A thin GitHub Actions wrapper lives in this repo (coming soon). Buyers who want to run ARC-01 routines inside a CI pipeline can reference them via:

```yaml
- uses: arctidedev/arc-01-routines@v1
  with:
    routine: standup
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

The wrapper source ships alongside the product download.

## Support

hello@arctide.dev. Direct line to a small team at Arctide, not a help desk.

## License

Single-seat lifetime. Use on any machines you own. No redistribution. Full terms in the product ZIP.

## About Arctide

Arctide is a one-person studio building focused tools for iOS, AI, and developer experience. https://arctide.dev
