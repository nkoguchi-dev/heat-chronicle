# SOPS + age入力とTerraform

AWS prodの本番入力は`infrastructure/aws/environments/prod/terraform.tfvars.enc`を正本としてSOPS暗号化し、Git管理します。GitHub rootの入力は`infrastructure/github/terraform.tfvars.enc`で別に管理します。
age秘密鍵、復号値、平文tfvars、plan/state、Webhookの平文はGitへ保存しません。実環境の未加工証跡も公開Issueやartifactへ載せません。廃止したprivateリポジトリや未追跡の端末コピーを本番入力の取得元にしません。

## 入力の取得と変更

- 最新の対象commitをcheckoutし、同じcheckoutのTerraform定義・provider lockfile・暗号化入力を組み合わせます。古い履歴の暗号文を現在の入力として使いません。
- `.sops.yaml`のage recipientに対応する秘密鍵を所有者の保護された場所へ配置します。秘密鍵はリポジトリに置きません。
- 暗号化入力の変更はリポジトリルートから`sops infrastructure/aws/environments/prod/terraform.tfvars.enc`で行い、再暗号化された同ファイルだけをcommitします。復号値をターミナルやログへ出しません。
- Webhook URL変更時は`discord_webhook_version`も増やします。URLはsensitive/ephemeral入力からSSMのwrite-only引数へ渡します。通常のsensitive指定だけではstate保存を防げません。
- commit前にSOPSのMAC検証付き復号と入力項目を確認し、staged検査で平文・秘密鍵・plan/stateの混入がないことを確認します。

## planとapply

bash/zshで、リポジトリルートから実行します。`HEAT_PROD_TFVARS`はcheckoutした暗号化入力の絶対パスです。`HEAT_PLAN`はGit外の所有者専用ディレクトリにある保存planのパスを指定します。

```sh
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
export HEAT_PROD_TFVARS="$(git rev-parse --show-toplevel)/infrastructure/aws/environments/prod/terraform.tfvars.enc"
# HEAT_PLANにはGit外の所有者専用ディレクトリの保存planパスを指定する。
python3 infrastructure/aws/modules/backend_api/discord/package.py
terraform -chdir=infrastructure/aws/environments/prod plan -var-file=<(sops -d "${HEAT_PROD_TFVARS:?}") -out="${HEAT_PLAN:?Set a protected plan path}"
# planの全差分をレビューし、本番操作の承認を得てから実行する。
terraform -chdir=infrastructure/aws/environments/prod apply -var-file=<(sops -d "${HEAT_PROD_TFVARS:?}") "${HEAT_PLAN:?}"
```

保存planにephemeral入力は保存されないのでapplyにも同じ入力を渡します。復号失敗時はplan/applyを続行しません。暗号化入力の取得・commitやmainへのmergeは本番applyではありません。
変更前にAWS identity、既存backend bucket/key、provider lockと入力の所有元を照合し、別stateを作りません。同じAWS資源を旧private cloneなどの別rootから重複管理しません。

age鍵の交換だけでは既に共有した過去の暗号文を守れないため、露出時は中のcredentialも評価します。
