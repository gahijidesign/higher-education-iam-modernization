# Scenario 01 — Employee Onboarding

## 1. Objective

Simulate onboarding a newly hired faculty employee in a higher education environment using Microsoft Entra ID.

The goal is to establish a repeatable identity provisioning process that creates a cloud-only user account, configures identity attributes, and assigns the appropriate security group.

## 2. Test Identity

| Attribute | Configuration |
|---|---|
| Display Name | Lifecycle Test Employee 01 |
| Username | newhire01 |
| User Type | Member |
| Account Type | Cloud-only |
| Department | Faculty |
| Job Title | Faculty Member |
| Security Group | SG-Faculty |
| Account Status | Enabled |

*Note: The final User Principal Name (UPN) will use the verified domain associated with the Entra tenant.*

## 3. Implementation Requirements

The onboarding process must:

1. Create a synthetic employee identity in Microsoft Entra ID.
2. Configure the required identity attributes.
3. Set the account as enabled.
4. Assign the employee to the appropriate security group (`SG-Faculty`).
5. Confirm the account does not receive unnecessary administrative privileges.

## 4. Expected Results

- New employee identity is successfully created.
- Required user attributes are correctly configured.
- Account is enabled.
- Employee is assigned to `SG-Faculty`.
- No unnecessary Entra directory roles are assigned.
- Existing Phase 01 identities and group memberships remain unchanged.

## 5. Validation

Validation will include:

- Verify the new identity appears in the Entra user directory.
- Inspect the user profile and configured attributes.
- Confirm account status is enabled.
- Verify membership in `SG-Faculty`.
- Review assigned directory roles.
- Capture screenshots documenting the completed configuration.

## 6. Evidence

Store screenshots and validation records in the Phase 02 evidence directory.

Evidence should demonstrate:
- User account creation.
- User profile and attributes.
- Security group membership.
- Account status and role validation.

## 7. Security Considerations

- Use synthetic test identities only.
- Do not use real employee information.
- Apply least-privilege principles.
- Do not assign administrative roles unless explicitly required.
- Keep credentials and secrets out of source control.

## 8. Status

**Not Started**

Implementation and validation will be completed before this scenario is marked as complete.
