# FortiGate Local User (VDOM-Scoped)

Rotates a local user account password within an explicitly named VDOM.

**Use when:** Multi-VDOM environments where the target local user account lives in a specific VDOM that differs from the default session context.

> **Action required:** Replace `<VDOM_NAME>` with the actual VDOM name before saving this template in PrivX. Dynamic VDOM support via template variable is not yet available.

## Template

```
@pipe_over_ssh=true
@use_sudo_pass=false
@list_format=edit $username\nset passwd $password\nnext
@list_item_prefix=""
@list_separator="\n"
@stdin=$user_password_list

config vdom
edit <VDOM_NAME>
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
| `<VDOM_NAME>` | Hardcoded. Replace with the target VDOM name (e.g. `edit CustomerA`) |

## Notes

> **Note:** `@list_format` defines only the per-account expansion (one `edit / set passwd / next` block). The FortiGate CLI command wrapper (`config vdom ... config user local ... end / exit`) belongs in the script body. FortiGate does not interpret semicolons as command separators, so `@list_separator` must be `"\n"` so each command is sent as a separate line via the `@pipe_over_ssh` stdin channel.

- No interactive stdin prompts are expected; config commands are passed directly via `@stdin=$user_password_list`.
- PrivX Password Rotation does not allocate a TTY. If a FortiOS feature requires an interactive prompt during rotation, it cannot be rotated through this workflow.
