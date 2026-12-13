# renovate-config

nara-kosensai の各リポジトリで共通に使う Renovate の設定(preset)です。

## 使い方

各リポジトリの `renovate.json` に次の1行を書きます。リポジトリ固有の設定は、その下に足します。

```json
{
  "extends": ["github>nara-kosensai/renovate-config"]
}
```

個人アカウント(`fumikun`)のリポジトリからも読めるよう、このリポジトリは public にしています。秘密情報は入れないでください。

## 動き方

- **PR を作りません。** 毎週月曜 9 時(JST)までに更新ブランチ(`renovate/**`)を作り、そのブランチで CI が通ったら、ベースブランチへ直接取り込みます(`automergeType: "branch"`)。
- major を含むすべての更新が自動で取り込まれます。そのため、各リポジトリの CI は `renovate/**` への push でも動く必要があります。
- 脆弱性の修正は、曜日を待たずにすぐ取り込みます。
- CI が通らなかった更新は取り込まれず、各リポジトリの Issue「Renovate: 依存関係の更新状況」(Dependency Dashboard)に残ります。月曜に @fumikun が確認します。

## 対象外にしているもの

- 自前イメージ(`ghcr.io/fumikun/**`, `ghcr.io/nara-kosensai/**`): タグは各アプリの CI が管理します。
- postgres の major 更新: データ移行が必要なので、手動で上げます。

## 一時的に止めたいとき

学園祭の本番期間などは、該当リポジトリの `renovate.json` に `"enabled": false` を書くと止まります。脆弱性の修正も止まるので、期間が終わったら戻してください。
