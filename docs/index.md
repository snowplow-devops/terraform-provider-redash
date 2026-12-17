# Redash Provider

!> **This provider is no longer maintained.** We haven't used Redash at Snowplow for some time, and we can't properly maintain a provider that we don't use ourselves. Version 0.9.3 is the final release. There will be no further bug fixes or security updates. You're welcome to [fork the repository](https://github.com/snowplow-devops/terraform-provider-redash) under the Apache 2.0 license.

Terraform provider for managing Redash configurations.

## Example Usage

```hcl
provider "redash" {
  redash_uri = "https://com.acme.redash"
}

resource "redash_data_source" "acme_corp" {
  name = "ACME Corporation Product Database"
  type = "redshift"

  options {
    host     = "newproducts.acme.com"
    port     = 5439
    dbname   = "products"
    user     = "wcoyote"
    password = "eth3LbeRt"
  }
}

resource "redash_group" "geniuses" {
  name = "ACME Users"
}

resource "redash_user" "wcoyote" {
  name   = "Wile E. Coyote"
  email  = "wcoyote@acme.com"
  groups = [redash_group.geniuses.id]

  depends_on = [
    redash_group.geniuses,
  ]
}

resource "redash_group_data_source_attachment" "wcoyote_acme" {
  group_id       = redash_group.geniuses.id
  data_source_id = redash_data_source.acme_corp.id

    depends_on = [
    redash_group.geniuses,
    redash_data_source.acme_corp,
  ]
}
```

## Argument Reference

* `redash_uri` (Required) The complete url to the instance you will be managing including protocol (e.g. https://acme.com/) 