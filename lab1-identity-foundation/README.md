# Lab 1: Identity Foundation

One truth, from HR.

## Goal
Build identity cubes in SailPoint IdentityIQ from a delimited HR feed and prove Joiner, Mover, and Leaver events.

## Steps
1. Create HR delimited file application, HR_Feed.csv is the source.
2. Use EmployeeID as the correlation key.
3. Map Department, Title, Manager, Status, and Email.
4. Run aggregation and account correlation.
5. Verify identity cubes are created.

## Scenarios
- Joiner: new employee record appears, identity cube created, birthright access assigned.
- Mover: employee moves Finance to IT, old department access removed, new access added.
- Leaver: employee status terminated, access deprovisioned, accounts disabled.
- Contractor: end date reached, contractor access removed.

## Evidence
- Aggregation task result with no errors
- Identity cube screenshots before and after each event
- Lifecycle event log

## Lessons
Clean HR data is the foundation. Bad manager, department, or status data breaks every downstream control.
