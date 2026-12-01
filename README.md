# Radar Cripto Omega — x402 v2 M2M API Suite (Base Mainnet)

Pay-per-call **x402 v2 (CAIP-2 `eip155:8453`)** API suite settling directly in **USDC on Base Mainnet** via PayAI Facilitator. Zero API keys, zero subscriptions, zero signup friction — built for autonomous AI agents and developers.

- **Try instantly on Poncho:** https://tryponcho.com/m/x402.omegascriptsvip.com
- **Live on-chain metrics (x402scan):** https://www.x402scan.com/recipient/0x1f4EE77D40AF1bb7b2B88AEBB34dE41048623E59/resources
- **Base API Origin:** `https://x402.omegascriptsvip.com`
- **Settlement Asset:** USDC on Base (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Protocol:** x402 v1 & v2 (`eip155:8453`)

---

## Live Endpoints & Pricing

| Endpoint | Method | Price (USDC) | Description |
| :--- | :--- | :--- | :--- |
| `/x402/domain` | `POST` | `$0.02` | SSL certificate, RDAP domain age, and crypto phishing risk audit |
| `/x402/wallet` | `POST` | `$0.03` | Base wallet ETH/USDC balances, tx count, EOA/contract check & activity tier |
| `/x402/scrape` | `POST` | `$0.04` | Headless Chromium URL-to-clean-Markdown extractor (JS-rendered pages) |
| `/x402/audit-code` | `POST` | `$0.08` | Static security scanner for Solidity, Python, and JavaScript |
| `/x402/ocr` | `POST` | `$0.08` | PDF and image OCR to structured Markdown |
| `/x402/scan` | `POST` | `$0.10` | Multi-chain EVM & Solana anti-rug and honeypot security report |
| `/x402/transcribe` | `POST` | `$0.10` | GPU-accelerated Whisper audio transcription with timestamps |
| `/x402/card` | `POST` | `$0.25` | High-res PNG anti-rug visual summary card |

---

## How Payment Works (HTTP 402 Flow)

1. Your agent sends a standard `POST` request to any endpoint (for example `/x402/domain`).
2. The server responds with `HTTP 402 Payment Required` containing the exact USDC amount and Base payment requirements.
3. Your x402 client signs the authorization and retries the request with the payment header.
4. Payment is verified and settled on Base Mainnet in ~2 seconds, and the server immediately returns `200 OK` with structured JSON.

### Quickstart (Test the 402 Challenge with `curl`)

```bash
curl -i -X POST https://x402.omegascriptsvip.com/x402/domain \
  -H "Content-Type: application/json" \
  -d '{"domain": "basescan.org"}'
```

### Quickstart with an x402 Client (Python / JS)

Any x402-compatible agent client (Poncho, Coinbase x402 SDK, PayAI client) can consume these endpoints automatically with a funded Base USDC wallet:

```text
# Example prompt inside Poncho:
Use Radar Cripto Omega + x402 M2M Suite endpoint /x402/scan to analyze token 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913 on Base.
```

---

## Architecture

- **Primary Gateway (`FastAPI` + `uvicorn`):** Always-on low-power Linux node handling x402 v1/v2 verification, Base RPC queries, domain audits, DexScreener/GoPlus/RugCheck aggregation, and static code scanning.
- **Headless Worker:** Dedicated Chromium node for clean JS-rendered Markdown extraction (`/x402/scrape`).
- **GPU Worker:** CUDA-accelerated Whisper node for fast audio transcription with timestamps (`/x402/transcribe`).

---

## Links & Support

- **Poncho Storefront:** https://tryponcho.com/m/x402.omegascriptsvip.com
- **x402scan Explorer:** https://www.x402scan.com/recipient/0x1f4EE77D40AF1bb7b2B88AEBB34dE41048623E59
- **Recipient Wallet (Base):** `0x1f4EE77D40AF1bb7b2B88AEBB34dE41048623E59`
