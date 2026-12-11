# ADR-0004: Hybrid Intent Acquisition

- Status: Accepted
- Date: 2026-12-11

## Context
自然言語入力を必須にすると初回表示や従来の操作性を損なう。

## Decision
Default / Explicit / Implicitを扱い、明示的要求を優先する。初回は基本UIを表示し、必要に応じて再構成する。

## Alternatives
完全自動推論、明示入力のみ

## Consequences
初期表示が安定するが、推論の訂正と状態管理が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
