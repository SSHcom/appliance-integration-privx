# FortiGate System Admin (Global Context)

Rotates a FortiGate system administrator account password using `config system admin`.

**Use when:** Rotating credentials for FortiGate system admin accounts. No interactive stdin prompts are expected; the config commands are passed directly via stdin.

## Template

```
@pipe_over_ssh=true
@use_sudo_pass=false
@list_format=edit $username\nset password $password\nnext
@list_item_prefix=""
@list_separator="\n"
@stdin=$user_password_list

config system admin
$user_password_list
end
exit
```

## Variables

| Variable | Description |
|---|---|
| `$username` | System admin account name |
| `$password` | New password to set |

## Notes

> **Note:** `@list_format` defines only the per-account expansion (one `edit / set password / next` block). The FortiGate CLI command wrapper (`config system admin ... end / exit`) belongs in the script body. FortiGate does not interpret semicolons as command separators, so `@list_separator` must be `"\n"` so each command is sent as a separate line via the `@pipe_over_ssh` stdin channel.

- No interactive stdin prompts are expected from FortiOS; the config commands are passed directly via `@stdin=$user_password_list`.
- PrivX Password Rotation does not allocate a TTY. If a FortiOS feature requires an interactive prompt (such as a password confirmation) during rotation, it cannot be rotated through this workflow.
