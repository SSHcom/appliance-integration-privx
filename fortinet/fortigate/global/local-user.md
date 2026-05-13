# FortiGate Local User (Current VDOM Context)

Rotates a local user account password within the current VDOM context of the SSH session. No explicit VDOM switching is performed.

**Use when:** Single-VDOM environments, or when the SSH session already lands in the correct VDOM context.

## Template

```
@pipe_over_ssh=true
@use_sudo_pass=false
@list_format=edit $username\nset passwd $password\nnext
@list_item_prefix=""
@list_separator="\n"
@stdin=$user_password_list

config user local
$user_password_list
end
exit
```

## Variables

| Variable | Description |
|---|---|
| `$username` | Local user account name |
| `$password` | New password to set |

## Notes

> **Note:** `@list_format` defines only the per-account expansion (one `edit / set passwd / next` block). The FortiGate CLI command wrapper (`config user local ... end / exit`) belongs in the script body. FortiGate does not interpret semicolons as command separators, so `@list_separator` must be `"\n"` so each command is sent as a separate line via the `@pipe_over_ssh` stdin channel.

- No interactive stdin prompts are expected from FortiOS; the config commands are passed directly via `@stdin=$user_password_list`.
- PrivX Password Rotation does not allocate a TTY. If a FortiOS feature requires an interactive prompt during rotation, it cannot be rotated through this workflow.
