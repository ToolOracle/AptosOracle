# AptosOracle

**Aptos blockchain intelligence MCP server** — 7 AI agent tools for Aptos (APT).

Part of [OracleNet](https://tooloracle.io) — 13 blockchain chains, one mesh.

## Connect

```bash
# Claude Code
claude mcp add --transport http aptos-oracle https://tooloracle.io/aptos/mcp/

# Any MCP client
POST https://tooloracle.io/aptos/mcp/
```

## Tools (7)

Move module analysis, DeFi protocol intelligence, NFT marketplace monitoring, token risk scoring

## Pricing

| Tier | Price | Limit |
|------|-------|-------|
| Free | $0 | free tools only |

> No paid tier is offered for this server: its tools are free (no key, no payment); tools classified HOLD in https://tooloracle.io/.well-known/x402.json are not available. ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Discovery

- **MCP Endpoint**: `https://tooloracle.io/aptos/mcp/`
- **Health**: `https://tooloracle.io/aptos/health`
- **Discovery JSON**: `https://tooloracle.io/aptos/discovery.json`
- **Agent Card**: `https://tooloracle.io/.well-known/agent.json`

## OracleNet

AptosOracle is part of OracleNet — an autonomous agent mesh spanning 13 blockchains. Agents can discover, trust, and transact with each other via W3C DIDs, Verifiable Credentials, and on-chain escrow.

- **Join**: `quantum_join` (OracleNet self-join) is currently **disabled**: calls are refused (OracleNet gateway `https://tooloracle.io/quantum/mcp/`)
- **DID**: `did:web:feedoracle.io`
- **Chains**: Ethereum, Solana, Bitcoin, XRPL, Arbitrum, Base, Hedera, Flare, TON, Sui, Stellar, BNB, Aptos

## Operator

FeedOracle Technologies — Bad Salzuflen, Germany  
[feedoracle.io](https://feedoracle.io) · [tooloracle.io](https://tooloracle.io)
