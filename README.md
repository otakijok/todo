# TODO

シンプルなTODOアプリ。依存関係なしの単一HTMLファイル。

**デモ:** https://otakijok.github.io/todo/

## 機能

- タスクの追加・完了・削除
- フィルター（すべて / 未完了 / 完了済み）
- ローカルストレージで永続化
- ダークモード対応

---

## セットアップ手順

### 1. GitHubリポジトリの作成

#### gh コマンドを使う場合

```bash
gh repo create todo \
  --public \
  --description "リポジトリの説明" \
  --source . \
  --remote origin \
  --push
```

#### 手動で行う場合

1. [github.com/new](https://github.com/new) を開く
2. Repository name に `todo` を入力
3. Description に説明を入力
4. **Public** を選択
5. **Create repository** をクリック
6. 表示されたコマンドをローカルで実行してプッシュ

```bash
git remote add origin https://github.com/<ユーザー名>/todo.git
git branch -M main
git push -u origin main
```

---

### 2. GitHub Pages へのデプロイ

#### gh コマンドを使う場合

```bash
gh api repos/<ユーザー名>/todo/pages \
  --method POST \
  -f 'source[branch]=main' \
  -f 'source[path]=/'
```

#### 手動で行う場合

1. GitHubのリポジトリページを開く
2. **Settings** タブをクリック
3. 左メニューの **Pages** をクリック
4. **Source** で **Deploy from a branch** を選択
5. Branch を `main` / `/ (root)` に設定して **Save**

公開URLは `https://<ユーザー名>.github.io/todo/` になります。
反映まで1〜2分かかります。
