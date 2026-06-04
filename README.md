# Storage Account Module

Creates an Azure Storage Account with configurable tier, replication, and blob versioning.

## Usage

```hcl
module "storage" {
  source = "./modules/storage_account"

  name                = "mystorageacct123"
  resource_group_name = "se-rg"
  location            = "eastus"
  account_tier        = "Standard"
  replication_type    = "LRS"

  tags = {
    environment = "workshop"
  }
}
```

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| name | Storage account name (globally unique) | string | — | yes |
| resource_group_name | Resource group name | string | — | yes |
| location | Azure region | string | — | yes |
| account_tier | Standard or Premium | string | `Standard` | no |
| replication_type | LRS, GRS, RAGRS, ZRS | string | `LRS` | no |
| account_kind | StorageV2, BlobStorage, etc. | string | `StorageV2` | no |
| enable_versioning | Enable blob versioning | bool | `false` | no |
| tags | Resource tags | map(string) | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| storage_account_id | Resource ID |
| storage_account_name | Account name |
| primary_connection_string | Connection string (sensitive) |
| primary_access_key | Access key (sensitive) |
| primary_blob_endpoint | Blob endpoint URL |
