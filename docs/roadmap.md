# NexGen v0.1 Roadmap

## 現行コードと移行
- data-transform: 現在は domain + page ID をキーにKVからPageContextを取得。Domain Interface / Resource Executorへ段階的に移行。
- markup-generator: 現在はPageContextをLLMに渡しHTML/CSSを直接生成。Intent Resolver、Hybrid Planner、Validator、A2UI Adapterへ段階的に移行。
- 既存2 Worker構成をPoCで維持し、React等のWeb Clientを追加する候補。物理的な分割は仕様で強制しない。
- 既存の公開デモは現行方式。新仕様の実装済み機能として扱わない。

## 実装順序
1. 仕様とADRのレビュー、正式なJSON Schema・API契約の設計。
2. 既存実装の秘密情報ログ・データアクセス境界・生成HTMLの安全性のレビューと改善（公開範囲は未確認）。
3. Resource First、Domain Context、Intent Resolver、Hybrid Planner、Validator、A2UI Adapter、Web Client。
4. Layered Cache、ストリーミング、差分更新、SSR/SEO検証。
5. Action Gateway、Prepare/Commit、Trusted UI、模擬購入・認可テスト。実決済・事前委譲はPoC対象外。
6. 検証結果をv0.2とADRへ反映。

## 暫定PoC目標（未合意の数値を含む）
- 独立した2ドメイン以上、同一Resourceで3種類以上のUI。
- キャッシュ済み初回表示1秒以内、キャッシュミス時の初回有用表示3秒以内。
- 同一モデル・データ・ネットワーク・表示要件で旧HTML方式と比較し、生成トークン数、TTFB、初回有用表示、描画完了、Workers CPU、クライアントCPU、コストを測定。冷・温キャッシュを分け、p50/p95を記録する。
- 再利用可能な構造化Intent/PlanのキャッシュヒットでLLM呼び出し0回。
- 元データとの不整合なし、ドメイン間不正アクセス・未承認重大操作の試験ケースをすべて拒否。
- 目標は未実測であり、性能保証ではない。

## 文書管理
現時点では既存2リポジトリに同じv0.1ベースラインを保存する。将来的な仕様専用リポジトリの設置は未決定。共通仕様変更時は両方を同期し、ADRで背景・選択肢・決定・影響を追跡する。
