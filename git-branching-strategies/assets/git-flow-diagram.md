# Git Flow ワークフロー図

## Git Flow ブランチ構成図

```mermaid
gitgraph
    commit id: "Initial"
    branch develop
    checkout develop
    commit id: "Dev 1"
    commit id: "Dev 2"
    
    branch feature/login
    checkout feature/login
    commit id: "Feature 1"
    commit id: "Feature 2"
    checkout develop
    merge feature/login
    commit id: "Merge feature"
    
    branch release/1.0
    checkout release/1.0
    commit id: "Release prep"
    commit id: "Bug fixes"
    
    checkout main
    merge release/1.0
    commit id: "Release 1.0" tag: "v1.0"
    
    checkout develop
    merge release/1.0
    commit id: "Back merge"
    
    checkout main
    branch hotfix/critical-bug
    checkout hotfix/critical-bug
    commit id: "Hotfix"
    
    checkout main
    merge hotfix/critical-bug
    commit id: "Hotfix merge" tag: "v1.0.1"
    
    checkout develop
    merge hotfix/critical-bug
    commit id: "Hotfix to dev"
```

## Git Flow フロー詳細図

```mermaid
flowchart TD
    A[main ブランチ] --> B[develop ブランチを作成]
    B --> C[feature ブランチを作成]
    C --> D[機能開発]
    D --> E[feature を develop にマージ]
    E --> F{リリース準備?}
    F -->|Yes| G[release ブランチを作成]
    F -->|No| C
    G --> H[リリース準備・バグ修正]
    H --> I[release を main にマージ]
    I --> J[タグ付け]
    J --> K[release を develop にマージ]
    K --> L{緊急修正必要?}
    L -->|Yes| M[hotfix ブランチを作成]
    L -->|No| C
    M --> N[緊急修正]
    N --> O[hotfix を main にマージ]
    O --> P[タグ付け]
    P --> Q[hotfix を develop にマージ]
    Q --> C
    
    style A fill:#ff6b6b
    style B fill:#4ecdc4
    style C fill:#45b7d1
    style G fill:#96ceb4
    style M fill:#feca57
```

## ブランチの役割

```mermaid
mindmap
  root((Git Flow))
    main
      本番環境
      リリース済みコード
      タグ管理
    develop
      開発統合
      次期リリース準備
      機能統合
    feature
      新機能開発
      個別作業
      develop から分岐
    release
      リリース準備
      バグ修正のみ
      develop から分岐
    hotfix
      緊急修正
      本番バグ対応
      main から分岐
```