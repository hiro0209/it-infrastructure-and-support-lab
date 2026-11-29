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

<img width="2545" height="1396" alt="image" src="https://github.com/user-attachments/assets/965c1e8d-d391-4f86-b8f0-beabff90867e" />


<img width="2154" height="748" alt="image" src="https://github.com/user-attachments/assets/08495f17-0635-46f2-a249-65338ccbf3e1" />


### Step 2. Configure the user's identity

The following values were entered:

| Field | Value / Configuration |
|---|---|
| User principal name (UPN) | `j.smith@taikihironakagmail.onmicrosoft.com` |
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


<img width="2551" height="1405" alt="image" src="https://github.com/user-attachments/assets/ed2eeda8-ad1c-432d-8d31-0c3da6b3d7b7" />


<img width="2545" height="1402" alt="image" src="https://github.com/user-attachments/assets/94361217-57ec-42b5-bdb1-6786490e608b" />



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

<img width="853" height="1338" alt="image" src="https://github.com/user-attachments/assets/c23af8f4-f783-4210-bee6-31cb9cf6e2ef" />
<img width="2554" height="1405" alt="image" src="https://github.com/user-attachments/assets/4f9963c6-27c1-4122-b938-112d91550040" />
<img width="2154" height="727" alt="image" src="https://github.com/user-attachments/assets/6d4efbc6-43fe-4312-b935-2c720a59cce2" />
<img width="2154" height="721" alt="image" src="https://github.com/user-attachments/assets/3c5c0fcc-0955-4863-87c2-ae907d466074" />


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

<img width="2545" height="1401" alt="image" src="https://github.com/user-attachments/assets/7f7f544a-8be1-4541-9ccd-f46cae119eb0" />
<img width="1722" height="1341" alt="image" src="https://github.com/user-attachments/assets/171c629d-fc27-409e-abc5-0dc1dfe388d2" />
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

<img width="1663" height="1080" alt="image" src="https://github.com/user-attachments/assets/0e31e3e8-5d1c-4c83-a421-18d8ca469f36" />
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

<img width="2157" height="1084" alt="image" src="https://github.com/user-attachments/assets/487ba49f-c654-4fdb-a1f1-c1a15fa7ffdf" />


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

<img width="2550" height="1399" alt="image" src="https://github.com/user-attachments/assets/e9298119-a459-4020-b81a-54db4bea54c8" />
<img width="1663" height="1084" alt="image" src="https://github.com/user-attachments/assets/24b49c86-2def-4870-b5f3-06398f45e336" />
<img width="2151" height="1342" alt="image" src="https://github.com/user-attachments/assets/6470779c-428d-4f84-b33e-70568641b99e" />
<img width="2548" height="1399" alt="image" src="https://github.com/user-attachments/assets/58b677e8-cb59-45f2-8caa-d669fd12ef93" />
<img width="2157" height="733" alt="image" src="https://github.com/user-attachments/assets/b5b3c264-3672-4f29-96c0-b7f630af044f" />

### Step 12. Locate the deleted user

1. Navigate to **Users → Deleted users**.
2. Locate James Smith in the deleted users list.

**Result:**

James Smith appeared in **Deleted users** after deletion.

**Technical explanation:**

Microsoft Entra ID uses a soft-delete process for ordinary user deletion. A deleted user is retained in the deleted users state for a limited recovery period rather than being immediately and permanently removed. The standard recovery period is 30 days.

<img width="2158" height="754" alt="image" src="https://github.com/user-attachments/assets/e0cb1871-7005-4b14-9aca-56c4da81d407" />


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

<img width="1113" height="754" alt="image" src="https://github.com/user-attachments/assets/24d4e947-37bc-40d3-b413-af997cba6cb5" />
<img width="1017" height="720" alt="image" src="https://github.com/user-attachments/assets/9d20fdea-768b-472f-bf78-187318f18896" />
<img width="2157" height="739" alt="image" src="https://github.com/user-attachments/assets/eadcf410-0085-4e8d-ab26-4b9e9b214899" />
<img width="2154" height="723" alt="image" src="https://github.com/user-attachments/assets/8afd8f77-d26a-4594-abbb-ff66f913acba" />


### Step 14. Verify the restored user

1. Navigate back to **All users**.
2. Refresh the user list.
3. Search for James Smith.

**Result:**

James Smith appeared again in **All users**. This confirmed that the user restoration operation completed successfully.

<img width="2158" height="729" alt="image" src="https://github.com/user-attachments/assets/982c1389-721e-44bc-9f44-65a08110b5fd" />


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
