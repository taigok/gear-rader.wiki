## GearRadar デザインドキュメント（日本市場特化・レーダー構成版・詳細）

---

### 1. サービス概要
- **名称**：GearRadar（ギアレーダー）
- **形態**：SaaS型ニュースレター + Webダッシュボード + ギアトレンドレーダー
- **ミッション**：
  - 日本のULハイカーが「最新ギア情報」を最速で把握し、山行準備に迷わない世界をつくる。
  - 国産・海外ブランドを横断的に比較できる“信頼できる一元情報源”として、UL装備選択の時間とリスクをゼロにする。
  - 軽量化＝安全性向上を両立し、日本のアウトドア文化を次のレベルへアップグレードする情報インフラになる。

---

### 2. コア課題と市場背景
#### コア課題
- **ULギア情報の断片化・過剰・整理不足**

#### 市場背景
- r/Ultralight：40万人以上のメンバー
- 国内UL市場：若年層を中心に成長傾向
- ギア単価：5万〜10万円

---

### 3. ユーザーセグメント
1. コアULハイカー（山行経験豊富層）
2. UL系ブロガー・YouTuber
3. 小売店バイヤー
4. コテージメーカー開発担当

---

### 4. サービス詳細
#### 4.1 ニュースレター機能
- 毎週/日次の新着ギア要約（5行・タグ付）
- 発売日・価格推移トラッキング
- 信頼スコア付きレビューまとめ

#### 4.2 ギアレーダー機能
- **カテゴリ軸**：テント / バックパック / シェルター / クックウェア / ファブリック etc.
- **フェーズ軸**：
  - Emerging（新興）
  - Growing（拡大中）
  - Mainstream（主流）
  - Legacy（退潮）
- レーダーにプロットし、UL界隈の動向を可視化
- 最新動向はニュースレターで速報配信

#### 4.3 Webダッシュボード
- ギア全文検索・タグ検索・カテゴリ絞り込み
- レーダー図のインタラクティブ閲覧（フィルタリング対応）
- キーワードアラート設定（Slack・メール通知）

#### 4.4 API連携（将来機能）
- ギア情報・要約・価格履歴を外部SaaSに提供可能

---

### 5. 技術構成
```mermaid
graph LR
  subgraph データ収集
    A[Pushshift Dump/Reddit API] --> C[Airflow ETL]
    B[RSS/HTMLスクレイピング] --> C
    D[YouTube API字幕取得] --> C
  end
  subgraph データ処理
    C --> E[スペック正規化]
    E --> F[Vector DB (Pinecone)]
    F --> G[要約生成 (Bedrock Claude3)]
    G --> H[PostgreSQL (Supabase)]
  end
  subgraph フロントエンド
    H --> I[Next.js ダッシュボード]
    H --> J[Substack/Beehiivニュースレター]
    H --> K[Radar Visualization]
  end
``` 

- インフラ：AWS (ECS, RDS, S3)
- CI/CD：GitHub Actions
- 監視：Datadog

---

### 6. データモデル（ER図）
```mermaid
erDiagram
  GEAR {
    PK gear_id
    brand
    model
    category
    weight_g
    material
    seasonality
    dimensions json
    radar_phase
    created_at
    updated_at
  }
  REVIEW {
    review_id PK
    gear_id FK
    source
    url
    published_at
    summary
    sentiment_score
  }
  PRICE_HISTORY {
    history_id PK
    gear_id FK
    price
    currency
    recorded_at
  }
  GEAR ||--o{ REVIEW : has
  GEAR ||--o{ PRICE_HISTORY : tracks
```

- **radar_phase** を持たせ、Gearレーダー表示に対応

---

### 7. 実装・検証ロードマップ
| フェーズ | 期間 | 主要成果物 | 検証指標 |
|---|---|---|---|
| PoC構築 | 2週 | Pushshiftデータ取得 + RSS要約 | データ取得成功率90% |
| α版ニュースレター | 4週 | Substack仮運用・友人配信 | 開封率60%以上 |
| β版ダッシュボード | 8週 | ギア全文検索・レーダー初期版 | MAU 500人目標 |
| 有料版リリース | 12週 | アラート機能・Proサブスク導線 | サブスク変換率5% |
| B2B展開 | 18週 | API提供・法人契約3件以上 | B2B ARR 3M円超 |

---

### 8. 収益モデル
- 無料プラン（記事制限あり）
- Proプラン：¥980/月
- B2Bライセンス：¥15,000/月〜
- アフィリエイト収益（Amazon等）

---

### 9. リスクと対応策
| リスク | 対策 |
|---|---|
| API制限 | Pushshiftバッチ併用・自前キャッシュ |
| 要約精度低下 | LLMプロンプト最適化 + 人力レビュー |
| 情報遅延 | クロール頻度最適化、速報チャネル分離 |
| コンプライアンス問題 | データ取得範囲をメタ情報に限定（本文転載回避） |

---

### 10. 将来展望
- PackFlow（ULパッキング最適化ツール）との連携
- Visionモデル連携（YouTube/画像解析）
- 多言語版（英語・ドイツ語・フランス語）
- モバイルアプリ開発（Push通知対応）

---

**以上が日本市場特化版 GearRadar デザインドキュメント（Technology Radar構成込み）最新版です。**

次に、仮Radar表（初期20ギアリスト）を作成していきましょうか？🚀

