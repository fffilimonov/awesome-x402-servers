# Awesome x402 Servers

Awesome Servers with x402 Payment Protocol Integration

> 📅 Updated for June 2025 release of x402 Whitepaper and Protocol Specs

---

## 📄 What is x402?

x402 is an open payment protocol built on top of HTTP using the long-reserved `402 Payment Required` status code. It enables AI agents, clients, and web services to conduct **autonomous pay-per-use payments** using stablecoins such as USDC on EVM-compatible blockchains.

It allows seamless machine-native transactions:

* No API keys
* No subscriptions
* No accounts
* No chargebacks
* Instant payments

**Read the full [x402 Whitepaper](https://x402.org)**

---

## 📁 Community Servers

* Proxy402 - Monetize any link in seconds. [Website](https://proxy402.com) [Github](https://github.com/Fewsats/proxy402)

---

* DocSmith Paid Document API - pay-per-call document processing over x402 v2 on Base mainnet, USDC settling to `0x7D3142475b7f1E59908f44990267bA06aBEB7B8D`. `/v1/text/extract` extracts text from PDF, DOCX, TXT, CSV, TSV, JSON or Markdown at $0.02 per document; `/v1/table/normalize` turns messy CSV/TSV into clean rows with per-column statistics at $0.002 per row ($0.02 minimum per call); `/v1/invoice/parse` returns vendor, amount, date, currency and invoice number with confidence scores at $0.01 per document. No API keys, no signup, no subscription. Free demo route `GET /v1/demo` needs no parameters and returns a built-in sample invoice parse (5 requests per hour per IP); machine-readable price list at `/v1/pricing`. [Website](https://47.85.56.25.sslip.io) [Docs](https://oleenwang.github.io/docsmith/) [Github](https://github.com/oleenwang/docsmith)
## Dashboard

* Base Mainnet Charts by programmer [Dune Analytics](https://dune.com/programmer/x402-base-mainnet)
* x402 @lifewillbeokay [Dune Analytics](https://dune.com/lifewillbeokay/x402)


## Demos / Talks

* x402: Building dynamic tools for AI agents, demos, and use-cases. [Youtube](https://www.youtube.com/watch?v=pL5LxhZ8iCY&t=1744s) 
* x402: Internet Native Payments for Humans and AI Agents. [Youtube](https://www.youtube.com/watch?v=_APaEVnyNWE)

---

## 📅 Supported Schemes

* **exact** (current): Uses EIP-3009 (`transferWithAuthorization`)
* **permit** (experimental): Uses EIP-2612 (`permit`) — enables streaming / usage-based payments via routing contracts.
* Future: Hybrid escrow-based settlement and multicall batching.

---

## 💪 Why x402?

* Built for **agentic commerce**
* Instant micropayments (\$0.001 per request possible)
* Supports AI agents, APIs, content paywalls, cloud compute, etc.
* No subscriptions, no API keys, no manual billing

---

## 🔎 Further Reading

* [x402 Whitepaper (May 2025)](https://x402.org)
* [EIP-3009 Spec](https://eips.ethereum.org/EIPS/eip-3009)
* [Docs](https://x402.gitbook.io/)
---

## 📗 Community

* [Reddit x402](https://www.reddit.com/r/x402)
* [Discord - Coinbase Developer Platform](https://discord.gg/invite/cdp)
* [GitHub - x402](https://github.com/coinbase/x402)
