# Enterprise Identity & Access Management | Microsoft Entra ID

**Author:** Jerome Crawford Jr.  
**Project type:** Simulated IAM training lab  
**Technologies:** Microsoft Entra ID P2 trial | IAM | PIM | IGA | Conditional Access

## Project overview

Simulated enterprise cloud identity administration: onboarding, group-based applications, transfers, MFA recovery, emergency access, PIM, access certification and offboarding.

[Open the annotated evidence portfolio (PDF)](Evidence-Portfolio.pdf)

## Selected implementation evidence

### 01. 01 | Tenant setup: administrative role

**What I did:** I assigned a scoped administrative role to the IAM Lab Administrator.

**Verification / result:** The Assigned roles view lists License Administrator as a direct assignment.

![01 | Tenant setup: administrative role](screenshots/01-admin-role.png)

*Source: submitted Lab 07 PDF, page 3.*

### 02. 02 | Department security groups

**What I did:** I created security groups for Finance, HR, IT and Sales.

**Verification / result:** Four assigned Security groups are listed; object IDs are masked.

![02 | Department security groups](screenshots/02-department-groups.png)

*Source: submitted Lab 07 PDF, page 7.*

### 03. 02 | Employee identity attributes

**What I did:** I populated departmental and job-related attributes for simulated employees.

**Verification / result:** The user list shows departments, job titles, employee IDs and account-enabled status.

![02 | Employee identity attributes](screenshots/03-employee-attributes.png)

*Source: submitted Lab 07 PDF, page 8.*

### 04. 03 | Group-based application assignment

**What I did:** I assigned SG-App-Finance to the CT-Finance-Portal enterprise application.

**Verification / result:** The Users and groups view lists the security group with the User role.

![03 | Group-based application assignment](screenshots/04-finance-app-assignment.png)

*Source: submitted Lab 07 PDF, page 11.*

### 05. 03 | Verify inherited application assignment

**What I did:** I checked Marcus Johnson's application list after the group assignment.

**Verification / result:** CT-Finance-Portal is assigned through SG-App-Finance. This is assignment evidence, not proof of live SSO.

![03 | Verify inherited application assignment](screenshots/05-user-app-assignment.png)

*Source: submitted Lab 07 PDF, page 12.*

### 06. 04 | Department transfer: before

**What I did:** I reviewed Marcus Johnson's existing Finance access before the move.

**Verification / result:** The Groups view lists SG-App-Finance and SG-Finance.

![04 | Department transfer: before](screenshots/06-finance-groups-before.png)

*Source: submitted Lab 07 PDF, page 15.*

### 07. 04 | Department transfer: after

**What I did:** I removed the old Finance groups and assigned HR groups for the simulated mover request.

**Verification / result:** The Groups view lists SG-App-HR and SG-HR instead of the Finance groups.

![04 | Department transfer: after](screenshots/07-hr-groups-after.png)

*Source: submitted Lab 07 PDF, page 16.*

### 08. 04 | Verify updated application assignment

**What I did:** I checked the employee application list after the transfer.

**Verification / result:** CT-HR-Portal is assigned through SG-App-HR; no live application sign-in is demonstrated.

![04 | Verify updated application assignment](screenshots/08-hr-app-assignment.png)

*Source: submitted Lab 07 PDF, page 17.*

### 09. 05 | Time-limited MFA recovery

**What I did:** I created a one-time Temporary Access Pass for the recovery scenario.

**Verification / result:** The details show a one-hour validity period and one-time use. The pass value is not shown.

![05 | Time-limited MFA recovery](screenshots/09-temporary-access-pass.png)

*Source: submitted Lab 07 PDF, page 20.*

### 10. 05 | Review authentication outcome

**What I did:** I reviewed the sign-in activity following the recovery exercise.

**Verification / result:** The event shows Success and MFA requirement satisfied by claim in the token; it does not show a fresh MFA challenge.

![05 | Review authentication outcome](screenshots/10-signin-review.png)

*Source: submitted Lab 07 PDF, page 22.*

### 11. 06 | Verify passkey authentication

**What I did:** I reviewed authentication details for a test sign-in.

**Verification / result:** Device-bound passkey authentication succeeded and the result says User approved.

![06 | Verify passkey authentication](screenshots/11-passkey-verification.png)

*Source: submitted Lab 07 PDF, page 25.*

### 12. 06 | Conditional Access emergency exclusions

**What I did:** I configured an MFA pilot policy and excluded two emergency access accounts.

**Verification / result:** The configuration shows two excluded users, one grant control and Report-only mode.

![06 | Conditional Access emergency exclusions](screenshots/12-emergency-exclusions.png)

*Source: submitted Lab 07 PDF, page 26.*

### 13. 06 | Validate Conditional Access evaluation

**What I did:** I reviewed the sign-in Report-only tab for the MFA pilot policy.

**Verification / result:** CA-001-Require-MFA-Pilot shows Report-only: Success. This is not enforced policy.

![06 | Validate Conditional Access evaluation](screenshots/13-report-only-result.png)

*Source: submitted Lab 07 PDF, page 27.*

### 14. 06 | Check non-applicable policy

**What I did:** I reviewed the policy evaluation for the exclusion scenario.

**Verification / result:** The policy is listed under Policies that will not apply, with reason Users and groups.

![06 | Check non-applicable policy](screenshots/14-policy-exclusion-evaluation.png)

*Source: submitted Lab 07 PDF, page 29.*

### 15. 07 | Configure PIM activation controls

**What I did:** I configured Authentication Administrator activation with one-hour duration, MFA, justification, ticket information and approval.

**Verification / result:** Role settings display these controls and non-permanent assignment settings.

![07 | Configure PIM activation controls](screenshots/15-pim-role-settings.png)

*Source: submitted Lab 07 PDF, page 31.*

### 16. 07 | Verify eligible role assignment

**What I did:** I configured the IAM Lab Administrator as eligible for Authentication Administrator.

**Verification / result:** The Eligible assignments view lists the lab administrator and assignment dates.

![07 | Verify eligible role assignment](screenshots/16-pim-eligible-assignment.png)

*Source: submitted Lab 07 PDF, page 32.*

### 17. 07 | Request time-bound privileged access

**What I did:** I requested one hour of Authentication Administrator access under simulated ticket IAM-007.

**Verification / result:** The activation form includes duration, ticket system, number and justification.

![07 | Request time-bound privileged access](screenshots/17-pim-ticket-request.png)

*Source: submitted Lab 07 PDF, page 33.*

### 18. 07 | Review privileged access approval

**What I did:** I reviewed and prepared approval of the request using the simulated service ticket.

**Verification / result:** The approval form identifies the requester, role and one-hour window; the next evidence shows the active assignment.

![07 | Review privileged access approval](screenshots/18-pim-approval.png)

*Source: submitted Lab 07 PDF, page 34.*

### 19. 07 | Verify activated privileged role

**What I did:** I checked My roles after approval.

**Verification / result:** Authentication Administrator is listed as Activated with an end time.

![07 | Verify activated privileged role](screenshots/19-pim-active-role.png)

*Source: submitted Lab 07 PDF, page 35.*

### 20. 07 | Verify role no longer active

**What I did:** I checked the active role list after the temporary role was removed.

**Verification / result:** Authentication Administrator is no longer in the active list; two other assigned roles remain.

![07 | Verify role no longer active](screenshots/20-pim-role-ended.png)

*Source: submitted Lab 07 PDF, page 36.*

### 21. 07 | Review privileged role audit

**What I did:** I reviewed the PIM resource audit for role assignment, activation and removal activity.

**Verification / result:** The log includes successful and failed events. Successful role operations are visible; a failed request remains part of the audit trail.

![07 | Review privileged role audit](screenshots/21-pim-audit.png)

*Source: submitted Lab 07 PDF, page 37.*

### 22. 08 | Establish access review baseline

**What I did:** I checked SG-App-Finance before certifying access.

**Verification / result:** Two direct members are listed: Marcus Johnson and Michael Wilson.

![08 | Establish access review baseline](screenshots/22-review-before.png)

*Source: submitted Lab 07 PDF, page 39.*

### 23. 08 | Record access certification decisions

**What I did:** I denied Marcus Johnson and approved Michael Wilson during the simulated Finance access review.

**Verification / result:** The reviewer decisions are shown independently of the system recommendations.

![08 | Record access certification decisions](screenshots/23-review-decisions.png)

*Source: submitted Lab 07 PDF, page 41.*

### 24. 08 | Verify applied review results

**What I did:** I checked the completed access review overview.

**Verification / result:** Result applied; two users reviewed, one approved and one denied.

![08 | Verify applied review results](screenshots/24-review-results.png)

*Source: submitted Lab 07 PDF, page 42.*

### 25. 08 | Verify entitlement remediation

**What I did:** I checked SG-App-Finance after applying the review results.

**Verification / result:** Only Michael Wilson remains in the direct members list.

![08 | Verify entitlement remediation](screenshots/25-review-remediation.png)

*Source: submitted Lab 07 PDF, page 43.*

### 26. 08 | Inspect access review audit trail

**What I did:** I reviewed audit events for access review decisions and application.

**Verification / result:** Approve, deny, apply decision and related review activities show Success.

![08 | Inspect access review audit trail](screenshots/26-review-audit.png)

*Source: submitted Lab 07 PDF, page 44.*

### 27. 09 | Disable account and revoke sign-in sessions

**What I did:** I disabled Marcus Johnson and invoked Revoke sessions during offboarding.

**Verification / result:** The account status shows Disabled and the portal reports successful sign-in session revocation.

![09 | Disable account and revoke sign-in sessions](screenshots/27-session-revocation.png)

*Source: submitted Lab 07 PDF, page 47.*

### 28. 09 | Remove license assignment

**What I did:** I removed the Entra ID P2 license from the departing user.

**Verification / result:** The portal shows Sign-in blocked, Licenses (0), Apps (0) and saved changes.

![09 | Remove license assignment](screenshots/28-license-removal.png)

*Source: submitted Lab 07 PDF, page 48.*

### 29. 09 | Inspect post-offboarding sign-in logs

**What I did:** I reviewed the departing employee's sign-in activity.

**Verification / result:** The most recent My Apps entry is a Failure with error 50057; prior successes remain in the log.

![09 | Inspect post-offboarding sign-in logs](screenshots/29-blocked-signin.png)

*Source: submitted Lab 07 PDF, page 49.*

### 30. 09 | Verify final offboarding state

**What I did:** I checked the final identity overview after cleanup.

**Verification / result:** Account status Disabled; group memberships, applications, assigned roles and assigned licenses all show zero.

![09 | Verify final offboarding state](screenshots/30-final-offboarding.png)

*Source: submitted Lab 07 PDF, page 50.*

## Scope and validation boundaries

All work was performed in a training tenant. Conditional Access was report-only; no live SSO integration or external application session revocation was demonstrated. Screenshots show individual observed actions and results, not production experience.

## Evidence handling

Images are extracted from the submitted lab reports. Some screenshots are cropped or masked for privacy and clarity; no command output or application result was generated or altered. Review all files before making the repository public.
