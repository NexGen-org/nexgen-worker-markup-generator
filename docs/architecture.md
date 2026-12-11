# NexGen Architecture v0.1.0

**Status:** Accepted (architecture decisions)  
**Date:** 2026-12-11

> The Web should be driven by intent, not by pages.

## 概要
NexGenは、ドメインが保有する意味的なResourceとユーザーのIntentを基に、AIが情報・機能・インターフェースを実行時に構成する意図駆動型Webアーキテクチャである。HTTPやURLを置換しない。ドメインが情報を提供し、ユーザーが目的を決め、AIが計画し、プログラムが検証・実行し、クライアントが表現する。

## 原則
Intent Driven / Resource First / Semantic First / Domain Sovereignty / AI Native / Deterministic Execution / Protocol Independent / Declarative Extension / Security by Design / Deployment Independent。

## 論理構成
```mermaid
flowchart TD
 U[User / Client] --> I[Intent Resolver]
 D[Domain Context] --> P[Hybrid Planner]
 I --> P
 P --> V[Execution Plan Validator]
 V --> R[Resource Executor]
 V --> G[Action Gateway]
 R --> S[Domain Resources]
 G --> A[Domain Action Executor]
 R --> B[Presentation Interface]
 G --> B
 B --> X[A2UI Adapter]
 X --> C[Renderer / Catalog / Theme]
 G --> T[Trusted UI]
 T --> G
 C --> U
```
論理的責務であり、個別のWorkerやサービスへの分割は必須ではない。Action Executorはドメイン側の最終認可を実施する。

## Domain / Resource
各ドメインが自身のデータ・機能・権限を独立管理する。内部DBや独自スキーマを規定しない。共通化するのはDiscovery、Schema、Semantics、Access。Domain ContextはIdentity、Resources、Schema、Semantics、Capabilities、Intent Definitions、Catalog、Theme、Policyを表す。Resourceは識別可能で意味的に解釈可能な情報単位であり、正本となる。ページ・UI・SEO用HTMLは派生情報として保持できる。

Manifestの公開場所候補: `https://example.com/.well-known/nexgen.json`（未登録・暫定）。以下は概念例で、正式なワイヤ仕様ではない。

```json
{
  "version": "0.1",
  "domain": "shop.example.com",
  "defaultIntent": "browse_products",
  "resources": "/nexgen/resources",
  "schemas": "/nexgen/schemas",
  "semantics": "/nexgen/semantics",
  "capabilities": "/nexgen/capabilities",
  "intents": "/nexgen/intents",
  "presentation": {
    "protocols": ["a2ui"],
    "catalog": "/nexgen/catalog",
    "theme": "/nexgen/theme"
  },
  "policy": "/nexgen/policy"
}
```

Resource例:
```json
{
  "id": "product-001",
  "domain": "shop.example.com",
  "type": "Product",
  "schema": "/schemas/product.json",
  "version": "1",
  "data": {"name": "Laptop 14", "price": 89800, "currency": "JPY"},
  "relations": [{"type": "hasReview", "resource": "reviews/review-001"}]
}
```

## Intent
Default / Explicit / Implicitを扱い、明示的な要求を暗黙推論より優先する。自然言語は必須ではない。初回はDefault Intentの基本UIを提供し、AIが利用できない場合もフォールバック可能とする。Intent Resolverは目的・必須条件・選好・文脈を正規化し、ユーザーが訂正できるようにする。Intentは認可・同意ではない。

```json
{
  "version": "0.1",
  "intent": {
    "goal": "search_products",
    "source": "explicit",
    "constraints": {"maxPrice": 100000},
    "preferences": {"lightweight": true}
  },
  "context": {"domain": "shop.example.com", "locale": "ja-JP"}
}
```

## Intelligence / Execution
Hybrid Plannerは原則、実データではなくメタデータとIntentからExecution Planを生成する。Validatorはスキーマ、許可された操作、対象、制約、認可を検証する。Executorが検索・集計・取得を実行し、意味分析・要約に限り認可済みの必要最小限のデータをAIに渡す。任意SQL・任意API・任意コード実行は許容しない。

```json
{
  "version": "0.1",
  "intent": "search_products",
  "operations": [
    {"type": "resource.query", "resource": "products", "filter": {"price": {"lte": 100000}}, "limit": 20}
  ],
  "analysis": {"required": false},
  "presentation": {"component": "ProductList", "dataPath": "/products"}
}
```

## Presentation
CoreはUIプロトコルから独立し、初期リファレンス実装はA2UI Adapterとする。表示計画とData Modelを分離し、Rendererがクライアントの共通CatalogとThemeを用いて描画する。ドメインは宣言的な組み合わせで拡張できるが、任意コードの配信は許可しない。未登録コンポーネント、循環参照、過剰なネスト、危険なURLを検証し、未対応時のフォールバックを用意する。独自拡張構文は今後定義する。

## Action / Authorization
Intent、Capability、Authorization、Consentは独立する。Action Gatewayは検証・認可・承認を管理し、ドメインが最終実行を担う。
| Risk | 操作 | 制御 |
|---|---|---|
| L0 | 公開参照 | 公開ポリシー |
| L1 | 非公開参照 | 認証・認可 |
| L2 | 低リスク変更 | 認可・必要な同意 |
| L3 | 購入・契約・決済 | 取引承認または有効な限定委譲 |
| L4 | 高額決済・アカウント削除 | 取引承認とポリシーに基づく追加認証 |

リスクはドメイン側が決定しAIは引き下げられない。重大操作はPrepareで取引内容を確定し、Trusted UIでユーザーに販売元・対象・数量・総額等を提示して承認を取得する。Commit時に主体・ドメイン・対象・内容・期限・認可・承認を再検証する。内容変更時は再承認。冪等性、リプレイ防止、競合制御、監査を適用する。Trusted UIはAIの表現制御から独立する。事前委譲は対象・金額・期間・回数等に限定し取消可能とする。PoCでは個別承認のみとする。

## Performance
Resource Cache / Domain Context Cache / Execution Plan Cache / Presentation Cacheを独立管理する。構造化Intentとパラメータ化された計画を再利用し、可能な場合にLLM呼び出しを省略する。初回表示はキャッシュ済みUIまたはフォールバックを優先する。ドメイン、認可境界、Intent、Schema/Catalog等のバージョンを適切にキーへ含め、依存情報の変更時に無効化・再検証する。キャッシュヒット時も認可を省略しない。

## Security
Default Deny、Least Privilege、Domain Isolation、Untrusted AI Output、Trusted Execution、Consent、Revocable Delegation、Auditability、Data Minimizationを必須原則とする。AI・クライアント・外部データは信頼できない入力として検証する。機密情報をログ・プロンプトに不必要に出力しない。ドメイン間で権限や非公開キャッシュを共有しない。OAuth 2.0 / OpenID Connect / WebAuthn等の既存技術を利用可能とし、独自暗号を原則作らない。

## Deployment
Centralized、Domain Hosted、Client Hosted、Hybridを許容する。実行基盤、実装言語、運営主体を限定しない。どの配置でもドメインによるデータ管理と最終認可を維持する。

## 実装と仕様の区別
18件のADRは採用済み。Manifest、JSONフィールド、公開API、エラー契約、バージョン交渉、拡張構文は暫定で、正式な相互運用仕様や適合性試験は未確定。現行コードはv0.1準拠ではない。
詳細な決定は [ADR一覧](adr/README.md)、実装計画は [Roadmap](roadmap.md) を参照。

## References
- [data-transform](https://github.com/NexGen-org/nexgen-worker-data-transform/blob/main/src/index.ts)
- [markup-generator](https://github.com/NexGen-org/nexgen-worker-markup-generator/blob/main/src/index.ts)
- [A2UI](https://a2ui.org/)
- [MCP](https://modelcontextprotocol.io/)
- [JSON Schema](https://json-schema.org/)
- [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/)
- [HTTP Semantics RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP Caching RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)
- [Well-Known URIs RFC 8615](https://www.rfc-editor.org/rfc/rfc8615)
- [OAuth RAR RFC 9396](https://www.rfc-editor.org/rfc/rfc9396)
- [OWASP Transaction Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Transaction_Authorization_Cheat_Sheet.html)
- [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)
