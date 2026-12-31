# Tirutomo.github.io

Hugo + PaperModを使ったMarkdown管理型ブログです。

## ローカル起動

Hugo ExtendedとGitをインストールしてから実行します。

```powershell
git submodule add --depth=1 https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
hugo server -D
```

http://localhost:1313/ で確認できます。

## 記事の追加

`content/posts/` に `.md` ファイルを作成します。公開する記事はFront Matterの `draft: false` にします。

```yaml
---
title: "記事タイトル"
date: 2026-12-31
draft: false
tags:
  - メモ
---
```

## GitHub Pages

GitHubリポジトリの Settings → Pages → Build and deployment → Source を `GitHub Actions` に設定します。
`main` ブランチへpushすると自動デプロイされます。

## 注意

この移行では旧サイトの `blog/` 配下ではなく、リポジトリ直下をHugoプロジェクトにします。
公開URLは旧 `/blog/` から `/` に変わり、記事URLも新しいHugo形式になります。
既存URLを維持する必要がある場合は、公開前にpermalinkまたはリダイレクトを追加してください。
