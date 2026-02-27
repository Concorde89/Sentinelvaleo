# AutoIncentive + Sentinel Integration

<p align="center">
  <img src="https://qtrypzzcjebvfcihiynt.supabase.co/storage/v1/object/public/base44-prod/public/68fdfe82a5012368ff3c6408/1ad81a7a9_xlogo.jpg" width="80" alt="AutoIncentive" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <strong>+</strong>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://sentinel.valeocash.com/sentinel_logo.png" width="80" alt="Sentinel" />
</p>

<p align="center">
  <strong>Enterprise-grade x402 payments with audit, compliance, and budget controls.</strong>
</p>

<p align="center">
  <a href="https://autoincentive.online">AutoIncentive</a> •
  <a href="https://sentinel.valeocash.com">Sentinel</a> •
  <a href="https://github.com/coinbase/x402">x402 Protocol</a>
</p>

---

## Overview

This repository provides integration guides for using [AutoIncentive](https://autoincentive.online) x402 payment infrastructure with [Sentinel](https://sentinel.valeocash.com) enterprise compliance layer.

**AutoIncentive** provides:
- Fast, low-cost x402 payment settlement (Base + Solana)
- Pay-per-request API endpoints (X/Twitter, DexScreener, Polymarket)
- AI agent payment infrastructure

**Sentinel** provides:
- Budget enforcement (per-call, hourly, daily, lifetime)
- Full audit trails with cryptographic receipts
- Spike detection and alerting
- Human approval workflows
- Compliance reporting and CSV export

**Together:** Your AI agents get cheap, fast payments with enterprise-grade controls.

---

## Why Use Both?

| Challenge | AutoIncentive | Sentinel | Combined |
|-----------|---------------|----------|----------|
| Payment settlement | ✅ Base + Solana | — | ✅ |
| Low fees | ✅ ~$0.001/tx | — | ✅ |
| Budget limits | — | ✅ Per-call, daily, total | ✅ |
| Audit trail | — | ✅ Full history + receipts | ✅ |
| Compliance reports | — | ✅ CSV/JSON export | ✅ |
| Approval workflows | — | ✅ Human-in-the-loop | ✅ |

---

## Quick Start

### 1. Install

```bash
npm install @x402/fetch @x402sentinel/x402
```

### 2. Setup

```typescript
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { wrapWithSentinel } from "@x402sentinel/x402";

// x402 client with AutoIncentive facilitator
const client = new x402Client({
  facilitatorUrl: "https://facilitator.x402endpoints.online",
});

const payingFetch = wrapFetchWithPayment(fetch, client, { signer });

// Add Sentinel for audit + budget
const secureFetch = wrapWithSentinel(payingFetch, {
  agentId: "my-agent",
  budget: {
    maxPerDay: "50.00",
    maxPerCall: "1.00",
  },
});

// Use it
const response = await secureFetch("https://x.x402endpoints.online/tweets/123");
```

That's it. Every payment is now tracked and budget-controlled.

---

## Documentation

| Guide | Description |
|-------|-------------|
| [Facilitator + Sentinel Integration](./docs/facilitator-sentinel-integration.md) | General integration guide for all AutoIncentive services |
| [X API + Sentinel Implementation](./docs/x-api-sentinel-implementation.md) | Full implementation guide for X/Twitter API with Sentinel |

---

## AutoIncentive Endpoints

These x402-enabled endpoints work seamlessly with Sentinel:

### X/Twitter API
| Endpoint | Price | Description |
|----------|-------|-------------|
| `x.x402endpoints.online/tweets/:id` | $0.0015 | Get tweet by ID |
| `x.x402endpoints.online/search` | $0.015 | Search recent tweets |
| `x.x402endpoints.online/users/:id` | $0.0015 | Get user profile |
| `x.x402endpoints.online/users/:id/tweets` | $0.003 | Get user timeline |

### DexScreener
| Endpoint | Price | Description |
|----------|-------|-------------|
| `dexscreener.x402endpoints.online/tokens/:address` | $0.001 | Token analytics |
| `dexscreener.x402endpoints.online/pairs/:chain/:address` | $0.001 | Pair data |

### Polymarket
| Endpoint | Price | Description |
|----------|-------|-------------|
| `polymarket.x402endpoints.online/markets` | $0.01 | List markets |
| `polymarket.x402endpoints.online/markets/:id` | $0.01 | Market details |

---

## Facilitator Details

AutoIncentive operates a public x402 facilitator for payment verification and settlement.

**Endpoint:** `https://facilitator.x402endpoints.online`

| Network | Signer Address | Currency |
|---------|----------------|----------|
| Base | `0xDCab6a5ddEB65De28BEDD218F9be1DBf5011D02C` | USDC |
| Solana | `9JRPU5K4haWWo1g3WSjCaq283uYcbxvfdEATkaSLw9X8` | USDC |

**Gas costs:**
- Base: ~$0.001 per settlement
- Solana: ~$0.0001 per settlement

---

## Use Cases

### AI Agent Fleet Management
```typescript
// Each agent gets its own budget
const researchAgent = wrapWithSentinel(payingFetch, {
  agentId: "research-bot",
  team: "data-ops",
  budget: { maxPerDay: "25.00" },
});

const socialAgent = wrapWithSentinel(payingFetch, {
  agentId: "social-monitor",
  team: "marketing",
  budget: { maxPerDay: "10.00" },
});
```

### Enterprise Compliance
```typescript
const secureFetch = wrapWithSentinel(payingFetch, {
  agentId: "prod-agent",
  humanSponsor: "ops@company.com",
  
  budget: {
    maxPerDay: "100.00",
    requireApproval: {
      above: "25.00",
      handler: slackApprovalFlow,
    },
  },
  
  audit: {
    enabled: true,
    storage: "jsonl",
    filePath: "./audit-log.jsonl",
  },
});
```

### Cost Monitoring
```typescript
import { AuditLogger } from "@x402sentinel/x402";

const logger = new AuditLogger({ storage: myStorage });

// Daily spend report
const summary = await logger.summarize({
  team: "data-ops",
  startTime: Date.now() - 86400000,
});

console.log(`Total: $${summary.total_spend}`);
console.log(`Requests: ${summary.count}`);
```

---

## Framework Support

Sentinel provides one-liner integrations:

| Framework | Package |
|-----------|---------|
| Express | `@x402sentinel/express` |
| Next.js | `@x402sentinel/next` |
| LangChain | `@x402sentinel/langchain` |
| Vercel AI SDK | `@x402sentinel/vercel-ai` |

See [implementation guide](./docs/x-api-sentinel-implementation.md#framework-examples) for examples.

---

## Links

### AutoIncentive
- Website: https://autoincentive.online
- Facilitator: https://github.com/Concorde89/facilitator
- X/Twitter: [@Autoincentiv3](https://x.com/Autoincentiv3)

### Sentinel
- Website: https://sentinel.valeocash.com
- SDK: https://github.com/valeo-cash/Sentinel
- NPM: [@x402sentinel/x402](https://www.npmjs.com/package/@x402sentinel/x402)

### x402 Protocol
- Specification: https://github.com/coinbase/x402
- Documentation: https://x402.org

---

## Contributing

We welcome contributions! If you have:
- Bug fixes or improvements
- Additional framework integrations
- New use case examples

Please open a PR or issue.

---

## License

MIT — see [LICENSE](./LICENSE)

---

<p align="center">
  Built with ❤️ by <a href="https://autoincentive.online">AutoIncentive</a>
</p>
