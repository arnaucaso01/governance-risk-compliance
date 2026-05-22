# Password Policy

## Objective
Establish minimum password strength and management requirements for all users and service accounts.

## Policy
- Minimum password length: **12 characters**
- Password complexity: enabled (uppercase, lowercase, numbers, special characters)
- Password history: remember last 5 passwords
- Maximum password age: **90 days**
- Account lockout: after 5 failed attempts (lockout duration: 30 minutes)
- Service accounts must use randomized passwords of at least 25 characters, stored in a secure vault.

## Enforcement
- Domain Controller enforces via Group Policy (gpedit.msc)
- Service account passwords reviewed quarterly
