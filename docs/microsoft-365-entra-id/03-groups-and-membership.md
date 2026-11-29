# Groups and Membership Management

## 1. Overview

This document records a practical exercise for creating a Microsoft Entra ID security group and managing its membership.

The objective was to create an assigned-membership security group, add a test user, verify the membership, and remove the user.

All results below are limited to actions performed and verified during this lab.

## 2. Lab Environment

| Component | Details |
|---|---|
| Identity platform | Microsoft Entra ID |
| Group name | `IT-Support-Team` |
| Group type | Security |
| Membership type | Assigned |
| Test user | James Smith |

> Security note: The test user's full UPN and tenant-specific identifiers are omitted from this document. Do not publish passwords, access tokens, recovery codes, or other authentication secrets in Markdown or screenshots.

## 3. Create a Security Group

### Step 1. Open the Groups page

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Navigate to **Identity → Groups → All groups**.
3. Select **New group**.

**Purpose:**  
To access the group creation workflow in Microsoft Entra ID.

**Screenshot:**  

<img width="1049" height="578" alt="image" src="https://github.com/user-attachments/assets/5dd3ce96-4bff-45f8-a8d9-b63e9b23e699" />


### Step 2. Configure and create the group

Configure the group with the following settings:

| Field | Value / Configuration |
|---|---|
| Group type | Security |
| Group name | `IT-Support-Team` |
| Group description | `Security group for IT Support team members` |
| Membership type | Assigned |
| Owners | Left at the default setting |
| Members | No members selected during initial creation |

Select **Create** to create the group.

**Result:**

- The `IT-Support-Team` security group was created.
- The group was configured with **Assigned** membership.

**Screenshot:**  

<img width="1050" height="578" alt="image" src="https://github.com/user-attachments/assets/b072960b-8d75-4116-a6b8-7868f6f84fe3" />
<img width="1048" height="578" alt="image" src="https://github.com/user-attachments/assets/a5910c74-d0ef-455c-8214-128798b898e1" />
<img width="1052" height="577" alt="image" src="https://github.com/user-attachments/assets/7105db63-cdfd-42f5-a277-0e6afae80598" />

<img width="1049" height="580" alt="image" src="https://github.com/user-attachments/assets/8335faca-56b4-457c-a0fd-d7b7b875e382" />


## 4. Add a User to the Group

### Step 3. Add James Smith

1. Open the `IT-Support-Team` group.
2. Open **Members**.
3. Select **Add members**.
4. Search for `James Smith`.
5. Select the matching user.
6. Select **Select** to complete the addition.

**Purpose:**  
To assign the test user to the security group.

**Result:**

- James Smith was added to `IT-Support-Team`.
- The user appeared in the group's Members list.

**Screenshot:**  
<img width="1050" height="575" alt="image" src="https://github.com/user-attachments/assets/a42e6036-1f31-45ed-bfd0-f86605ae0741" />


<img width="695" height="555" alt="image" src="https://github.com/user-attachments/assets/ae2160a6-b6a2-4d1e-8ed4-f929963773ea" />


## 5. Verify Group Membership

### Step 4. Check the group configuration and membership

1. Open the group's **Overview** page.
2. Check the group name, group type, and membership type.
3. Open **Members**.
4. Confirm that James Smith is listed.

**Verification results:**

| Item | Expected / Observed result |
|---|---|
| Group name | `IT-Support-Team` |
| Group type | Security |
| Membership type | Assigned |
| Member count | 1 |
| James Smith listed in Members | Confirmed |

**Screenshot:**  
<img width="1048" height="580" alt="image" src="https://github.com/user-attachments/assets/56e3ef1e-d576-4e2a-8f33-e8075049ae88" />
<img width="1049" height="574" alt="image" src="https://github.com/user-attachments/assets/7e2541a9-5d92-468a-8ca1-ee8dd116293b" />
<img width="1049" height="575" alt="image" src="https://github.com/user-attachments/assets/86aa207d-31aa-44b9-b9b6-ca262fbb5d48" />


## 6. Remove a User from the Group

### Step 5. Remove James Smith

1. Open the `IT-Support-Team` group.
2. Open **Members**.
3. Select James Smith.
4. Click the **More options (...)** menu.
5. Select **Remove**.
6. Complete the confirmation if prompted.
7. Check the Members list again.

**Purpose:**  
To practise removing a user from a group when their group membership is no longer required.

**Result:**

- James Smith was removed from `IT-Support-Team`.
- The user no longer appeared in the Members list.

**Screenshot:**  
<img width="1049" height="577" alt="image" src="https://github.com/user-attachments/assets/c2751a2e-53c1-4699-8509-7ed866dcdc70" />

<img width="1049" height="578" alt="image" src="https://github.com/user-attachments/assets/09af5a73-955d-47c5-8ffb-0d35fec242f1" />

<img width="713" height="496" alt="image" src="https://github.com/user-attachments/assets/4355e802-12db-4226-b73e-9e60ab73b5a4" />

<img width="1049" height="578" alt="image" src="https://github.com/user-attachments/assets/c00b59f9-44e8-4385-be47-93a8629cecb4" />

<img width="1052" height="577" alt="image" src="https://github.com/user-attachments/assets/89c7611b-ac6d-41e8-b918-6e07d3208a96" />


## 7. Verification Summary

| Verification item | Result |
|---|---|
| Security group created | Successful |
| Group configured with Assigned membership | Confirmed |
| James Smith added to the group | Successful |
| Membership visible in Members list | Confirmed |
| James Smith removed from the group | Successful |
| James Smith absent from Members list after removal | Confirmed |

## 8. Technical Explanation

### Security group

A security group is used to manage access to resources by assigning permissions to a group rather than configuring access separately for each individual user. The actual access granted depends on the permissions assigned to that group on the target resource.

### Assigned membership

Assigned membership is a manually managed membership type. An administrator adds or removes users directly. This is suitable for a small team whose membership is maintained by an administrator.

### Group-based access management

Group-based access management can simplify administration when multiple users require the same access. Instead of assigning the same permission to each user individually, an administrator can assign the permission to a group and manage access by changing group membership.

Removing a user from a group does not automatically prove that all of the user's access has been revoked. The effective result depends on which resources use that group for authorization and how quickly those systems apply membership changes.

## 9. Conclusion

In this lab, I created a Microsoft Entra ID security group named `IT-Support-Team` with **Assigned** membership. I added James Smith to the group, verified that the user appeared in the Members list, and then removed the user using **More options (...) → Remove**. I confirmed that the user no longer appeared in the group's membership list. 

The lab verified group membership changes; it did not test access to a separate application or resource.
