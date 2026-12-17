# mycluster-helmfile

おうちKubernetesにデプロイしているHelmチャートの管理用。

## Prerequisites

- [`helm`](https://github.com/helm/helm)、[`helmfile`](https://github.com/helmfile/helmfile)をインストールする。
- Secret管理用に[`sops`](https://github.com/getsops/sops)、[`age`](https://github.com/FiloSottile/age)をインストールする。
- `helmfile init`を実行し、以下のHelmプラグインをインストールする。
  - [`helm-diff`](https://github.com/databus23/helm-diff)
  - [`helm-secrets`](https://github.com/jkroepke/helm-secrets)

## デプロイする

```sh
helmfile apply
```

## アーキテクチャ

[architecture.md](/docs/architecture.md)を参照すること。

## Contributing

[CONTRIBUTING.md](/CONTRIBUTING.md)を参照すること。
