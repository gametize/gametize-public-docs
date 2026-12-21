---
title: Your Billing Summary on Gametize.com
description: What the Billing Summary block and the plan details on your project cards tell you about your Gametize.com subscription.
audience: admin
section: dashboard
status: limited-availability
---

# Your Billing Summary on Gametize.com

## Overview

On Gametize.com, every **Project** runs on its own plan, and each plan is billed to a specific
administrator - normally the Project's owner. The top of your Gametize.com dashboard carries a
**Your Billing Summary** block: it flags anything that could interrupt the paid Projects billed
to you - a missing or expiring payment card, your account balance - and your project cards show
each Project's plan status inline, so problems surface before players feel them.

> **Availability:** This summary appears on **Gametize.com** only. Enterprise platforms show a
> plain project dashboard with no billing block. This guide covers what the dashboard *shows*;
> managing plans, cards, and invoices is handled on the **Billing** and **Invoices** pages,
> reached from the same area.

## Who sees it

The **Your Billing Summary** block reflects *your* payment details - the card, balance, and
billing email tied to the administrator account you are signed in with, and the paid Projects
billed to you. Another administrator who owns or is billed for different Projects sees their
own summary, not a single shared one. The plan links on individual project cards (**Upgrade**,
**View**) and the downgrade options are for that Project's **Owner** only - other project roles
see the plan status text without the management links.

## The Billing Summary block

Across the top of the dashboard, **Your Billing Summary** shows alerts when your payment
setup needs attention, and a short summary of where charges will come from.

| What you may see | What it means |
| --- | --- |
| "Scheduled payments for your active paid Projects will fail." with an **Add a Credit Card** button | You have paid plans but no stored card. Add a card so renewals succeed. |
| "Your default credit card has expired." (or expires in 30 / 60 days) with a **set a new default credit card** link | Renewals are at risk. Update the card on your **Billing** page. |
| A prompt to **Reset Credit Card Information** | Your card was stored under an older verification system; reset it once on the **Billing** page. |
| "Future charges will be deducted from your current account balance of $X." | Your **Account Balance** pays first, with any excess billed to your card ending in the shown digits. |
| "Billing emails are sent to ..." | The address that receives invoices and payment notices. **Change email?** goes to your account settings. |
| "You have N Projects, of which M are on paid plans (including trials)." | A count of the Projects you own and the paid plans billed to you. |

Beside the summary sits your **Account Balance** with its amount, a **Top-up** button, and a
**Transaction History** link.

## Plan status on each project card

Each Project's card shows the plan context for that Project:

- **Subscription:** the plan name. The Project's owner sees **Upgrade** and **View** links
  (or an **Upgrade Plan** button on the free plan).
- **Renews [date] at [price]/month or /year using account balance / credit card** - on paid
  plans.
- **Trial Ends on [date]** - while the Project is in a trial.
- A **Players (without ads)** meter showing how close the Project is to its plan's player
  limit, with an upgrade shortcut. Once the Project passes the limit, ads become visible to
  players until you upgrade or reduce players.

Warning bars sit across the top of the card when the plan itself is in trouble:

| Bar | Meaning |
| --- | --- |
| "Payment Failure Grace Period: A payment has failed for this Project..." | A renewal charge failed; fix the card to stop the countdown. |
| "This Project will downgrade to the lowest plan after N days from [date]." | You are inside the grace period after a failed payment. |
| "This Project has been downgraded from [plan]." | Non-payment downgrade already applied. |
| "Downgrades to [plan] on [date]." | A downgrade you scheduled when changing plans. |
| "You are reaching your usage limit. Upgrade now." / "As you have reached your plan limit, ads are currently visible..." | The Project is near or past its plan's ad-free player limit. |

From the account menu at the top right you can also open **Billing** (cards, balance) and
**Invoices** (payment documents).

## Things to know

- **Trials count as paid plans** in the summary line - a Project on a trial is protected from
  the payment alerts above.
- **The meter is the ad-free player limit only** ("Players (without ads)") - other plan
  limits are described on the plan selection page, not on the card.
- **One payment method set, many Projects.** A card problem on your billing account can affect
  every paid Project billed to you at once; the dashboard flags it at the top for that reason.
- **Prices are in US dollars.** Plan prices and the balance show USD figures per plan period.

## Related documentation

- [Project cards on your dashboard](./project-cards.md) - the rest of what a card shows.
- [Your account settings](../account/account-settings.md) - the email address billing notices
  use.
