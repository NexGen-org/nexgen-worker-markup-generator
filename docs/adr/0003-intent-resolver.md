# ADR-0003: Intent Resolver

- Status: Accepted
- Date: 2026-12-11

## Context
自然言語や操作を直接UI生成に結合したくない。

## Decision
Intentを正規化する論理的責務を設ける。独立Workerや別のLLM呼び出しは必須ではない。

## Alternatives
UI生成と一体化した未構造の入力

## Consequences
検証と再利用が容易になるが、スキーマ設計が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
