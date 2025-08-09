# GitHub Flow ワークフロー図

## GitHub Flow ブランチ構成図

```mermaid
gitgraph
    commit id: "Initial"
    commit id: "Main 1"
    commit id: "Main 2"
    
    branch feature/user-auth
    checkout feature/user-auth
    commit id: "Auth 1"
    commit id: "Auth 2"
    commit id: "Auth 3"
    
    checkout main
    merge feature/user-auth
    commit id: "Merge PR #1"
    commit id: "Deploy"
    
    branch feature/dashboard
    checkout feature/dashboard
    commit id: "Dashboard 1"
    commit id: "Dashboard 2"
    
    checkout main
    commit id: "Hotfix"
    commit id: "Deploy fix"
    
    merge feature/dashboard
    commit id: "Merge PR #2"
    commit id: "Deploy"
    
    branch feature/api-update
    checkout feature/api-update
    commit id: "API 1"
    commit id: "API 2"
    
    checkout main
    merge feature/api-update
    commit id: "Merge PR #3"
    commit id: "Deploy"
```

## GitHub Flow フロー詳細図

```mermaid
flowchart TD
    A[main ブランチ] --> B[feature ブランチを作成]
    B --> C[機能開発・コミット]
    C --> D[プルリクエスト作成]
    D --> E[コードレビュー]
    E --> F{レビュー承認?}
    F -->|No| G[修正・追加コミット]
    G --> E
    F -->|Yes| H[main にマージ]
    H --> I[自動デプロイ]
    I --> J[feature ブランチ削除]
    J --> K{新機能開発?}
    K -->|Yes| B
    K -->|No| L[完了]
    
    M[緊急修正が必要] --> N[hotfix ブランチ作成]
    N --> O[修正・コミット]
    O --> P[プルリクエスト作成]
    P --> Q[緊急レビュー]
    Q --> R[main にマージ]
    R --> S[緊急デプロイ]
    S --> T[hotfix ブランチ削除]
    
    style A fill:#ff6b6b
    style B fill:#45b7d1
    style D fill:#96ceb4
    style H fill:#4ecdc4
    style I fill:#feca57
    style N fill:#ff9ff3
```

## GitHub Flow の特徴

```mermaid
mindmap
  root((GitHub Flow))
    シンプル
      main ブランチのみ
      短期間ブランチ
      継続的デプロイ
    プルリクエスト中心
      コードレビュー
      議論・フィードバック
      品質管理
    継続的デプロイ
      マージ後即座にデプロイ
      小さな変更を頻繁に
      フィードバックループ
    協調開発
      オープンソース向け
      分散チーム対応
      透明性重視
```

## ブランチライフサイクル

```mermaid
stateDiagram-v2
    [*] --> FeatureStart: 新機能開始
    FeatureStart --> Development: ブランチ作成
    Development --> Development: コミット追加
    Development --> PullRequest: PR作成
    PullRequest --> Review: レビュー依頼
    Review --> Development: 修正必要
    Review --> Approved: 承認
    Approved --> Merged: main にマージ
    Merged --> Deployed: 自動デプロイ
    Deployed --> Cleanup: ブランチ削除
    Cleanup --> [*]: 完了
    
    [*] --> HotfixStart: 緊急修正
    HotfixStart --> HotfixDev: hotfix ブランチ
    HotfixDev --> HotfixPR: 緊急PR
    HotfixPR --> HotfixMerge: 緊急マージ
    HotfixMerge --> HotfixDeploy: 緊急デプロイ
    HotfixDeploy --> [*]: 完了
```