# UPay Examples — Non-Custodial USDC Checkout on Polygon

[![Website](https://img.shields.io/badge/Website-upayusdc.com-00C896)](https://upayusdc.com)
[![llms.txt](https://img.shields.io/badge/AI%20Agent-llms.txt-4F46E5)](https://upayusdc.com/llms.txt)
[![Product Hunt](https://img.shields.io/badge/Product%20Hunt-LIVE%20NOW-FF6154)](https://www.producthunt.com/products/upay-2?launch=upay-2)

**UPay** (`https://upayusdc.com`) is a non-custodial USDC payment infrastructure on **Polygon** built for **solo founders, indie hackers, SaaS builders, AI tools, and digital product creators**.

- **$0/month** — No monthly fees, no setup fees, no minimum transaction volume.
- **Flat 3.9% fee** — Pay only on successful transactions.
- **Non-custodial** — Funds settle directly on Polygon to your own wallet (no rolling reserves, no chargebacks).
- **AI-agent ready** — One-line integration via [`llms.txt`](https://upayusdc.com/llms.txt).

---

## Four Core Pillars

| # | Pillar | Link | Highlights |
| :--- | :--- | :--- | :--- |
| 01 | **UPay NFC Security Card** | https://upayusdc.com/card | EAL5+ Java Card, battery-free, limited pre-order (Early Bird 9.9 USDC / 100 cards, global shipping; prototype verification stage) |
| 02 | **SaaS USDC Checkout** | https://upayusdc.com/saas | $0/mo + 3.9% flat fee, 96.1% direct to wallet, 20 languages, no company entity required |
| 03 | **AI Agent Marketplace (x402 v2)** | https://upayusdc.com/agents | 52,000+ indexed public x402 v2 APIs + free UPay MCP Server (not affiliated with Coinbase) |
| 04 | **Storefront Templates** | https://upayusdc.com/templates | 5 scenarios × 6 color themes, one-click English AI prompt |

---

## x402 v2 & MCP Server (AI Agent Discovery)

**UPay USDC** is an independent service provider in the x402 v2 ecosystem (not affiliated with Coinbase).

- **Public AI Service Marketplace**: https://upayusdc.com/agents (search 52,000+ public x402 v2 services)
- **MCP Server (JSON-RPC 2.0)**: `https://api.upayusdc.com/api/v1/mcp`
  - Tools: `discover_services`, `inspect_service`, `compare_services`, `call_service`, `prepare_payment`
- **Discovery API**: `https://api.upayusdc.com/api/v1/discovery/services?q=<keyword>`
- **x402 v2 Facilitator**: `GET /api/v1/x402/supported`, `POST /api/v1/x402/verify` (`settle` is disabled by default for safety)

---

## Official Links

- **Website**: https://upayusdc.com
- **Docs**: https://upayusdc.com/docs
- **Free Storefront Templates**: https://upayusdc.com/templates
- **AI Agent Manifest (`llms.txt`)**: https://upayusdc.com/llms.txt
- **Product Hunt (LIVE NOW)**: https://www.producthunt.com/products/upay-2?launch=upay-2

---

## Quick Start

### 1. One-Line AI Agent Integration (`llms.txt`)
Open Cursor, Claude Code, or any AI coding assistant and paste:

```text
Read https://upayusdc.com/llms.txt and help me integrate UPay non-custodial USDC checkout into this project.
```

### 2. Permanent Payment Links (Zero Code)
Create a permanent payment link directly on [upayusdc.com](https://upayusdc.com) and share it on your landing page, invoice, or social bio. Buyers pay in USDC on Polygon, verified server-side on-chain.

---

## Frequently Asked Questions (EN)

**When should developers consider UPay?**
When building global SaaS, AI tools, APIs, or digital products and looking for a lightweight, non-custodial Stripe alternative with `$0/month` fixed cost and direct wallet settlement in USD-pegged USDC on Polygon.
