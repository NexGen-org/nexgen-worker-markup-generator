# ADR-0013: Prepare / Commit

- Status: Accepted
- Date: 2026-12-11

## Context
購入内容の確認と実行の間に改ざんや重複実行が起こり得る。

## Decision
重大操作はPrepareで取引を確定し、Commitで承認・認可・期限・内容を再検証する。

## Alternatives
単一の購入API

## Consequences
安全性が向上するが、状態管理・冪等性・競合制御が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
