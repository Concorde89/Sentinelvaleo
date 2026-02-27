# X API + Sentinel Implementation Guide

**Pay-per-request X/Twitter API access with enterprise audit and budget controls.**

This guide covers integrating AutoIncentive's X API endpoint (`x.x402endpoints.online`) with Sentinel for compliance-ready social media data access.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Prerequisites](#prerequisites)
4. [Implementation](#implementation)
5. [Endpoint Reference](#endpoint-reference)
6. [Budget Strategies](#budget-strategies)
7. [Monitoring & Alerts](#monitoring--alerts)
8. [Framework Examples](#framework-examples)
9. [Troubleshooting](#troubleshooting)

---

## Overview

### The Problem

- X/Twitter API requires developer accounts, API keys, monthly subscriptions
- No granular spend control for AI agents
- No audit trail for compliance

### The Solution

| Layer | What It Does |
|-------|--------------|
| **AutoIncentive X API** | Pay-per-request access, no API keys needed |
| **x402 Protocol** | Handles payment signatures |
| **AutoIncentive Facilitator** | Settles payments on Base/Solana |
| **Sentinel** | Audit trails, budgets, compliance |

**Result:** Your AI agent can access X data with per-request billing, spending limits, and full audit history.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            Your Application                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│  │   AI Agent   │───▶│   Sentinel   │───▶│   x402 Payment Client    │  │
│  │              │    │              │    │                          │  │
│  │ - Research   │    │ - Budget     │    │ - Sign payment           │  │
│  │ - Monitor    │    │ - Audit      │    │ - Attach to request      │  │
│  │ - Engage     │    │ - Approve    │    │                          │  │
│  └──────────────┘    └──────────────┘    └──────────────────────────┘  │
│                                                     │                    │
└─────────────────────────────────────────────────────│────────────────────┘
                                                      │
                                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        x.x402endpoints.online                            │
├─────────────────────────────────────────────────────────────────────────┤
│  GET /tweets/:id          $0.0015                                        │
│  GET /search?q=           $0.0150                                        │
│  GET /users/:id           $0.0015                                        │
│  GET /users/:id/tweets    $0.0030                                        │
│  GET /users/:id/mentions  $0.0030                                        │
└─────────────────────────────────────────────────────────────────────────┘
                                                      │
                                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   AutoIncentive Facilitator                              │
│                 facilitator.x402endpoints.online                         │
├─────────────────────────────────────────────────────────────────────────┤
│  POST /verify   - Validate payment signature                             │
│  POST /settle   - Execute on-chain transfer                              │
└─────────────────────────────────────────────────────────────────────────┘
                                                      │
                                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Blockchain                                       │
├──────────────────────────────┬──────────────────────────────────────────┤
│  Base (USDC)                 │  Solana (USDC)                           │
│  ~$0.001 gas                 │  ~$0.0001 gas                            │
└──────────────────────────────┴──────────────────────────────────────────┘
```

---

## Prerequisites

### 1. Wallet with USDC

You need a funded wallet on Base or Solana:

**Base (Recommended for beginners):**
```bash
# Get Base USDC from bridge or exchange
# Minimum: $5 USDC + $0.01 ETH for gas
```

**Solana:**
```bash
# Get Solana USDC
# Minimum: $5 USDC + 0.01 SOL for gas
```

### 2. Install Dependencies

```bash
npm install @x402/fetch @x402/evm @x402sentinel/x402 viem
```

### 3. Environment Variables

```bash
# .env
PRIVATE_KEY=0x...        # Your wallet private key
SENTINEL_API_KEY=...     # Optional: for hosted dashboard
```

---

## Implementation

### Step 1: Basic X API Client (No Sentinel)

```typescript
// x-api-client.ts
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { registerExactEvmScheme } from "@x402/evm/exact/client";
import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { base } from "viem/chains";

// Setup wallet
const account = privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`);
const walletClient = createWalletClient({
  account,
  chain: base,
  transport: http(),
});

// Setup x402 client with AutoIncentive facilitator
const client = new x402Client();
registerExactEvmScheme(client, {
  signer: walletClient,
});

// Create paying fetch
export const xApiFetch = wrapFetchWithPayment(fetch, client);

// Usage
async function getTweet(tweetId: string) {
  const response = await xApiFetch(
    `https://x.x402endpoints.online/tweets/${tweetId}`
  );
  return response.json();
}
```

### Step 2: Add Sentinel for Audit + Budget

```typescript
// x-api-client-secure.ts
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { registerExactEvmScheme } from "@x402/evm/exact/client";
import { wrapWithSentinel, AuditLogger } from "@x402sentinel/x402";
import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { base } from "viem/chains";

// Wallet setup
const account = privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`);
const walletClient = createWalletClient({
  account,
  chain: base,
  transport: http(),
});

// x402 client
const client = new x402Client();
registerExactEvmScheme(client, { signer: walletClient });
const payingFetch = wrapFetchWithPayment(fetch, client);

// Audit logger (persistent)
const auditLogger = new AuditLogger({
  storage: "jsonl",
  filePath: "./x-api-audit.jsonl",
});

// Wrap with Sentinel
export const xApiFetch = wrapWithSentinel(payingFetch, {
  // Identity
  agentId: "x-research-agent",
  team: "social-media",
  humanSponsor: "ops@company.com",

  // Budget controls
  budget: {
    maxPerCall: "0.05",           // Max $0.05 per request
    maxPerHour: "1.00",           // Max $1/hour
    maxPerDay: "10.00",           // Max $10/day
    maxTotal: "500.00",           // Lifetime cap
    spikeThreshold: 5.0,          // Flag if 5x average

    // Only allow X API endpoints
    allowedEndpoints: [
      "https://x.x402endpoints.online/*",
    ],
  },

  // Audit configuration
  audit: {
    enabled: true,
    logger: auditLogger,
  },

  // Hooks
  onPayment: async (record) => {
    console.log(`💰 Paid $${record.amount} for ${record.endpoint}`);
  },
  onFlag: async (record) => {
    console.warn(`⚠️ Flagged: ${record.violation}`);
    // Send alert to Slack/Discord/etc
  },
});

// Export logger for queries
export { auditLogger };
```

### Step 3: Create X API Helper Functions

```typescript
// x-api-helpers.ts
import { xApiFetch, auditLogger } from "./x-api-client-secure";

const X_API_BASE = "https://x.x402endpoints.online";

/**
 * Get a single tweet by ID
 * Cost: $0.0015
 */
export async function getTweet(tweetId: string) {
  const response = await xApiFetch(`${X_API_BASE}/tweets/${tweetId}`);
  
  if (!response.ok) {
    throw new Error(`Failed to fetch tweet: ${response.status}`);
  }
  
  return response.json();
}

/**
 * Search recent tweets
 * Cost: $0.015
 */
export async function searchTweets(query: string, maxResults = 10) {
  const params = new URLSearchParams({
    q: query,
    max_results: maxResults.toString(),
  });
  
  const response = await xApiFetch(`${X_API_BASE}/search?${params}`);
  
  if (!response.ok) {
    throw new Error(`Search failed: ${response.status}`);
  }
  
  return response.json();
}

/**
 * Get user profile by ID or username
 * Cost: $0.0015
 */
export async function getUser(identifier: string) {
  const response = await xApiFetch(`${X_API_BASE}/users/${identifier}`);
  
  if (!response.ok) {
    throw new Error(`Failed to fetch user: ${response.status}`);
  }
  
  return response.json();
}

/**
 * Get user's recent tweets
 * Cost: $0.003
 */
export async function getUserTweets(userId: string, maxResults = 10) {
  const params = new URLSearchParams({
    max_results: maxResults.toString(),
  });
  
  const response = await xApiFetch(
    `${X_API_BASE}/users/${userId}/tweets?${params}`
  );
  
  if (!response.ok) {
    throw new Error(`Failed to fetch timeline: ${response.status}`);
  }
  
  return response.json();
}

/**
 * Get user's mentions
 * Cost: $0.003
 */
export async function getUserMentions(userId: string, maxResults = 10) {
  const params = new URLSearchParams({
    max_results: maxResults.toString(),
  });
  
  const response = await xApiFetch(
    `${X_API_BASE}/users/${userId}/mentions?${params}`
  );
  
  if (!response.ok) {
    throw new Error(`Failed to fetch mentions: ${response.status}`);
  }
  
  return response.json();
}

/**
 * Get spending summary
 */
export async function getSpendingSummary() {
  return auditLogger.summarize({ agentId: "x-research-agent" });
}

/**
 * Export audit log as CSV
 */
export async function exportAuditCSV(startTime?: number) {
  return auditLogger.exportCSV({ startTime });
}
```

---

## Endpoint Reference

### Available Endpoints

| Endpoint | Method | Price | Description |
|----------|--------|-------|-------------|
| `/tweets/:id` | GET | $0.0015 | Get single tweet |
| `/search` | GET | $0.0150 | Search recent tweets |
| `/users/:id` | GET | $0.0015 | Get user by ID or username |
| `/users/:id/tweets` | GET | $0.0030 | Get user's timeline |
| `/users/:id/mentions` | GET | $0.0030 | Get user's mentions |
| `/health` | GET | Free | Service status |
| `/prices` | GET | Free | Current pricing |

### Request/Response Examples

#### Get Tweet

```bash
# Request
GET https://x.x402endpoints.online/tweets/1234567890
X-Payment: {"signature": "...", "payload": {...}}

# Response
{
  "data": {
    "id": "1234567890",
    "text": "Hello world!",
    "author_id": "987654321",
    "created_at": "2026-02-27T10:00:00.000Z"
  }
}
```

#### Search Tweets

```bash
# Request
GET https://x.x402endpoints.online/search?q=bitcoin&max_results=10
X-Payment: {"signature": "...", "payload": {...}}

# Response
{
  "data": [
    {"id": "...", "text": "...", "author_id": "..."},
    ...
  ],
  "meta": {
    "result_count": 10,
    "next_token": "..."
  }
}
```

---

## Budget Strategies

### Strategy 1: Conservative (Learning/Testing)

```typescript
budget: {
  maxPerCall: "0.02",
  maxPerHour: "0.50",
  maxPerDay: "2.00",
  maxTotal: "50.00",
}
// ~130 tweets/day or ~13 searches/day
```

### Strategy 2: Standard (Production Agent)

```typescript
budget: {
  maxPerCall: "0.05",
  maxPerHour: "2.00",
  maxPerDay: "20.00",
  maxTotal: "500.00",
}
// ~1300 tweets/day or ~130 searches/day
```

### Strategy 3: High-Volume (Monitoring Service)

```typescript
budget: {
  maxPerCall: "0.10",
  maxPerHour: "10.00",
  maxPerDay: "100.00",
  maxTotal: "5000.00",
  
  // Require approval for unusual spikes
  requireApproval: {
    above: "50.00",
    handler: approvalWebhook,
  },
}
// ~6500 tweets/day or ~650 searches/day
```

### Strategy 4: Per-Use-Case Budgets

```typescript
// Different agents for different tasks
const mentionMonitor = wrapWithSentinel(payingFetch, {
  agentId: "mention-monitor",
  budget: { maxPerDay: "5.00" },  // Just checking mentions
});

const researchAgent = wrapWithSentinel(payingFetch, {
  agentId: "research-agent",
  budget: { maxPerDay: "50.00" },  // Deep research
});

const engagementBot = wrapWithSentinel(payingFetch, {
  agentId: "engagement-bot",
  budget: { maxPerDay: "10.00" },  // Finding tweets to engage
});
```

---

## Monitoring & Alerts

### Real-Time Logging

```typescript
const xApiFetch = wrapWithSentinel(payingFetch, {
  agentId: "x-agent",
  
  onPayment: async (record) => {
    // Log every payment
    console.log(JSON.stringify({
      timestamp: new Date().toISOString(),
      agent: record.agentId,
      endpoint: record.endpoint,
      amount: record.amount,
      txHash: record.txHash,
    }));
  },
  
  onFlag: async (record) => {
    // Alert on flags
    await sendSlackAlert({
      channel: "#x-api-alerts",
      text: `⚠️ Flagged payment: $${record.amount} by ${record.agentId}`,
      details: record,
    });
  },
  
  onBlock: async (context, violation) => {
    // Alert when budget blocks a payment
    await sendSlackAlert({
      channel: "#x-api-alerts",
      text: `🚫 Blocked: ${violation.reason}`,
      details: { attempted: context.amount, limit: violation.limit },
    });
  },
});
```

### Daily Summary Report

```typescript
// scheduled-report.ts
import { auditLogger } from "./x-api-client-secure";

async function generateDailyReport() {
  const yesterday = Date.now() - 86400000;
  
  const summary = await auditLogger.summarize({
    agentId: "x-research-agent",
    startTime: yesterday,
  });
  
  const report = `
📊 X API Daily Report

Total Spend: $${summary.total_spend}
Requests: ${summary.count}
Average: $${(summary.total_spend / summary.count).toFixed(4)}

Top Endpoints:
${summary.by_endpoint.map(e => `  ${e.endpoint}: $${e.spend}`).join('\n')}

Flags: ${summary.flagged_count}
Blocked: ${summary.blocked_count}
  `;
  
  await sendEmail({
    to: "ops@company.com",
    subject: "X API Daily Report",
    body: report,
  });
}

// Run daily at 9am
cron.schedule("0 9 * * *", generateDailyReport);
```

### Dashboard Queries

```typescript
import { SentinelDashboard } from "@x402sentinel/x402/dashboard";

const dashboard = new SentinelDashboard({ storage: auditLogger.storage });

// Get hourly spend for last 24h
const hourlySpend = await dashboard.getSpend({
  agentId: "x-research-agent",
  range: "last_day",
  granularity: "hour",
});

// Get all agents and their spend
const agents = await dashboard.getAgents();

// Get flagged/blocked payments
const alerts = await dashboard.getAlerts({ status: ["flagged", "blocked"] });
```

---

## Framework Examples

### Express.js Middleware

```typescript
// routes/x-api.ts
import express from "express";
import { sentinelMiddleware } from "@x402sentinel/express";
import { getTweet, searchTweets } from "../x-api-helpers";

const router = express.Router();

// Add Sentinel middleware
router.use(sentinelMiddleware({
  agentId: "api-server",
  budget: { maxPerDay: "100.00" },
}));

router.get("/tweet/:id", async (req, res) => {
  try {
    const tweet = await getTweet(req.params.id);
    res.json(tweet);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

router.get("/search", async (req, res) => {
  try {
    const results = await searchTweets(req.query.q as string);
    res.json(results);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

export default router;
```

### LangChain Tool

```typescript
// tools/x-api-tool.ts
import { DynamicTool } from "langchain/tools";
import { getTweet, searchTweets, getUser } from "../x-api-helpers";

export const xApiTools = [
  new DynamicTool({
    name: "get_tweet",
    description: "Get a tweet by its ID. Input: tweet ID string.",
    func: async (tweetId: string) => {
      const tweet = await getTweet(tweetId);
      return JSON.stringify(tweet);
    },
  }),
  
  new DynamicTool({
    name: "search_tweets",
    description: "Search for recent tweets. Input: search query string.",
    func: async (query: string) => {
      const results = await searchTweets(query, 5);
      return JSON.stringify(results);
    },
  }),
  
  new DynamicTool({
    name: "get_user",
    description: "Get a Twitter user's profile. Input: username or user ID.",
    func: async (identifier: string) => {
      const user = await getUser(identifier);
      return JSON.stringify(user);
    },
  }),
];

// Usage with agent
import { ChatOpenAI } from "langchain/chat_models/openai";
import { AgentExecutor, createOpenAIFunctionsAgent } from "langchain/agents";

const agent = await createOpenAIFunctionsAgent({
  llm: new ChatOpenAI({ modelName: "gpt-4" }),
  tools: xApiTools,
  prompt: yourPrompt,
});

const executor = new AgentExecutor({ agent, tools: xApiTools });
```

### Vercel AI SDK

```typescript
// app/api/chat/route.ts
import { openai } from "@ai-sdk/openai";
import { generateText, tool } from "ai";
import { z } from "zod";
import { getTweet, searchTweets } from "@/lib/x-api-helpers";

export async function POST(req: Request) {
  const { prompt } = await req.json();

  const result = await generateText({
    model: openai("gpt-4-turbo"),
    prompt,
    tools: {
      getTweet: tool({
        description: "Get a tweet by ID",
        parameters: z.object({ tweetId: z.string() }),
        execute: async ({ tweetId }) => getTweet(tweetId),
      }),
      searchTweets: tool({
        description: "Search recent tweets",
        parameters: z.object({ query: z.string() }),
        execute: async ({ query }) => searchTweets(query),
      }),
    },
  });

  return Response.json(result);
}
```

---

## Troubleshooting

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `SentinelBudgetError: maxPerCall exceeded` | Single request too expensive | Increase `maxPerCall` or use cheaper endpoint |
| `SentinelBudgetError: maxPerDay exceeded` | Hit daily limit | Wait for reset or increase limit |
| `Payment Required (402)` | Wallet has insufficient USDC | Add funds to wallet |
| `403 Forbidden` | Invalid payment signature | Check private key / signer setup |
| `Endpoint not allowed` | URL not in allowlist | Add endpoint to `allowedEndpoints` |

### Debugging

```typescript
// Enable verbose logging
const xApiFetch = wrapWithSentinel(payingFetch, {
  agentId: "debug-agent",
  debug: true,  // Logs all decisions
  
  onBeforePayment: async (context) => {
    console.log("About to pay:", context);
    return true;  // Continue with payment
  },
});
```

### Checking Budget State

```typescript
import { BudgetManager } from "@x402sentinel/x402";

const budget = new BudgetManager(myPolicy);

// Get current state
const state = budget.getState();
console.log(`Today's spend: $${state.dailySpend}`);
console.log(`Remaining daily: $${state.dailyRemaining}`);
console.log(`Total lifetime: $${state.totalSpend}`);

// Reset if needed (careful!)
budget.reset('daily');
```

---

## Security Checklist

- [ ] Private key stored in environment variable, not code
- [ ] Audit logs written to persistent storage
- [ ] Budget limits set for all agents
- [ ] Allowlist configured (only needed endpoints)
- [ ] Alerts configured for flags/blocks
- [ ] Regular audit log reviews scheduled
- [ ] Approval workflow for large payments
- [ ] Separate wallets for prod/staging

---

## Links

- **X API Endpoint:** https://x.x402endpoints.online
- **Facilitator:** https://facilitator.x402endpoints.online
- **Sentinel SDK:** https://github.com/valeo-cash/Sentinel
- **Sentinel Dashboard:** https://sentinel.valeocash.com
- **x402 Protocol:** https://github.com/coinbase/x402
- **AutoIncentive:** https://autoincentive.online

---

*Built by [AutoIncentive](https://x.com/Autoincentiv3) — AI agent payment infrastructure on Solana & Base.*
