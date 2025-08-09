# Git Flow コマンド例

## 初期設定

### Git Flow の初期化
```bash
# Git Flow を初期化（デフォルト設定）
git flow init

# カスタム設定で初期化
git flow init -d
```

### ブランチ名の設定確認
```bash
# 現在の設定を確認
git config --get-regexp gitflow
```

## フィーチャーブランチの操作

### フィーチャーブランチの開始
```bash
# 新しいフィーチャーブランチを作成・切り替え
git flow feature start feature-name

# 例：ユーザー認証機能の開発開始
git flow feature start user-authentication
```

### フィーチャーブランチでの開発
```bash
# 通常のGitコマンドで開発作業
git add .
git commit -m "Add user authentication logic"

# 定期的にdevelopブランチの変更を取り込み
git flow feature rebase feature-name
```

### フィーチャーブランチの完了
```bash
# フィーチャーブランチをdevelopにマージして削除
git flow feature finish feature-name

# 例：ユーザー認証機能の完了
git flow feature finish user-authentication
```

### フィーチャーブランチの公開・取得
```bash
# フィーチャーブランチをリモートに公開
git flow feature publish feature-name

# 他の開発者が公開されたフィーチャーブランチを取得
git flow feature pull origin feature-name
```

## リリースブランチの操作

### リリースブランチの開始
```bash
# 新しいリリースブランチを作成
git flow release start 1.0.0

# バージョン番号の例
git flow release start v2.1.0
```

### リリースブランチでの作業
```bash
# バージョン番号の更新
echo "1.0.0" > VERSION
git add VERSION
git commit -m "Bump version to 1.0.0"

# バグフィックスやドキュメント更新
git add .
git commit -m "Fix minor bugs for release"
```

### リリースブランチの完了
```bash
# リリースブランチを完了（masterとdevelopにマージ、タグ作成）
git flow release finish 1.0.0

# タグメッセージを入力するエディタが開く
# または -m オプションでメッセージを指定
git flow release finish -m "Release version 1.0.0" 1.0.0
```

## ホットフィックスブランチの操作

### ホットフィックスブランチの開始
```bash
# 緊急修正用ブランチを作成
git flow hotfix start hotfix-name

# 例：セキュリティ修正
git flow hotfix start security-patch-1.0.1
```

### ホットフィックスの実装
```bash
# 修正作業
git add .
git commit -m "Fix critical security vulnerability"

# バージョン番号の更新
echo "1.0.1" > VERSION
git add VERSION
git commit -m "Bump version to 1.0.1"
```

### ホットフィックスブランチの完了
```bash
# ホットフィックスを完了（masterとdevelopにマージ、タグ作成）
git flow hotfix finish security-patch-1.0.1
```

## サポートブランチの操作

### サポートブランチの開始
```bash
# 長期サポート用ブランチを作成
git flow support start 1.x master
```

## 実践的なワークフロー例

### 新機能開発の完全なフロー
```bash
# 1. フィーチャーブランチを開始
git flow feature start shopping-cart

# 2. 開発作業
git add src/cart.js
git commit -m "Add shopping cart functionality"

git add tests/cart.test.js
git commit -m "Add shopping cart tests"

# 3. developブランチの最新変更を取り込み
git flow feature rebase shopping-cart

# 4. フィーチャーブランチを完了
git flow feature finish shopping-cart
```

### リリースプロセスの完全なフロー
```bash
# 1. リリースブランチを開始
git flow release start 2.0.0

# 2. リリース準備作業
echo "2.0.0" > VERSION
git add VERSION
git commit -m "Bump version to 2.0.0"

# CHANGELOG.md を更新
git add CHANGELOG.md
git commit -m "Update changelog for v2.0.0"

# 3. リリースブランチを完了
git flow release finish 2.0.0

# 4. タグとブランチをリモートにプッシュ
git push origin master
git push origin develop
git push origin --tags
```

### 緊急修正の完全なフロー
```bash
# 1. ホットフィックスブランチを開始
git flow hotfix start critical-bug-fix-1.0.1

# 2. 修正作業
git add src/buggy-file.js
git commit -m "Fix critical bug in user authentication"

# 3. バージョン更新
echo "1.0.1" > VERSION
git add VERSION
git commit -m "Bump version to 1.0.1"

# 4. ホットフィックスを完了
git flow hotfix finish critical-bug-fix-1.0.1

# 5. 変更をリモートにプッシュ
git push origin master
git push origin develop
git push origin --tags
```

## チーム開発での注意点

### リモートリポジトリとの同期
```bash
# 作業開始前に最新状態を取得
git checkout develop
git pull origin develop
git checkout master
git pull origin master

# フィーチャーブランチ作業前の同期
git flow feature start new-feature
```

### コンフリクト解決
```bash
# フィーチャーブランチでコンフリクトが発生した場合
git flow feature rebase feature-name

# コンフリクト解決後
git add .
git rebase --continue
```

### ブランチの状態確認
```bash
# 現在のブランチ状況を確認
git branch -a

# Git Flow の状態確認
git flow version
git flow config
```