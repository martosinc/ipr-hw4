# Запуск Terraform

```bash
yc config set cloud-id <CLOUD_ID>
yc config set folder-id <FOLDER_ID>
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
```

```bash
ssh-keygen -t ed25519 -f ~/.ssh/hw4 -N ""
```

```hcl
provider_installation {
  network_mirror {
    url     = "https://terraform-mirror.yandexcloud.net/"
    include = ["registry.terraform.io/*/*"]
  }
  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}
```


```bash
terraform init
terraform plan
terraform apply
```

Проверка:

```bash
ssh -i ~/.ssh/hw4 ubuntu@$(terraform output -raw external_ip)
hostname
ip -brief address
exit
```

Удаление созданных ресурсов

```bash
terraform destroy
```
