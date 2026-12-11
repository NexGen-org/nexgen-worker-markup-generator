# ADR-0014: Trusted UI

- Status: Accepted
- Date: 2026-12-11

## Context
AI生成UIが金額や購入先を偽装する可能性がある。

## Decision
最終承認画面は信頼された実装が管理し、AIや宣言的拡張による変更を禁止する。

## Alternatives
AI生成の確認画面

## Consequences
取引内容を保護できるが、信頼された表示経路が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
