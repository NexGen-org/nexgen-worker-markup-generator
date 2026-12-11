# ADR-0017: Security & Trust Principles

- Status: Accepted
- Date: 2026-12-11

## Context
AIやクライアントの出力は信頼できない。

## Decision
Default Deny、Least Privilege、Domain Isolation、Untrusted AI Output、Trusted Execution、Consent、Revocable Delegation、Auditability、Data Minimizationを適用する。Intent・Capability・認可・同意を分離する。

## Alternatives
生成結果の暗黙的信頼

## Consequences
防御を構造化できるが、各境界での検証・監査が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
