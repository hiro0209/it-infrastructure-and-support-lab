# Multifactor Authentication (MFA)

## 1. Overview

This document records a practical Microsoft Entra ID exercise covering authentication-method availability, Security Defaults, Microsoft Authenticator registration, sign-in log investigation, and sign-in diagnostics.

The objective was to understand how MFA is made available and required in a Microsoft Entra ID Free tenant, register Microsoft Authenticator for a test user, perform the registration-flow test, and investigate authentication events.

Only actions actually performed and results observed during the lab are marked as completed. A successful fresh MFA challenge in the Entra interactive sign-in log was **not verified**.

## 2. Lab Environment

| Component | Details |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant license | Microsoft Entra ID Free |
| Test account | James Smith (test user) |
| Authentication app | Microsoft Authenticator |
| Smartphone | Android |
| Lab purpose | Help Desk / IT Support practice |

> Security and privacy: User principal names, tenant identifiers, IP addresses, request IDs, session IDs, and other identifying values are intentionally omitted. Do not publish an Authenticator QR code, setup secret, or other registration credential.

## 3. Prerequisites

- Access to the Microsoft Entra admin center with permission to view authentication-method and tenant settings.
- A test user account.
- An Android or iOS smartphone.
- **Microsoft Authenticator must be installed on the smartphone** before beginning the app-registration and authentication verification steps.
- Access to the test user's My Sign-ins / Security info page.

## 4. Authentication Methods Policy

### Step 1. Review the authentication methods policy

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Navigate to **Protection → Authentication methods → Policies**.
3. Review the methods and their enabled state and target scope.
4. Open the **Microsoft Authenticator** method to inspect its configuration.

**Purpose:**  
To identify which authentication methods are available to users and whether Microsoft Authenticator is enabled for the intended user scope.

**Observed configuration:**

| Method | Observed policy state / target |
|---|---|
| Passkey (FIDO2) | Enabled / All users |
| Microsoft Authenticator | Enabled / All users |
| SMS | Disabled |
| Temporary Access Pass | Enabled / All users |
| Hardware OATH (Preview) | Disabled |
| Software OATH | Enabled / All users |
| Voice call | Disabled |
| Password | Enabled / All users |
| Email OTP | Enabled / All users |
| Certificate-based authentication | Disabled |
| Verified ID | Disabled |
| QR code | Disabled |

The Microsoft Authenticator policy details showed:

- Status: Enabled
- Target: All users
- Registration: Optional
- Authentication mode: Any

**Interpretation:**

An enabled authentication-method policy makes that method available within its configured scope. It does not prove that an individual user has registered the method, nor does it mean that every sign-in will trigger an MFA challenge.

**Screenshot evidence:**
- Authentication methods policy overview.
- Microsoft Authenticator policy details.

## 5. Security Defaults

### Step 2. Check Security Defaults

1. In the Microsoft Entra admin center, navigate to **Identity → Overview → Properties** (the exact navigation label may vary with portal updates).
2. Open **Manage security defaults**.
3. Review the displayed status.

**Purpose:**  
To check whether Microsoft's baseline identity-protection settings are enabled for the tenant.

**Observed result:**

The portal displayed the message:

> Your organization is protected by security defaults.

Security Defaults was enabled.

**Technical explanation:**

Security Defaults provides a baseline set of identity-protection controls for tenants. It includes MFA-related protections and blocks legacy authentication. It is not a replacement for granular Conditional Access policies.

Conditional Access requires Microsoft Entra ID Premium licensing (P1 or higher) and was outside the available configuration for this Microsoft Entra ID Free lab.

**Important distinction:**

Security Defaults being enabled does not mean that every user is challenged for MFA at every sign-in. The actual requirement depends on the sign-in context and Microsoft's enforcement behavior.

**Screenshot evidence:**
- Security Defaults enabled status.

## 6. Microsoft Authenticator Registration

### Step 3. Check the test user's existing authentication methods

1. Navigate to **Identity → Users → All users**.
2. Open the test user, James Smith.
3. Open **Authentication methods**.
4. Review the registered methods.

**Observed result:**

Before registration, Microsoft Authenticator was not listed as a registered method for the test user.

**Screenshot evidence:**
- Test user's Authentication methods page before registration.

### Step 4. Register Microsoft Authenticator

1. On the smartphone, install and open Microsoft Authenticator.
2. On a computer, open the test user's [My Sign-ins / Security info](https://mysignins.microsoft.com/security-info) page.
3. Choose the option to add an authentication method.
4. Select **Authenticator app** and follow the displayed setup instructions.
5. Complete the registration flow using Microsoft Authenticator on the smartphone.
6. Complete the test authentication requested during setup.

**Purpose:**  
To associate Microsoft Authenticator with the test user's account and verify that the app can complete the registration flow.

**Observed result:**

- Microsoft Authenticator was added to the test user's authentication methods.
- The test authentication in the registration flow was completed successfully.
- The Authentication methods page subsequently showed Microsoft Authenticator as registered.

**Security note:**  
A QR code or setup secret used during registration is a credential. It must not be included in a public portfolio screenshot.

**Screenshot evidence:**
- Registration completion screen (with any QR code or secret excluded).
- Test authentication success screen.
- Test user's Authentication methods page after registration.

## 7. Notification Permission Check

### Step 5. Check Android notification permission

The Android notification settings for Microsoft Authenticator were reviewed.

**Observed result:**

Notifications were enabled for Microsoft Authenticator.

**Interpretation:**

This confirms the Android notification permission setting. It does not independently prove that a push notification was delivered, displayed, or approved during a later sign-in.

**Screenshot evidence:**
- Android notification permission settings showing notifications enabled.

## 8. Sign-in Logs Investigation

### Step 6. Review interactive sign-in events

1. Open the Microsoft Entra admin center.
2. Navigate to **Identity → Monitoring & health → Sign-in logs**.
3. Select the **Interactive user sign-ins** view.
4. Review the relevant events for the test account.
5. Open an event and inspect its basic information, authentication requirement, status, and available authentication details.

**Purpose:**  
To distinguish successful sign-ins, failed sign-ins, and events for which MFA was required or satisfied by an existing token claim.

### Observed events

The following events were reviewed during the lab on 30 November 2026. Exact user and tenant identifiers have been omitted.

| Event | Application | Status | Authentication requirement | Relevant detail |
|---|---|---|---|---|
| 16:11:29 | My Account Controls V2 | Success | Single-factor authentication | MFA requirement satisfied by claim in the token |
| 16:39:14 | Azure Portal | Failure | Multifactor authentication | Error code 50133 |
| 16:38:27 | My Profile | Success | Single-factor authentication | Not evidence of a fresh MFA challenge |

**Interpretation:**

- The My Account Controls V2 event reported that the MFA requirement was satisfied by a claim in the token. This indicates that Entra accepted an MFA claim already present in the token; it does **not** prove that a new Authenticator notification was approved during that specific sign-in.
- The Azure Portal event showed that multifactor authentication was required, but the sign-in failed with error 50133. A requirement for MFA is not proof that MFA was successfully completed.
- The My Profile success event was marked as single-factor authentication and therefore is not evidence of a fresh MFA challenge.

### Verification limitation

A successful interactive sign-in event whose **Authentication Details** explicitly shows a successful Microsoft Authenticator authentication step was not identified during this lab.

Therefore, this portfolio does not claim that a fresh Authenticator MFA challenge was successfully completed and recorded in the Entra sign-in logs.

## 9. Sign-in Diagnostic: Incorrect Credential

### Step 7. Investigate a failed My Sign-ins attempt

The Microsoft Entra sign-in diagnostic for a failed My Sign-ins event was reviewed.

**Diagnostic summary:**

- Application: My Sign-ins
- Client application: Browser
- Operating system: Windows 10
- Device identity: No Device Identity
- Attempts: 1 similar attempt from the same application and device within the past 48 hours
- Diagnostic result: The password or other credential supplied was incorrect

**Purpose:**  
To interpret the diagnostic information associated with an unsuccessful sign-in and identify plausible causes.

**Technical explanation:**

The diagnostic described two broad possibilities:

- A high number of repeated attempts from the same application and device may indicate that an application is repeatedly submitting an outdated stored password.
- A low number of attempts may be consistent with a mistyped or forgotten password.

Only one similar attempt was reported in this case. This makes a user input error a possible explanation, but the diagnostic does not establish the exact root cause.

**Result:**

The event was identified as an incorrect-credential failure. It was not an MFA failure and does not indicate whether Microsoft Authenticator was successfully used.

**Privacy note:**  
The diagnostic displayed an IP address and geographic location. These details are intentionally excluded from this public portfolio.

## 10. Verification Summary

| Verification item | Result |
|---|---|
| Reviewed authentication methods policy | Completed |
| Confirmed Microsoft Authenticator policy enabled | Completed |
| Confirmed Security Defaults enabled | Completed |
| Checked test user's methods before registration | Completed |
| Installed and used Microsoft Authenticator on Android | Completed |
| Registered Microsoft Authenticator for the test user | Completed |
| Completed test authentication in the registration flow | Successful |
| Confirmed Authenticator appeared in the user's registered methods | Completed |
| Checked Android notification permission | Notifications enabled |
| Reviewed interactive sign-in logs | Completed |
| Identified a sign-in event where MFA was required | Completed |
| Identified a successful fresh Authenticator MFA step in Authentication Details | Not verified |
| Reviewed an incorrect-credential sign-in diagnostic | Completed |

## 11. Troubleshooting Notes and Key Concepts

### Authentication method availability vs. registration

An authentication-method policy controls whether a method is available to users in its scope. User registration is a separate step. An enabled policy alone does not confirm that a user has registered the method.

### MFA requirement vs. MFA completion

A sign-in log showing **Multifactor authentication** as the authentication requirement indicates that MFA was required for that event. It does not, by itself, prove that the user completed the MFA challenge successfully.

### MFA claim in the token

A token may contain an authentication claim indicating that an MFA requirement was previously satisfied. Entra may accept that claim without prompting the user for a new Authenticator approval during the current event.

### Incorrect credential

An incorrect-credential diagnostic concerns the credentials submitted during sign-in. It should not be classified as an MFA failure unless the sign-in event's authentication details show that the failure occurred during an MFA step.

## 12. Conclusion

In this lab, I reviewed Microsoft Entra authentication-method policies, confirmed that Security Defaults was enabled, registered Microsoft Authenticator for a test user, and successfully completed the test authentication in the registration flow.

I also checked Android notification permissions, reviewed interactive sign-in logs, and used sign-in diagnostics to investigate an incorrect-credential failure.

The log review demonstrated why it is important to distinguish between an MFA requirement, an MFA claim already present in a token, and a newly completed Authenticator challenge. Although MFA was required for one reviewed Azure Portal sign-in, that event failed. A successful fresh Authenticator step in the sign-in log's Authentication Details was not verified.

The exercise was therefore completed with this limitation explicitly recorded. No unverified MFA success is claimed.
