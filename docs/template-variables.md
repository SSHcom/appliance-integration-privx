# Template Variable Reference

All templates in this repository use the following variable conventions.

## Control Variables (`@` prefix)

These are PrivX-specific directives that control how the script is executed
over SSH.

| Variable | Type | Description |
|---|---|---|
| `@pipe_over_ssh` | bool | When `true`, the command body is piped to the SSH session via stdin rather than executed as a direct SSH command |
| `@use_sudo_pass` | bool | When `true`, PrivX injects the sudo password for privilege escalation. Set to `false` for network OS targets such as FortiOS that do not use sudo |
| `@list_format` | string | Template for each item in the credential list. Substitution variables (`$username`, `$password`) are expanded per account. Use `\n` for newlines within the value |
| `@list_item_prefix` | string | String prepended to each rendered `@list_format` item. Set to `""` in all current templates |
| `@list_separator` | string | String inserted between rendered items when multiple accounts are rotated in one pass. Set to `"\n"` in all current templates |
| `@stdin` | string | Data fed to the SSH session via stdin. All current templates use `$user_password_list`, which is the rendered output of `@list_format` |

## Substitution Variables (`$` prefix)

These are replaced by PrivX at runtime with the actual credential values.

| Variable | Description |
|---|---|
| `$username` | The account username being rotated |
| `$password` | The new password to set |

## Hardcoded Placeholders

| Placeholder | Description |
|---|---|
| `<VDOM_NAME>` | Must be replaced manually with the target VDOM name before saving the template in PrivX. Dynamic VDOM support via template variable is not yet available. |

## TTY Limitation

PrivX Password Rotation does not allocate a TTY for the rotation session.
Templates therefore send only configuration commands over the
`@pipe_over_ssh` stdin channel and do not handle interactive prompts.
Vendors or account types that require a current-password prompt or any
other interactive confirmation cannot be rotated through this workflow.
