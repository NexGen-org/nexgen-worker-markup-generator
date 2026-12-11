# ADR-0002: A2UI Reference Implementation

- Status: Accepted
- Date: 2026-12-11

## Context
HTML/CSS直接生成に負荷と待ち時間の課題がある。

## Decision
初期リファレンス実装でA2UIを採用する。Coreの必須プロトコルとはしない。

## Alternatives
HTML直接生成、独自UIプロトコル

## Consequences
既存Rendererを活用できるが、対応カタログ・バージョン・性能を検証する。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
