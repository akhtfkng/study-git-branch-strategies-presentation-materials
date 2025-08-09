# GitHub Flow コマンド例

## 基本的なワークフロー

### 1. 最新のmainブランチを取得
```bash
# mainブランチに切り替え
git checkout main

# 最新の変更を取得
git pull origin main
```

### 2. フィーチャーブランチの作成
```bash
# 新しいブランチを作成して切り替え
git checkout -b feature/user-authentication

# または git switch を使用（Git 2.23以降）
git switch -c feature/user-authentication
```

### 3. 開発作業とコミット
```bash
# ファイルを編集後、変更をステージング
git add src/auth.js
git add tests/auth.test.js

# コミットメッセージを記述
git commit -m "Add user authentication functionality

- Implement login/logout methods
- Add password validation
- Include unit tests for auth module"
```

### 4. 定期的なコミットとプッシュ
```bash
# 小さな変更を頻繁にコミット
git add .
git commit -m "Fix typo in authentication error message"

# ブランチをリモートにプッシュ
git push origin feature/user-authentication

# 初回プッシュ時（上流ブランチを設定）
git push -u origin feature/user-authentication
```

### 5. Pull Requestの作成
```bash
# GitHub CLI を使用してPRを作成
gh pr create --title "Add user authentication" --body "Implements user login/logout functionality with validation"

# または、ブラウザでGitHubにアクセスしてPRを作成
```

### 6. コードレビューとフィードバック対応
```bash
# レビューフィードバックに基づく修正
git add .
git commit -m "Address code review feedback

- Improve error handling
- Add input validation
- Update documentation"

# 修正をプッシュ（PRが自動更新される）
git push origin feature/user-authentication
```

### 7. PRのマージとクリーンアップ
```bash
# GitHub上でPRをマージ後、ローカルでクリーンアップ
git checkout main
git pull origin main

# フィーチャーブランチを削除
git branch -d feature/user-authentication

# リモートブランチも削除（GitHubで自動削除されない場合）
git push origin --delete feature/user-authentication
```

## 実践的なワークフロー例

### 新機能開発の完全なフロー
```bash
# 1. 最新のmainブランチから開始
git checkout main
git pull origin main

# 2. フィーチャーブランチを作成
git checkout -b feature/shopping-cart

# 3. 開発作業
# ファイルを編集...
git add src/cart.js
git commit -m "Add shopping cart basic structure"

git add src/cart-item.js
git commit -m "Implement cart item management"

git add tests/cart.test.js
git commit -m "Add comprehensive cart tests"

# 4. 作業中の定期的なプッシュ
git push -u origin feature/shopping-cart

# 5. 追加の開発とコミット
git add src/cart-ui.js
git commit -m "Add shopping cart UI components"
git push origin feature/shopping-cart

# 6. Pull Requestを作成
gh pr create --title "Implement shopping cart functionality" \
  --body "- Add cart data structure
- Implement add/remove items
- Include comprehensive tests
- Add UI components"

# 7. レビュー後の修正
git add .
git commit -m "Fix cart calculation bug found in review"
git push origin feature/shopping-cart

# 8. マージ後のクリーンアップ
git checkout main
git pull origin main
git branch -d feature/shopping-cart
```

### ホットフィックスの緊急対応フロー
```bash
# 1. 緊急修正用ブランチを作成
git checkout main
git pull origin main
git checkout -b hotfix/security-vulnerability

# 2. 修正作業
git add src/security.js
git commit -m "Fix critical security vulnerability in auth module"

# 3. 即座にプッシュ
git push -u origin hotfix/security-vulnerability

# 4. 緊急PRを作成
gh pr create --title "URGENT: Fix security vulnerability" \
  --body "Critical security fix - requires immediate review and deployment"

# 5. レビュー・承認後、即座にマージ
# GitHub上でマージ

# 6. クリーンアップ
git checkout main
git pull origin main
git branch -d hotfix/security-vulnerability
```

### 複数人での協調開発
```bash
# 他の開発者のブランチをチェックアウト
git fetch origin
git checkout -b feature/other-developer-feature origin/feature/other-developer-feature

# 変更を確認
git log --oneline
git diff main

# 自分のブランチに他の開発者の変更を取り込み
git checkout feature/my-feature
git merge main  # または git rebase main

# コンフリクト解決後
git add .
git commit -m "Resolve merge conflicts with main"
git push origin feature/my-feature
```

## GitHub CLI を活用したワークフロー

### Pull Request管理
```bash
# PRの一覧表示
gh pr list

# 特定のPRをチェックアウト
gh pr checkout 123

# PRの状態確認
gh pr status

# PRをマージ
gh pr merge 123 --merge  # マージコミット
gh pr merge 123 --squash # スカッシュマージ
gh pr merge 123 --rebase # リベースマージ
```

### Issue連携
```bash
# Issueに関連するブランチを作成
gh issue develop 456 --checkout

# PRとIssueを関連付け
gh pr create --title "Fix user login issue" --body "Closes #456"
```

### レビュー管理
```bash
# レビューを要求
gh pr create --reviewer username1,username2

# レビューステータスを確認
gh pr checks

# レビューコメントを表示
gh pr view 123
```

## 継続的インテグレーション連携

### GitHub Actions との連携
```bash
# PRを作成すると自動でCI/CDが実行される
git push origin feature/new-feature

# CIの状態確認
gh pr checks

# CIが失敗した場合の修正
git add .
git commit -m "Fix failing tests"
git push origin feature/new-feature
```

### デプロイメント連携
```bash
# mainブランチへのマージで自動デプロイ
# PRマージ後の確認
git checkout main
git pull origin main

# デプロイ状況の確認（GitHub Actionsログ）
gh run list
gh run view [run-id]
```

## ブランチ管理のベストプラクティス

### ブランチ命名規則
```bash
# 機能追加
git checkout -b feature/user-profile-page
git checkout -b feature/payment-integration

# バグ修正
git checkout -b fix/login-validation-error
git checkout -b fix/cart-calculation-bug

# ホットフィックス
git checkout -b hotfix/security-patch
git checkout -b hotfix/critical-performance-fix

# ドキュメント更新
git checkout -b docs/api-documentation
git checkout -b docs/readme-update
```

### コミットメッセージの規則
```bash
# 良いコミットメッセージの例
git commit -m "Add user authentication middleware

- Implement JWT token validation
- Add role-based access control
- Include comprehensive error handling
- Update API documentation"

# 従来型コミット（Conventional Commits）
git commit -m "feat: add user authentication system"
git commit -m "fix: resolve login validation issue"
git commit -m "docs: update API documentation"
git commit -m "test: add unit tests for auth module"
```

### リモート同期の管理
```bash
# 定期的なmainブランチとの同期
git checkout feature/my-feature
git fetch origin
git merge origin/main

# または rebase を使用
git rebase origin/main

# 強制プッシュが必要な場合（注意して使用）
git push --force-with-lease origin feature/my-feature
```