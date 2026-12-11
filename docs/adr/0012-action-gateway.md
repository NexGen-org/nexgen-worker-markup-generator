# ADR-0012: Action Gateway

- Status: Accepted
- Date: 2026-12-11

## Context
AI生成UIから重大な操作を直接実行させない。

## Decision
操作を信頼されたGatewayで検証し、ドメイン側で最終認可する。

## Alternatives
AIから直接APIを実行

## Consequences
制御・監査が容易になるが、操作APIの契約が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
