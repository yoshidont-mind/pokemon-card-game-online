# 実装ログ: Cloud Functions の Node.js を 20 から 24 へ更新

作成日: 2026-12-11（JST）

> ルール:
> - 秘匿情報は記載しない（必要なら `<REDACTED>`）。
> - ターミナル出力は本ファイル内に直接記載する。

## 進捗サマリ

- [x] 版の指定箇所の確認
- [x] 22 か 24 かの決定（24）
- [x] engines・`.nvmrc`・lockfile の更新
- [x] 手元の確認（Node 24.12.0）
- [x] 古いコンテナ画像の cleanup policy 設定（1 日）
- [x] Functions + Hosting の入れ直し
- [x] 本番の確認

## 背景

- 2026-12-09 に Node.js の security release が出た。
- Cloud Run functions の runtime 表では、`nodejs20` は 2026-10-30 に decommission 済み。作成・更新ができず、既存のものも無効化される可能性がある。
- `nodejs22` は 2027-04-30 に deprecation、2027-10-31 に decommission。
- `nodejs24` は 2028-04-30 に deprecation、2028-10-31 に decommission。firebase-tools 15.39.0 は `nodejs24` を GA としている。
- 以上から 24 を採用した。

## 変更

- `.nvmrc`: `20.19.6` → `24`
- `package.json` / `package-lock.json`（ルート）: `engines.node` を `>=20 <21` → `>=24 <25`
- `functions/package.json`: `engines.node` を `"20"` → `"24"`
- `functions/package-lock.json`: npm 11（Node 24 付属）で作り直した。
  - 旧 lockfile は npm 10 では `npm ci` が通るが、npm 11 では次のエラーで失敗する。Cloud Build も nodejs24 では npm 11 の `npm ci` を使う。

    ```text
    npm error `npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync.
    npm error Missing: @pkgjs/parseargs@0.11.0 from lock file
    npm error Missing: fsevents@2.3.3 from lock file
    ```

  - 既存の部品の version / resolved / integrity の変化は 0。追加は optional の部品 26 個（`@unrs/resolver-binding-*`、`fsevents` など）だけ。npm 10 でも `npm ci` が通る。
- ルートの lockfile は npm 11 でも `npm ci` が通るので、`engines` の 1 行だけを直した。

## 手元の確認（Node 24.12.0 / npm 11.6.2）

- `functions`: `npm ci` 成功。`firebase-functions` の discovery で `proxyDeck`（https）と `budgetGuard`（pubsub `billing-budget-alerts-proxy-stop`）を出力。
- `functions`: express 経由で `proxyDeck` を呼んだ。`deckCode` なしで 400、形式不正で 400、POST で 405。`budgetGuard` は無関係の予算通知を無視した。
- ルート: `npm ci` 成功。`CI=true npm test -- --watchAll=false` は 16 suites / 206 tests すべて成功。`npm run build` 成功（既存の eslint 警告 1 件: `src/components/PlayingField.js` 3137 行）。
- `npm run test:rules` は Firestore エミュレーターが未取得のため未実行。

## 入れ直しの注意点（次回のため）

- 手元の global の firebase-tools 13.34.0 は `nodejs24` を知らない。firebase-tools 15 系（Node 20 以上で動かす）が必要。今回は `npx -y firebase-tools@15.39.0` を使った。
- `firebase.json` の `/api/proxy` は `pinTag: true`。サイトの release は Cloud Run のタグで関数の特定の revision に固定される。関数だけを入れ直してもサイトは古い revision を使い続けるので、Hosting も一緒に入れ直す必要がある。
- 公開中のサイト（2026-02-22 20:46 の release）は main と中身が違う。`1e6d2c6` 時点のコードで build すると、`main.542b3ff7.js`・`main.fb7509b9.css`・`index.html` が公開中とバイト単位で一致した。今回はこの build を `--public` で指定し、画面を変えずに入れ直した。
  - main には、2026-02-23 の画面の変更 8 コミット（`8bd78c3`〜`356bb8a`）が未公開のまま残っている。
- Artifact Registry の `gcf-artifacts`（asia-northeast1、約 108MB）に cleanup policy がなかった。firebase-tools 15 は、非対話の実行で `--force` がないと、関数のリリース後にエラーで止まる。先に `functions:artifacts:setpolicy` を実行した。

## 実行コマンド/出力

```bash
$ npx -y firebase-tools@15.39.0 functions:artifacts:setpolicy --location asia-northeast1 --days 1 --force --project pokemon-card-game-online-80212
✔  Successfully set up cleanup policy that deletes images older than 1 days

$ npx -y firebase-tools@15.39.0 deploy --only functions,hosting --public <1e6d2c6 の build> --project pokemon-card-game-online-80212 --non-interactive
i  functions: updating Node.js 24 (2nd Gen) function proxyDeck(asia-northeast1)...
i  functions: updating Node.js 24 (2nd Gen) function budgetGuard(asia-northeast1)...
✔  functions[budgetGuard(asia-northeast1)] Successful update operation.
✔  functions[proxyDeck(asia-northeast1)] Successful update operation.
✔  hosting[pokemon-card-game-online-80212]: release complete
✔  Deploy complete!
```

- deploy 中に「firebase-functions が古い」という警告が出た（6.6.0）。Node 24 での動作には影響しない。

## 本番の確認

```bash
$ firebase functions:list
│ budgetGuard │ v2 │ google.cloud.pubsub.topic.v1.messagePublished │ asia-northeast1 │ 256 │ nodejs24 │
│ proxyDeck   │ v2 │ https                                         │ asia-northeast1 │ 256 │ nodejs24 │

$ firebase hosting:channel:list
│ live │ 2026-12-12 00:16:33 │ https://pokemon-card-game-online-80212.web.app │ never │
```

- `proxydeck` の最新 revision は `proxydeck-00008-lob`。新しいタグ `fh-b91612d153f59304` が付いている。
- `budgetguard` の最新 revision は `budgetguard-00002-baz`。
- 公開中の `asset-manifest.json`・`index.html`・`main.542b3ff7.js`・`main.fb7509b9.css` は、入れ直し前と同じだった。
- `https://pokemon-card-game-online-80212.web.app/api/proxy` は、`deckCode` なしで 400 `{"error":"deckCode is required"}` を返した。Cloud Run のログで、`proxydeck-00008-lob` がタグ `fh-b91612d153f59304` 経由で受けたことを確認した。
- `budgetGuard` は本番では動かしていない（Pub/Sub への送信が要るため）。

## 戻し方

- サイト: Firebase コンソールの Hosting の release 履歴から、前の release（2026-02-22）へ rollback する。`/api/proxy` は古い revision（タグ `fh-9ef7de95976c9b49` → `proxydeck-00006-rah`、Node 20）へ戻る。
- Node 20 は decommission 済みなので、関数を Node 20 で入れ直すことはできない。
