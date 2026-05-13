## PrivX Password Rotation Templates

SSH-based password rotation script templates for use with **SSH PrivX** via:
`Administration → Deployment → Deploy Password Rotation`

Tested with **SSH PrivX v43**.

## Prerequisites

Set up the target host the same way you would for a standard Linux password
rotation in PrivX. See the PrivX documentation for the host registration and
SSH key configuration steps.

## Limitations

- **No interactive TTY support.** PrivX Password Rotation does not allocate
  a TTY for the rotation session. Vendors or account types that require
  interactive prompts (for example, a CLI that prompts for the current
  password before accepting a new one) cannot be rotated through this
  workflow.
- **FortiGate VDOM selection.** Dynamic VDOM selection via a template
  variable is not yet supported in PrivX. The VDOM name must be hardcoded
  as `<VDOM_NAME>` in VDOM-scoped templates.

## Supported Products

| Vendor | Product | Versions | Folder |
|---|---|---|---|
| Fortinet | FortiGate | 7.4, 7.6 | [`fortinet/fortigate/`](./fortinet/fortigate/) |
| Fortinet | FortiManager | 7.4, 7.6 | [`fortinet/fortimanager/`](./fortinet/fortimanager/) |

Additional vendors will be added as sibling folders under their own vendor
group (for example, `cisco/`, `juniper/`).

## Repository Structure

```
appliance-integration-privx-dev/
├── README.md                         # This file
├── docs/
│   ├── template-variables.md         # Reference for all template variables
│   └── fortinet/
│       ├── fortigate.md              # FortiGate deployment guide
│       └── fortimanager.md           # FortiManager deployment guide
└── fortinet/
    ├── fortigate/
    │   ├── global/                   # System admin and local user, global scope
    │   └── vdom-scoped/              # Local user accounts within a specific VDOM
    └── fortimanager/
        └── global/                   # Admin accounts, global scope
```

Each vendor folder contains one subfolder per product. Each product folder
contains one subfolder per scope or account type, and each scope folder
holds the template files for the rotation operations supported in that
scope.

## Use Case Guide

| Use case | Template |
|---|---|
| FortiGate system admin | `fortinet/fortigate/global/system-admin.md` |
| FortiGate local user, current VDOM context | `fortinet/fortigate/global/local-user.md` |
| FortiGate local user, explicit VDOM | `fortinet/fortigate/vdom-scoped/local-user.md` |
| FortiManager admin | `fortinet/fortimanager/global/admin.md` |

## Template Structure

Each template is a single code block with two parts:

1. **Directives** (`@` prefix): PrivX control variables that define how the
   script is executed over SSH.
2. **Script body**: the actual CLI commands sent to the device via stdin.

The `@list_format` directive defines only the per-account expansion (one
credential change operation per account). The device CLI wrapper (for
example `config system admin ... end` on FortiGate) belongs in the script
body, where `$user_password_list` expands to all per-account blocks joined
by `@list_separator` (`"\n"`).

```
@pipe_over_ssh=true
@use_sudo_pass=false
@list_format=<per-account commands only>
@list_item_prefix=""
@list_separator="\n"
@stdin=$user_password_list
<enter config mode>
$user_password_list
<exit config mode>
exit
```

> **Important:** `@list_separator` must be `"\n"`. FortiOS does not
> interpret semicolons as command separators, so each command must be sent
> as a separate line via the `@pipe_over_ssh` stdin channel.

See [`docs/template-variables.md`](./docs/template-variables.md) for the
full variable reference.

## Documentation

See the [`docs/`](./docs/) folder for per-product deployment guides and the
template variable reference.
