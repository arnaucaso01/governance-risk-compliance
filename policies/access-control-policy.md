# Access Control Policy

## Objective
Ensure that users only have the minimum necessary access to perform their job functions (Least Privilege).

## Policy
- Administrative accounts must be separate from standard user accounts.
- Remote access requires multi‑factor authentication (MFA) or strong VPN authentication.
- Unused user accounts must be disabled after 30 days of inactivity.
- Access rights must be reviewed every 6 months.
- Privileged accounts must be monitored.

## Enforcement
- AD groups define access roles.
- Regular audits using PowerShell scripts or native AD tools.
