# Somaru Digital 静的サイト移行・初期構築計画 v1.0

作成日：2026-12-14
対象：https://somaru-digital.com/

## 1. 目的・前提

既存のWordPressを廃止し、Astroによる静的サイトへ移行する。既存記事はないため記事変換は不要。ドメインとXserver契約を維持し、デザインは新規開発する。AI（Codex）による記事作成・リライト・SEO検査を容易にし、将来的にSMART HOME ISMと音楽ブログにも再利用できるメディア運営基盤を構築する。

コンセプト候補はAI・個人開発・業務改善・自動化の実践メディア。正式なコンセプトやデザインは未確定であり、初期技術構築と分離する。

## 2. 採用技術

| 技術 | 用途 |
|---|---|
| Astro | 静的HTML生成（MITライセンス） |
| Markdown | 記事管理 |
| JSON | 必要に応じたデータ管理 |
| 独自CSS | デザイン・レスポンシブ対応 |
| TypeScript / JavaScript | 検索・独自ツール |
| Node.js / npm | ローカル開発・ビルド |
| Git | 変更履歴・復元 |
| Codex | 開発・記事編集・検査支援 |
| Xserver | 静的ファイルの配信 |

公開サーバーではAstro、Node.js、PHP、MySQLの稼働を必要としない構成とする。外部API等を追加しなければ既存のサーバー・ドメイン契約以外の追加費用は原則不要。

## 3. 作業順序（重要）

1. Xserverの現状確認・バックアップ
2. ローカルでAstroサイトを構築
3. ビルド・プレビュー・公開前検査
4. WordPressを停止・アンインストールし静的ファイルへ切り替え
5. 本番確認・必要に応じて復元
6. 安定稼働確認後、不要なDB等を整理

新サイトが完成するまで既存WordPressは削除しない。

## 4. Xserver事前確認・バックアップ

サーバーパネル：https://www.xserver.ne.jp/login_server.php

- [ ] 対象ドメインが somaru-digital.com であることを確認
- [ ] SSL設定、DNS、ネームサーバー、www有無の転送設定を記録
- [ ] WordPress簡単インストールの対象・設置先を確認
- [ ] wp-config.php等から使用DBを確認（認証情報は公開しない）
- [ ] Search Consoleの所有権確認方式、解析タグ、既存URLを記録
- [ ] public_html全体（隠しファイル含む）をローカルへバックアップ
- [ ] MySQLをエクスポートし、復元方法を確認

通常の公開先：`somaru-digital.com/public_html/`。実際の設置先は管理画面で確認する。ドメイン設定、DNS、SSL、メール設定は原則変更しない。バックアップは公開ディレクトリ外に保存する。

## 5. ローカル開発環境

Windowsのターミナルで確認する。

```powershell
node -v
npm -v
```

Astroが要求するNode.jsのバージョンを公式ドキュメントで確認し、必要なら対応LTS版を導入する。

```powershell
npm create astro@latest
cd somaru-digital
npm run dev
```

プロジェクト名：somaru-digital。Minimalテンプレート、依存パッケージ導入、Git初期化を推奨。React等は必要になるまで追加しない。通常の開発URLは http://localhost:4321/ 。

### ディレクトリ構成案

```text
somaru-digital/
  src/
    components/       # 共通UI・SEO
    layouts/          # ページテンプレート
    pages/            # 公開ルート
    content/articles/ # Markdown記事
    content.config.ts # コンテンツ定義
    styles/           # 独自CSS
    lib/              # 共通処理
  public/
    images/
    robots.txt
  scripts/            # 検査・自動化
  docs/               # 仕様・運用手順
  astro.config.mjs
  package.json
  package-lock.json
  README.md
  AGENTS.md
  dist/               # ビルド成果物（自動生成）
```

### Astro設定例

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://somaru-digital.com',
  output: 'static',
  trailingSlash: 'always',
});
```

```powershell
npx astro add sitemap
```

末尾スラッシュは新規サイトの暫定方針。他サイトでは既存URLに合わせる。

## 6. 初期実装仕様

- 共通ヘッダー・フッター、トップページ、記事一覧・詳細テンプレート
- カテゴリ・タグ、Markdown記事管理、下書き除外
- 独自CSS、スマホ対応、アクセシビリティ
- title、description、canonical、OGP、適切な構造化データ
- XMLサイトマップ、robots.txt、RSS、パンくず、404ページ
- 公開日・更新日、画像最適化、内部リンク検査
- ビルド・公開前検査、README.md、AGENTS.md

記事がない間は空のカテゴリやダミー記事を検索対象として公開しない。サイトマップには実際に公開する正規URLのみを掲載する。下書きや秘密情報は成果物に含めない。

記事メタデータはtitle、slug、description、publishedAt、updatedAt、category、tags、draft等を定義し、型・必須項目・URL重複を検査する。公開日は実際の日付を保持し、更新日は実質的な更新時に変更する。

## 7. ビルドと公開前検査

```powershell
npm run build
npm run preview
```

- [ ] dist/index.html が存在する
- [ ] PC・スマホ表示、画像・CSS・JSが正常
- [ ] リンク切れ、URL重複、メタ情報不備がない
- [ ] canonical・サイトマップが本番ドメインを指す
- [ ] 下書き・認証情報・開発ファイルが含まれない
- [ ] 404ページが生成される

## 8. Xserverでの切り替え

### 8.1 WordPressの撤廃

新サイトの準備とバックアップ完了後に、サーバーパネル → WordPress簡単インストール → インストール済み一覧 → 対象サイトの削除へ進む。簡単インストール以外で設置した場合は実際の構成に合わせる。

削除画面でファイル・DBの削除範囲を必ず確認する。共有DBや他サイトへの影響が不明なら実行しない。必要に応じて旧ファイルを公開領域外に退避する方式を選ぶ。ドメインそのものは削除しない。

### 8.2 残存ファイル

| 対象 | 対応 |
|---|---|
| wp-admin / wp-content / wp-includes | バックアップ後、対象サイトのもののみ撤去 |
| wp-config.php / wp-login.php / index.php等 | WordPress用であることを確認し撤去 |
| .htaccess | WordPress用rewriteを除去。HTTPS・必要な転送等は維持 |
| .user.ini | 内容・必要性を確認 |
| .well-known | 原則維持 |
| 所有権確認HTML・既存必要ファイル | 維持または再配置 |

隠しファイルを含め一律削除しない。必要に応じてXserverの設定に適合する `ErrorDocument 404 /404.html` を設定し、実際のHTTPステータスを検査する。

### 8.3 アップロード

Xserverファイルマネージャまたは安全なファイル転送（FTPS/SFTP等）を利用する。`dist/` 自体ではなく、その中身を `somaru-digital.com/public_html/` に配置する。

```text
public_html/
  index.html
  404.html
  robots.txt
  sitemap-index.xml  # 生成される場合
  _astro/
  images/
  ...
```

src、node_modules、.git、.env、バックアップ、管理用スクリプトは公開しない。更新時は旧アセットを早期削除して表示が壊れないように注意する。

### 8.4 公開後確認

- [ ] https://somaru-digital.com/ が正常に表示される
- [ ] HTTPからHTTPS、www有無の正規URLへの転送が正常
- [ ] PC・スマホでCSS・JS・画像が正常
- [ ] 存在しないURLがHTTP 404を返す
- [ ] WordPress管理画面が公開されていない
- [ ] robots.txt、サイトマップ、canonicalが正常
- [ ] Search Consoleの所有権確認・解析設定を維持
- [ ] 他サイト・メールに影響がない

問題があれば静的ファイルを退避し、バックアップした旧ファイル・DB・設定を復元する。安定稼働確認後に専用MySQL DBを整理してもよい。共用DBや共用ユーザーは削除しない。不明なら残してよい。

## 9. 記事運用・共通メディア基盤

CodexでMarkdownを作成・編集 → ローカルプレビュー → 人間の確認・自動検査 → Git保存 → ビルド → Xserverへ公開。

共通化候補：記事スキーマ、SEOコンポーネント、サイトマップ・RSS、画像最適化、内部リンク・鮮度検査、AIリライト、公開前検査、デプロイ処理。サイト固有のブランド・デザイン・記事・URL設定とは分離する。

最初から大規模な独自CMSや過度な抽象化は行わない。Somaru Digitalで運用し、必要な機能を追加する。SMART HOME ISM、音楽ブログへ展開する際は既存記事・URL・画像・SEO情報の移行検査を別途実施する。

## 10. Codexへの初期開発指示

> 本計画に従い、Somaru DigitalのAstro静的サイトをローカルで構築してください。既存記事の移行は不要です。Markdown記事管理、共通レイアウト、独自CSS、SEO基本機能、下書き管理、公開前検査を実装してください。将来の他サイト展開を意識してサイト固有設定と共通処理を分離しつつ、過度な抽象化は避けてください。README.mdとAGENTS.mdに開発・記事編集・検査・公開ルールを記載してください。初期段階では本番アップロード、WordPress削除、DB削除は実行しないでください。ビルド・プレビューを検証し、変更内容、検査結果、未対応事項、手動で必要な作業を報告してください。

## 11. 工数目安・未確認事項

Xserver確認・バックアップ15〜30分、WordPress撤廃5〜15分、Astro初期構築10〜20分、共通機能数時間〜数日、公開確認15〜30分。デザインは別途。いずれも概算。

実際のXserver契約・設置方法・DB共有状況・既存設定・Search Console・Node.jsバージョンは未確認。実作業前に確認する。本計画は手順書であり、サーバー変更や削除は実施していない。

## 12. 参考リンク

- Xserver WordPress簡単インストール：https://www.xserver.ne.jp/manual/man_install_auto_word.php
- Astro公式日本語ドキュメント：https://docs.astro.build/ja/
- Node.js：https://nodejs.org/ja
