# GitLab Flow ワークフロー図

## GitLab Flow ブランチ構成図（環境ブランチ付き）

```mermaid
gitgraph
    commit id: "Initial"
    commit id: "Main 1"
    
    branch feature/payment
    checkout feature/payment
    commit id: "Payment 1"
    commit id: "Payment 2"
    
    checkout main
    merge feature/payment
    commit id: "Merge MR #1"
    
    branch pre-production
    checkout pre-production
    merge main
    commit id: "Deploy to staging"
    
    branch production
    checkout production
    merge pre-production
    commit id: "Deploy to prod"
    
    checkout main
    branch feature/notifications
    checkout feature/notifications
    commit id: "Notify 1"
    commit id: "Notify 2"
    
    checkout main
    merge feature/notifications
    commit id: "Merge MR #2"
    
    checkout pre-production
    merge main
    commit id: "Stage deploy"
    
    checkout production
    merge pre-production
    commit id: "Prod deploy"
    
    checkout main
    branch hotfix/security
    checkout hotfix/security
    commit id: "Security fix"
    
    checkout main
    merge hotfix/security
    commit id: "Hotfix merge"
    
    checkout pre-production
    merge main
    commit id: "Hotfix stage"
    
    checkout production
    merge pre-production
    commit id: "Hotfix prod"
```

## GitLab Flow フロー詳細図

```mermaid
flowchart TD
    A[main ブランチ] --> B[feature ブランチ作成]
    B --> C[機能開発]
    C --> D[マージリクエスト作成]
    D --> E[コードレビュー]
    E --> F{レビュー承認?}
    F -->|No| G[修正]
    G --> E
    F -->|Yes| H[main にマージ]
    H --> I[pre-production にマージ]
    I --> J[ステージング環境デプロイ]
    J --> K[テスト実行]
    K --> L{テスト合格?}
    L -->|No| M[修正・再テスト]
    M --> K
    L -->|Yes| N[production にマージ]
    N --> O[本番環境デプロイ]
    
    P[緊急修正] --> Q[hotfix ブランチ作成]
    Q --> R[修正実装]
    R --> S[main にマージ]
    S --> T[各環境に順次デプロイ]
    
    style A fill:#ff6b6b
    style B fill:#45b7d1
    style I fill:#96ceb4
    style J fill:#4ecdc4
    style N fill:#feca57
    style O fill:#ff9ff3
```

## GitLab Flow 環境戦略

```mermaid
mindmap
  root((GitLab Flow))
    環境ブランチ
      main
        開発統合
        機能完成コード
      pre-production
        ステージング環境
        統合テスト
      production
        本番環境
        リリース済みコード
    リリース戦略
      継続的デプロイ
        環境順次デプロイ
        段階的リリース
      リリースブランチ
        バージョン管理
        長期サポート
    マージリクエスト
      コードレビュー
      自動テスト
      品質ゲート
```

## GitLab Flow バリエーション

### 1. 環境ブランチ戦略

```mermaid
flowchart LR
    A[main] --> B[pre-production]
    B --> C[production]
    
    D[feature/A] --> A
    E[feature/B] --> A
    F[hotfix/X] --> A
    
    style A fill:#4ecdc4
    style B fill:#96ceb4
    style C fill:#ff6b6b
```

### 2. リリースブランチ戦略

```mermaid
flowchart TD
    A[main] --> B[release/2.1]
    A --> C[release/2.2]
    A --> D[release/2.3]
    
    B --> E[production]
    C --> E
    D --> E
    
    F[feature/X] --> A
    G[feature/Y] --> A
    
    H[hotfix/2.1.1] --> B
    I[hotfix/2.2.1] --> C
    
    style A fill:#4ecdc4
    style B fill:#96ceb4
    style C fill:#96ceb4
    style D fill:#96ceb4
    style E fill:#ff6b6b
```

## デプロイメントフロー

```mermaid
stateDiagram-v2
    [*] --> Development: 機能開発開始
    Development --> MergeRequest: MR作成
    MergeRequest --> Review: レビュー
    Review --> Development: 修正必要
    Review --> MainMerged: main にマージ
    MainMerged --> Staging: ステージングデプロイ
    Staging --> StagingTest: テスト実行
    StagingTest --> Staging: テスト失敗
    StagingTest --> Production: 本番デプロイ
    Production --> [*]: リリース完了
    
    [*] --> Hotfix: 緊急修正
    Hotfix --> HotfixMR: 緊急MR
    HotfixMR --> MainMerged: 緊急マージ
```