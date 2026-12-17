# Architecture Overview

## プロジェクト構成

サービス毎にディレクトリを分け、各サービスのリリースは個別のhelmfileで管理する。

ここでのサービスの分割の粒度は、概ねKubernetesの名前空間の単位と一致する。

```text
.
│  .sops.yaml
│  helmfile.yaml.gotmpl
│  README.md
│  
├─<サービス1>
│  │  helmfile.lock
│  │  helmfile.yaml.gotmpl
│  ├─environments
│  │  └─default
│  │          <リリース>.yaml
│  │          ...
│  ├─secrets
│  │      <リリース>.yaml
│  │      ...
│  └─values
│          <リリース>.yaml
│          ...
├─...
│
└─<サービスN>
    │  helmfile.lock
    │  helmfile.yaml.gotmpl
    ├─environments
    │  └─default
    └─values
```

## メンタルモデル

基本方針として、`git diff`を実行した際に、変更対象となったサービスを即座に識別できる構成とする。
前述の通り、サービスの分割粒度は、概ねKubernetesのNamespace単位と一致するものとする。

各サービスでは複数のリリースを管理し、ライフサイクルが異なるリソースは別リリースとして分離する。
たとえば、`ConfigMap`や`Secret`はローテーションなど、ワークロードとは独立したライフサイクルを持つため、分離することが望ましい。

`ConfigMap`や`Secret`のように、専用のHelm Chartを用意するには過度となるリリースには[`raw chart`](https://artifacthub.io/packages/helm/main/raw)を採用する。
helmfileの`needs`を用いて依存関係を定義できるため、小規模なリソースであってもHelmリリースとして一元管理することが望ましい。

また、`helmfile create`で生成されるディレクトリ構造を維持しているため、新規サービスを追加する際も単一コマンドで完結し、作業を最小限に抑えられる。
