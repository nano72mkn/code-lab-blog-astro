# Cloudflare 移行の調査メモ（2026-10-22・見送り）

code-lab.xyz を Vercel から Cloudflare Workers（静的アセット）へ移せるか調べた。オーナーの判断で **Vercel のまま** にしたので、移行はしていない。また検討するときのためのメモ。

## わかったこと

- **全ページ静的にできる。** サーバーで動いているのは次の2つだけ
  - `/rss.xml`（`src/pages/rss.xml.js`）：`prerender = true` にすれば静的にできる
  - `/endpoint`（`src/pages/endpoint.ts`）：Vercel のお試し用。消してよい
- `TimeLine.astro` / `ActivityTime.astro` の `prerender = false` はコンポーネントに書かれているので効いていない。トップは `prerender = true` で、タイムラインはビルド時に外部 RSS 11本を読んで固定される（公開したときだけ更新される）
- 外部 RSS が1本でも読めないとビルドが失敗する（`getActivities.ts` の `Promise.all`）
- 環境変数・`vercel.json`・Vercel の画像最適化は使っていない（`astro:assets` の `Image` は外部 favicon をそのまま出している）

## Vercel 固有のもの

| もの | 場所 | 移すときの案 |
|---|---|---|
| `@astrojs/vercel/serverless` | `astro.config.mjs` | 外して `output: "static"` |
| Web Analytics | アダプタの `webAnalytics` | Cloudflare Web Analytics |
| Speed Insights | `BaseLayout.astro`・`BlogPost.astro` | 消す（Cloudflare Web Analytics の Core Web Vitals で代わりにする） |
| `Cache-Control: s-maxage=60` | `src/pages/index.astro` | 静的ページでは効いていないので消す |

## 移すときの手順の案

1. 上の変更と `wrangler.jsonc`（`assets.directory: "./dist"`）を足す。手本は ad-site（scrono）。team-poc.com は Workers ではなく Cloudflare Pages
2. ビルドして `*.workers.dev` で確認
3. オーナーの OK を取ってから、Cloudflare で今の apex レコード（Vercel 向け）を控え、Worker に Custom Domain `code-lab.xyz` をつなぐ。MX・TXT（iCloud）は触らない。www はない
4. 1〜2週間ようすを見てから Vercel を止める
5. 戻し方：Custom Domain を外し、控えたレコードを戻す
