---
name: omron-route53-dnssec-zone
description: Creates a public Route 53 hosted zone that is signed with DNSSEC, with its own KMS signing key, and can delegate a subdomain to a zone in another AWS account. Use it when a Terraform configuration needs DNS for a public domain or subdomain, when setting up name servers or DS records at a registrar, when changing, moving or removing such a zone or rotating its signing key, or when reviewing any of these. A wrong order of steps takes the whole domain offline. Not for private zones, and it doesn't create the records inside the zone.
license: MIT
---

# Using the DNSSEC zone module

The module creates a public hosted zone, a key-signing key (KSK) with a KMS key of
its own, and turns signing on. A second module inside it, `modules/delegation`,
points a parent zone at the zone of a subdomain.

**Before you change a zone that is already in use, read
[references/live-zone.md](references/live-zone.md).** Rotating the key, turning DNSSEC
off and moving a delegation each have a fixed order, with waiting times.

## Minimal example

```hcl
# Route 53 only accepts DNSSEC keys from us-east-1, whatever region you use for the rest.
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}

module "label" {
  source  = "registry.connectstudios.com/omron/label/null"
  version = "~> 1.1"

  namespace   = "vlt"
  region      = "us"
  stage       = "prd"
  application = "platform"
}

module "example_com" {
  source    = "registry.connectstudios.com/omron/route53-dnssec-zone/aws"
  version   = "~> 1.1"
  providers = { aws = aws.us_east_1 }

  name        = "example" # for the tags and the key's alias
  domain_name = "example.com"
  context     = module.label.context
}

# Records are yours to add, with the zone's id.
resource "aws_route53_record" "www" {
  provider = aws.us_east_1 # the zone's account

  zone_id = module.example_com.zone_id
  name    = "www.example.com"
  type    = "CNAME"
  ttl     = 300
  records = ["target.example.net"]
}

output "for_the_registrar" {
  value = {
    name_servers = module.example_com.name_servers
    ds_record    = module.example_com.ds_records["primary"]
  }
}
```

It needs Terraform 1.9 and version 6 of the AWS provider, or later.

## Inputs

| Input | What it does |
|---|---|
| `name` (required) | Last part of the label's id. Letters, digits, `-` and `_`, so no dots. |
| `domain_name` (required) | The domain, in lowercase and without a dot at the end. A change replaces the zone, which the module refuses. |
| `context` (required) | From the OMRON label module: `module.label.context`. |
| `key_signing_keys` | One KSK, called `primary`, by default. A second one only during a rotation. |
| `signing_status` | `SIGNING` by default. See the reference before you use `NOT_SIGNING`. |
| `comment` | The zone's comment. |
| `extra_tags` | More tags. The label's own tags win. |

## Outputs

| Output | For |
|---|---|
| `zone_id`, `zone_name` | Records in the zone. |
| `zone` | An object with `arn`, `name` and `zone_id`, for modules that take a whole zone. |
| `name_servers` | The NS records at the registrar or in the parent zone. |
| `ds_records` | The DS record per KSK: `record` as one string, and `key_tag`, `algorithm`, `digest_type` and `digest` separately, since most registrar forms ask for those. Also the KSK's `status`. |
| `kms_key_arns`, `kms_key_aliases` | The signing key per KSK, for alarms and audits. |
| `signing_status`, `id`, `tags`, `label_context` | What the module made, for further use. `label_context` has no name, so give a child label its own. |

## A new domain: the order

Is the domain already in use, with its zone somewhere else? Then do two things before
step 2, or it goes offline:

- Create **all** its records in the new zone, and compare the answers of both zones.
- If the old zone is signed, remove its DS record at the registrar, and wait that
  record's TTL.

1. Apply. The zone exists and signs, but nobody asks it anything yet.
2. Set the domain's name servers at the registrar to `name_servers`. Wait until the
   old NS records have expired, often 48 hours.
3. Add the DS record at the registrar, from `ds_records["primary"]`. From then on,
   resolvers check every answer.
4. Set alarms on the zone's CloudWatch metrics `DNSSECInternalFailure` and
   `DNSSECKeySigningKeysNeedingAction`. Either one means that the domain may soon
   stop working, or already has.

Never do step 3 before step 2: a DS record that doesn't match the zone the name
servers point to makes the whole domain fail.

## A subdomain in another account

The subdomain gets a zone of its own, in its own account. The delegation creates the
NS and DS records in the **parent** zone, so it gets the parent's provider:

```hcl
module "test_example_com" {
  source    = "registry.connectstudios.com/omron/route53-dnssec-zone/aws"
  version   = "~> 1.1"
  providers = { aws = aws.test_us_east_1 } # the subdomain's account

  name        = "example-test"
  domain_name = "test.example.com"
  context     = module.label.context
}

module "test_example_com_delegation" {
  source    = "registry.connectstudios.com/omron/route53-dnssec-zone/aws//modules/delegation"
  version   = "~> 1.1"
  providers = { aws = aws.parent } # the parent zone's account

  parent_zone  = module.example_com.zone
  domain_name  = module.test_example_com.zone_name
  name_servers = module.test_example_com.name_servers
  ds_records = {
    primary = module.test_example_com.ds_records["primary"].record
  }
}
```

For a new subdomain, the NS and DS records can go in one apply, as long as the
subdomain's zone already signs. If the two zones are in different configurations,
apply the subdomain's first, and pass on its name servers and DS record.

`ns_ttl` is two days and `ds_ttl` one hour by default. Without `ds_records`, the
subdomain works, but nobody can check its answers.

## Mistakes to look for

1. **The provider isn't us-east-1.** The plan fails with "Route 53 accepts DNSSEC
   signing keys from us-east-1 only".
2. **The module block is removed or renamed.** `prevent_destroy` doesn't help then,
   because Terraform reads it from the block that is gone. The plan deletes the zone,
   and a new one has other name servers. For a new name, add a `moved` block. Also
   deny the pipeline `route53:DeleteHostedZone`.
3. **An entry in `key_signing_keys` is renamed or removed** outside the last step of a
   rotation. That deletes the KSK and its KMS key. Route 53 refuses it as long as the
   DS record is still there, so the apply fails.
4. **`signing_status = "NOT_SIGNING"` while the DS record still exists.** Every
   resolver that checks DNSSEC then rejects the domain.
5. **The delegation's `ds_records` follows all KSKs,** as in
   `{ for name, ds in module.sub.ds_records : name => ds.record }`. During a rotation,
   that changes the DS record and the KSK in one apply, without the wait in between.
   Name each record.
6. **The delegation gets the subdomain's provider.** Its records belong in the parent
   zone.
7. **The pipeline may disable the key or change its policy.** Deny `kms:DisableKey` and
   `kms:PutKeyPolicy` on keys that sign. A signing key that stops working takes the
   domain offline.
8. **The context comes from CloudPosse's label.** The module accepts it, but silently
   drops what it doesn't know, such as `environment`. Use the OMRON label module.
9. **A second KSK "to be safe".** It adds a key to guard and no protection. Two is for
   a rotation.
