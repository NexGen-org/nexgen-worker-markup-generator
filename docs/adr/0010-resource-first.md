# ADR-0010: Resource First

- Status: Accepted
- Date: 2026-12-11

## Context
ページを正本にすると同一情報を目的別に再利用しにくい。

## Decision
Resourceを正本とし、ページ・UIは派生情報として保持可能とする。

## Alternatives
Page Centric、ページを一切保持しないResource Centric

## Consequences
再利用性と初回表示・SEOを両立するが、派生情報の整合性管理が必要。

## Related
[Architecture v0.1](../architecture.md) / [ADR index](README.md)
