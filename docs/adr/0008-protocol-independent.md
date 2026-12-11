# ADR-0008: Protocol Independent

- Status: Accepted
- Date: 2026-12-11

## Context
特定のUI技術への依存を避けたい。

## Decision
CoreとPresentation Adapterを分離し、初期実装はA2UIのみとする。

## Alternatives
A2UI必須、独自プロトコル必須

## Consequences
将来の交換が容易になる一方、境界設計が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
