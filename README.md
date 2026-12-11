# Home Infrastructure as Code

> [!IMPORTANT]
> **このリポジトリの Terraform と Ansible は、もう使っていません（2026-12）。**
> k3s クラスタ（Proxmox の VM 4 台と k3s 本体）と nginx の LXC は [home-infra-mamela](https://github.com/ieyoukan/home-infra-mamela) に移行し、[Mamela](https://github.com/ieyoukan/mamela) で管理しています（宣言を main に push すると mamelacd が plan・承認・apply する）。ほかのゲストも順に home-infra-mamela に移します。
> クラスタの中のアプリは、これまでどおり [home-manifests](https://github.com/ieyoukan/home-manifests)（Argo CD）で管理しています。
>
> - `terraform apply` / `destroy` や Ansible のプレイブック（`playbook-k3s-setup.yml` など）を、今のノードに対して実行しないでください。k3s の版（今は Mamela が上げている）や、kubectl などのリンクを古い状態に戻してしまいます。
> - 下の内容は、移行前の構成の記録として残しています。

Terraform + Ansible + ArgoCD + GitHub Actions で自宅 K3s クラスタを完全自動化するリポジトリです。

## 🎯 アーキテクチャ

```
【GitHub Actions】(CI/CD)
     ↓
【Terraform】→【Proxmox】→【VMs】
     ↓
【Ansible】→【K3s HA Cluster】(kube-vip)
     ↓          ├─ 3x Control Plane (etcd)
【ArgoCD】 　    ├─ 2x Worker Nodes
     ↓          └─ AdGuard Home (LXC)
【Kubernetes Apps】
     ↓
【Cloudflare Tunnel】→【インターネット】
```

**特徴**
- 🏗️ **Infrastructure as Code**: Terraform + Ansible
- 🔄 **GitOps**: ArgoCD による宣言的デプロイ
- 🔒 **HA構成**: kube-vip による仮想 IP フェイルオーバー
- ⚙️ **完全自動化**: GitHub Actions で CI/CD

## 🚀 構成

- **Proxmox VE**: 3x Control Plane + 2x Worker VMs
- **K3s**: HA embedded etcd + kube-vip
- **ArgoCD**: GitOps デプロイメント
- **AdGuard Home**: DNS フィルタリング (LXC)

## ⚡ クイックスタート

### GitHub Actions でデプロイ

Actions → `deploy_to_runner` → `Run workflow`

**パラメータ**:
- `terraform_action`: `plan` / `apply` / `destroy`
- `ansible_target`: `k3s_setup` / `argocd_install`


## 🔑 GitHub Secrets

| Secret | 説明 |
|--------|------|
| `PROXMOX_API_URL` | Proxmox API URL |
| `PROXMOX_TOKEN_ID` | API Token ID |
| `PROXMOX_TOKEN_SECRET` | API Token Secret |
| `PROXMOX_VE_SSH_PRIVATE_KEY` | SSH private key |
| `SSH_PUBLIC_KEY` | SSH public key |
| `UBUNTU_PASSWORD` | VM password |
| `TERRAFORM_CLOUD_TOKEN` | Terraform Cloud token |

## 📦 デプロイフロー

1. **インフラ構築**: GitHub Actions → Terraform → Proxmox VMs 作成
2. **K3s セットアップ**: Ansible → K3s HA クラスタ + kube-vip
3. **ArgoCD 導入**: Ansible → ArgoCD インストール
4. **アプリデプロイ**: `home-manifests` リポジトリに push → ArgoCD 自動同期

## 🔗 関連リポジトリ

- **Application Manifests**: https://github.com/p-nasimonan/home-manifests
