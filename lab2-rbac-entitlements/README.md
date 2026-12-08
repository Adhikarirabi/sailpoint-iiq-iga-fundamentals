# Lab 2: RBAC and Entitlements

Access by role, not by person.

## Goal
Design birthright roles by department so access is consistent, reviewable, and easy to remove.

## Role Model
- Finance department -> Finance-Base role: finance application, shared drive, reporting read only.
- IT department -> IT-Base role: IT application, admin tools read only, ticketing.
- HR department -> HR-Base role: HR application, payroll view only where approved.

## Steps
1. Create entitlement catalog from application accounts.
2. Build IT roles and business roles.
3. Assign birthright roles by department attribute.
4. Run role refresh and provisioning.
5. Verify mover keeps only new department access.

## Evidence
- Role hierarchy diagram
- Entitlement list per role
- Provisioning transaction history

## Lessons
Roles must stay small and clear. One role with everything is just direct access with a new name.
