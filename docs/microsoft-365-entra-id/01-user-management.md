# User Management

## 1. Overview

This document records practical user account management tasks performed in Microsoft Entra ID.

The objective was to practise common Help Desk and IT Support operations, including creating a user, reviewing and updating user properties, disabling and re-enabling an account, and deleting and restoring a user.

All procedures and results below are based on actions performed in the lab.

## 2. Lab Environment

| Component | Details |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant | Default Directory |
| License | Microsoft Entra ID Free |
| Administrative account role | Global Administrator |
| Test user | James Smith |
| User type | Member |
| Usage location | Australia |

> Note: Tenant and Azure account setup are outside the scope of this exercise. The environment had already been created before this lab.

## 3. Create a New User

### Step 1. Open the user management page

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Navigate to **Identity → Users → All users**.
3. Select **New user → Create new user**.

**Purpose:**  
To create a standard internal user account for a new employee.


<img width="1010" height="554" alt="image" src="https://github.com/user-attachments/assets/93b262e6-fed4-4981-8b33-d5ab75879e8d" />


<img width="668" height="232" alt="image" src="https://github.com/user-attachments/assets/a54cd3f1-263e-4577-b392-98b7b64ae2a4" />


### Step 2. Configure the user's identity

The following values were entered:

| Field | Value / Configuration |
|---|---|
| User principal name (UPN) | `j.smith@[REDACTED]` |
| Mail nickname | Automatically derived from the UPN |
| Display name | `James Smith` |
| Password | Auto-generate password |
| Account enabled | Enabled |

**Technical explanation:**

- **User principal name (UPN):** The sign-in name used to identify the user. It consists of a user name and a verified domain in the tenant.
- **Mail nickname:** An alias attribute associated with the user's mail-related identity. In this exercise, it was automatically derived from the UPN.
- **Display name:** The name displayed in the Microsoft Entra admin center and other Microsoft services.
- **Auto-generate password:** Microsoft Entra ID generated an initial password. The generated password was not included in this documentation.
- **Account enabled:** The account was created in an enabled state.

> Security note: Never publish generated passwords, temporary credentials, or other secrets in a public GitHub repository.


<img width="791" height="440" alt="image" src="https://github.com/user-attachments/assets/042b8fc2-ffce-4757-8a79-522b2de2a7e6" />


<img width="791" height="436" alt="image" src="https://github.com/user-attachments/assets/91747172-2693-4baf-abbb-420d7f5216fa" />



### Step 3. Configure user properties

The following profile information was entered on the **Properties** page.

#### Identity

| Field | Value |
|---|---|
| First name | James |
| Last name | Smith |
| User type | Member |
| Authorization info | Not configured |

#### Job Information

| Field | Value |
|---|---|
| Job title | IT Support Technician |
| Company name | Contoso |
| Department | IT |
| Employee ID | Not configured |
| Employee type | Employee |
| Employee hire date | Not configured |
| Office location | Not configured |
| Manager | Not configured |

The contact information fields were left blank because they were not required for this test account.

#### Parental Controls

The account was configured as an adult test user. No minor consent information was provided.

#### Settings

| Field | Value |
|---|---|
| Usage location | Australia |

**Technical explanation:**

Usage location identifies the country or region associated with a user. It is relevant to service and license assignment. It does not, by itself, assign a Microsoft 365 license.

### Step 4. Review assignments

The **Assignments** page displayed:

`No assignments to display`

No groups or administrative roles were assigned.

- **Add group:** Not used.
- **Add role:** Not used.

**Why no administrative role was assigned:**

James Smith was created as a standard employee account, not an administrator. This follows the principle of least privilege: users should receive only the permissions required for their responsibilities.

<img width="1321" height="1249" alt="image" src="https://github.com/user-attachments/assets/ad99c8ca-d12a-480f-8b0f-2a7beeb55642" />
<img width="1300" height="931" alt="image" src="https://github.com/user-attachments/assets/dffb326e-270e-47a3-99d4-fe6fac05405c" />

<img width="973" height="1341" alt="image" src="https://github.com/user-attachments/assets/101fd2d6-728f-4144-94cf-c7c17657b3a0" />



### Step 5. Review and create the user

The entered settings were reviewed, and **Create** was selected.

**Result:**

- The admin center displayed a successful user creation notification.
- The user was subsequently found in **All users** after refreshing the list.

**Portal observation:**

The refresh option was available from the ellipsis (**…**) menu at the top of the user list. Refreshing the list updated the displayed user records.

<img width="410" height="591" alt="image" src="https://github.com/user-attachments/assets/159dc74e-afa7-447b-8e3b-27a8c425c124" />

<img width="1012" height="559" alt="image" src="https://github.com/user-attachments/assets/0771c111-7894-4093-b6ea-e0c94706d779" />


<img width="1112" height="375" alt="image" src="https://github.com/user-attachments/assets/30dc0e37-ea05-4cd9-95a2-7b67e938b1c4" />


<img width="1111" height="373" alt="image" src="https://github.com/user-attachments/assets/3e8674c1-09fd-4b07-a59e-36aa87d00c7f" />


## 4. Verify User Details

### Step 6. Review the user overview

After selecting James Smith from **All users**, the **Overview** page was reviewed.

The following details were checked:

- Display name
- User principal name (UPN)
- User type
- Account enabled status

### Step 7. Review user properties

The **Properties** page was opened to check the profile information entered during user creation, including the user's name, job information, and usage location.

**Result:**  
The user details were available in the user properties page.

<img width="1054" height="581" alt="image" src="https://github.com/user-attachments/assets/aa77b4c1-ed67-4417-960d-67b8d9b2c3cc" />


<img width="715" height="557" alt="image" src="https://github.com/user-attachments/assets/ea319bdd-0ad8-41d9-ba1a-885176a2e66b" />


<img width="1701" height="562" alt="image" src="https://github.com/user-attachments/assets/5df47c02-c1e9-4c6b-abcb-2e6f5f39d3b9" />


## 5. Update User Properties

### Step 8. Change the department

The user's department was updated from `IT` to `IT Support`.

**Procedure:**

1. Open James Smith from **All users**.
2. Navigate to **Properties**.
3. Locate **Job Information**.
4. Change **Department** to `IT Support`.
5. Save the change.

**Result:**

- The portal displayed the notification `Successfully changed`.
- After reopening the editable property, the Department field showed `IT Support`.
- The updated value was also observed on the user properties page.

**Technical explanation:**

A successful update notification and a subsequent read-back of the property provide evidence that the change was saved. A list or overview page may not immediately show the latest value, so checking the property itself is a useful verification step.

<img width="1690" height="1341" alt="image" src="https://github.com/user-attachments/assets/1a6d418d-189f-41b5-b8ba-114e0f06dce8" />

<img width="1312" height="1335" alt="image" src="https://github.com/user-attachments/assets/3504fffe-6083-4c10-b00f-621d89a4eea1" />
<img width="1312" height="1335" alt="image" src="https://github.com/user-attachments/assets/56e26942-6c6a-4a1d-ae51-704529381762" />

## 6. Disable and Re-enable a User

### Step 9. Disable the account

The **Account enabled** setting was located in the user's account status settings.

**Procedure:**

1. Open James Smith.
2. Locate **Account enabled**.
3. Clear the checkbox.
4. Save the change.
5. Reopen or refresh the setting to verify its state.

**Result:**

The checkbox remained cleared after saving and checking the setting again. The account was disabled.

**Technical explanation:**

Disabling an account prevents the user from initiating new sign-ins. It should not be treated as a guarantee that all existing sessions or access tokens have been immediately revoked. Session revocation is a separate administrative action when required.

<img width="833" height="542" alt="image" src="https://github.com/user-attachments/assets/6b6b753b-f295-4a73-bcf9-56cd34daab02" />



<img width="1134" height="553" alt="image" src="https://github.com/user-attachments/assets/96176c40-7108-40f8-8611-77c4b91bc378" />

<img width="1125" height="1342" alt="image" src="https://github.com/user-attachments/assets/a80b48dc-5eeb-4b04-806a-1439b080ba37" />


<img width="1125" height="1342" alt="image" src="https://github.com/user-attachments/assets/11a15a9d-a7d7-47a0-b007-b5d6433704bc" />


### Step 10. Re-enable the account

**Procedure:**

1. Open the account status setting again.
2. Select the **Account enabled** checkbox.
3. Save the change.
4. Reopen the setting to verify the state.

**Result:**

The account was re-enabled. The checkbox was selected after saving.

<img width="1081" height="545" alt="image" src="https://github.com/user-attachments/assets/4f64eb17-2e4f-4318-a8a5-2dd7470fb25b" />


During this part of the exercise, the updated department value `IT Support` was also visible.

<img width="571" height="541" alt="image" src="https://github.com/user-attachments/assets/c246862c-788c-4a3b-a5cc-b217f7ab61e0" />


## 7. Delete and Restore a User

> Warning: Deleting a user affects access to organizational resources. In a production environment, follow the organization's approval, retention, and offboarding procedures. This exercise used only the test account James Smith.

### Step 11. Delete the test user

**Procedure:**

1. Open James Smith from **All users**.
2. Select **Delete**.
3. Confirm that the selected account is James Smith.
4. Confirm the deletion.
5. Refresh the user list.

**Result:**

- The portal displayed a deletion notification.
- James Smith disappeared from **All users** after the list was refreshed.

<img width="1057" height="581" alt="image" src="https://github.com/user-attachments/assets/75ff3738-4874-49d9-8081-d40016949b4c" />


<img width="833" height="542" alt="image" src="https://github.com/user-attachments/assets/f1c0ea40-5c91-41df-9c62-14fceb9643e9" />



<img width="889" height="554" alt="image" src="https://github.com/user-attachments/assets/928d7c68-fcce-43b6-a2fb-b4fa093bffb4" />


<img width="1055" height="581" alt="image" src="https://github.com/user-attachments/assets/40b01210-e170-44c7-ab7a-a9cfa0f50566" />


<img width="1186" height="404" alt="image" src="https://github.com/user-attachments/assets/fc513417-b932-491e-aed0-c21357fe3808" />


### Step 12. Locate the deleted user

1. Navigate to **Users → Deleted users**.
2. Locate James Smith in the deleted users list.

**Result:**

James Smith appeared in **Deleted users** after deletion.

**Technical explanation:**

Microsoft Entra ID uses a soft-delete process for ordinary user deletion. A deleted user is retained in the deleted users state for a limited recovery period rather than being immediately and permanently removed. The standard recovery period is 30 days.


<img width="1186" height="415" alt="image" src="https://github.com/user-attachments/assets/e3c6a4f5-2840-4d69-a87d-3d6516613b2d" />


### Step 13. Restore the deleted user

**Procedure:**

1. Select James Smith in **Deleted users**.
2. Select **Restore user**.
3. Confirm the restoration.
4. Wait for the success notification.
5. Refresh the **Deleted users** list.

**Result:**

- The portal displayed a successful restoration notification.
- James Smith disappeared from **Deleted users** after the list was refreshed.

<img width="815" height="554" alt="image" src="https://github.com/user-attachments/assets/c1a117ca-2f0a-4de6-93fe-b831d2487a81" />

<img width="744" height="527" alt="image" src="https://github.com/user-attachments/assets/185e90a8-4c0d-4f61-88b9-441f47072045" />


<img width="1184" height="406" alt="image" src="https://github.com/user-attachments/assets/560bd83b-ada0-463c-a32a-d49217c01a74" />


<img width="2154" height="723" alt="image" src="https://github.com/user-attachments/assets/8afd8f77-d26a-4594-abbb-ff66f913acba" />


### Step 14. Verify the restored user

1. Navigate back to **All users**.
2. Refresh the user list.
3. Search for James Smith.

**Result:**

James Smith appeared again in **All users**. This confirmed that the user restoration operation completed successfully.


<img width="1187" height="399" alt="image" src="https://github.com/user-attachments/assets/727f5a03-e412-46ea-933c-618ea1c26171" />


## 8. Final Results

| Task | Result |
|---|---|
| Create a user | Successful |
| Configure UPN and profile properties | Completed |
| Review user overview and properties | Completed |
| Review group and role assignments | Completed; no assignments made |
| Update department | Successful; `IT` → `IT Support` |
| Disable account | Successful |
| Re-enable account | Successful |
| Delete test user | Successful |
| Find deleted user | Successful |
| Restore deleted user | Successful |
| Verify restored user in All users | Successful |

## 9. Key Technical Learnings

- A UPN is used as a user's sign-in identity in Microsoft Entra ID.
- The mail nickname can be automatically derived from the UPN during user creation.
- User properties store identity, job, contact, and usage-location information.
- Group membership and administrative role assignment are separate access-management decisions.
- The principle of least privilege means avoiding unnecessary administrative permissions.
- The **Account enabled** setting controls whether an account is enabled for sign-in.
- A successful update should be verified by reading the property again.
- Refreshing the user list can help display recently created, deleted, or restored users.
- Deleted users can be restored during the soft-delete retention period.
- Deleting a user and restoring a user are distinct operations from disabling and re-enabling an account.

## 10. Conclusion

This exercise provided hands-on experience with core Microsoft Entra ID user lifecycle operations.

A test user was created, reviewed, updated, disabled, re-enabled, deleted, and restored. Each operation was checked in the Microsoft Entra admin center, and the restored user was confirmed in **All users**.
