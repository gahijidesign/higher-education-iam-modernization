Phase 2 — Identity Lifecycle Management

1. Objective

Implement identity lifecycle management processes for a simulated higher education institution using Microsoft Entra ID.

This phase builds upon the identity foundation established in Phase 1 by introducing practical identity administration scenarios involving onboarding, role changes, access reassignment, and offboarding.

The objective is to demonstrate how identities and access permissions are managed throughout an organization's workforce lifecycle.

2. Environment

Component                                         Configuration

Identity Platform                              Microsoft Entra ID

Tenant                                         Personal Azure tenant

Directory Edition                             Microsoft Entra ID Free

Identity Type                                  Cloud-only Member

Group Type                                        Security

Membership Type                                   Assigned

Automation                            PowerShell / Microsoft Graph (planned)


3. Implementation Scenarios

Scenario 01 — Employee Onboarding
* Create a synthetic employee identity.
* Configure basic identity attributes.
* Assign the appropriate security group.
* Validate account creation and group membership.

Scenario 02 — Employee Role Changes
* Simulate an employee changing departments.
* Update relevant identity attributes.
* Identify existing access that is no longer required.

Scenario 03 — Access Reassignment
* Remove outdated security group membership.
* Assign the employee to the appropriate new security group.
* Validate updated access assignments.

Scenario 04 — Contractor Offboarding
* Simulate the end of a contractor engagement.
* Remove contractor group membership.
* Disable the contractor identity.
* Validate the resulting account state.

Scenario 05 — Account Deactivation
* Disable a synthetic identity.
* Verify account status.
* Document the access removal and deactivation process.

4. Automation

PowerShell and Microsoft Graph will be explored to automate selected identity lifecycle operations.

Planned automation activities:

User provisioning.
Security group membership management.
Identity attribute updates.
Account disablement.
Lifecycle validation.

5. Security Considerations

Synthetic identities only.
No production credentials or sensitive information.
Least-privilege access principles.
Validate access changes before and after implementation.
Avoid unnecessary directory role assignments.
Preserve separation between standard and privileged identities.

6. Validation

Each implementation scenario will include:

Defined expected outcomes.
Configuration verification.
Identity and group membership checks.
Evidence screenshots.
Technical documentation.

7. Evidence

Implementation screenshots, validation records, and automation artifacts will be stored in the evidence/, validation/, and automation/ directories as applicable.

8. Status

Phase 2: In Progress

Implementation and validation have not yet been completed.
