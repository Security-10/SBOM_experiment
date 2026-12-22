# SBOM_experiment
SBOM実習用リポジトリ

## 構成
- イントラネットのノードを構築するだけ
- 古いバージョンを固定して脆弱性を含めること
- k3sを構築
```bash
SBOM_experiment/
├── README.md                  # 構築手順・構成概要
├── .gitignore                 # kubeconfig や一時ファイルを除外
├── manifests/
│   └── intranet-sbom-lab.yaml # 修正済みの最新マニフェスト
└── inventory/
    ├── k3s-version.txt        # 再現用のK3sバージョン記録
    └── all-images.txt         # 実際の全ユニークイメージ一覧

```

![Diagram](../docs/sbom-k3s-architecture.svg)
