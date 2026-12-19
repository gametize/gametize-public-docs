---
title: Your account settings
description: Update your profile, choose which emails you receive, secure your account with a password or two-factor authentication, or request deletion.
audience: admin
section: account
---

# Your account settings

## Overview

**Settings** manages your own administrator account - the profile details other users of your
projects see, the notifications you receive, and how you sign in. It is separate from any
project: every person with console access has their own Settings page and can only change
their own account.

## Open Settings

In the admin console, open the account menu on the right side of the screen (your avatar and
name) and select **Settings**. The page groups your options into three tabs: **Account**,
**Notifications**, and **Security**. Each tab has its own **Save Changes** button.

## Update your profile (Account tab)

The **Account** tab ("Details about your account") holds:

- **Name** - required; shown to players and other administrators.
- **Gender** and **Country/Region (Optional)** - used for statistics and regional settings.
- **Preferred Timezone (Optional)** - the timezone dates and times are shown to you in.
- **Email** - the address you sign in with.
- **Gametize.com:** **Company Name**, **Address**, and **City** (all optional) - details for
  your account.

Select **Save Changes** after editing.

### Changing your email address

**Gametize.com:** changing your email takes effect through a verification flow:

1. Enter the new address and select **Save Changes**.
2. A confirmation popup explains what happens: you are **signed out** and your account is
   **deactivated** until you confirm. A re-activation link is sent to the new address, and
   that link expires after a limited validity period (shown in the popup).
3. Re-enter the new email address in the popup and select **Confirm Update**.
4. Sign in to your email, open the message, and follow the link to re-activate your account.

If the email does not arrive, check your spam or junk folder.

On other Gametize-powered platforms, the verification flow may not be enforced - your email
address updates when you save, and you stay signed in.

## Choose your notifications (Notifications tab)

On Gametize.com, the **Notifications** tab has three options; on other Gametize-powered
platforms, the general option is shown:

- **General Notifications** - "Receive email notifications on activities related to me in my
  project and other projects I've joined." Uncheck it to stop activity emails.
- **Gametize.com:** **Billing Notifications** - emails about billing activity on your account.
- **Gametize.com:** **Other Notifications** - optional marketing communications such as
  promotions, offers, and occasional product updates.

Select **Save Changes** to apply.

## Secure your account (Security tab)

### Password

If your account has a password, you can change it: enter **Current Password**, then **New
Password**, then **Confirm New Password**, and select **Save Changes**. The password rules your
platform enforces are shown on this tab - by default, at least 8 characters using a mix of
uppercase letters, lowercase letters, and numbers.

If you signed up through a social account and never set a password, the tab notes that you
have not set one and recommends doing so - add a new password and save to enable email +
password sign-in as a backup.

### Two-factor authentication (2FA)

Where 2FA is available for your account, the Security tab shows **2FA Verification**
("Google Authenticator or Authy app verification") with an **Enabled / Disabled** switch.

To enable:

1. Switch 2FA on. A popup appears with a QR code.
2. In your authenticator app (Google Authenticator or Authy), scan the QR code. If you cannot
   scan it, choose **your secret key** and enter the key manually.
3. Type the 6-digit code your app generates into the popup and select **Enable 2FA
   Verification**.

From then on, signing in asks for a code from your app in addition to your password.

To disable, switch it off and confirm the warning popup - disabling removes the extra security
layer.

### Linked accounts (Gametize.com)

> **Gametize.com:** when social sign-in is set up on your account, an extra **Linked
> Accounts** tab lists the social accounts (Google, Facebook, Microsoft) connected to your
> login. You can link a new provider with its **Continue with ...** button, or remove a
> linked account with its **Remove ... Account** button.

## Delete your account

At the foot of the Settings page, **Delete Account** lets you request removal of your own
account and personal data:

1. Select **delete your account**.
2. Read the popup: after you submit the request, the support team contacts you at your
   account's email address within **48 hours** to verify it. Once verified, your personal data
   is removed from the system within 7 days.
3. Select **Confirm Request**. You will see "A request to delete your account has been sent."

Deleting your administrator account does not delete the projects you own - transfer or delete
those separately (see [Transfer project ownership](../players/transfer-project-ownership.md)
and [Reset or delete a project](../projects/reset-and-delete.md)).

## Things to know

- **Timezone matters for reports.** Set your **Preferred Timezone** so dates in the console
  match your working day.
- **Email changes may sign you out everywhere.** **Gametize.com:** where the verification flow
  applies, plan the change when you are not mid-task.
- **2FA depends on your platform.** The 2FA switch appears only where two-factor
  authentication is enabled for your account type.

## Troubleshooting

**I set up 2FA but lost my authenticator app.**
Contact support - account recovery for a 2FA-locked administrator requires verification.

**The re-activation email after my email change never arrived.**
Check spam or junk, and make sure the address has no typo. If the link expired, sign in with
your old address (if still active) or contact support.

## Related documentation

- [Troubleshooting player sign-in](../players/troubleshoot-player-sign-in.md)
- [The user manager role](../players/user-manager-role.md)
- [Reset or delete a project](../projects/reset-and-delete.md)
