# Lab 3: SoD and Policy Violations

No one creates and approves the same payment.

## Goal
Create a Segregation of Duties policy, create a violation on purpose, investigate it, and remediate it.

## Policy
- SoD-Finance: Create Payment plus Approve Payment is a conflict.
- A user must never hold both entitlements at the same time.

## Steps
1. Create SoD policy with conflicting entitlements.
2. Assign both entitlements to a test user.
3. Run policy violation scan, violation detected.
4. Investigate who granted access, when, and why.
5. Remove one entitlement, rescan, violation cleared.

## Evidence
- Policy definition
- Violation report before remediation
- Clean scan after remediation

## Lessons
SoD is not only a technical control. It needs business owners who understand the risk and approve exceptions with compensating controls.
