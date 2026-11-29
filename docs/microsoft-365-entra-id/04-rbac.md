# Role-Based Access Control (RBAC)

## 1. Overview

This document records a practical exercise for assigning and removing a built-in administrative role in Microsoft Entra ID.

The objective was to assign the **Helpdesk Administrator** role to a test user, verify the assignment, and then remove the role assignment.

Only actions performed during this lab are recorded as completed. The lab verified the role assignment and removal in the Entra admin center; it did not test the role's effective permissions by performing a password reset while signed in as the test user.

## 2. Lab Environment

| Component | Details |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant license | Microsoft Entra ID Free |
| Administrative account role | Global Administrator (as displayed in the portal) |
| Test user | James Smith |
| Administrative role used | Helpdesk Administrator |
| Role type | Built-in |
| Lab purpose | Help Desk / IT Support practice |

> Security note: Helpdesk Administrator is marked as a **privileged role** in the Entra admin center. Assign privileged roles only when required, use the principle of least privilege, and remove temporary lab assignments after verification. User-specific identifiers and tenant details are intentionally omitted.

## 3. Understand RBAC

Role-based access control (RBAC) grants permissions through roles rather than assigning every permission individually.

In Microsoft Entra ID:

- A **role definition** describes the permissions included in a role.
- A **role assignment** grants that role to a user, group, or other supported principal.
- Removing a role assignment removes that principal's direct assignment of the role.

The Helpdesk Administrator role is a Microsoft Entra built-in role. Its documented capabilities include resetting passwords for non-administrator users and Helpdesk Administrators. It does not provide unrestricted password-reset authority over every administrator account.

## 4. Assign the Helpdesk Administrator Role

### Step 1. Open the test user's role assignments

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Navigate to **Identity → Users → All users**.
3. Open the test user, **James Smith**.
4. Select **Assigned roles** from the user's management menu.
5. Select **Add assignments**.

**Purpose:**  
To manage directory-role assignments for the selected user.

**Screenshot:**  
<!-- Add screenshot: James Smith > Assigned roles, before assignment / Add assignments action. -->

### Step 2. Select and assign the built-in role

1. In the role selection experience, find **Helpdesk Administrator**.
2. Select the role.
3. Complete the assignment using the portal's **Assign** action.

**Purpose:**  
To grant the selected test user the permissions associated with the Helpdesk Administrator built-in role.

**Result:**

- The Helpdesk Administrator role was assigned to James Smith.
- The assignment was subsequently visible in the user's **Assigned roles** area.

**Screenshot:**  
<!-- Add screenshot: Helpdesk Administrator displayed in James Smith's Assigned roles list. -->

## 5. Remove the Role Assignment

### Step 3. Remove Helpdesk Administrator

1. Return to James Smith's **Assigned roles** page.
2. Locate **Helpdesk Administrator**.
3. Open the role's **More options (...)** menu.
4. Select **Remove** / **Remove assignment** (the label shown by the portal).
5. Confirm the removal if prompted.

**Purpose:**  
To revoke the temporary administrative role assignment after the lab exercise.

**Result:**

- The Helpdesk Administrator assignment was removed.
- The role was no longer assigned to James Smith through this assignment.

**Screenshot:**  
<!-- Add screenshot: James Smith's Assigned roles list after Helpdesk Administrator was removed. -->

## 6. Verification Summary

| Verification item | Result |
|---|---|
| Opened the test user's Assigned roles page | Successful |
| Added the Helpdesk Administrator built-in role | Successful |
| Role appeared in the user's role assignments | Confirmed during the exercise |
| Removed the Helpdesk Administrator assignment | Successful |
| Completed the assignment and removal exercise | Successful |
| Tested the role's password-reset permissions while signed in as James Smith | Not performed |

## 7. Licensing and Built-in Roles

The Entra admin center displayed a notice that **Microsoft Entra ID Premium P1 or P2 is required to create custom roles**.

This exercise used the existing **built-in Helpdesk Administrator** role. It did not involve creating a custom role or configuring Privileged Identity Management (PIM).

Licensing requirements differ by feature. Do not interpret the custom-role licensing notice as proof that every built-in role assignment requires Premium licensing. In this lab tenant, the built-in role assignment and removal workflow was completed.

## 8. Security Considerations

### Principle of least privilege

Users should receive only the permissions necessary for their responsibilities. A Helpdesk Administrator role is more powerful than a standard user role and should not be assigned casually.

### Privileged role handling

Because the portal identifies Helpdesk Administrator as a privileged role:

- Assign it only to an appropriate support administrator.
- Review role assignments regularly.
- Remove temporary or unnecessary assignments.
- Use a separate test account for permission testing where possible.
- Do not publish credentials, tenant-specific identifiers, or authentication secrets in screenshots.

### Assignment verification is not permission testing

Seeing a role in **Assigned roles** confirms that the assignment was created. It does not, by itself, prove that every permission behaves as expected in a real support scenario. A separate controlled test would be required to validate a specific operation, such as resetting an eligible non-administrator user's password.

## 9. Conclusion

In this lab, I opened the **Assigned roles** page for the test user, James Smith, and assigned the built-in **Helpdesk Administrator** role. I then used the role's **More options (...) → Remove** action to remove the assignment.

This exercise demonstrated the basic RBAC workflow in Microsoft Entra ID: assigning a built-in administrative role and removing that assignment when it is no longer needed. The assignment lifecycle was verified in the admin center. The effective password-reset permissions of the test user were not separately tested.
