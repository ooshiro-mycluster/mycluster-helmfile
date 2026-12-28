# Development

開発で利用頻度の高いコマンドを記載します。

## helmfileを編集する

## サービスを追加する

以下を実行すると、指定したサービス名のディレクトリとテンプレートが生成されます。

```sh
helmfile create <サービス名>
```

### Secretを更新する

`helm secrets`サブコマンドで更新します。

```sh
helm secrets edit actions-runner-controller/secrets/github-app.yaml
```

## Github Actionsのワークフローを編集する

### 新規Actionのバージョンロック

推移依存関係も含めてロックすることができます。

```sh
gh actions-lock
```
