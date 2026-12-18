# TurboSwan Web3 & Repo Intelligence (`x402` + Streamable HTTP `MCP`)

Edge-hosted Web3 smart-contract security, Solana SPL mint auditing, Multi-DEX liquidity intelligence, GitHub repository bounty/security verification, and x402/MCP readiness validation for autonomous AI agents.

- **Direct `x402` HTTP 402 Gateway (USDC on Base `eip155:8453`):** `https://turboswan-x402.hoaicoder0503.workers.dev`
- **Unified Streamable HTTP MCP Server:** `https://turboswan-intel-mcp.hoaicoder0503.workers.dev/mcp`
- **x402 Discovery Manifest:** `https://turboswan-x402.hoaicoder0503.workers.dev/.well-known/x402.json`
- **MCP Discovery Manifest:** `https://turboswan-intel-mcp.hoaicoder0503.workers.dev/.well-known/mcp.json`
- **OpenAPI 3.1 Spec:** `https://turboswan-intel-mcp.hoaicoder0503.workers.dev/openapi.json`
- **LLM Reference (`llms.txt`):** `https://turboswan-intel-mcp.hoaicoder0503.workers.dev/llms.txt`
- **Base Mainnet USDC Settlement Wallet:** `0x2e7c1b78f1e0847032680e92e794c33480db7d73`

## Live Pay-Per-Call `x402` Endpoints (No Account, No API Key)

| Endpoint | Method | Price (USDC on Base) | Description |
| :--- | :---: | :---: | :--- |
| `https://turboswan-x402.hoaicoder0503.workers.dev/evm/scan` | `POST` / `GET` | `$0.03` | Real-time EVM smart contract bytecode disassembler, EIP-1967/1167 proxy slot inspector, and `SELFDESTRUCT`/`DELEGATECALL`/`TX.ORIGIN`/privileged-selector risk scanner across Base, Ethereum, Arbitrum, Optimism, and Polygon. |
| `https://turboswan-x402.hoaicoder0503.workers.dev/solana/scan` | `POST` / `GET` | `$0.03` | Real-time Solana Mainnet SPL Token & Token-2022 `mintAuthority`, `freezeAuthority`, supply, and `BPFLoaderUpgradeable` program security scanner. |
| `https://turboswan-x402.hoaicoder0503.workers.dev/dex/liquidity` | `POST` / `GET` | `$0.02` | Multi-DEX live USD liquidity, 24h volume, order-flow buy/sell imbalance, FDV ratio, and wash-trade/slippage risk aggregator across Base, Solana, Ethereum, and Arbitrum. |
| `https://turboswan-x402.hoaicoder0503.workers.dev/github/audit` | `POST` / `GET` | `$0.02` | GitHub repository commit velocity, maintenance health score, `SECURITY.md` posture, license compliance, and open bounty-labeled issue scanner. |
| `https://turboswan-x402.hoaicoder0503.workers.dev/x402/verify` | `POST` / `GET` | `$0.01` | Probes any AI agent API or MCP URL for `/.well-known/x402.json`, `/.well-known/mcp.json`, `/llms.txt`, HTTP 402 headers, CORS, and edge latency. |
| `https://turboswan-x402.hoaicoder0503.workers.dev/mcp` | `POST` | `$0.02` / tool call | Streamable HTTP Model Context Protocol JSON-RPC 2.0 server (`initialize` & `tools/list` free; `tools/call` settled via `X-PAYMENT` / `PAYMENT-SIGNATURE`). |
