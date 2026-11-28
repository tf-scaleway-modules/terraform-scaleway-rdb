# Security

## Reporting a vulnerability

Do not open a public issue. Report it privately through
[GitHub private vulnerability reporting](https://github.com/tf-scaleway-modules/terraform-scaleway-rdb/security/advisories/new).
See the [organization security policy](https://github.com/tf-scaleway-modules/.github/blob/main/SECURITY.md)
for scope and response times.

## What lands in state

| Item | In state | In plan file | Mitigation |
|------|----------|--------------|------------|
| `admin_user_password` | No (write-only) | No (ephemeral input) | Bump `admin_user.password_version` to rotate |
| `user_passwords` | No (write-only) | No (ephemeral input) | Bump `users[*].password_version` to rotate |
| `clone_from`, `manual_backups[*].expires_at` | Yes (instance ID, timestamp; not secret) | Yes | None needed; a clone takes no password (`admin_user` and `admin_user_password` must be null) |
| `instance_certificate` output | Yes (sensitive, public certificate of the instance) | Yes | None needed beyond sensitive handling |

State must be stored encrypted with restricted access. `*.tfstate*`, `*.tfvars` and plan files must never be committed.

## Network exposure

An ACL rule `0.0.0.0/0` is rejected unless `allow_public_access = true`. Other very wide
IPv4 ranges (prefix shorter than /8, such as `0.0.0.0/1`) only raise the
`acl_wide_ranges` plan-time warning: review it in the plan output. Prefer a private network.
