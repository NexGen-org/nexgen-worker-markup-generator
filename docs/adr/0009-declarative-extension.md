# ADR-0009: Declarative Extension

- Status: Accepted
- Date: 2026-12-11

## Context
ドメイン独自UIとクライアントの安全性を両立したい。

## Decision
クライアントが共通コンポーネントを管理し、ドメインは宣言的な組み合わせで拡張する。任意コードは許可しない。

## Alternatives
固定Catalogのみ、ドメイン提供コードの動的ロード

## Consequences
表現力と安全性を両立するが、拡張検証とフォールバックが必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
