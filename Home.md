# Overview

## What is Gift Aid
Gift Aid is a UK (United Kingdom) tax scheme to help charities by allowing them to claim an extra 25% on each donations back from the government when the donor is a UK Tax Payer - That means, a £10 gift becomes £12.50 for the charity — at no extra cost to the donor. 
Charities file claims with HMRC (the UK tax authority) to collect it.

A Gift Aid Declaration can come from a Donation - usually ticking a box confirming Gift Aid Eligibility.
Or from any means such as filling-up a form, text message, verbally or by any other means as long as the Charity can provide an auditable record for HMRC.

## Aim of this Project
Build a free, open-source Salesforce package that lets UK charities manage the entire Gift Aid lifecycle end-to-end, whilst still giving an opportunity for business by automating the HMRC submission process by a registered agent claiming on-behalf the charity.

The process captures a Gift Aid declarations from any source: a donation checkbox, a public web form, or manual entry, producing an auditable record for HMRC.

Gift Aid Eligibility can be easily configured separately at both donor and donation level using simple, admin-configurable criteria.
Produce HMRC claims — export eligible donations as a CSV ready for the HMRC Gateway, and track claim status back in Salesforce.

Currently, the initial project has been built to only work with NPSP **not using Person Accounts** and donations must be tracked using the Opportunity Object (not Payments Object), but it's still compatible with Recurring Donations.

Follow-up the steps to install the unmanaged package and have a look! 
We are looking for all sorts of feedback and contributions.

## The one-size-fits-all problem
Future plans aims to make the package fully agnostic, but that means trading-off the simplicity of this initial implementation. 
At the moment, "Gift Aided" donations to claim are tracked in the same Opportunity Record, and a simple report produces a list of donations that can be submitted to HMRC, filtered by the Donors' Declaration Period (start and end date).

Building an agnostic package brings complexity to the data model and background processes, as donations to claim needs to be decoupled from _whatever_ is currently used to track donations, that means different objects according to the implementation in place (Gift Transactions in NPC, Payments in NPSP, etc). To mention a couple of items that needs to be place:
* Multiple triggers across the objects in used.
* Duplicated data as each eligible donation must have a corresponding "Gift Aid Donation" record which is the one used to claim.
* Batches processes to generate these "Gift Aid Donation" records retrospectively when a donor with previous donations declares Gift Aid.

All achievable, but maybe worth to produce separated packages.
 
# Behind the scenes
{...}

# Installation Steps
## Package Installation Link
_{coming soon}_
## Post-Installation Steps
* Assign Gift Aid Permission Set
* Add Gift Aid fields to the Contact Page Layouts or dynamic forms in used - recommended in a separated Gift Aid section
* Add Gift Aid Related List to Contacts
{...}

# Dependencies (List of Components)
 
## Objects
 
| Object | Purpose |
|---|---|
| Gift Aid Declaration (custom) | Child of Contact (Master-Detail; Lookup if Person Accounts). Stores each declaration with its period of validity and source. |
| Contact | Donor-level Gift Aid status and rolled-up declaration dates. |
| Opportunity | Donation-level Gift Aid flags, eligible amount and claim tracking. |
 
## Fields
 
### Gift Aid Declaration
 
| Field | Data Type | Notes / Automation |
|---|---|---|
| Donor | Master-Detail | May need to be a Lookup if Person Accounts is used. |
| Is Active | Checkbox | TRUE when the declaration has started and either has no End Date or today falls between Start and End Date. Set by a record-triggered flow (create/update) and a nightly scheduled flow (on end date). |
| Declaration Date | Date | Close Date of the originating donation. |
| Start Date | Date | Defaulted by formula: 4 tax years back from the Declaration Date (6 April boundary). |
| End Date | Date | Manually inputted when the Donor notifies they are no longer eligible. |
| Origin / Source | Picklist | Web / Email / Phone / Paper … |
| Link to Origin / Source | URL | Optional: link to an SF record (e.g. Opportunity) or an external link. |
| Declared Name / Declared Address | Text | Multiple fields — TBC how to populate automatically from donation import (may need extra Opportunity fields or a staging object). |
 
### Contact (or Person Account)
 
| Field | Data Type | Notes / Automation |
|---|---|---|
| Gift Aid Status | Formula (Text) | Eligible / Ineligible / Unknown. |
| Gift Aid Start Date | Roll-Up | From child declarations. |
| Gift Aid End Date | Roll-Up | From child declarations. |
 
### Opportunity
 
| Field | Data Type | Notes / Automation |
|---|---|---|
| Contact / Donor | Lookup | Standard field. |
| Close Date / Donation Date | Date | Standard field. |
| Amount | Currency | Standard field. |
| GA Eligible Amount | Currency | Portion of the donation eligible for GA. |
| Gift Aid Declared | Checkbox | Donor has specified that GA can be claimed. |
| Is GA Eligible | Formula (Checkbox) | Checks Name & Address fields; customisable by admins (e.g. restrict by Record Type). |
| Gift Aid Claimed | Checkbox | Populated when the GA claim is submitted to HMRC. |
| Gift Aid Claimed Date | Date | Populated when the GA claim is submitted to HMRC. |
| GA Claimed By | Text | If non-null, the GA Claim is not processed. |
 
## Automation
 
| Flow Type | Object | Criteria / Inputs | Actions |
|---|---|---|---|
| Record-Triggered Flow | Opportunity | isGiftDeclared = true AND Claimed By = null | Pass data to the Declaration Creation subflow. |
| Record-Triggered Flow | Recurring Donation | isGiftDeclared = true AND Claimed By = null | Pass data to the Declaration Creation subflow. |
| Auto-launched Flow (Subflow) | N/A | Inputs: Declaration Date, ContactId, Address (optional), Declared Name (optional), Source, Source URL (optional) | Creates a GA Declaration record only if the Contact does not already have an active declaration. |
| Scheduled Flow | Gift Aid Declaration | Nightly | Recalculates Is Active as End Dates pass. |
 
## Reports & Dashboard
 
- Claim report: Opportunities where Is GA Eligible = true, Contact Gift Aid Status = Active, and Close Date between the Contact's GA Start and End Date — exported as CSV for the HMRC Gateway.
- Eligible Contact but Gift Aid Status is Unknown.
- Non-eligible Contact but Gift Aid Status is Active.
- Contact eligibility re-check (every 2 years).
- Dashboard linking to "due to claim" Opportunities.

## Experience Cloud
 
- Public Gift Aid Declaration form: https://orgfarm-740c648d11-dev-ed.develop.my.site.com/GiftAid

# Roadmap
1. Finalise the installable package** — produce a Managed Package with public installation links.
2. Create a 1-4-All (agnostic) solution** — modular packages for each NPSP/NPC implementation type, with Gift Aid records decoupled into their own object.
3. Triggers to start the Gift Aid process after a declaration is made.
4. Track Donation eligibility (dynamic, admin-customisable criteria).
5. Track Donor eligibility (dynamic criteria, including declared-but-not-eligible and eligible-but-not-declared).
6. Store Gift Aid Donations and Gift Aid Claims.
7. Export Gift Aid Donations for the HMRC claim, including claim tracking (Submitted, Accepted, Paid, etc.).
8. Submit Gift Aid Declarations from an external form.
9. Reports on Gift Aid claims revenue.
10. Gift Aid App or Tab — a centralised place for the package (modify eligibility, etc.).
11. Produce the Managed Package.
12. Public documentation.

# Next Steps
- Add a warning and disclaimer screen component in the Experience Site Screen Flow about not querying data and exposing it publicly — best practice is to DML into a staging object.
- Replace Record-Triggered Flows with Apex Triggers under the TDTM framework, allowing management from the UX (check for AFNC). The handler only needs the triggering record Id, stored in a text field.
- Move Gift Aid recording into a separate object for an agnostic solution with NPSP (Opportunities or Payments) or AFNC (Gift Donations) — e.g. a [Gift Aid Claim] child object of whatever tracks donations.
- Handle Person Accounts.
- Enable external partners to collaborate by handling the claim-submission part of the process.
- Enable retrospectively creating Gift Aid Claim records from a Gift Aid Declaration record.
- Retrospective claims: define a separate process to work out Donors with multiple GA declarations and gaps (periods of eligibility).
- Gift Aid experts: investigate declaration start dates, and whether a supporter can have multiple declarations in different time periods (or the latest one overlapping a previously closed declaration).
- Streamline exporting Opportunities for the Gift Aid claim, and stamp back the Claim Date once submitted.
- Create LWCs to replace modifying Page Layouts — instead of asking installers to add fields and related lists manually, provide drag-and-drop LWCs to display Gift Aid information.

# How to contribute
Install the package and test!

For feedback, improvements, or anything else, raise an issue in the repository
https://github.com/SFDO-Community-Sprints/gift-aid/issues