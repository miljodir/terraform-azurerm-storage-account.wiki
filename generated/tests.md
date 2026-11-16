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
  source = "git@github.com:miljodir/terraform-azurerm-storage-account?ref=0.0.1"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 0.0.1 (2026-11-16)
* PR [#33](https://github.com/miljodir/terraform-azurerm-storage-account/pull/33) - Fix Allow firewall transitions without reintroducing network rule drift

```
Fix existing storage accounts not switching from Deny to Allow. Explicitly manage Allow firewall rules and normalize only AzureRM's Allow/AzureServices/no-exceptions refresh special case to avoid perpetual drift; preserve Deny and other exception configurations.
```

