# ADR-0006: Common Interface + Domain Schema

- Status: Accepted
- Date: 2026-12-11

## Context
業界によってデータ構造が異なる。

## Decision
発見・構造記述・意味記述・アクセスのインターフェースを共通化し、内部スキーマは各ドメインに委ねる。

## Alternatives
完全共通スキーマ、完全自由型

## Consequences
ドメインの自由度を維持するが、意味の相互運用には明示的な定義が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
