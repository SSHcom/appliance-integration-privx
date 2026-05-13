# FortiManager Administrator (Global Context)

Rotates a FortiManager administrator account password via SSH.

**Use when:** Rotating credentials for FortiManager admin accounts. The password is set directly via the CLI config. No interactive stdin prompt is expected from FortiManager for the `set passwd` command.

## Template

```
@pipe_over_ssh=true
@use_sudo_pass=false
@list_format=edit $username\nset passwd $password\nnext
@list_item_prefix=""
@list_separator="\n"
@stdin=$user_password_list

config system admin user
$user_password_list
end
exit
```

## Variables

| Variable | Description |
|---|---|
| `$username` | Administrator account name |
| `$password` | New password to set |

## Notes

> **Note:** `@list_format` defines only the per-account expansion (one `edit / set passwd / next` block). The FortiManager CLI command wrapper (`config system admin user ... end / exit`) belongs in the script body. FortiManager does not interpret semicolons as command separators, so `@list_separator` must be `"\n"` so each command is sent as a separate line via the `@pipe_over_ssh` stdin channel.

- FortiManager uses `config system admin user` (not `config system admin` as on FortiGate). This is a confirmed difference between the two products.
- The password field is `set passwd` (not `set password`). FortiManager stores it encrypted with the `ENC` prefix internally after the first write.
- FortiManager does not interactively prompt for a confirmation when using the `set passwd` command in config mode via SSH pipe; config commands are passed directly via `@stdin=$user_password_list`.
- PrivX Password Rotation does not allocate a TTY. If a FortiManager feature requires an interactive prompt during rotation, it cannot be rotated through this workflow.
