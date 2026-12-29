# Changing a zone that is in use

As soon as the registrar or the parent zone has a DS record, resolvers check every
answer. If the DS record and the zone's keys don't match, the whole domain stops
working for them, and it stays that way until the caches expire. So take one step per
apply, and wait where it says so.

"The parent" is the registrar, or the parent zone with `modules/delegation`. There,
each change to the DS record is a change to `ds_records`.

## Read the waiting times first

```sh
dig example.com DNSKEY @<one of name_servers>             # TTL of the zone's keys
dig example.com DS @<a name server of the parent>         # TTL of the DS record
```

A delegation's `ds_ttl` is one hour by default. A top-level domain often has a day or
two. Lowering a TTL only helps for answers that are cached after the change, so lower
it in an apply of its own, and wait the old TTL first.

## Rotate the key

Only with a reason: the key may have been misused. There is no schedule. Route 53
rotates the zone-signing key itself. The new key is always of the same kind and in the
same account: the module can't change the algorithm, or use a key from elsewhere.

1. **Add the new KSK.**

   ```hcl
   key_signing_keys = {
     primary   = {}
     secondary = {}
   }
   ```

   Then add its DS record, `ds_records["secondary"]`, at the parent, **next to** the old
   one.
2. **Wait** the TTL of the DNSKEY records or of the DS record, whichever is longer.
3. **Remove the old DS record** at the parent, and wait the DS record's TTL.
4. **Turn the old KSK off,** in an apply of its own:

   ```hcl
   key_signing_keys = {
     primary   = { status = "INACTIVE" }
     secondary = {}
   }
   ```

   Check that the domain still works, with `dig +dnssec example.com` through a resolver
   that checks DNSSEC. Up to here, you can still set it back to `ACTIVE`.
5. **Remove the old entry.** First point everything that still reads
   `ds_records["primary"]`, such as an output for the registrar, to
   `ds_records["secondary"]`. Otherwise the plan fails with "Invalid index". The plan
   must delete that one KSK, its KMS key and the key's alias, and nothing else. The
   remaining entry keeps its name.

The pipeline needs `route53:DeleteKeySigningKey`, `kms:ScheduleKeyDeletion` and
`kms:DeleteAlias` for step 5.

KSK names have 3 to 128 letters, digits or underscores. Two names must also differ
without underscores and in lowercase, because the key's alias leaves those out.

## Turn DNSSEC off

1. Remove the DS record at the parent.
2. Wait its TTL.
3. Apply `signing_status = "NOT_SIGNING"`.

## Move a delegation to another zone

Never change the name servers and the DS record together. An old one in a cache next to
a new one fails.

1. Remove the DS record (`ds_records = {}`), and wait its TTL.
2. Point `name_servers` at the new zone. Also change the NS record in the old zone
   itself, which Route 53 gives a TTL of two days. Wait the longer of the two old TTLs.
3. Add the new zone's DS record.

If somebody made the delegation by hand, import its records first. Route 53 refuses to
create records that already exist. The addresses are `aws_route53_record.ns` and
`aws_route53_record.ds[0]` in the delegation module.

## Get back a key that was deleted by mistake

KMS keeps a deleted key for 30 days. Putting the entry back in `key_signing_keys` is
not enough: that makes a **different** key, which doesn't match the DS record.

1. `aws kms cancel-key-deletion --region us-east-1 --key-id <key ARN>`. The key is then disabled.
2. `aws kms enable-key --region us-east-1 --key-id <key ARN>`.
3. Put the entry back, and import the key in the same apply:

   ```hcl
   import {
     to = module.example_com.module.signing_key["primary"].aws_kms_key.this
     id = "<key ID>"
   }
   ```

The KSK that Terraform then creates on that key matches the old DS record again.
