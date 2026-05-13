# FortiGate Password Rotation Deployment Guide

**Connection type:** SSH
**PrivX path:** `Administration → Deployment → Deploy Password Rotation`

## Account Types

FortiGate has two account types, each with its own template:

| Account type | FortiOS config path | Template folder |
|---|---|---|
| System administrator | `config system admin` | `global/` |
| Local user | `config user local` | `global/` or `vdom-scoped/` |

## VDOM Limitation

Dynamic VDOM selection via a PrivX template variable is not yet supported.
The VDOM name must be hardcoded in the template by replacing `<VDOM_NAME>`
with the actual VDOM name as configured on the device.

## Template Selection

| Scenario | Template |
|---|---|
| System administrator rotation | `global/system-admin.md` |
| Local user, SSH session already in correct VDOM context | `global/local-user.md` |
| Local user, explicit VDOM switch required | `vdom-scoped/local-user.md` |

## Deployment Steps

1. Log in to PrivX and navigate to **Administration → Deployment → Deploy Password Rotation**.
2. Click **Add** to create a new rotation configuration.
3. Set **Connection type** to **SSH**.
4. Select or create a **Host** entry pointing to the FortiGate device.
5. Paste the appropriate template from this repository into the **Script template** field.
6. If using a VDOM-scoped template, replace `<VDOM_NAME>` with the correct VDOM name.
7. Assign the target **account** and verify that PrivX holds the SSH credentials needed to connect.
8. Use **Test** to confirm the rotation executes before enabling scheduled rotation.

## Notes

- PrivX Password Rotation does not allocate a TTY. FortiOS account types
  that require a current-password prompt or any other interactive
  confirmation cannot be rotated through this workflow.
- FortiManager-managed FortiGate devices may require adjustments depending
  on the management model. See [`../../fortinet/fortimanager/`](../../fortinet/fortimanager/)
  for FortiManager templates.
