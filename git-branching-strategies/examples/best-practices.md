# Gitブランチ戦略 ベストプラクティス集

## 共通のベストプラクティス

### ブランチ命名規則

#### 推奨される命名パターン
```bash
# 機能開発
feature/機能名
feature/user-authentication
feature/shopping-cart
feature/payment-integration

# バグ修正
fix/バグ内容
fix/login-error
fix/calculation-bug
fix/memory-leak

# ホットフィックス
hotfix/修正内容
hotfix/security-patch
hotfix/critical-bug

# リリース（Git Flowの場合）
release/バージョン
release/1.0.0
release/v2.1.0

# ドキュメント
docs/内容
docs/api-documentation
docs/readme-update
```

#### 避けるべき命名パターン
```bash
# ❌ 悪い例
test
fix
new-feature
branch1
temp
my-branch
```

### コミットメッセージのベストプラクティス

#### 良いコミットメッセージの構造
```
タイプ: 簡潔な説明（50文字以内）

詳細な説明（必要に応じて）
- 変更の理由
- 影響範囲
- 関連するIssue番号

Closes #123
```

#### 推奨されるコミットタイプ
```bash
feat: 新機能の追加
fix: バグ修正
docs: ドキュメントの変更
style: コードスタイルの修正（機能に影響しない）
refactor: リファクタリング
test: テストの追加・修正
chore: ビルドプロセスやツールの変更
```

#### 良いコミットメッセージの例
```bash
git commit -m "feat: add user authentication system

- Implement JWT token-based authentication
- Add login/logout endpoints
- Include password hashing with bcrypt
- Add middleware for protected routes

Closes #45"
```

### ブランチ管理の原則

#### 1. ブランチの寿命を短く保つ
```bash
# ✅ 良い例：小さな機能単位でブランチを作成
git checkout -b feature/add-login-button
# 1-2日で完了、すぐにマージ

# ❌ 悪い例：大きすぎる機能でブランチが長期化
git checkout -b feature/complete-user-system
# 数週間〜数ヶ月かかる大きな変更
```

#### 2. 定期的な同期
```bash
# 毎日の作業開始時
git checkout main
git pull origin main
git checkout feature/my-feature
git merge main  # または git rebase main
```

#### 3. 小さく頻繁なコミット
```bash
# ✅ 良い例：論理的な単位でコミット
git add src/auth.js
git commit -m "Add authentication logic"

git add tests/auth.test.js
git commit -m "Add authentication tests"

git add docs/auth.md
git commit -m "Add authentication documentation"
```

## 戦略別ベストプラクティス

### Git Flow のベストプラクティス

#### リリースブランチの管理
```bash
# リリースブランチでは新機能を追加しない
git flow release start 1.0.0

# バグフィックスとドキュメント更新のみ
git add CHANGELOG.md
git commit -m "Update changelog for v1.0.0"

git add package.json
git commit -m "Bump version to 1.0.0"
```

#### ホットフィックスの迅速な対応
```bash
# 緊急度に応じて迅速に対応
git flow hotfix start critical-security-fix

# 最小限の変更で修正
git add src/security.js
git commit -m "Fix SQL injection vulnerability"

# 即座に完了
git flow hotfix finish critical-security-fix
```

### GitHub Flow のベストプラクティス

#### Pull Request の品質
```bash
# 詳細な説明を含むPRを作成
gh pr create --title "Add user authentication" \
  --body "## 概要
新しいユーザー認証システムを実装

## 変更内容
- JWT トークンベースの認証
- ログイン/ログアウト機能
- パスワードハッシュ化
- 認証ミドルウェア

## テスト
- [ ] ユニットテスト追加
- [ ] 統合テスト実行
- [ ] セキュリティテスト完了

## 関連Issue
Closes #123"
```

#### コードレビューの効率化
```bash
# レビュー前のセルフチェック
git diff main --name-only  # 変更ファイル確認
git diff main              # 変更内容確認

# テストの実行
npm test
npm run lint
```

### GitLab Flow のベストプラクティス

#### 環境別ブランチの管理
```bash
# 環境ごとの適切なマージタイミング
git checkout production
git merge master  # 本番環境へのデプロイ時のみ

git checkout staging
git merge master  # ステージング環境での検証後
```

## トラブルシューティング

### よくある問題と解決方法

#### 1. マージコンフリクトの解決

##### コンフリクト発生時の対応
```bash
# マージ時にコンフリクトが発生
git merge main
# Auto-merging src/app.js
# CONFLICT (content): Merge conflict in src/app.js

# コンフリクトファイルを確認
git status

# ファイルを編集してコンフリクトを解決
# <<<<<<< HEAD
# 自分の変更
# =======
# 他の人の変更
# >>>>>>> main

# 解決後にコミット
git add src/app.js
git commit -m "Resolve merge conflict in app.js"
```

##### リベース時のコンフリクト
```bash
git rebase main
# コンフリクト発生

# ファイルを編集して解決
git add .
git rebase --continue

# 解決できない場合は中止
git rebase --abort
```

#### 2. 間違ったコミットの修正

##### 直前のコミットメッセージを修正
```bash
git commit --amend -m "正しいコミットメッセージ"
```

##### コミットを取り消し
```bash
# 直前のコミットを取り消し（変更は保持）
git reset --soft HEAD~1

# 直前のコミットを完全に取り消し
git reset --hard HEAD~1
```

##### 特定のコミットを取り消し
```bash
# 特定のコミットの変更を打ち消すコミットを作成
git revert <commit-hash>
```

#### 3. ブランチの誤操作

##### 間違ったブランチで作業した場合
```bash
# 現在の変更を一時保存
git stash

# 正しいブランチに移動
git checkout correct-branch

# 変更を復元
git stash pop
```

##### ブランチを間違って削除した場合
```bash
# 削除したブランチを復元
git reflog  # 削除前のコミットハッシュを確認
git checkout -b recovered-branch <commit-hash>
```

#### 4. リモートとの同期問題

##### プッシュが拒否された場合
```bash
# リモートの変更を取得
git fetch origin

# マージまたはリベース
git merge origin/main
# または
git rebase origin/main

# 再度プッシュ
git push origin feature-branch
```

##### 強制プッシュが必要な場合
```bash
# 安全な強制プッシュ
git push --force-with-lease origin feature-branch

# ⚠️ 危険：他の人の変更を上書きする可能性
git push --force origin feature-branch
```

## セキュリティのベストプラクティス

### 機密情報の管理

#### .gitignore の適切な設定
```bash
# 機密ファイルを除外
echo ".env" >> .gitignore
echo "config/secrets.yml" >> .gitignore
echo "*.key" >> .gitignore
echo "*.pem" >> .gitignore

git add .gitignore
git commit -m "Add security files to gitignore"
```

#### 既にコミットした機密情報の削除
```bash
# ファイル履歴から完全に削除
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch config/secrets.yml' \
  --prune-empty --tag-name-filter cat -- --all

# または git-filter-repo を使用（推奨）
git filter-repo --path config/secrets.yml --invert-paths
```

### コミット署名

#### GPG署名の設定
```bash
# GPGキーを生成
gpg --full-generate-key

# Gitに署名キーを設定
git config --global user.signingkey <key-id>
git config --global commit.gpgsign true

# 署名付きコミット
git commit -S -m "Signed commit message"
```

## パフォーマンスの最適化

### 大きなリポジトリの管理

#### 部分クローン
```bash
# 最新のコミットのみクローン
git clone --depth 1 <repository-url>

# 特定のブランチのみクローン
git clone --single-branch --branch main <repository-url>
```

#### Git LFS の活用
```bash
# Git LFS を初期化
git lfs install

# 大きなファイルをLFSで管理
git lfs track "*.psd"
git lfs track "*.zip"
git lfs track "*.mp4"

git add .gitattributes
git commit -m "Add LFS tracking for large files"
```

### リポジトリのメンテナンス

#### 定期的なクリーンアップ
```bash
# 不要なブランチを削除
git branch --merged | grep -v main | xargs -n 1 git branch -d

# リモート追跡ブランチをクリーンアップ
git remote prune origin

# ガベージコレクション
git gc --aggressive --prune=now
```

## チーム開発のベストプラクティス

### コードレビューの効率化

#### レビュー前のチェックリスト
- [ ] テストが通ることを確認
- [ ] リンターエラーがないことを確認
- [ ] コミットメッセージが適切
- [ ] 変更内容が小さく理解しやすい
- [ ] ドキュメントが更新されている

#### 効果的なレビューコメント
```bash
# ✅ 建設的なコメント
"この部分でエラーハンドリングを追加することを検討してください。
例外が発生した場合のユーザー体験を改善できます。"

# ❌ 非建設的なコメント
"これは間違っています。"
```

### ブランチ保護ルール

#### GitHub/GitLab での設定例
```yaml
# GitHub Branch Protection Rules
- Require pull request reviews before merging
- Require status checks to pass before merging
- Require branches to be up to date before merging
- Require linear history
- Include administrators
```

### 継続的インテグレーション連携

#### CI/CD パイプラインの例
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      - run: npm ci
      - run: npm test
      - run: npm run lint
```

これらのベストプラクティスを適用することで、チーム開発の効率性と品質を大幅に向上させることができます。