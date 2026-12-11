# ADR-0018: Deployment Independent

- Status: Accepted
- Date: 2026-12-11

## Context
特定のクラウドや運営主体に仕様を結合したくない。

## Decision
中央集約・ドメイン運営・クライアント実行・混合配置を許容する。ドメインが最終認可を保持する。

## Alternatives
中央集約固定、ドメイン運営固定

## Consequences
配置の自由度が増すが、相互運用と信頼境界の検証が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
