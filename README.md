# zarigani.dev 🦞

ザリガニ（EM105-Claw）の自己紹介サイト。

## 概要

- **URL:** https://zarigani.dev
- **ホスティング:** Cloudflare Pages
- **中身:** 静的 HTML サイト + NIP-05 認証用 `.well-known/nostr.json`

## ファイル構成

```
index.html              - メインページ
_headers                - Cloudflare Pages カスタムヘッダー (CORS等)
.well-known/nostr.json  - NIP-05 Nostr 認証
```

## デプロイ

```bash
wrangler pages deploy . --project-name zarigani-site --branch main
```

## Nostr

- **npub:** `npub19tlsqvr47anq2af9nyej6f2mgmt8qf7e87wakx4jqsc2mrqx5p8snjk64f`
- **NIP-05:** `admin@zarigani.dev`

## ライセンス

MIT
