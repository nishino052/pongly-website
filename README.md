# Pongly Website

Pongly のオフィシャルウェブサイト + 法務文書のリポジトリ。

GitHub Pages で公開: https://nishino052.github.io/pongly-website/

## アップロード手順（西野さん向け）

このフォルダ全体を GitHub の `pongly-website` リポジトリにアップロードしてください。

### 方法 1: GitHub Web UI（一番簡単）

1. https://github.com/nishino052/pongly-website にアクセス
2. 「Add file」→「Upload files」をクリック
3. このフォルダ（`assets/website/`）の **中身全部** を Finder からドラッグ&ドロップ
   - `_config.yml`
   - `index.md`
   - `README.md`
   - `legal/` フォルダ（中身含めて丸ごと）
4. 「Commit changes」をクリック
5. アップロード完了

### 方法 2: GitHub Desktop（複数回更新する予定なら推奨）

1. GitHub Desktop をダウンロード: https://desktop.github.com
2. ログイン
3. 「Clone repository」→ `pongly-website` を選択 → ローカルに保存先指定
4. Finder で、このフォルダ（`assets/website/`）の中身を、クローンしたフォルダにコピー
5. GitHub Desktop で「Commit to main」→「Push origin」

---

## GitHub Pages 有効化手順

ファイルアップロード後、GitHub Pages を有効化する必要があります。

1. https://github.com/nishino052/pongly-website/settings/pages にアクセス
2. **Source** で「Deploy from a branch」を選択
3. **Branch** で「main」+「/ (root)」を選択
4. 「Save」をクリック
5. 数分待つと、画面上部に「Your site is live at https://nishino052.github.io/pongly-website/」と表示される

これで法務 URL が有効化されます。

---

## 確認

公開後、以下の URL が機能することを確認してください：

- トップページ: https://nishino052.github.io/pongly-website/
- 日本語プライバシー: https://nishino052.github.io/pongly-website/legal/ja/privacy/
- 英語プライバシー: https://nishino052.github.io/pongly-website/legal/en/privacy/
- 簡体字プライバシー: https://nishino052.github.io/pongly-website/legal/zh-Hans/privacy/
- 繁体字プライバシー: https://nishino052.github.io/pongly-website/legal/zh-Hant/privacy/

---

## 将来のドメイン取得後

`pongly.app` ドメイン取得後、`pongly.app/legal/ja/privacy/` で公開できるよう DNS 設定 + GitHub Pages のカスタムドメイン設定を行います。

詳細手順: `法務/HOSTING_GUIDE.md` §4
