# AWXローカル検証環境構築手順書（WSL2 + VirtualBox + Minikube + AWX）

## 累積構成情報

- **ホストOS**: Windows 11
- **WSL2ディストリ**: Ubuntu 22.04
- **ローカルVM**: VirtualBox + Vagrant + Terraform
- **Ansible/AWX実行環境**: Minikube + AWX Operator

---

## 【第1章】VirtualBox / Vagrant / Terraform のインストール（Windows側・コマンドベース or 手動）

### ■ Chocolatey（必要なら）
- **使用シェル**: PowerShell（管理者として実行）
- **用途**: Windowsパッケージ管理（Linuxのaptのようなもの）

#### コマンド（インストール）
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.SecurityProtocolType]::Tls12; `
iwr https://chocolatey.org/install.ps1 -UseBasicParsing | iex
```

#### 表示例
```text
# 成功時
Chocolatey vX.X.X
... Installed the following:
...

# 失敗時
iwr : The term 'iwr' is not recognized...
→ PowerShell を管理者権限で開いていない可能性
```

---

### ■ VirtualBox のインストール
- **使用シェル**: PowerShell（管理者）
- **作業ディレクトリ**: 任意（例：`C:\Users\ユーザー名`）
- **公式サイト**: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

#### ⛏ 手動インストールの場合の選択ガイド
- 通常は Windows hosts 用の `.exe` を選択
- Intel/AMD どちらのCPUでも共通
- リンク例：
  - https://download.virtualbox.org/virtualbox/7.0.14/VirtualBox-7.0.14-161095-Win.exe

#### コマンド（Chocolatey経由）
```powershell
choco install virtualbox -y
```

#### 表示例
```text
# 成功時
The install of virtualbox was successful.

# 失敗時
Error - Installation of 'virtualbox' failed...
→ 他の仮想化ソフトが競合している可能性
```

#### コマンド（バージョン確認）
```powershell
VBoxManage --version
```

#### 表示例
```text
# 成功時
7.0.14r161095

# 失敗時
'VBoxManage' is not recognized
→ パスが通っていない、またはインストール失敗
```

---

### ■ VirtualBox Extension Pack
- **公式URL**: https://download.virtualbox.org/virtualbox/
- **選択方法**:
  - VirtualBox 本体と同じバージョンの `.vbox-extpack` をダウンロード
  - 例：https://download.virtualbox.org/virtualbox/7.0.14/Oracle_VM_VirtualBox_Extension_Pack-7.0.14.vbox-extpack

#### コマンド（インストール）
```powershell
VBoxManage extpack install --replace .\Oracle_VM_VirtualBox_Extension_Pack-7.0.14.vbox-extpack
```

#### 表示例
```text
# 成功時
Successfully installed "Oracle VM VirtualBox Extension Pack".

# 失敗時
The installer failed with exit code 1
→ バージョン不一致や既にインストール済みの可能性
```

---

### ■ Vagrant のインストール
- **公式URL**: https://developer.hashicorp.com/vagrant/downloads

#### ⛏ 手動インストールの場合の選択ガイド
- Windows用の `.msi` インストーラー（64-bit）を選択
- 例：https://releases.hashicorp.com/vagrant/2.4.3/vagrant_2.4.3_x86_64.msi

#### コマンド（Chocolatey経由）
```powershell
choco install vagrant -y
```

#### 表示例
```text
# 成功時
vagrant has been installed.

# 失敗時
The term 'choco' is not recognized
→ Chocolatey未インストール
```

#### コマンド（バージョン確認）
```powershell
vagrant --version
```

#### 表示例
```text
# 成功時
Vagrant 2.4.3

# 失敗時
'vagrant' is not recognized
→ パスが通っていない、またはインストール失敗
```

---

### ■ Terraform のインストール
- **公式URL**: https://developer.hashicorp.com/terraform/downloads

#### ⛏ 手動インストールの場合の選択ガイド
- Windows (64-bit) の zip ファイルを選択し展開
- terraform.exe を `C:\tools\bin` などに配置
  - 例：https://releases.hashicorp.com/terraform/1.5.7/terraform_1.5.7_windows_amd64.zip

#### コマンド（Chocolatey経由）
```powershell
choco install terraform -y
```

#### 表示例
```text
# 成功時
terraform has been installed.

# 失敗時
Error - unable to download terraform
→ ネット接続、プロキシなどを確認
```

#### コマンド（バージョン確認）
```powershell
terraform --version
```

#### 表示例
```text
# 成功時
Terraform v1.11.4

# 失敗時
'terraform' is not recognized
→ パスが通っていない、またはインストール失敗
```

---

### ■ Git Bash や WSL2 から使えるように PATH を通す
- **使用シェル**: Git Bash / WSL2 Bash
- **設定ファイル**: `~/.bashrc`（`.bash_profile` から読み込まれる）
- **作業ディレクトリ**: `/home/ユーザー名` または `/c/tools/bin` など

#### コマンド（PATH追加とバージョン確認）
```bash
# ~/.bashrc に追記
export PATH="/c/tools/bin/terraform:$PATH"

# 設定を反映し、バージョン確認
source ~/.bashrc
terraform --version
```

#### 表示例
```text
# 成功時
Terraform v1.11.4

# 失敗時
terraform: command not found
→ パスが通っていない、または配置ミス
```

---

## 【第2章】WSL2 + Docker Desktop + Minikube の構築

### ■ 1. WSL2 の有効化（Windows 側）
- **使用シェル**: PowerShell（管理者）
- **目的**: Linux サブシステム機能の有効化と WSL2 バージョンの設定

#### コマンド
```powershell
wsl --install
```

#### コマンドの意味
- `wsl --install`: WSL2 を有効にし、デフォルトの Ubuntu をインストール

#### 表示例
```text
# 成功時
インストールが完了しました。再起動しています...

# 失敗時
WSL は既にインストールされています
```

#### バージョン確認
```powershell
wsl --version
```

#### 表示例
```text
# 成功時
WSL バージョン: 1.2.5.0

# 失敗時
'wsl' は内部コマンドまたは外部コマンドとして認識されていません
→ Windows のバージョンが古い、または PATH が通っていない
```

---

### ■ 2. Ubuntu ディストリビューションの導入
- **方法**: Microsoft Store またはコマンドで導入
- **おすすめバージョン**: Ubuntu 22.04 LTS

#### コマンド（CLIで直接指定する場合）
```powershell
wsl --install -d Ubuntu-22.04
```

#### 表示例
```text
# 成功時
Ubuntu 22.04 をインストールしています...

# 失敗時
指定されたディストリビューションが見つかりません
→ スペルやバージョン名が正しいか確認
```

---

### ■ 3. Docker Desktop のインストールとWSL連携
- **公式URL**: https://www.docker.com/products/docker-desktop/
- **対象OS**: Windows 10/11 64bit

#### 手動インストール手順
1. 上記URLからインストーラーをダウンロード（例：`Docker Desktop Installer.exe`）
2. インストール時に「WSL2 バックエンドを有効にする」にチェック
3. 再起動後、WSL2 統合対象のディストリに Ubuntu を指定

#### 確認方法
- GUI：「Settings > Resources > WSL Integration」で Ubuntu が有効化されているか確認

---

## 【第3章】Minikube + AWX(Ansible) の構築


### ■ 1. Minikube のインストール（WSL2内 Ubuntu）
- **使用シェル**: Ubuntu (bash)
- **作業ディレクトリ**: `/home/<user>/dev/awx_on_minikube`

#### コマンド（インストール）
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

#### コマンドの意味
- `curl -LO`: ファイルをダウンロード（`-L` リダイレクト追従、`-O` ファイル名保持）
- `install`: 実行ファイルを適切なパスに配置し実行権限を付与

#### 表示例
```text
# 成功時
minikube version: v1.xx.x

# 失敗時
Permission denied → sudo 付け忘れ
```

#### 起動コマンド（Docker driver使用）
```bash
minikube start --driver=docker
```

#### コマンドの意味
- `--driver=docker`: Docker を仮想化ドライバとして使用（WSL2と親和性が高い）

#### 表示例
```text
# 成功時
Done! kubectl is now configured to use "minikube"

# 失敗時
Docker デーモンが起動していない
```

---

### ■ 2. Minikube 動作確認

#### ノード確認
```bash
kubectl get nodes
```

#### 表示例
```text
# 成功時
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.32.0

# 失敗時
The connection to the server localhost:8080 was refused
→ minikube start が完了していない
```


### ■ 3. Minikube 動作確認

#### ノード確認
```bash
kubectl get nodes
```

#### 表示例
```text
# 成功時
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.32.0

# 失敗時
The connection to the server localhost:8080 was refused
→ minikube start が完了していない
```

---

### ■ 4. AWX Operator のクローンとデプロイ（WSL2内 Ubuntu）
- **使用シェル**: Ubuntu (bash)
- **作業ディレクトリ**: `/home/work/dev/awx_on_minikube`

#### コマンド（Git クローン）
```bash
git clone https://github.com/ansible/awx-operator.git
cd awx-operator
```

#### 表示例
```text
# 成功時
Cloning into 'awx-operator'...
Receiving objects: 100% (...)
Resolving deltas: 100% (...)
```

#### コマンド（AWX Operator デプロイ）
```bash
make deploy NAMESPACE=awx
```

#### 表示例
```text
# 成功時
customresourcedefinition.apiextensions.k8s.io/awxs.awx.ansible.com configured
...
deployment.apps/awx-operator-controller-manager created
```

#### コマンド（Pod 状況確認）
```bash
kubectl get pods -n awx
```

#### 表示例
```text
# 成功時
awx-web-xxxxx  3/3 Running
awx-task-xxxxx 4/4 Running
...

# 失敗時
ImagePullBackOff
→ ネットワーク不調またはイメージ名ミス
```

#### サービス確認とURL取得
```bash
kubectl get svc -n awx
minikube service awx-service -n awx --url
```

#### 表示例
```text
# 成功時
http://127.0.0.1:36723

# 注意点
❗ Because you are using a Docker driver on linux, the terminal needs to be open to run it.
```

#### 管理者パスワード確認
```bash
kubectl get secret awx-admin-password -n awx -o jsonpath="{.data.password}" | base64 --decode && echo
```

#### 表示例
```text
hogehogefugafuga
```

---
