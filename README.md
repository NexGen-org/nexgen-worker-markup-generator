# nexgen-worker-markup-generator

現在はPageContextからLLMでHTML/CSSを生成するWorker。v0.1ではNexGen Core / A2UI Presentation Adapterへの移行を予定しています。

## NexGen Architecture v0.1

NexGenはIntent-Driven Web Architectureを定義するプロジェクトです。18件の設計判断は採用済みですが、現行コードはまだv0.1準拠ではありません。

- [Architecture v0.1](docs/architecture.md)
- [Architecture Decision Records](docs/adr/README.md)
- [Implementation Roadmap](docs/roadmap.md)

## デプロイ先

Cloudflare Workers

## 既存デモ

https://sample-appss.com/page/page-101

## カスタムGPT（擬似MCP・既存）

https://chatgpt.com/g/g-67f57e20044c8191b8ac4f05425d49d0-nexgen-mcp-demo
