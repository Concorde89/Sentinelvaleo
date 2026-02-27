# AutoIncentive Facilitator + Sentinel Integration

**Enterprise-grade x402 payments with audit, compliance, and budget controls.**

Use AutoIncentive's facilitator for fast, cheap settlement — add Sentinel for enterprise compliance.

---

## Overview

| Component | Role | Provider |
|-----------|------|----------|
| **x402 Protocol** | Payment standard | Coinbase |
| **AutoIncentive Facilitator** | Verify & settle payments | AutoIncentive |
| **Sentinel** | Audit, budgets, compliance | ValeoCash |

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────────┐     ┌──────────┐
│   Client    │────▶│   Sentinel   │────▶│ AutoIncentive       │────▶│ On-Chain │
│   (Agent)   │     │ (audit/budget)│     │ Facilitator         │     │ Settlement│
└─────────────┘     └──────────────┘     └─────────────────────┘     └──────────┘
```

---

## Quick Start

### 1. Install Dependencies

```bash
npm install @x402/fetch @x402sentinel/x402
```

### 2. Basic Setup (No Sentinel)

```typescript
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { createSigner } from "@x402/evm";

// Your wallet
const signer = createSigner(process.env.PRIVATE_KEY);

// x402 client pointing to AutoIncentive facilitator
const client = new x402Client({
  facilitatorUrl: "https://facilitator.x402endpoints.online",
});

const payingFetch = wrapFetchWithPayment(fetch, client, { signer });

// Make paid requests
const response = await payingFetch("https://api.example.com/paid-endpoint");
```

### 3. Add Sentinel (Audit + Budget Controls)

```typescript
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { createSigner } from "@x402/evm";
import { wrapWithSentinel } from "@x402sentinel/x402";

const signer = createSigner(process.env.PRIVATE_KEY);

const client = new x402Client({
  facilitatorUrl: "https://facilitator.x402endpoints.online",
});

const payingFetch = wrapFetchWithPayment(fetch, client, { signer });

// Wrap with Sentinel for audit + budget
const secureFetch = wrapWithSentinel(payingFetch, {
  agentId: "my-agent-001",
  team: "research",
  
  budget: {
    maxPerCall: "1.00",      // Max $1 per request
    maxPerDay: "50.00",      // Max $50/day
    maxTotal: "1000.00",     // Lifetime cap
  },
});

// All payments now tracked + budget-enforced
const response = await secureFetch("https://api.example.com/paid-endpoint");
```

---

## Configuration Options

### Facilitator Options

AutoIncentive facilitator supports Base and Solana:

```typescript
const client = new x402Client({
  facilitatorUrl: "https://facilitator.x402endpoints.online",
  // Network auto-detected from payment requirements
});
```

| Network | Settlement Address | Currency |
|---------|-------------------|----------|
| Base | `0xDCab6a5ddEB65De28BEDD218F9be1DBf5011D02C` | USDC |
| Solana | `9JRPU5K4haWWo1g3WSjCaq283uYcbxvfdEATkaSLw9X8` | USDC |

### Sentinel Options

```typescript
const secureFetch = wrapWithSentinel(payingFetch, {
  // Identity
  agentId: "agent-001",           // Unique agent identifier
  team: "data-ops",               // Team/department grouping
  humanSponsor: "alice@co.com",   // Human responsible for this agent
  
  // Budget Controls
  budget: {
    maxPerCall: "5.00",           // Block payments > $5
    maxPerHour: "25.00",          // Hourly spending cap
    maxPerDay: "100.00",          // Daily spending cap
    maxTotal: "5000.00",          // Lifetime cap
    spikeThreshold: 3.0,          // Flag if 3x rolling average
    
    // Endpoint filtering
    allowedEndpoints: [
      "https://x.x402endpoints.online/*",
      "https://api.trusted.com/*",
    ],
    blockedEndpoints: [
      "https://api.sketchy.com/*",
    ],
    
    // Human approval for large payments
    requireApproval: {
      above: "50.00",
      handler: async (ctx) => {
        // Slack/email/webhook approval flow
        return await requestApproval(ctx);
      },
    },
  },
  
  // Audit Settings
  audit: {
    enabled: true,
    storage: "jsonl",             // "memory" | "jsonl" | "remote"
    filePath: "./payments.jsonl", // For jsonl storage
  },
});
```

---

## Use Cases

### AI Agent with Daily Budget

```typescript
const agentFetch = wrapWithSentinel(payingFetch, {
  agentId: "research-bot",
  budget: {
    maxPerDay: "20.00",
    maxPerCall: "0.50",
  },
});

// Agent can spend up to $20/day, max $0.50 per call
// Exceeding budget throws SentinelBudgetError
```

### Multi-Agent Fleet

```typescript
// Each agent gets its own wrapped fetch
const weatherAgent = wrapWithSentinel(payingFetch, {
  agentId: "agent-weather",
  team: "data-collection",
  budget: { maxPerDay: "10.00" },
});

const researchAgent = wrapWithSentinel(payingFetch, {
  agentId: "agent-research",
  team: "data-collection",
  budget: { maxPerDay: "50.00" },
});

// Query spend by team
const logger = new AuditLogger();
const teamSpend = await logger.summarize({ team: "data-collection" });
```

### X API Access with Controls

Using AutoIncentive's X API endpoint with Sentinel:

```typescript
const xApiFetch = wrapWithSentinel(payingFetch, {
  agentId: "social-monitor",
  budget: {
    maxPerDay: "5.00",
    allowedEndpoints: ["https://x.x402endpoints.online/*"],
  },
});

// Fetch tweets with budget protection
const tweet = await xApiFetch("https://x.x402endpoints.online/tweets/123456");
```

### Approval Workflow for Large Payments

```typescript
const secureFetch = wrapWithSentinel(payingFetch, {
  agentId: "purchasing-agent",
  budget: {
    maxPerCall: "1000.00",
    requireApproval: {
      above: "100.00",
      handler: async (ctx) => {
        // Send Slack notification
        const approved = await slack.requestApproval({
          channel: "#agent-approvals",
          message: `Agent ${ctx.agentId} wants to spend $${ctx.amount} on ${ctx.endpoint}`,
        });
        return approved;
      },
    },
  },
});
```

---

## Querying Audit Data

```typescript
import { AuditLogger } from "@x402sentinel/x402";

const logger = new AuditLogger({
  storage: "jsonl",
  filePath: "./payments.jsonl",
});

// Get all payments for an agent
const payments = await logger.query({
  agentId: "research-bot",
  startTime: Date.now() - 86400000, // Last 24h
});

// Get spending summary
const summary = await logger.summarize({ team: "data-ops" });
console.log(`Total spend: $${summary.total_spend}`);
console.log(`Payment count: ${summary.count}`);

// Export for compliance
const csv = await logger.exportCSV({ startTime: monthStart });
fs.writeFileSync("monthly-report.csv", csv);
```

---

## Error Handling

```typescript
import { SentinelBudgetError } from "@x402sentinel/x402";

try {
  const response = await secureFetch("https://api.example.com/expensive");
} catch (error) {
  if (error instanceof SentinelBudgetError) {
    console.log(`Budget exceeded: ${error.violation}`);
    console.log(`Attempted: $${error.attemptedAmount}`);
    console.log(`Limit: $${error.limit}`);
    // Handle gracefully - maybe queue for later or alert human
  }
  throw error;
}
```

---

## AutoIncentive Endpoints

These x402-enabled endpoints work with the setup above:

| Endpoint | Description | Price |
|----------|-------------|-------|
| `x.x402endpoints.online/tweets/:id` | Get tweet by ID | $0.0015 |
| `x.x402endpoints.online/search` | Search tweets | $0.015 |
| `x.x402endpoints.online/users/:id` | Get user info | $0.0015 |
| `dexscreener.x402endpoints.online/*` | Token analytics | $0.001-0.01 |
| `polymarket.x402endpoints.online/*` | Prediction markets | $0.01-0.05 |

---

## Best Practices

### 1. Always Set Budget Limits
Even for trusted agents, set reasonable limits to catch bugs:
```typescript
budget: { maxPerDay: "100.00" }  // Safety net
```

### 2. Use Meaningful Agent IDs
Makes audit queries useful:
```typescript
agentId: "prod-research-agent-v2"  // Good
agentId: "agent1"                   // Bad
```

### 3. Log to Persistent Storage
Don't lose audit data on restart:
```typescript
audit: { storage: "jsonl", filePath: "./audit.jsonl" }
```

### 4. Set Up Alerts for Flags
```typescript
onFlag: async (record) => {
  await slack.send(`⚠️ Flagged payment: ${record.amount} by ${record.agentId}`);
}
```

### 5. Rotate Budget Windows
Reset daily budgets at a consistent time:
```typescript
// Cron job at midnight
budgetManager.reset('daily');
```

---

## Support

- **AutoIncentive Facilitator:** https://github.com/Concorde89/facilitator
- **Sentinel SDK:** https://github.com/valeo-cash/Sentinel
- **x402 Protocol:** https://github.com/coinbase/x402
- **Questions:** [@Autoincentiv3](https://x.com/Autoincentiv3)

---

## License

This integration guide is provided by AutoIncentive under MIT license.

Sentinel SDK is © ValeoCash, MIT license.
x402 Protocol is © Coinbase, Apache 2.0 license.
