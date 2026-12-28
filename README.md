# Portfolio

[![CI](https://github.com/msageha/portfolio/actions/workflows/ci.yaml/badge.svg?event=pull_request)](https://github.com/msageha/portfolio/actions/workflows/ci.yaml)

[https://msageha.net](https://msageha.net) のソースコード。
[Astro](https://astro.build/) 製のポートフォリオ + ブログサイト。

## 技術スタック

- **フレームワーク**: Astro 7 (静的サイト生成)
- **UI**: Astro + React 19 (TSX はビルド時に静的な HTML として出力し、ブラウザでの処理は素の TypeScript で書く) + Tailwind CSS 4
- **コンテンツ**: Markdown (Astro Content Collections, `content/blog/`)
- **検索**: [Pagefind](https://pagefind.app/) (ビルド時に静的インデックスを生成)
- **日本語改行**: [BudouX](https://github.com/google/budoux) (ビルド時に Markdown の文節境界へ `<wbr>` を挿入する Sätteri plugin。`src/lib/budouxHastPlugin.ts`)
- **OG 画像**: [satori](https://github.com/vercel/satori) + [sharp](https://sharp.pixelplumbing.com/) でビルド時に生成 (`src/pages/og/`)
- **RSS / sitemap**: `@astrojs/rss` と自前の `src/pages/sitemap.xml.ts` (記事の `updated` / `date` を lastmod に使う)
- **デプロイ**: Cloudflare (Git 連携ビルド、custom domain: msageha.net)

## 開発

このリポジトリは [mise](https://mise.jdx.dev/) の利用を前提としている。
Node.js の版は `mise.toml` に exact version で書き、Cloudflare のビルドが読む `.node-version` にも同じ版を書く (CI の verify job が一致を確かめ、Renovate が両方を同じ PR で更新する)。
`prek` (pre-commit hook 管理)・`arbitre`・`shellcheck` (arbitre が workflow の `run:` 検査に使う)・`dprint` (md/json/yaml/toml フォーマッタ)・`typos`・`zizmor`・`gitleaks`・`fnox`・`gh`・`wrangler` (Cloudflare CLI) は mise 管理のツールとしてインストールされる。
共通の構成は [dope-corp/template](https://github.com/dope-corp/template) に揃えている。

```shell
mise trust    # 初回のみ: このディレクトリの mise.toml を信頼する
mise install  # mise.toml のツールをインストールし、Git hook をセットアップする
npm ci
```

```shell
npm run dev        # 開発サーバー (http://localhost:4321)
npm run build      # 本番ビルド (dist/) + Pagefind インデックス生成
npm run preview    # ビルド結果のプレビュー
mise run check     # 型検査 (astro check・tsc) と lint・整形の検査 (Biome)
mise run format    # Biome で整形し、import と CSS のプロパティを並べ替える
```

TypeScript・JavaScript・Astro・CSS は [Biome](https://biomejs.dev/) が lint と整形を受け持つ。lint は安定版のルールをグループごとにすべて有効にし、このリポジトリに合わないルールだけを理由付きで `biome.jsonc` から外している。重大度が info の診断 (マジックナンバーなど) も検査を失敗させる (Biome は info では失敗しないので、`mise run check` が件数を数える)。型検査は `astro/tsconfigs/strictest` に従い、astro check は hint も失敗として扱う。

リポジトリ固有の補助タスクは `mise run <task>` で実行する。詳細は [タスク](#タスク) を参照。

検索機能 (Pagefind) は静的インデックスに依存するため、`npm run dev` では動作しない。
`npm run build && npm run preview` で確認する。

## Pre-commit フック

Git hook は [prek](https://github.com/j178/prek) (`.pre-commit-config.yaml`) で一元管理する。
`mise install` 実行時に自動で `prek install` が走り、`pre-commit` / `commit-msg` / `pre-push` の hook が有効になる。

- pre-commit: 汎用チェック (trailing-whitespace 等・`main` への直接の commit の拒否)、typos (つづり)、arbitre と zizmor (GitHub Actions の workflow)、[dprint](https://dprint.dev/) (`.md` / `.json` / `.yaml` / `.toml`)、`mise run format` と `mise run check`、gitleaks (シークレット)、`mise.toml` 変更時の README タスク一覧の同期
- pre-push: `npm run build` を実行し、Markdown 変換・OG 画像・Pagefind を含むビルドが通ることを確かめる
- commit-msg: [commitlint](https://commitlint.js.org/) ([Conventional Commits](https://www.conventionalcommits.org/) 準拠チェック。規則は `.config/commitlint.config.mjs`)

CI でも pull request 時に、pre-commit の hook を全ファイルに対して実行する ([CI](#ci))。

## 依存パッケージの install script ポリシー

npm の `allowScripts` 機構 ([RFC 868](https://github.com/npm/rfcs/pull/868)、npm >= 11.16) を使い、依存パッケージの install script (preinstall / install / postinstall) は `package.json` の `allowScripts` に列挙したパッケージだけに許可する。さらに `.npmrc` の `strict-allow-scripts=true` により、未承認の install script を持つ依存が入ると install は警告ではなく hard fail する (ローカル・CI・Cloudflare ビルドとも)。

install script が必要な依存を新たに追加して install が `ESTRICTALLOWSCRIPTS` で失敗した場合は、script の内容を確認したうえで次のコマンドで承認する。

```shell
npm approve-scripts <pkg> --no-allow-scripts-pin
```

エントリはバージョン pin なし (name-only) で登録する。pin 付きにすると Renovate がエントリを追従できず、依存更新のたびに install が壊れるためである。バージョンの固定と更新猶予は lockfile と、Renovate の `minimumReleaseAge` と `.npmrc` の `min-release-age` (どちらも 7 日) が担う。

## タスク

タスクは `mise run <task>` で実行する。

<!-- dprint-ignore-start -->
<!-- mise-tasks -->
## `check`

- **Usage:** `check`

Type-check, lint and check formatting (astro check / tsc / biome)

## `clean`

- **Usage:** `clean`

Remove build artifacts (dist/, .astro/)

## `cleanup-previews`

- **Usage:** `cleanup-previews`

Delete all Cloudflare Pages preview deployments

## `docs`

- **Usage:** `docs`

Sync the task list embedded in README.md with mise.toml

## `format`

- **Usage:** `format`

Format sources and sort imports and CSS properties with biome

## `install`

- **Usage:** `install`

Install npm dependencies

## `pre-commit`

- **Usage:** `pre-commit`

全ファイルに pre-commit の hook を実行する (CI の prek job と同じ検査)
<!-- /mise-tasks -->
<!-- dprint-ignore-end -->

## ブログ記事の追加

`content/blog/<dir>/index.md` を作成する。frontmatter (`updated` と `tags` 以外は必須。schema は `src/content.config.ts`):

```yaml
---
title: "記事タイトル"
date: "2026-01-01"
updated: "2026-01-02" # 任意。sitemap の lastmod と dateModified に使われる
slug: "url-slug"
tags: ["タグ1", "タグ2"]
description: "記事の説明"
---
```

`slug` (英小文字・数字・ハイフン) が公開 URL (`/blog/<slug>/`) になる。`tags` は `/blog/tags/<tag>/` の URL にもなるため `; , / ? : @ & = + $ # %` は使えず、`.` / `..` だけのタグも使えない。`description` は一覧・OGP・RSS の説明文に使われる。本文にはタイトルの h1 を書かない (ページ側が出力する)。

## CI

`.github/workflows/ci.yaml` と `pr-title.yaml` は pull request 時に次の job を並列に実行する。`actions-lint / zizmor`・`actions-lint / arbitre`・`gitleaks / gitleaks`・`pr-title / pr-title` は [msageha/.github](https://github.com/msageha/.github) の reusable workflow を呼ぶ。

- `prek`: `mise run pre-commit` で `.pre-commit-config.yaml` の hook を全ファイルに実行する。
- `actions-lint / zizmor`・`actions-lint / arbitre`: zizmor と arbitre を online の検査込みで実行する。
- `verify`: `.node-version` と `mise.toml` の Node.js の一致を確かめ、`npm ci` → `npm audit --audit-level=high` → `npm run build` を実行する。
- `gitleaks / gitleaks`: コミット履歴全体を対象に [gitleaks](https://github.com/gitleaks/gitleaks) でシークレットスキャンを行う。
- `pr-title / pr-title`: PR の題を commitlint で検査する (squash merge の commit の件名になるため)。

`claude.yaml` (`@claude` のメンションへの応答) と `claude-sweep.yaml` (週次の差分レビュー) は、リポジトリの secret `CLAUDE_CODE_OAUTH_TOKEN` を使う。

依存関係の更新は [Renovate](https://docs.renovatebot.com/) が [msageha/.github の preset](https://github.com/msageha/.github/blob/main/renovate-preset.json) (`.github/renovate.json`) で担う。`mise.toml` のツールと Node.js (`.node-version` を含む) も同じ PR で `mise.lock` ごと更新する。patch / minor の更新は公開から 7 日経った版だけを使い、CI が通れば Renovate が自動 merge する。脆弱性の alert による更新は 7 日を待たずに PR になり、人手で merge する。`package-lock.json` の作り直し (lock file maintenance) は、npm が `.npmrc` の `min-release-age` で 7 日の猶予を守ることを Renovate が確かめたうえで行い、CI が通れば自動 merge する。

## デプロイ

main ブランチへの push で Cloudflare の Git 連携ビルドが走り、自動デプロイされる。
Cloudflare 側のビルド設定:

- Build command: `npm run build`
- Build output directory: `dist`
- Node バージョン: `.node-version` (`mise.toml` と同じ exact version) を自動検出

## ライセンス

Copyright (C) 2023-2026 Mizuki Sango (msageha)

サイトのコードは [AGPL-3.0-only](LICENSE) で公開する。配布するときは、著作権表示を残し、受け取る人にソースコードを同じライセンスで提供する必要がある。改変版をネットワーク越しに使わせるときも、使う人にソースコードを同じように提供する必要がある。

ブログの記事 (`content/blog/`) とプロフィール写真 (`src/images/profile.jpg`) は対象外で、転載と改変を許諾しない。
