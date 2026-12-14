---
title: Troubleshooting player sign-in
description: What to check when a Player cannot receive or use their verification code.
audience: admin
section: players
---

# Troubleshooting player sign-in

When your Project uses verification-code sign-in, sign-in problems are almost always
email-delivery problems. This page is for organisers and support staff who help Players
sign in. For the Player-facing flow, see
[Signing in with a verification code](../../player/getting-started/sign-in-with-a-verification-code.md).

---

## Checklist

Use this checklist when a Player says they cannot sign in. In almost every case the answer is
email delivery or the code's lifetime - not an account fault.

1. **Is the email address right?** A typo means the code went somewhere else, and the Player will
   appear "locked out" while a brand-new account waits under the misspelt address.
2. **Did the mail land in Spam / Junk / Promotions?** Point the Player at your sending address and
   ask them to mark you as not spam so future codes arrive in the main inbox.
3. **Is the code current?** Remind them the newest code is the only valid one, and that it expires
   (usually within 10 minutes).
4. **Is the mailbox full or auto-forwarded?** Delivery to a full or redirected mailbox fails silently
   from the Player's point of view.
5. **Resend too often?** The cooldown (usually about 60 seconds) applies to everyone; asking the Player to
   wait one full countdown is faster than troubleshooting.
6. **Invite-only Project?** Signing in successfully and being allowed into a Project are separate
   checks. A valid code will not open a private Project - add the Player to the Project's player
   list instead.
7. **Accounts created before code sign-in was switched on** may still be waiting on an activation
   email, because activation is still enforced at sign-in. The **Re-send Activation Email** page
   lets the Player enter their email and receive the activation link again. It is not linked
   from the sign-up screen and is not available in the mobile app, so Players in a pure app
   cannot self-serve; support has to point them to it, or activate the account from the player
   list.
8. **Players you invite** no longer need a password to distribute. When code sign-in is on, the
   invitation letter is sent without a password and the Player signs in with a code - safer than a
   password emailed in plain text. Invited accounts are confirmed for you at the same time.
9. **Guest or trial Players** are unaffected: they have no email address, so they receive no codes
   and cannot use code sign-in until they convert to a full account. Note that conversion still
   asks for a password today, so a converted guest has both a password and, on next sign-in,
   a code.
10. **Custom fields as sign-in IDs**: if your Project signs Players in with an employee number or
    member ID rather than an email, verification code sign-in is not available to those accounts - codes travel by email only. Keep those Players on password sign-in.
11. **The code never appears in your logs or screens.** If anyone asks you to read a Player's code
    to them over the phone, decline - that is the same as asking for their password.
12. **Where codes are issued differs slightly by entry point.** Registering inside a mobile app or
    web integration emails the first code immediately; the embedded sign-up form on a Project page
    confirms the account but sends no email until the Player signs in. Both routes then behave the
    same way: the Player requests a code from the sign-in screen. If a Player says "I registered and
    got nothing", that is likely why - have them sign in and request a code.

---

---

## Related documentation

- [Signing in with a verification code](../../player/getting-started/sign-in-with-a-verification-code.md)
  - the Player's view of the same flow.
- [The User Manager role](./user-manager-role.md) - inviting Players and managing accounts.
