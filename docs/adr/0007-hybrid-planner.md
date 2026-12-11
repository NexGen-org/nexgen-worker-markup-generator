# ADR-0007: Hybrid Planner

- Status: Accepted
- Date: 2026-12-11

## Context
全データをLLMへ渡すと負荷・情報漏えいリスクが増える。

## Decision
原則としてAIは計画を生成し、プログラムが検証・実行する。要約・意味分析等の場合のみ必要最小限の認可済みデータをAIへ渡す。

## Alternatives
直接生成、常にPlanのみ

## Consequences
柔軟性と効率を両立するが、計画検証と分析経路の制御が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
