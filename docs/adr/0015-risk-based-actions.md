# ADR-0015: Risk-Based Action Classification

- Status: Accepted
- Date: 2026-12-11

## Context
すべての操作に同じ確認を要求すると利便性が低下する。

## Decision
L0公開参照、L1非公開参照、L2低リスク変更、L3重大変更、L4高リスク変更に分類する。ドメインのポリシーが決定し、AIは引き下げられない。

## Alternatives
一律承認、AIによるリスク決定

## Consequences
操作に適した制御が可能だが、分類とポリシーの維持が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
