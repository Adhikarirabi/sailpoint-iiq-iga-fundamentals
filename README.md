# SailPoint IdentityIQ IGA Fundamentals Project

![SailPoint](https://img.shields.io/badge/SailPoint-IdentityIQ-blue)
![IGA](https://img.shields.io/badge/IGA-Governance-navy)
![JML](https://img.shields.io/badge/JML-Lifecycle-green)
![RBAC](https://img.shields.io/badge/RBAC-Entitlements-lightblue)
![Certification](https://img.shields.io/badge/Access-Certification-purple)

**Author:** Rabi Adhikari | Fort Worth, TX
**Target Roles:** IAM Engineer | SailPoint Engineer | Identity Governance Engineer
**Certifications:** SailPoint Certified IdentityIQ Engineer, SailPoint Certified Identity Security Engineer, CISSP
**Environment:** SailPoint IdentityIQ, GitHub, CSV delimited files
*Original project. Fictional data. No affiliation with any employer or client.*

**Inspiration credit:** This project format was inspired by Sanjeev Shrestha (Shrestha Technologies, https://www.linkedin.com/in/sanjeev-shrestha-iam) and his SailPoint-IIQ IGA Fundamentals Project. Full credit to the creator for the idea and structure. All content, labs, and data here are my own original work.

## Overall Architecture Overview

```
HR Source -> Identity Cubes -> Roles and Entitlements -> SoD Policies
          -> Access Certification -> Access Requests

Lab 1 Identity Foundation | Lab 2 RBAC and Entitlements
Lab 3 SoD and Policy Violations | Lab 4 Access Certification
```

HR Source -> Identity Cubes -> Roles and Entitlements -> SoD Policies -> Access Certification -> Access Requests

## Quick Navigation and Status

| Lab | Focus Area | Status |
|---|---|---|
| Lab 1 | Identity Foundation | Complete |
| Lab 2 | RBAC and Entitlements | Complete |
| Lab 3 | SoD and Policy Violations | Complete |
| Lab 4 | Access Certification and Requests | Complete |

## Why I Built This

I wanted a simple hands-on project that shows the full identity lifecycle in one place, from HR feed to access review. This is how I think about IGA in real work: clean identity data first, then roles, then policy, then proof.

## What This Project Shows

- Joiner, Mover, Leaver lifecycle from an HR feed
- Role based access control with birthright roles by department
- Segregation of Duties policy design, violation detection, and remediation
- Quarterly access certification with reviewer decisions and audit history
- Access requests with approval workflow

## Repository Structure

```
sailpoint-iiq-iga-fundamentals/
  lab1-identity-foundation/
  lab2-rbac-entitlements/
  lab3-sod-policy-violations/
  lab4-access-certification/
  data/
  images/
```

## License

For learning and portfolio use. All identities and data are fictional.
