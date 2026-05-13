# FortiManager Password Rotation Deployment Guide

**Connection type:** SSH
**PrivX path:** `Administration → Deployment → Deploy Password Rotation`

## Account Types

FortiManager uses a single administrator account model accessed via SSH.

| Account type | Template folder |
|---|---|
| Administrator | `global/` |

## Template Selection

| Scenario | Template |
|---|---|
| Administrator rotation | `global/admin.md` |

## Deployment Steps

1. Log in to PrivX and navigate to **Administration → Deployment → Deploy Password Rotation**.
2. Click **Add** to create a new rotation configuration.
3. Set **Connection type** to **SSH**.
4. Select or create a **Host** entry pointing to the FortiManager device.
5. Paste the appropriate template from this repository into the **Script template** field.
6. Assign the target **account** and verify that PrivX holds the SSH credentials needed to connect.
7. Use **Test** to confirm the rotation executes before enabling scheduled rotation.

## Notes

- PrivX Password Rotation does not allocate a TTY. FortiManager account
  types that require a current-password prompt or any other interactive
  confirmation cannot be rotated through this workflow.
- FortiManager does not use VDOM scoping for its own administrator
  accounts. VDOM-scoped templates are only applicable to FortiGate devices.
  See [`../../fortinet/fortigate/`](../../fortinet/fortigate/) for
  FortiGate templates.
