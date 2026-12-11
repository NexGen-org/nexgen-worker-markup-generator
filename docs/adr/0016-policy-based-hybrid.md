# ADR-0016: Policy-Based Hybrid

- Status: Accepted
- Date: 2026-12-11

## Context
安全性と限定的な自律操作を両立したい。

## Decision
重大操作は原則個別承認。将来は対象・金額・期間・回数等を限定した取消可能な事前承認も許容する。PoCは個別承認のみ。

## Alternatives
常に個別承認、広範な自律権限

## Consequences
柔軟性があるが、委譲の失効・予算の原子的検証が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
