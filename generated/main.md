<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-storage-account?ref=1.13.1"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.7, < 2.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | > 4.0, < 6.0 |
| <a name="requirement_random"></a> [random](#requirement\_random) | ~> 3.5 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | > 4.0, < 6.0 |
| <a name="provider_random"></a> [random](#provider\_random) | ~> 3.5 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_network_vars"></a> [network\_vars](#module\_network\_vars) | git@github.com:miljodir/cp-shared.git//modules/public_nw_ips | public_nw_ips/v1 |

## Resources

| Name | Type |
|------|------|
| [azurerm_advanced_threat_protection.atp](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/advanced_threat_protection) | resource |
| [azurerm_private_endpoint.pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_storage_account.account](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_account) | resource |
| [azurerm_storage_account_static_website.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_account_static_website) | resource |
| [random_string.unique](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource Group Name where resources should be placed. | `string` | n/a | yes |
| <a name="input_access_tier"></a> [access\_tier](#input\_access\_tier) | The access tier for the storage account. Defaults to Hot. | `string` | `"Hot"` | no |
| <a name="input_account_kind"></a> [account\_kind](#input\_account\_kind) | The type of storage account. Defaults to StorageV2. Valid options are BlobStorage, BlockBlobStorage, FileStorage, Storage and StorageV2. | `string` | `"StorageV2"` | no |
| <a name="input_allow_known_public_ips"></a> [allow\_known\_public\_ips](#input\_allow\_known\_public\_ips) | Allow known public IPs and enable public network access. Null retains inference from a d-* resource group name; false disables the override and known IP lookup/rules, but does not override public\_network\_access\_enabled. | `bool` | `null` | no |
| <a name="input_allow_nested_items_to_be_public"></a> [allow\_nested\_items\_to\_be\_public](#input\_allow\_nested\_items\_to\_be\_public) | Allow nested items to be public? Defaults to false. | `bool` | `false` | no |
| <a name="input_allowed_copy_scope"></a> [allowed\_copy\_scope](#input\_allowed\_copy\_scope) | Limit the copy scope of incoming data to the storage account. Defaults to AAD. | `string` | `"AAD"` | no |
| <a name="input_azure_files_authentication"></a> [azure\_files\_authentication](#input\_azure\_files\_authentication) | - `directory_type` - (Required) Specifies the directory service used. Possible values are `AADDS`, `AD` and `AADKERB`.<br/><br/>---<br/>`active_directory` block supports the following:<br/>- `domain_guid` - (Required) Specifies the domain GUID.<br/>- `domain_name` - (Required) Specifies the primary domain that the AD DNS server is authoritative for.<br/>- `domain_sid` - (Required) Specifies the security identifier (SID).<br/>- `forest_name` - (Required) Specifies the Active Directory forest.<br/>- `netbios_domain_name` - (Required) Specifies the NetBIOS domain name.<br/>- `storage_sid` - (Required) Specifies the security identifier (SID) for Azure Storage. | <pre>object({<br/>    directory_type                 = string<br/>    default_share_level_permission = optional(string, "None")<br/>    active_directory = optional(object({<br/>      domain_guid         = optional(string, null)<br/>      domain_name         = optional(string, null)<br/>      domain_sid          = optional(string, " ")<br/>      forest_name         = optional(string, " ")<br/>      netbios_domain_name = optional(string, " ")<br/>      storage_sid         = optional(string, " ")<br/>    }))<br/>  })</pre> | `null` | no |
| <a name="input_blob_properties"></a> [blob\_properties](#input\_blob\_properties) | Specifies blob service properties. | <pre>object({<br/>    versioning_enabled            = optional(bool)<br/>    change_feed_enabled           = optional(bool)<br/>    change_feed_retention_in_days = optional(number)<br/>    last_access_time_enabled      = optional(bool)<br/>  })</pre> | `null` | no |
| <a name="input_blob_soft_delete_retention_days"></a> [blob\_soft\_delete\_retention\_days](#input\_blob\_soft\_delete\_retention\_days) | Specifies the number of days that the blob should be retained, between 1 and 365 days. Defaults to 7 | `number` | `7` | no |
| <a name="input_change_feed_enabled"></a> [change\_feed\_enabled](#input\_change\_feed\_enabled) | Is the blob service properties for change feed events enabled? Defaults to false. | `bool` | `false` | no |
| <a name="input_container_soft_delete_retention_days"></a> [container\_soft\_delete\_retention\_days](#input\_container\_soft\_delete\_retention\_days) | Specifies the number of days that the container should be retained, between 1 and 365 days. Defaults to 7 | `number` | `7` | no |
| <a name="input_cors_rules"></a> [cors\_rules](#input\_cors\_rules) | CORS rules for the Blob service. Each rule specifies the allowed origins, methods, headers, exposed headers, and max age. | <pre>list(object({<br/>    allowed_origins    = list(string)<br/>    allowed_methods    = list(string)<br/>    allowed_headers    = list(string)<br/>    exposed_headers    = list(string)<br/>    max_age_in_seconds = number<br/>  }))</pre> | `[]` | no |
| <a name="input_cross_tenant_replication_enabled"></a> [cross\_tenant\_replication\_enabled](#input\_cross\_tenant\_replication\_enabled) | Is support for cross-tenant replication enabled? Defaults to false. | `bool` | `false` | no |
| <a name="input_dns_resource_group_name"></a> [dns\_resource\_group\_name](#input\_dns\_resource\_group\_name) | DNS Resource Group Name where resources should be placed. | `string` | `"p-dns-pri"` | no |
| <a name="input_enable_advanced_threat_protection"></a> [enable\_advanced\_threat\_protection](#input\_enable\_advanced\_threat\_protection) | Enable or disable advanced threat protection? Defaults to false. | `bool` | `false` | no |
| <a name="input_enable_restore_policy"></a> [enable\_restore\_policy](#input\_enable\_restore\_policy) | Is restore policy enabled? Defaults to false. | `bool` | `false` | no |
| <a name="input_enable_soft_delete"></a> [enable\_soft\_delete](#input\_enable\_soft\_delete) | Enable or disable soft delete for blobs and containers. | `bool` | `true` | no |
| <a name="input_enable_versioning"></a> [enable\_versioning](#input\_enable\_versioning) | Is versioning enabled? Default to false. | `bool` | `false` | no |
| <a name="input_https_only"></a> [https\_only](#input\_https\_only) | Is HTTPS only enabled? Defaults to true. Must be false for using NFS protocol towards Azure Files. | `bool` | `true` | no |
| <a name="input_is_hns_enabled"></a> [is\_hns\_enabled](#input\_is\_hns\_enabled) | Is Hierarchical Namespace enabled? This can be used with Azure Data Lake Storage Gen 2. Defaults to false. | `bool` | `false` | no |
| <a name="input_last_access_time_enabled"></a> [last\_access\_time\_enabled](#input\_last\_access\_time\_enabled) | Is the last access time based tracking enabled? Default to false. | `bool` | `false` | no |
| <a name="input_location"></a> [location](#input\_location) | Location where resources should be placed. | `string` | `"norwayeast"` | no |
| <a name="input_min_tls_version"></a> [min\_tls\_version](#input\_min\_tls\_version) | Minimum TLS version. Defaults to 1.2 as the older ones are considered insecure. | `string` | `"TLS1_2"` | no |
| <a name="input_network_rules"></a> [network\_rules](#input\_network\_rules) | Network rules restricting access to the storage account. Allow is explicitly managed; Allow with only AzureServices bypass and no exceptions is normalized to None to avoid AzureRM refresh drift. | <pre>object({<br/>    default_action      = optional(string, "Deny")<br/>    bypass              = optional(list(string), ["None"]),<br/>    ip_rules            = optional(list(string), []),<br/>    subnet_ids          = optional(list(string)),<br/>    private_link_access = optional(list(object({ endpoint_resource_id = string, endpoint_tenant_id = string })), [])<br/>  })</pre> | <pre>{<br/>  "bypass": [<br/>    "None"<br/>  ],<br/>  "default_action": "Deny",<br/>  "ip_rules": [],<br/>  "private_link_access": [],<br/>  "subnet_ids": []<br/>}</pre> | no |
| <a name="input_nfsv3_enabled"></a> [nfsv3\_enabled](#input\_nfsv3\_enabled) | Is the NFS protocol enabled for the Blob service? Defaults to false. | `bool` | `false` | no |
| <a name="input_private_dns_zone_ids"></a> [private\_dns\_zone\_ids](#input\_private\_dns\_zone\_ids) | Existing private DNS zone resource IDs keyed by private endpoint subresource (for example file). Empty or omitted lists do not create a DNS zone group. | `map(list(string))` | `{}` | no |
| <a name="input_private_endpoints"></a> [private\_endpoints](#input\_private\_endpoints) | List of private endpoints that should be enabled. Supported values: blob, blob\_secondary, table, table\_secondary, queue, queue\_secondary, file, file\_secondary, web, web\_secondary, dfs, dfs\_secondary | `list(any)` | `[]` | no |
| <a name="input_provisioned_billing_model_version"></a> [provisioned\_billing\_model\_version](#input\_provisioned\_billing\_model\_version) | The provisioned billing model version of the storage account. Possible values are null and `V2`. Defaults to null. | `string` | `null` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Is public network access enabled? Defaults to true. | `bool` | `true` | no |
| <a name="input_purpose"></a> [purpose](#input\_purpose) | Purpose of your storage account. | `string` | `"sa"` | no |
| <a name="input_restore_policy_days"></a> [restore\_policy\_days](#input\_restore\_policy\_days) | Specifies the number of days that the restore policy should be retained, between 1 and 365 days. Defaults to 7 | `number` | `30` | no |
| <a name="input_sftp_enabled"></a> [sftp\_enabled](#input\_sftp\_enabled) | Is SFTP enabled? Defaults to false. | `bool` | `false` | no |
| <a name="input_share_properties"></a> [share\_properties](#input\_share\_properties) | Azure Files service properties, including FileStorage accounts. Null leaves share properties unmanaged; omitted nested properties use provider defaults. | <pre>object({<br/>    retention_policy = optional(object({<br/>      days = number<br/>    }))<br/>    smb = optional(object({<br/>      versions                        = optional(set(string))<br/>      authentication_types            = optional(set(string))<br/>      kerberos_ticket_encryption_type = optional(set(string))<br/>      channel_encryption_type         = optional(set(string))<br/>      multichannel_enabled            = optional(bool)<br/>    }))<br/>  })</pre> | `null` | no |
| <a name="input_shared_access_key_enabled"></a> [shared\_access\_key\_enabled](#input\_shared\_access\_key\_enabled) | Enable or disable shared access key. Defaults to false, as this is somewhat of a security risk. | `bool` | `false` | no |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | The SKUs supported by Microsoft Azure Storage. Defaults to Standard\_RAGRS Valid options are Premium\_LRS, Premium\_ZRS, Standard\_GRS, Standard\_GZRS, Standard\_LRS, Standard\_RAGRS, Standard\_RAGZRS, Standard\_ZRS. | `string` | `"Standard_RAGRS"` | no |
| <a name="input_static_website"></a> [static\_website](#input\_static\_website) | Static website configuration. | <pre>object({<br/>    index_document     = optional(string)<br/>    error_404_document = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_storage_account_name"></a> [storage\_account\_name](#input\_storage\_account\_name) | Name of your storage account if you want explicit naming. Defaults to a combination of workloadname, prefix, and a random string. | `string` | `null` | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Subnet resource Id for private endpoints. | `string` | `null` | no |
| <a name="input_unique"></a> [unique](#input\_unique) | Provide a unique string if you want to use an already generated one. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_private_endpoints"></a> [private\_endpoints](#output\_private\_endpoints) | Outputs private endpoints created for the storage account. |
| <a name="output_storage_account"></a> [storage\_account](#output\_storage\_account) | Output from all values for the created storage account. |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.13.1 (2026-11-16)
* PR [#33](https://github.com/miljodir/terraform-azurerm-storage-account/pull/33) - Fix Allow firewall transitions without reintroducing network rule drift

```
Fix existing storage accounts not switching from Deny to Allow. Explicitly manage Allow firewall rules and normalize only AzureRM's Allow/AzureServices/no-exceptions refresh special case to avoid perpetual drift; preserve Deny and other exception configurations.
```

## 1.13.0 (2026-10-29)
* PR [#30](https://github.com/miljodir/terraform-azurerm-storage-account/pull/30) - Add Blob service CORS rules

```
Add optional Blob service CORS configuration.
```

## 1.12.0 (2026-10-27)
* PR [#29](https://github.com/miljodir/terraform-azurerm-storage-account/pull/29) - Support private Azure Files storage configuration

```
Add Azure Files share properties, explicit private endpoint DNS zone IDs, and a known-public-IP opt-out for private accounts. Honor Premium_ZRS instead of forcing Premium_LRS. Require Terraform >= 1.7, < 2.0 for the existing removed block. Existing input defaults and output shapes are retained.
```

## 1.11.1 (2026-07-30)
* PR [#28](https://github.com/miljodir/terraform-azurerm-storage-account/pull/28) - Fix storage account allow network rule drift

```
Fix perpetual network rule drift when storage accounts use Allow with bypass rules.
```

## 1.11.0 (2026-07-29)
* PR [#27](https://github.com/miljodir/terraform-azurerm-storage-account/pull/27) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.10.0 (2026-03-20)
* PR [#26](https://github.com/miljodir/terraform-azurerm-storage-account/pull/26) - adds default_share_level_permission to azure_files_authentication

```
adds default_share_level_permission to azure_files_authentication
```

## 1.9.0 (2025-11-28)
* PR [#25](https://github.com/miljodir/terraform-azurerm-storage-account/pull/25) - add more granular control over versioning and change feed

```
add more granular control over versioning and change feed
```

## 1.8.1 (2025-11-19)
* PR [#24](https://github.com/miljodir/terraform-azurerm-storage-account/pull/24) - fix-private-endpoints-default-value

```
Fix incorrect default value for var.private_endpoints
```

## 1.8.0 (2025-09-25)
* PR [#22](https://github.com/miljodir/terraform-azurerm-storage-account/pull/22) - Support provisioned v2 tier for Azure files

```
Support provisioned v2 tier
```

## 1.7.2 (2025-07-02)
* PR [#21](https://github.com/miljodir/terraform-azurerm-storage-account/pull/21) - Correct default

```
Correct default value for accounts with backup enabled.
```

## 1.7.1 (2025-06-28)
* PR [#20](https://github.com/miljodir/terraform-azurerm-storage-account/pull/20) - Add proerty set by azure backup

```
Ensure TF does not override properties set by azure backup
```

## 1.7.0 (2025-03-27)
* PR [#19](https://github.com/miljodir/terraform-azurerm-storage-account/pull/19) - adds option to disable soft delete

```
adds option to disable soft delete
```

## 1.6.0 (2025-02-04)
* PR [#18](https://github.com/miljodir/terraform-azurerm-storage-account/pull/18) - removes dns record from module

```
removes dns record from module
```

## 1.5.0 (2025-01-28)
* PR [#17](https://github.com/miljodir/terraform-azurerm-storage-account/pull/17) - Ensure resources prefixed "d-" get automatic openings

```
This will require whoever is running terraform init to also have access to the repository containing the IPs which are to be whitelisted.
The idea is that resources prefixed "d-" get some automatic firewall openings from certain public IPs.
```

## 1.4.2 (2025-01-28)
* PR [#16](https://github.com/miljodir/terraform-azurerm-storage-account/pull/16) - ignore changes to tags & ttl on dns records

```
ignore changes to tags & ttl on dns records
```

## 1.4.1 (2025-01-15)
* PR [#15](https://github.com/miljodir/terraform-azurerm-storage-account/pull/15) - ignore changes to private_dns_zone_group

```
ignore changes to private_dns_zone_group in private endpoint resources
```

## 1.4.0 (2024-10-31)
* PR [#14](https://github.com/miljodir/terraform-azurerm-storage-account/pull/14) - adds support for setting static website on storage account

```
adds support for setting static website on storage account
```

## 1.3.4 (2024-09-02)
* PR [#12](https://github.com/miljodir/terraform-azurerm-storage-account/pull/12) - Multi-repo update: Ensure terraform uses azurerm 4.0 provider

```
Preparation for 4.0 upgrade
```

## 1.3.2 (2024-08-05)
* PR [#11](https://github.com/miljodir/terraform-azurerm-storage-account/pull/11) - Fix deprecated params

```
Remove deprecated parameter
```

## 1.3.0 (2024-07-10)
* PR [#9](https://github.com/miljodir/terraform-azurerm-storage-account/pull/9) - Limit copy scopes and cross tenant replication

```
Implements support for more security best practices
```

## 1.2.0 (2024-02-15)
* PR [#7](https://github.com/miljodir/terraform-azurerm-storage-account/pull/7) - Exclude blob_properties for filestorage, support azure_files_authenticatino

```
Resolve issues when creating storage accounts of type "FileStorage"
Add support for setting azure_files_authentication (can be used by hybrid joined VMs to use storage accounts)
```

## 1.1.10 (2024-02-09)
* PR [#8](https://github.com/miljodir/terraform-azurerm-storage-account/pull/8) - Update inputs

```
Overrides new default value from azurerm proivder version 3.91.0
```

## 1.1.5 (2024-02-01)
* PR [#6](https://github.com/miljodir/terraform-azurerm-storage-account/pull/6) - adds private endpoints to output

```
adds private endpoints to output
```

## 1.1.1 (2023-11-30)
* PR [#5](https://github.com/miljodir/terraform-azurerm-storage-account/pull/5) - Fix logic if unique string is missing

```
- Fix logic if random_string is null
- Default to deny None
```

## 1.1.0 (2023-11-29)
* PR [#4](https://github.com/miljodir/terraform-azurerm-storage-account/pull/4) - Add improvements to logic

```
Do not create random_string unless needed
Add support for overriding https_only flag
```

## 1.0.0 (2023-11-29)
* PR [#3](https://github.com/miljodir/terraform-azurerm-storage-account/pull/3) - New attempt at creating tag

```
Trigger initial release of pre-exiting module
```