# ADR-0011: Layered Cache

- Status: Accepted
- Date: 2026-12-11

## Context
毎回AIを呼ぶ方式では遅延とコストが増える。

## Decision
Resource、Domain Context、Execution Plan、Presentationを独立してキャッシュする。認可検証は省略しない。

## Alternatives
Data Only、Full Response

## Consequences
再利用性が向上するが、無効化・権限境界・バージョン管理が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
