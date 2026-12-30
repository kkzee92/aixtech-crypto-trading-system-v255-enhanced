# Zero-Trust Cyber & Data Security Architecture (v255)

## Core Principles

- **Never trust, always verify**: All inputs (market data, agent outputs, user configs) are validated.
- **Least privilege**: API keys (if any) are trade-only, never withdraw. Agents receive redacted snapshots only.
- **Defense in depth**: Multiple independent gates (anomaly, risk, kill switches).
- **Immutable audit**: HMAC-chained logs with correlation IDs for forensics.
- **AI-agent harness**: Isolation, redaction, structured validation, and context minimization (building on zeekiankok92 patterns).

## Components

- `ContextRedactor`: Strips API keys, secrets, seed phrases, private key patterns, JWTs, wallet addresses (ETH/BTC), exchange-specific tokens, and sensitive strings (expanded in v255).
- `AuditLogger`: Append-only chaining with SHA-256 HMAC-style integrity and version metadata.
- `RiskGate`: Deterministic, non-bypassable checks including ADX, CCI, Williams%R, MFI, CMF, Aroon, RSI divergence, SMI, liquidity, anomaly.
- Rate-limit and circuit-breaker stubs on external feeds.
- Encryption-at-rest recommendations for state stores.

## Operational Checklist

- Rotate secrets regularly.
- Scan dependencies and secrets in CI.
- Test kill switches.
- Monitor anomaly scores and audit integrity.
- Use paper/testnet only.
