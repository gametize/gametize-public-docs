---
title: Signing In With a Verification Code (No Password)
description: How to create an account and sign in using a code sent to your email - no password.
audience: player
section: getting-started
---

# Signing In With a Verification Code (No Password)

## Overview

When **passwordless sign-in** is turned on for your Project, Players sign in with only two
things:

1. Their **email address**.
2. A **verification code** that is sent to that email address.

There is no password to create, remember, change, or forget. Every sign-in is confirmed by
a short numeric code delivered by email, which expires on its own after a few minutes and
can only be used once.

This guide explains what a Player sees and does, in the order it happens, plus what to do
when a code does not arrive or does not work.

> **Wording you will see on screen:** the app always calls this a **verification code**.
> You will never be asked for an "OTP" or anything technical - just the code from your email.

## What Changes and What Stays the Same

| | Before (password sign-in) | Now (verification code sign-in) |
| --- | --- | --- |
| Create an account | Name, email, password | Name and email only - **no password box** |
| Sign in | Email + password | Email + **verification code** from your inbox |
| Remember a secret | Yes | No |
| "Forgot your password?" | Common link | Not needed - you never have a password |
| Activation email with a link | Some Projects required it | Not needed - the code proves you own the email |
| Points, badges, Topics, Teams, rewards | Unchanged | Unchanged |
| Guest / trial access | No email needed | Unchanged - guest access still has no email, so no codes |

**In short:** signing up gets *shorter* (two fields instead of three), and signing in becomes
*"type your email, then copy the code"*.

> **Gametize.com:** this platform's form has four fields before code sign-in (name, email,
> password, confirm password), its register button is **Register now** on a screen titled
> **"No Gametize Account yet? Join us today!"**, and two consent boxes are required on the form -
> see "Gametize.com specifics" near the end of this guide.

## Before You Start (Players)

- You need access to the **email account** you registered with - the code goes there and only there.
- Codes are numbers only. The usual code is **6 digits** and is usually valid for **10 minutes**,
  but your Project can set its own length and lifetime. Always follow the number shown on your
  screen (for example "Enter your 6-digit verification code").
- Your mailbox must be able to receive new mail. Full inboxes are the most common reason a
  Player never sees a code.

---

## Part 1 - Creating Your Account (Sign Up)

### 1. Open the sign-up screen

From your Project's home page or the app you were given, open **Sign Up** / **Register**. The
screen is titled **"Get Your Account!"**.

If you arrived from a friend's referral, your email address is already filled in and greyed out -
that is normal, and it is how your friend earns their referral points.

### 2. Enter your name and email address

| Field | Notes |
| --- | --- |
| **Avatar** (optional) | A profile picture. You can skip it and add one later. |
| **Name** | Your display name. Web links and unusual symbols are rejected. |
| **Email** | Must be an address you can open. This becomes your sign-in ID. |
| Extra questions | Some Projects add their own fields (department, age group, and so on). |

**There is no password field.** That is not a bug or a missing step - with verification code
sign-in the platform refuses to store a password for you at all.

If you reach a sign-up screen that still shows a password box, that Project has not switched to
verification code sign-in; follow its instructions instead.

### 3. Select **Register**

You will see a confirmation message, usually:

> **Thank you for signing up!** You may return to the sign in page to proceed further.

Registration does **not** sign you in automatically, and you are not asked to confirm a link from
a separate email either. You go back to the sign-in screen and use a code, exactly like every
future sign-in.

What happened behind the scenes, in plain terms: your account was created and marked as confirmed,
because a code that only ever reaches your inbox already proves the address is yours. On older
Projects, that confirmation step used to be a separate "click this activation link" email. With
code sign-in, one mechanism does both jobs.

---

## Part 2 - Signing In With a Verification Code

This is the everyday flow, and the one you will use most often.

### 1. Enter your email address on the sign-in screen

Type the email you registered with and continue. If you typed an address that has no account
yet, the app will usually offer to create one for you and may pre-fill a suggested name taken
from your email address.

### 2. Open your inbox and look for the code

You will receive an email titled **"Your verification code"** that says, in effect:

> Use the verification code below to complete your sign-in.
> **Verification Code:** 123456
> This verification code will expire in 10 minutes. If you did not attempt to sign in, you may ignore this email.

Check these if it is not there within a minute:

- **Spam / Junk**, and the **Promotions** or **Updates** tabs if your mail app uses them.
- Search your mail for the word "verification".
- Confirm the address you typed is the one you actually registered.

### 3. Enter the code on the sign-in screen

The screen says **"Verification code"** and **"We have sent a verification code to your email."**
Type the digits into the boxes. Numbers only, no spaces, and all digits are required before the
app will accept it. It is safe to read the code on a second device - for example your phone for
email and your laptop for the app.

### 4. Select **Continue** and you are signed in

On your first sign-in you may see **"Hello! A few quick steps before you sign in."** - that page
asks for anything the Project still needs from you, such as confirming your display name, a
referral code, or permission to email you activity updates. You will not be asked for a password.
Answer it once and you are through.

### The single-use rule

A code works **once**. Once you have signed in with it, it is spent. Asking for a new code
replaces the old one, so if you requested twice, only the newest code works.

### Asking for another code

Under the code boxes there is a **Resend verification code** link. After you use it, the link
rests for a short cooldown (usually about **60 seconds**, shown as "Resend available in 30s").
That pause exists to keep inboxes quiet, and it applies wherever you request from - refreshing
the page does not skip it.

---

## Part 3 - Messages You May See, and What to Do

| Message on screen | What it means | What to do |
| --- | --- | --- |
| "Please enter your verification code." | The boxes are empty. | Type the code from the email. |
| "Your verification code must be 6 digits." | Too few digits entered, or a space slipped in. | Re-type the full number. |
| "You have entered an incorrect verification code." | The digits do not match. | Check for a mistyped digit. Each code tolerates only a handful of wrong tries (usually 5). |
| "Your verification code is invalid or has expired." | The code is older than its lifetime, or a newer code replaced it. | Use **Resend verification code** and enter the fresh one. |
| "Too many incorrect attempts. Please request a new verification code." | This code is locked after repeated wrong entries. | Request a new code; the new one starts with a clean slate. |
| "Please wait 60 seconds before requesting another verification code." | You hit the resend cooldown. | Wait for the countdown, then resend once. |
| "A new verification code has been sent to your email." | Resend worked. | Open your inbox. |
| "This sign-in no longer requires a verification code." | That sign-in attempt is already finished or replaced. | Just sign in again from the start. |
| "Please enter both your name and email address." | Sign-up form incomplete. | Fill in name and email. |
| A message saying the email is already registered | An account already exists for that email. | Do not re-register - go to the sign-in screen and request a code. |
| A message about this Project being private, or that you do not have access | The Project is invite-only and your account is not on its list. | Ask the Project owner or your organiser to invite you. |
| A message saying your account is not activated | Your account predates this sign-in method and was never confirmed. | Ask your organiser to send you a new activation email. |

**If nothing helps:** sign-in attempts are limited per app, so a burst of repeated tries can be
gently refused for a moment. Wait a minute, close and reopen the app, and try one more time with
a freshly requested code.

---

## Part 4 - Using More Than One Device

Signing in with a code on a new phone or browser does **not** log you out of your other devices.
Each device you sign in on keeps its own sign-in, so you can use the app on your phone and your
laptop at the same time and your points and progress stay in step - they belong to your account,
not to one device.

Because there is no password, a shared or borrowed device is easy to use and easy to leave: sign
in with a code when you start, and **sign out** on that device when you finish.

---

## Part 5 - Keeping Your Account Safe

With no password, **the code is the key**. Please treat it like one.

- **Never share a code**, and never send one to anyone in chat, email, or a form - not even to
  someone claiming to be support. Nobody legitimate will ask you for it.
- **Protect your mailbox** with a strong password and, if your mail provider offers it, two-step
  verification. Whoever controls your email controls your account.
- **An unexpected code email is not a breach.** It usually means someone typed your address (or
  mistyped theirs). The email itself says you can ignore it. If codes arrive repeatedly without
  you asking, tell your organiser and tighten your mailbox security.
- **You have no password to remember**, so there is nothing to write down or reuse from other sites.
- Codes are **single-use** and **short-lived**, so an old code sitting in your inbox cannot be reused.
- **Sign out** on any device that is not yours.

---

## Gametize.com specifics

On Gametize.com the flow has a few extra steps and different copy. Everything above still
applies; these are the differences a Gametize.com Player or organiser will notice.

**Sign-up screen.** Title **"No Gametize Account yet? Join us today!"**, button **Register now**.
Before verification-code sign-in the form had four fields (name, email, password, confirm
password) - so signing up drops from four fields to two. There is no avatar picker on this
platform's form. Two agreement boxes appear above the button:

- **"I have read and agree to Gametize's End-User Software License Agreement and Privacy
  Policy."** - required; leaving it unticked returns
  *"Please agree to the End-User Software License Agreement and Privacy Policy to proceed."*
- **"I would like to receive marketing communications..."** - optional.

**Gametize staff emails are blocked** for Player accounts
(*"Due to security restrictions, this email address may not be used."*) - use your own personal
address. Duplicate registration says **"Seems like you already have a Gametize Account!"**.

**One-time Terms of Service step on first sign-in.** After entering a valid code you land on
**"Hello! A few quick steps before you sign in."** with **"Review our Terms of Service"** -
tick **"I have read and agree to Gametize's Terms of Service, including Gametize's Community
Guidelines"** and continue. This is once per account, not per Project: your Gametize account is
shared across Projects, so the ToS + Community Guidelines acceptance is recorded against the
account. Expect it even if you ticked the boxes at sign-up (those covered the Licence and
Privacy Policy for that registration). Organisers: treat this page as platform policy, not a
failed login. Guest (trial) sign-in always shows its own robot check, and an
*"Invalid captcha response"* message just means redoing the "not a robot" puzzle.

**Your account travels with you.** With code sign-in, your email is your single Gametize
identity. Once confirmed, you can join other Projects on the platform without registering again
- the same code flow opens the door each time, and you keep one profile rather than one
password per app.

**Changing your email address.** Players update it themselves in account settings (on other
platforms ask your organiser). Until it is changed, codes keep going to the old address; you
cannot move your account onto a Gametize staff address.

**Resend Activation Email caveat.** When code sign-in is on, the "Re-send activation email" link
is hidden from the sign-up page itself, so a Player cannot find it on their own; support has to
point them to the Re-send Activation Email page or activate the account from the admin console.

**Plan allowance.** Adding Players to a private Project counts against your subscription plan's
player allowance - watch it when inviting.

---

## Frequently Asked Questions

**Do I still need a password?**
No. Do not create one on other sites "for this app", and do not accept requests for one.

**Why was there no password box at sign-up?**
By design. The platform will not store a password for a Project using code sign-in, so there is
nothing to set.

**Can I sign in without my email - for example on a plane?**
No. Each new sign-in needs a fresh code, so you need to be able to open your mailbox at that moment.
Once you are signed in you do not need your email again until that sign-in ends.

**How long can I keep using my current sign-in?**
A code is only for the moment you sign in. After that, your sign-in stays open until you sign out,
or your Project's own rules end it. You do not need another code while it is open.

**I asked for a code twice - which one do I use?**
The newest. Requesting a code replaces the previous one.

**Can someone else sign in as me if they know my email address?**
Not without opening your mailbox, because the code only ever goes there. That is why protecting
your email is the important habit.

**I changed my email address.**
Ask your organiser or Project owner to update the address on your account. Until then, codes keep
going to the old address.

**Is this safer than a password?**
For most Players, yes - codes are unique to each sign-in, single-use, short-lived, cannot be reused
across other sites, and cannot be guessed from a weak or remembered password.

---

## Related documentation

- [Troubleshooting player sign-in (for organisers)](../../admin/players/troubleshoot-player-sign-in.md)
  - what to check when a Player cannot get a code.
- [Managing your roster as an organiser](../../admin/players/user-manager-role.md) - inviting Players and managing accounts.
