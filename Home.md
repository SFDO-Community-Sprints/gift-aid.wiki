## Overview
 
### What is Gift Aid
 
Gift Aid is a UK tax scheme that helps charities by allowing them to claim an extra 25% on each donation back from the government when the donor is a UK taxpayer — a £10 gift becomes £12.50 for the charity, at no extra cost to the donor. Charities file claims with HMRC (the UK tax authority) to collect it.
 
A Gift Aid Declaration can come from a donation — usually ticking a box confirming Gift Aid eligibility — or from any other means such as a form, a text message, a phone call or a conversation, as long as the charity can provide an auditable record for HMRC.
 
Official Guidelines: [HMRC Detailed tax guidance for charities | Chapter 3: Gift Aid](https://www.gov.uk/government/publications/charities-detailed-guidance-notes/chapter-3-gift-aid)
 
### Aim of this Project
 
Build a free, open-source Salesforce package that lets UK charities manage the entire Gift Aid lifecycle end-to-end, whilst still leaving room for partners to automate the HMRC submission step as a registered agent claiming on behalf of the charity.
 
The package:
 
- **Captures declarations** from any source — a donation checkbox, a public web form, or manual entry — producing an auditable record for HMRC.
- **Tracks eligibility** separately at donor and donation level, using simple, admin-configurable criteria.
- **Produces HMRC claims** — groups eligible donations under a Gift Aid Claim record, exports them as a CSV ready for the HMRC Gateway, and tracks the claim status back in Salesforce.
 
The initial release works with **NPSP only**, **without Person Accounts**, with donations tracked on the **Opportunity** object (not Payments). Recurring Donation instalments are handled as Opportunities, using the NPSP Recurring Donations module, which may need to be installed and enabled separately.
 
Installation and contributor setup are in the repository [README](https://github.com/SFDO-Community-Sprints/gift-aid#readme). We are looking for all sorts of feedback and contributions.
 
### Out of Scope
 
- How donations get into Salesforce (payment processors, imports, etc.).
- How the claim file gets into HMRC — charities submit through their own HMRC Gateway (or via an agent).
 
### The one-size-fits-all problem
 
Future plans aim to make the package fully agnostic, but that means trading off the simplicity of this initial implementation and increasing data storage, since every eligible donation would need a duplicate record to claim from.
 
At the moment, "Gift Aided" donations to claim are tracked on the same Opportunity record, linked to the Gift Aid Coverage Period that covers them and to the Gift Aid Claim they were submitted in.
 
Building an agnostic package adds complexity to the data model and background processes, because donations to claim need to be decoupled from *whatever* is currently used to track donations — different objects depending on the implementation (Gift Transactions in NPC, Payments in NPSP, etc). Among other things, that requires:
 
- Multiple triggers across the objects in use.
- Duplicated data, as each eligible donation needs a corresponding "Gift Aid Donation" record, which is the one used to claim. This roughly doubles the records per claimable donation and increases data storage use.
- Batch processes to generate those "Gift Aid Donation" records retrospectively when a donor with previous donations declares Gift Aid.
 
All achievable, but probably better delivered as separate packages. See #40 and #43.
 
## How It Works
 
When a donation is saved with **Gift Aid Declared** ticked, or a supporter submits the public web form, the package records a Gift Aid Declaration {the Gift Aid Declaration history record, still to be built} and, from it, creates a **Gift Aid Coverage Period** on the related Contact, but only if the Contact has no active one. The address as declared is stored on the Gift Aid Declaration record, not on the Coverage Period, which only holds the period itself {the declarable address also stays on the Contact — confirm against the ERD}. Its Start Date defaults to four years back (the most HMRC allows), counted either in tax years (6 April) or as a rolling 48 months, as set in Custom Metadata. It stays open until an End Date and End Reason are entered; while open, it is known as an Active Gift Aid Declaration.
 
A Coverage Period is what makes a donation claimable. When an Opportunity is saved, the package checks whether its Close Date falls within an active Coverage Period on the Primary Contact. If it does, the Opportunity is linked to that Coverage Period. Only Opportunities linked to a valid Coverage Period can be included in a Gift Aid Claim; an Opportunity with no Coverage Period link is never claimed, even if Gift Aid Declared is ticked.
 
When the charity is ready to claim, staff create a **Gift Aid Claim** for a date range (typically the four years HMRC allows, though an organisation may prefer to claim only what has accrued since its last claim, such as the previous quarter). A batch links every eligible, covered and unclaimed Opportunity in that range to the Claim. The Claim is exported as a CSV for the HMRC Gateway. A donation is "claimed" when it is linked to a Claim; the claim date is read from the parent Claim, so nothing is stamped on each Opportunity. Because the batch only picks up unclaimed Opportunities, a donation already linked to a Gift Aid Claim is never included in a later claim.
 
Auxiliary reports help data cleaning and Gift Aid drives, such as "Eligible but not declared" or "Declared but not eligible". Staff use them to mass email donors asking for or confirming eligibility, and to end Coverage Periods for donors who are no longer eligible.
 
## Data Model
 
- 2026-10-20 [Original Data Model by Abdullah](https://github.com/SFDO-Community-Sprints/gift-aid/issues/29#issuecomment-6290091996)
- 2026-11-05 [Updated and downloadable version](https://github.com/user-attachments/files/34440766/Gift_Aid_Data_Model_Process_Flow.html)
- 2026-05-11 [Editable Schema (ERD) in dbdiagram.io](https://dbdiagram.io/d/Gift-Aid-Schema-6aec4ae2f1d298b57374b3d5)

<img width="1308" height="1321" alt="Screenshot 2026-12-11 at 14 11 40" src="https://github.com/user-attachments/assets/ae7c14e0-2e6c-4243-b9d1-657335bdc43b" />
 
## Process Flow
 
### 1. A declaration is captured
 
A Gift Aid Coverage Period is created against the donor (Contact) from any of these sources:
 
| Source | How it arrives | What triggers the Coverage Period |
| --- | --- | --- |
| Donation | An Opportunity is saved with Gift Aid Declared ticked, a Primary Contact and no Claimed Date | Record-triggered flow Opportunity\_Gift\_Aid\_Trigger |
| Web form | A supporter submits the public form (screen flow Gift\_Aid\_Declaration\_Form) | The screen flow itself |
| Manual | A user records a Gift Aid Declaration against the Contact (e.g. declared by phone), which then creates a Coverage Period or is ignored if an active one exists {GitHub issue to raise: users should not create Coverage Periods directly; needs the Declaration history record and a small data model change} | {To be designed: automation on the Declaration record} |
| Address received | A Contact whose address was "gone away" gets a new Mailing Street or Postal Code | Record-triggered flow Gift\_Aid\_Manage\_Postal\_Address\_Changes |
| Recurring Donation | Not built yet. Running the Donation path on instalment Opportunities would be wrong, as NPSP creates 12 of them up front; the declaration should be captured on the Recurring Donation itself {GitHub issue to raise: trigger on the Recurring Donation vs a trigger on Opportunity that only runs when the instalment number = 1} | — |
 
The donation and web form sources call one subflow, **Gift\_Aid\_Coverage\_Period\_Record\_Creation**, so the creation rules live in one place.
 
### 2. Only one active Coverage Period per donor
 
Before calling the subflow, Opportunity\_Gift\_Aid\_Trigger checks the Contact's **Gift Aid Status**. The subflow runs only when the status is not *Active*.
 
- **Active Coverage Period exists** → nothing is created. The existing period already covers the donation. Updating **Gift Aid Last Confirmation Date** on the Contact is planned (#14).
- **No active Coverage Period** → a new Gift Aid Coverage Period is created with:
  - **Declaration Date** — the Opportunity Close Date when it comes from a donation; today's date from the web form.
  - **Start Date** — left blank by the subflow. The before-save flow Gift\_Aid\_Claim\_Period\_BeforeSave fills it from the Custom Metadata rule **Start Date Calculation Rule** (*Tax Years*, the default: 6 April four tax years before the Declaration Date; *Rolling 4 Years*: 48 months before the Declaration Date). The field stays editable: override it when the donor limits the backdate, when re-declaring after a cancellation, or when importing declarations from another system.
  - **End Date / End Reason** — blank. Set when the donor is no longer a UK taxpayer, withdraws, or the address is lost.
  - **Declared Address** — Address Line 1, City and Postcode as stated by the donor at the time of declaring (HMRC requires this). Declared Name is still open (#26).
  - **Source** — Phone / Webform.
 
Known gaps: a Contact with status *Cancelled* still gets a new period created (#51); a re-declaration after a period of non-eligibility should not backdate four years (#44).
 
### 3. The Coverage Period is maintained and donations are linked
 
- **Active** (formula on the Coverage Period) is TRUE when Start Date ≤ today and End Date is blank or ≥ today. No scheduled flow is needed.
- The Contact carries two roll-ups, **Number of Active** and **Number of Ended** Coverage Periods, and the formula **Gift Aid Status**: *Cancelled* (a Cancellation Date or Reason is set) / *Active* / *Former* / *Not Declared*. Admins can adapt the formula.
- **On create** of a Coverage Period, flow Gift\_Aid\_Coverage\_Period\_AfterSave\_Create links the Contact's Opportunities whose Close Date falls between Start Date and End Date (or today when open-ended) by setting **Gift Aid Coverage Period** on each Opportunity.
- **On update**, flow Gift\_Aid\_Coverage\_Period\_AfterSave\_Update unlinks Opportunities that no longer fall in the window or no longer belong to the Contact, and links those that now do.
- **Address changes**: The current address or last known address are stored in a field called "Claimable Address", which is used in a simple report to generate the submission file. The flow `Gift_Aid_Manage_Postal_Address_Changes` runs when a Contact is created or Mailing Street or Mailing Postal Code changes. If the address is blanked, it sets **Address Gone Away Date** and ends the active Coverage Periods with End Reason *Gone Away*. When an address arrives again, it clears the date and creates a new Coverage Period starting the day after the gone-away date (ADR-006). The address is currently stored as JSON as originally was meant to be extracted by another process, but new issue #72 fetches the address to use in the claim directly from the Contact - An overseas address keeps the full address, with X as postcode.
 
### 4. Each donation is assessed for eligibility
 
On the Opportunity:
 
- **Gift Aid Declared** — the donor ticked the box for this gift.
- **Is Gift Aid Eligible** — set to TRUE by the before-save flow Opportunity\_BeforeSave\_Gift\_Aid\_Eligibilty. The flow's entry conditions hold the rules (today: Record Type = Donation or Payment Method = Bank Transfer). Admins edit the entry conditions to fit their org. Moving the rules to Custom Metadata is open (#37).
- **Gift Aid Claimed Amount** — the claimable portion when only part of the gift is eligible.
 
### 5. A claim is produced
 
When the charity is ready to claim (typically each quarter), staff create a **Gift Aid Claim** with Claim Start Date and Claim End Date. Two ways to link the donations:
 
- Tick **Auto Link Donations** before saving. The TDTM handler GiftAidClaim\_TDTM starts the batch GiftAidClaimPopulatorBatch. The batch runs again when the dates change or the box is ticked later. This needs the NPSP Trigger Handler record registered with **Asynchronous unticked** (see the README [Post-Installation Steps](https://github.com/SFDO-Community-Sprints/gift-aid#post-installation-steps)).
- Leave it unticked and press the **Link Donations** quick action on the record once the dates are checked. Same batch, on demand. Use this when you do not want the system updating thousands of Opportunities unexpectedly.
 
The batch links every Opportunity where:
 
1. **Is Gift Aid Eligible** = TRUE, **and**
2. **Gift Aid Coverage Period** is set (the gift falls in a declaration window), **and**
3. the Primary Contact has a Mailing Street and Postal Code, **and**
4. **Gift Aid Claim** is blank (not yet linked to a claim), **and**
5. Close Date falls between Claim Start Date and Claim End Date.
 
Point 2 is what makes backdating work: a Coverage Period created today with a Start Date four tax years back links the donor's earlier, unclaimed gifts, and the next Claim picks them up.
 
Linking runs as a batch job, so large claims (6K–10K rows per quarter in some organisations) take a few minutes. HMRC accepts a maximum of 1,000 rows per schedule.
 
The Claim's gifts are exported with the report type **GA Claims with Gifts** as a CSV in the HMRC schedule layout and uploaded to the charity's HMRC Gateway (#16).
 
Known gaps: the batch never unlinks Opportunities that fall out of range when the Claim dates change (#54); Line Count, Total Donations Amount and Expected Gift Aid are not calculated (#52); donations claimed by a third party (e.g. an agent such as Enthuse) have no way to be excluded yet (#53).
 
### 6. The claim is stamped back
 
After submission, staff set the Claim's **Status** to *Submitted*, **Submitted On** and **HMRC Submission Reference**. Nothing is stamped on the Opportunities: a donation is claimed when its **Gift Aid Claim** lookup is set, and the claim date is read from the parent Claim. Locking the Claim dates once submitted is part of #54.
 
## Process Modelling
 
### Process Flow Diagram
 
Dashed boxes are planned, not built. Mermaid source for the wiki:
 
```mermaid
flowchart TD
    A[Donation with GA ticked] --> D[Coverage Period subflow]
    B[Recurring Donation with GA ticked] -.-> D
    C[Public web form] --> D
    D -.->|active period exists| E[Update Last Confirmation Date<br/>on Contact]
    D -->|none active| F[Create Coverage Period<br/>Start = 4 years back, tax years or rolling<br/>per Custom Metadata]
    M[Manual entry by staff] --> F
    F --> L[Link Opportunities whose Close Date<br/>falls in the Coverage Period]
    H[Opportunity saved<br/>isGiftAidEligible set] -.-> L
    L --> K[Create Gift Aid Claim<br/>Auto Link Donations ticked<br/>or Link Donations action]
    K --> N[Batch links claimable Opportunities]
    N -.-> O[Calculate Line Count and totals]
    N --> J[Export HMRC schedule CSV<br/>and submit on Gateway]
    J --> S[Record Status, Submitted On<br/>and HMRC reference]
    X[Donor no longer eligible<br/>or address gone away] --> Y[Set End Date and End Reason<br/>on Coverage Period]
    Y --> Z[Unlink Opportunities<br/>after the End Date]
    style B stroke-dasharray: 5 5
    style E stroke-dasharray: 5 5
    style H stroke-dasharray: 5 5
    style O stroke-dasharray: 5 5
```
 
### BPMN
 
<img width="2106" height="1063" alt="Screenshot 2026-12-11 at 14 16 30" src="https://github.com/user-attachments/assets/b48f8848-c8d0-40e5-887a-523250c48b4c"/>

BPMN image from [BPMN Sketch Miner](https://www.bpmn-sketch-miner.ai/index.html#EYBwNgdgXAbgjAKALRIQegwAgOIEsBmALpgIK4AmmAphOUoQPZI2UgBODAxlQM48KZ0WALIBDXBEwhRhABZRM5BhBm5lmAO645OAsTKVCuTgGsq5ADSYIDTKM5GYVTAGEGTtqIDmzgApU2NXIEABFlBjYFAAo8Jx5FZVV1LR08IlIKTCNTcwBKIQAhKnwIqiQeUSdMfDAGDUweKkJ43B40wgMAUTBcL1xgMCoEAGVRQZ4Stm4FUaqAeRAQCMIAVwhtAE9NbVlddINMEKpOMFE2cwQAJTXXdwDvPwCghpXgGrqEEgdcKrcPB8w-kCDEo6jcEEI9kIAH4EAA5BhCYaQtjEEIyKgKEorNiYDZUM7xYD2ExWSEADzxBLY8QimA4YB6EC8mCiLhWPEYAFtMMImqJyDJRPSVoN8i5zhjbv8fICniDtjpyMdTudKALyOc+EJLscInRCIEvD41dVavUwXdPLKgUEEAAZCQmTALJaotbaXC8TSyBiNVy1f3owjOfBjMAtSTCv73G3y4IuWRnTaYZGifD4aJGLkBTCdWiYBj4TAncQ8kDx-IYEgrRiYR0QZ1hFRGZTxbJmSyF3ENpuJVsQeIARxWxmdULUEAQEoJIb2+kyLlOuB5kyysmcpZXUnjQm6vX6gysTM7WVs0atANtCtEBZsxHxxC3OeCo3Gk2m9adJeXXNEA2cV1lg9IxvTrORnCXMshDESk4AsAAGJD6TqeIK1xAAJYRLhcBpOA3chRSGRNk0ILY0wzBROnJN1iCg7dRHiLCcLwgiiNcYYADURleLltFY8x2PUZjcOwDENFEDYEBE6J6J5c5uB+PJpyTQIyNTSFKMwXVOH1DSZA5Kxhl47QQ0oOYowLET6WKAIaG4BAombJJBx-MtlMEDA0EOcJcTGSVyC2JN4lvOxvl+S842BYIADo4s+cLIMix5osLSRwUhBxYQATV4IRfFOCAIHMBQVhAQU53tRi6OUfBcDYP8B0OKVLQhKEHW-ID3XWUD4g0X1-SXP1nGDUNw0jOxpVjFK7TimKBCEby5gg3EeAYHFuH4ZsImiYzgD45p5wySgNCoYBqgiLl8jfXgP0xbSbhja0ZoVHhXneDQEDmhaSLU8jNMzVlttxZVSy1TBgC2EBfWKqwqD-XAwG7KRRHQ8VJTnJ6r3jTA-wgFZwykm6JgiT9exdRZgJ6r0+oGyDAxGqUw0ZCaLxlF7YvizysGBhpGBAIkqAkFkqB6PoANCXzogRIw6u9GxMFqZlc2FABVABpLJRBoySAnFVSUwowHhiaPMC1GuwC3zShdUY9RLXZuVopGMZbtJ+7VYgE8KdokCabsIhcwgs3KFGxysai54WA8xbSHITVeHiLxlGcUQJKk37DYB6JfD9YhzlWNhiq7DUtXic4uTuSh8A4HkMqha7XZJqZ7pN-R47LnAU9IdPmpDBBrbCxwksd69yD6nYbLtyRsG7kh0-D5Knaj2g8iAA)

<details>
<summary>*Use this text to edit:</summary>

```text
/// Gift Aid end-to-end process
 
/// Main path: donation with Gift Aid ticked, no active Coverage Period
Donor: (Gives donation with Gift Aid ticked)
//Before-save flow sets isGiftAidEligible
Salesforce: Save Opportunity with Gift Aid Declared
Run Coverage Period subflow
Active Coverage Period on Contact?
No
//Start Date: four years back, tax years or rolling (Custom Metadata rule)
Create Coverage Period with declared address
//Record-triggered flow on Coverage Period
Link Opportunities whose Close Date falls in a Coverage Period
Charity Staff: (timer End of claim period)
//Auto Link Donations ticked, or Link Donations quick action
Create Gift Aid Claim for the claim period
//Eligible, linked to a Coverage Period and not yet claimed
Salesforce: Link claimable Opportunities to the Claim
//Max 1,000 rows per HMRC schedule
Charity Staff: Export Claim as HMRC schedule CSV
Submit schedule on HMRC Gateway
HMRC: (Claim received)
Charity Staff: Record Status, Submitted On and HMRC reference
(Donations claimed)
 
/// Donor already has an active Coverage Period
...
Active Coverage Period on Contact?
Yes
//Planned: update Last Confirmation Date on Contact
Link Opportunities whose Close Date falls in a Coverage Period
...
 
/// Other sources
Donor: (Submits Gift Aid web form)
Salesforce: Run Coverage Period subflow
...
 
Charity Staff: (Donor declares by phone, email or paper)
Create Coverage Period manually
Salesforce: Link Opportunities whose Close Date falls in a Coverage Period
...
 
/// Donor stops being eligible
Donor: (Notifies no longer a UK taxpayer)
Charity Staff: Set End Date and End Reason on Coverage Period
Salesforce: Unlink Opportunities after the End Date
(Coverage Period ended)
 
/// Address gone away
Charity Staff: (Post returned, address removed from Contact)
Salesforce: Set Address Gone Away Date
End active Coverage Periods with reason Gone Away
(Coverage Period ended)
```

</details>
 
## HMRC Open Questions
 
- **New address after a gone-away is a non-UK address.** The package creates a new Coverage Period starting the day after the gone-away date (ADR-006). What happens if the new address is outside the UK?
 
## HMRC FAQs
 
- **Gift Aid Declaration from couples or joint accounts.** A donation is eligible as long as one of the account holders is Gift Aid eligible and there is no evidence the donation has been given by the non-eligible other half. If both are eligible, the donation is eligible. Ref. Chapter 3.32 Donations from joint bank accounts.
- **Gift Aid Declaration covering period.** A declaration can cover a specific donation, 4 years of past donations and/or future donations. The description text in the declaration checkbox must specify the type of declaration made. The charity needs to provide evidence linking each donation to a declaration.
- **Claiming on an ended declaration.** A donor might end their declaration due to change of address, or any other reason. Donations that happened under that declaration are still claimable. Similarly, an active declaration can become void, and only linked donations should become ineligible, not all. For these reasons, donations are linked to individual Coverage Periods.
 
## ADR - Architectural Decision Records

<details>
<summary><b>ADR-001 — Store the declared Address on the Gift Aid Coverage Period</b></summary>

Status: Accepted, Oct 2026

Context: HMRC requires the donor's name and address as they were when the declaration was made. The Contact only holds the current values, which change over time (name changes, house moves, address removed when post is returned). Reading them from the Contact at claim time means looking them up in NPSP address history when the current address is gone.

Options considered: read from the Contact at claim time; read from NPSP Address history; copy onto the Coverage Period.

Decision: The Gift Aid Coverage Period stores the declared Address Line 1, City and Postcode at the time of the declaration, copied from the source (donation, web form or manual entry). Declared Name is not stored yet (#26).

Consequences: The Coverage Period stays a valid audit record on its own, even if the Contact changes. The fields duplicate Contact data by design and are not kept in sync.

Related issues: #13, #26

</details>

<details>
<summary><b>ADR-002 — Opportunity is the Gift Aid Donation record</b></summary>

Status: Accepted, Oct 2026

Context: Claimable donations could be tracked on a separate custom object, on a mirrored Opportunity with its own Record Type, or on the donation Opportunity itself.

Options considered: separate Gift Aid Donation object; mirrored Opportunity Record Type; fields on the Opportunity.

Decision: All Gift Aid fields live on the Opportunity. No separate record is created.

Consequences: No duplicated records or sync batches, and claims work with standard reports. The package is tied to the NPSP Opportunity model; other donation objects (Payments, NPC Gift Transactions) will need a separate, decoupled package (#40, #43).

Related issues: #16, #20, #40, #43

</details>

<details>
<summary><b>ADR-003 — Link each Opportunity to the Coverage Period that covers its Close Date</b></summary>

Status: Accepted, Oct 2026

Context: Coverage Periods have different Start and End Dates (ended periods, periods started later than four years back), and a Contact can have several ended periods and one active. Finding which donations fall inside those windows was manual work, and the donations then had to be added to the claim by hand.

Options considered: filter the claim on the Contact's Start/End roll-ups; a separate "Gift Aid Donation" object; a lookup on the Opportunity.

Decision: A lookup on the Opportunity (GiftAidCoveragePeriod__c) points to the Coverage Period whose dates cover its Close Date. Only linked Opportunities can be claimed. Linking runs from record-triggered flows on the Coverage Period (create and update). A Custom Metadata switch for immediate / batch linking is planned, not built.

Consequences: Ended periods and gaps are handled automatically, and each claimed donation has an auditable link to its declaration. Creating a Coverage Period can update many Opportunities at once; the flows update in bulk, and a batch mode is still open for large orgs. Contact Start/End roll-ups are removed (ADR-004).

Related issues: #13, #15, #17, #20, #34

</details>

<details>
<summary><b>ADR-004 — Deprecate the Contact roll-ups of Start/End Date</b></summary>

Status: Accepted, Oct 2026

Context: Filtering claims on the Contact's Gift Aid Start/End Date assumed one continuous window per donor. It fails when a donor has an ended period and a new one with a gap, and when a period started later than four years back.

Options considered: keep the roll-ups and handle gaps manually; keep the roll-ups and add exception reports; drop them.

Decision: Contact.Gift_Aid_Start_Date__c and Contact.Gift_Aid_End_Date__c are removed. The Contact keeps only counts (Number of Active / Ended Coverage Periods) and the Gift Aid Status formula. The Opportunity's Coverage Period lookup is the source of truth for claims.

Consequences: Reports filter on the Opportunity lookup, not on Contact dates. Installers upgrading from 0.1.0.x lose the two Contact fields.

Related issues: #13, #20, #28

</details>

<details>
<summary><b>ADR-005 — Gift Aid Claim is the parent of claimed Opportunities; no claimed date per Opportunity</b></summary>

Status: Accepted, Oct 2026

Context: After a submission the exported Opportunities had to be stamped as claimed to avoid re-claiming. Some organisations export 6K–10K rows per quarter, so a report plus a mass update was slow and error-prone.

Options considered: report export plus a file-upload LWC to mass update the Claimed Date; a parent Claim record with a batch job that links the Opportunities.

Decision: A Gift Aid Claim record groups the donations of one HMRC submission. Opportunities link to it through a lookup set by a reusable batch (GiftAidClaimPopulatorBatch), called from a TDTM trigger when Auto Link Donations is ticked or from the Link Donations quick action. The claim date is read from the parent Claim; nothing is stamped on each Opportunity.

Consequences: Claims are auditable records with their own status, totals and HMRC reference. Donations claimed outside the package (agents, previous systems) need a way to be represented (#53). Date changes on a Claim after linking need handling (#54).

Related issues: #24, #30, #52, #53, #54

</details>

<details>
<summary><b>ADR-006 — A gone-away address ends the Coverage Period; the new period starts the day after</b></summary>

Status: Accepted, Dec 2026

Context: When post comes back "gone away", the charity no longer holds the donor's home address. HMRC says a change of address does not invalidate a declaration, but a declaration is invalid if the charity cannot get the donor's details (Chapter 3.9.2). Donations received before a declaration ends still qualify (Chapter 3.8.2). Donations made before the address was lost can be claimed with the last known address. Later donations cannot be claimed until a new address is known.

Options considered: keep the period open and hold donations at claim time (linking would also have to read the Address Gone Away Date to find donations in the gap); end the period and reopen the same period when an address arrives; end the period and create a new period when an address arrives.

Decision: When the Contact's address is removed, flow Gift_Aid_Manage_Postal_Address_Changes sets the Address Gone Away Date and ends the active Coverage Period on that date with End Reason Gone Away. When a new address arrives, the flow creates a new Coverage Period that starts the day after the gone-away date, so donations in the gap are covered. Claims use the Gift Aid Claimable Address: the current address, or the last known address when the current one is empty.

Consequences: Linking reads only Coverage Period dates and needs no other check. A single period could cover the same donations, but the package keeps two periods on purpose for auditing: the ended period shows when the last known address applied and when it was lost, and the new period shows when the new address arrived. Donations before the gone-away date are claimed with the last known address. Donations in the gap wait until the new period exists. HMRC does not say whether gap donations qualify once the address is found again; sending the donor a written statement at the new address, with 30 days to cancel (Chapter 3.8.1), is the safe route.

Related issues: #13, #27, #38, #57, #59

</details>

<details>
<summary><b>ADR-007 — Stop mass updating Opps that cascade into custom NPSP and DLRS triggers generating backlog of items</b></summary>
Mass updating Opportunities for every Gift Aid change (new declaration or date change, new/updated Gift Aid Claims, Claimed By or data migrations), forces to run all triggers in Opportunities such as NPSP, DLRS and custom triggers, where some of them will create scheduled items cluttering the system. To run this association at run time using with an LWC or junction object is data needs to be store permanently in the system (like Claimed Date).
</details>
 
## Installation Steps
 
### Package Installation Link
 
The package is delivered as an **unlocked package (2GP)** so it can be upgraded in place. The install link is published in the repository [README](https://github.com/SFDO-Community-Sprints/gift-aid#installation) once each version is released.
 
### Post-Installation Steps
 
The post-installation checklist is versioned with the package, so it lives in the repository README: [Post-Installation Steps](https://github.com/SFDO-Community-Sprints/gift-aid#post-installation-steps). It covers the permission set, registering the NPSP trigger handler, page setup, the Gift Aid Claims tab, the eligibility rules to review and the reports.
 
## Dependencies (List of Components)
 
### Objects
 
| Object | Purpose |
| --- | --- |
| Contact | Donor-level Gift Aid status, cancellation and claimable address. |
| Opportunity | Donation-level Gift Aid flags, eligibility, coverage period and claim links. |
| Recurring Donations | When used by NPSP, parent object of Opportunity instalments. |
| GiftAidCoveragePeriod\_\_c | Holds the declarations' eligibility timeline. Replaces Gift Aid Declaration. |
| GiftAidClaim\_\_c | The claim submitted to HMRC. Linked Opportunities are its donations. |
| GACP\_Custom\_Settings\_\_mdt | Custom Metadata Type. Package configuration (see Configuration). |
| Gift\_Aid\_Bypass\_Setting\_\_c | Hierarchy Custom Setting. Bypasses automation per org, profile or user. |
 
### Fields: Contact (or Person Account)
 
| Field | Data Type | Notes / Automation |
| --- | --- | --- |
| Active\_GACP\_\_c | Formula (Checkbox) | TRUE when NumberOfActiveGiftAidClaimPeriods\_\_c > 0. Handy for reports. |
| AddressGoneAwayDate\_\_c | Date | Date the charity learnt the donor no longer lives at the address. Set and cleared by flows. |
| Gift\_Aid\_Cancellation\_Date\_\_c | Date | Date this Contact stops being eligible. |
| Gift\_Aid\_Cancellation\_Reason\_\_c | Picklist | Deceased / Non Tax Payer / Retired / Unknown/Other. |
| GiftAidClaimableAddress\_\_c | Text Area | Current postal address, or last known address if current is empty. Used in claims. Superseded by #72 |
| GiftAidLastConfirmationDate\_\_c | Date | Last declaration or confirmation date. HMRC recommends re-confirming every 2 years. Not yet written by automation (#14). |
| Gift\_Aid\_Status\_\_c | Formula (Text) | Cancelled / Active / Former / Not Declared, from the Coverage Period counts and Cancellation fields. Admin-customisable. |
| NumberOfActiveGiftAidClaimPeriods\_\_c | Roll-Up Summary | COUNT of Coverage Periods with no End Date. |
| NumberOfEndedGiftAidClaimPeriods\_\_c | Roll-Up Summary | COUNT of Coverage Periods with an End Date. |
 
### Fields: Opportunity
 
| Field | Data Type | Notes / Automation |
| --- | --- | --- |
| npsp\_\_Primary\_Contact\_\_c | Lookup | Standard NPSP field. |
| CloseDate | Date | Standard field. |
| Amount | Currency | Standard field. |
| Gift\_Aid\_Declared\_\_c | Checkbox | Donor ticked Gift Aid on this gift. Triggers the Gift Aid process. |
| isGiftAidEligible\_\_c | Checkbox | Donation-level eligibility. Set by flow Opportunity\_BeforeSave\_Gift\_Aid\_Eligibilty. |
| Payment\_Method\_\_c | Picklist | Cash / Bank Transfer / Cheque. Read by the eligibility flow. |
| GiftAidCoveragePeriod\_\_c | Lookup | The Coverage Period whose dates contain CloseDate. Set by the Coverage Period flows. No link = not claimable. |
| GiftAidClaim\_\_c | Lookup | The Claim this gift was exported in. Set by GiftAidClaimPopulatorBatch. Blank = not yet claimed. |
| Gift\_Aid\_Claimed\_Amount\_\_c | Currency | Amount submitted to HMRC. Lower than Amount when only part of the gift is eligible. |
| Gift\_Aid\_Claimed\_Date\_\_c | Date | No longer stamped by the package (ADR-005). Read the parent Claim's SubmittedOn\_\_c instead. Kept for donations claimed by a third party (#53). |
| Adjusted\_in\_Claim\_\_c | Lookup | The Claim in which this gift was adjusted. |
| Adjustment\_Reason\_\_c | Picklist | Why the gift was adjusted. Values are placeholders (TBC). |
| Tax\_\_c | Currency | Label: Tax Over-Claimed. Tax over-claimed on this gift. |
 
### Fields: Gift Aid Coverage Period (GiftAidCoveragePeriod\_\_c)
 
Replaces the Gift Aid Declaration object.
 
| Field | Data Type | Notes / Automation |
| --- | --- | --- |
| Name | Auto Number | Coverage Period ID. Display format {...}. |
| Contact\_\_c | Master-Detail(Contact) | The donor this period belongs to. Drives the Contact roll-ups and sharing. |
| StartDate\_\_c | Date | First day covered. When blank, set from DeclarationDate\_\_c by the Custom Metadata rule: Tax Years (6 April four tax years back) or Rolling 4 Years (48 months back). |
| EndDate\_\_c | Date | Last day covered. Blank = open-ended. Set on cancellation or ineligibility. |
| EndReason\_\_c | Picklist | Why the period ended. Global value set Reason: Change Of Circumstances / Duplicate GAD / Gone Away / Has Duplicate Commitments / Invalid Declaration / Joint record / No Valid Address / Restricted to Single Gift / Set up in error / Withdrawn by Donor. |
| ActiveFormula\_\_c | Formula (Checkbox) | StartDate\_\_c <= TODAY() and (EndDate\_\_c blank or >= TODAY()). |
| DeclarationDate\_\_c | Date | Date the donor declared (gift Close Date, or today for the web form). |
| Source\_\_c | Picklist | Phone / Webform. |
| AddressLine1\_\_c | Text(255) | Declared address. |
| AddressCity\_\_c | Text(255) | As above. |
| AddressPostCode\_\_c | Text(255) | As above. Goes on the HMRC schedule. |
 
### Fields: Gift Aid Claim (GiftAidClaim\_\_c)
 
| Field | Data Type | Notes / Automation |
| --- | --- | --- |
| Name | Auto Number | Gift Aid Claim Name. Display format {...}. |
| Status\_\_c | Picklist | In Progress / Submitted. Exported / Paid to be added (#12 {or new issue}). |
| ClaimStartDate\_\_c | Date | First Close Date the claim covers. Required for Auto Link Donations. |
| ClaimEndDate\_\_c | Date | Last Close Date the claim covers. Blank = today. |
| AutoLinkDonations\_\_c | Checkbox | When ticked, the TDTM handler runs GiftAidClaimPopulatorBatch on save and when the dates change. |
| LineCount\_\_c | Number(18, 0) | Number of linked Opportunities. Not yet calculated (#52). HMRC accepts max 1,000 per schedule. |
| TotalDonationsAmount\_\_c | Currency(16, 2) | Sum of Gift\_Aid\_Claimed\_Amount\_\_c across linked Opportunities. Not yet calculated (#52). |
| ExpectedGiftAid\_\_c | Currency(16, 2) | Tax expected back: TotalDonationsAmount\_\_c x 25%. Not yet calculated (#52). Stored, not formula, so it survives rate changes. |
| OverclaimAdjustment\_\_c | Currency(16, 2) | Tax over-claimed in earlier claims, deducted from this one. Goes in HMRC Box 2. |
| AdjustmentExplanation\_\_c | Long Text Area(20000) | Explanation HMRC asks for when Box 2 is filled. HMRC form allows 350 characters; keep within that. |
| SubmittedOn\_\_c | Date | Date the schedule was sent to HMRC. The claim date of every linked Opportunity. |
| HMRCSubmissionReference\_\_c | Text(50) | Reference from the HMRC acknowledgment page. |
 
### Configuration
 
| Component | Type | Field / Record | Notes |
| --- | --- | --- | --- |
| GACP\_Custom\_Settings\_\_mdt | Custom Metadata Type | Start\_Date\_Calculation\_Rule\_\_c | Tax Years (default, 6 April four tax years back) / Rolling 4 Years (48 months back). Sets how far back a Coverage Period starts. |
| GACP\_Custom\_Settings\_\_mdt | Custom Metadata Record | Start\_Date | Default record read by the Coverage Period flows. |
| Gift\_Aid\_Bypass\_Setting\_\_c | Hierarchy Custom Setting | Bypass\_All\_\_c | Bypasses all Gift Aid triggers, flows and validation rules. |
| Gift\_Aid\_Bypass\_Setting\_\_c | Hierarchy Custom Setting | Bypass\_Flows\_\_c | Bypasses Gift Aid record-triggered flows. |
| Gift\_Aid\_Bypass\_Setting\_\_c | Hierarchy Custom Setting | Bypass\_Triggers\_\_c | Bypasses Gift Aid Apex triggers. |
| Gift\_Aid\_Bypass\_Setting\_\_c | Hierarchy Custom Setting | Bypass\_Validation\_Rules\_\_c | Bypasses validation rules that read this setting. |
| npsp\_\_Trigger\_Handler\_\_c | NPSP data record | GiftAidClaim\_TDTM | Not packaged. Created post-install (see Post-Installation Steps). |
 
### Removed in the Amsterdam Sprint (Oct 2026)
 
| Component | Replaced by |
| --- | --- |
| Gift\_Aid\_Declaration\_\_c (object, tab, layout, record page, 3 flows) | GiftAidCoveragePeriod\_\_c |
| Contact.Gift\_Aid\_Start\_Date\_\_c | GiftAidCoveragePeriod\_\_c.StartDate\_\_c |
| Contact.Gift\_Aid\_End\_Date\_\_c | GiftAidCoveragePeriod\_\_c.EndDate\_\_c |
| Contact.Gift\_Aid\_Eligibility\_\_c | — |
| Opportunity.Is\_Gift\_Aid\_Eligible\_\_c | Opportunity.isGiftAidEligible\_\_c |
| Opportunity.Gift\_Aid\_Claimed\_\_c | Opportunity.GiftAidClaim\_\_c |
| Opportunity.Gift\_Aid\_Exclusion\_\_c | — |
| Opportunity.GiftAidClaimed\_Formula\_\_c | Opportunity.GiftAidClaim\_\_c |
| GiftAidClaim\_\_c.EarliestGiftDate\_\_c | GiftAidClaim\_\_c.ClaimStartDate\_\_c |
| Reports Gift Aid Claim, Eligible not declared, Ineligible with declaration | Report types (see Reports & Dashboard) |
 
### Automation
 
| Type | Name | Object | Notes / Automation |
| --- | --- | --- | --- |
| Record-Triggered Flow | Opportunity\_BeforeSave\_Gift\_Aid\_Eligibilty | Opportunity | Before save, create and update. Sets isGiftAidEligible\_\_c = TRUE when the entry conditions match (Record Type = Donation or Payment Method = Bank Transfer). Edit the entry conditions per org. |
| Record-Triggered Flow | Opportunity\_Gift\_Aid\_Trigger | Opportunity | After save, create and update. Gift\_Aid\_Declared\_\_c = TRUE, Gift\_Aid\_Claimed\_Date\_\_c blank, Primary Contact set. If the Contact's Gift\_Aid\_Status\_\_c is not Active, calls the Coverage Period subflow. |
| Auto-launched Flow (Subflow) | Gift\_Aid\_Coverage\_Period\_Record\_Creation | Gift Aid Coverage Period | Called by Opportunity\_Gift\_Aid\_Trigger and Gift\_Aid\_Declaration\_Form. Creates the Coverage Period with Declaration Date and declared address. Inputs: contactDetail, declarationDate, mailingStreet, mailingCity, mailingZipCode. |
| Record-Triggered Flow | Gift\_Aid\_Claim\_Period\_BeforeSave | Gift Aid Coverage Period | Before save, create and update. When StartDate\_\_c is blank, sets it from GACP\_Custom\_Settings\_\_mdt (Tax Years / Rolling 4 Years). |
| Record-Triggered Flow | Gift\_Aid\_Coverage\_Period\_AfterSave\_Create | Gift Aid Coverage Period | After create. Links the Contact's Opportunities whose Close Date falls between Start Date and End Date (or today when open-ended). Honours Gift\_Aid\_Bypass\_Setting\_\_c. |
| Record-Triggered Flow | Gift\_Aid\_Coverage\_Period\_AfterSave\_Update | Gift Aid Coverage Period | After update. Unlinks Opportunities outside the new window or on another Contact, links those now inside. Honours Gift\_Aid\_Bypass\_Setting\_\_c. |
| Record-Triggered Flow | Gift\_Aid\_Manage\_Postal\_Address\_Changes | Contact | After update when Mailing Street or Postal Code changes. Address blanked: sets AddressGoneAwayDate\_\_c and ends active periods with End Reason Gone Away. Address received: clears the date and creates a new period from the day after. |
| Screen Flow | Gift\_Aid\_Declaration\_Form | Contact | Public declaration form. Finds or creates the Contact, then calls the Coverage Period subflow. Screens: Gift Aid Declaration, Security Warning, Success. |
| Apex Trigger | TDTM\_GiftAidClaimTrigger | Gift Aid Claim | NPSP TDTM dispatcher trigger. Needs the npsp\_\_Trigger\_Handler\_\_c record for GiftAidClaim\_TDTM, Asynchronous unticked (with it ticked, NPSP passes old values equal to new, so date changes never re-link). |
| Apex TDTM Handler | GiftAidClaim\_TDTM, GiftAidClaim\_TDTMTest | Gift Aid Claim | After insert and update. Calls GiftAidClaimService. |
| Apex Service | GiftAidClaimService | Gift Aid Claim | When AutoLinkDonations\_\_c = TRUE and ClaimStartDate\_\_c is set, and on update when the dates change or the box is ticked later, starts GiftAidClaimPopulatorBatch. Uses GiftAidClaimBatchQueueable only when the Claim is saved inside a batch or future job. |
| Queueable Apex | GiftAidClaimBatchQueueable | Gift Aid Claim | Fallback for batch or future contexts, where a batch cannot be started directly. Starts GiftAidClaimPopulatorBatch one Claim at a time and chains the rest. |
| Batch Apex | GiftAidClaimPopulatorBatch, GiftAidClaimPopulatorBatchTest | Gift Aid Claim | Links Opportunities to the Claim: isGiftAidEligible\_\_c = TRUE, GiftAidCoveragePeriod\_\_c set, Contact has Mailing Street and Postal Code, GiftAidClaim\_\_c blank, Close Date in the Claim's range. Only adds links; never unlinks (#54). Does not calculate totals (#52). |
| Apex Service | GiftAidOpportunityService | Opportunity | Builds the batch query, filters valid addresses, matches Close Dates to Claims. Exposes executeBatchForClaim for the Link Donations quick action. |
| Apex Controller | GiftAidFieldSetController, GiftAidFieldSetControllerTest | Contact | Serves the Gift Aid Section Fields field set to the giftAidCard LWC. |
| Record-Triggered Flow | Gift\_Aid\_Claim\_After\_Save\_on\_Create\_Update | Gift Aid Claim | Rescinded, invalid draft. Still in the package directory; to be removed before the next build. |
| Record-Triggered Flow | Contact\_Flow\_After\_Save\_on\_Update, Gift\_Aid\_Remove\_Address\_Gone\_Away\_Date\_when\_address\_is\_received | Contact | Obsolete. Replaced by Gift\_Aid\_Manage\_Postal\_Address\_Changes. To be removed before the next build. |
 
Post-install scripts (not packaged): `scripts/apex/registerTriggerHandlers.apex` and `scripts/data/npsp__Trigger_Handler__c.csv` register the TDTM handler. Add one entry per future handler.
 
### UI
 
| Type | Name | Object / Context | Notes |
| --- | --- | --- | --- |
| LWC | giftAidCard (Contact Gift Aid Summary) | Contact record page | Shows the fields in the Gift Aid Section Fields field set: status, active and ended period counts, claimable address, cancellation date and reason. Enhancements in #48 (PR #50). |
| LWC | linkDonationsAction | Gift Aid Claim | Behind the Link Donations quick action. Calls GiftAidOpportunityService.executeBatchForClaim. |
| Quick Action | GiftAidClaim\_\_c.LinkDonations | Gift Aid Claim | Link Donations. Runs the populator batch for the current Claim on demand. |
| Custom Tab | GiftAidClaim\_\_c | Gift Aid Claim | Gift Aid Claims tab. Add it to your app. A configuration app or tab is open (#41). |
| Lightning Page | Contact\_Record\_Page | Contact | Reference record page with the giftAidCard and the Coverage Periods related list. |
| Lightning Page | Opportunity\_Record\_Page | Opportunity | Reference record page with the Gift Aid fields. |
| Field Set | Contact.GiftAidSectionFields | Contact | Gift Aid Section Fields. Drives what giftAidCard displays. |
| Page Layout | Gift Aid Claim Layout | Gift Aid Claim | Record detail layout. Review pending (#52). |
| Page Layout | Gift Aid Coverage Period Layout | Gift Aid Coverage Period | Record detail layout. |
| Page Layout | GAD Custom Setting Layout | GACP\_Custom\_Settings\_\_mdt | Custom Metadata record layout. |
| Report Type | Opps\_GiftAid\_Contact | Opportunity | Opportunities with Gift Aid Contact. Opportunities linked to the Contact's Gift Aid fields. |
| Report Type | GA\_Claims\_with\_Gifts | Gift Aid Claim | GA Claims with Gifts. Claims with their linked Opportunities, for the HMRC export. |
| Global Value Set | Reason | Gift Aid Coverage Period | End Reason values. Shared so other objects can reuse them. |
| Permission Set | Gift\_Aid\_Management | All | Gift Aid Management. A single and simple permission set to allow access to Objects, fields, Gift Aid Claims tab and Apex classes for staff who manage declarations and claims. It can be expanded into multiple PS in future (eg. Manager, ability to delete GAD, etc) |
| Unpackaged | Contact Layout, Opportunity Layout | Contact, Opportunity | Reference classic layouts in `unpackaged/`. Not installed with the package. |
| Unpackaged | Gift\_Aid\_Declaration\_Form site, network, guest profile | Experience Cloud | Reference site configuration in `unpackaged/`. Not installed with the package (#21). |
 
## Reports & Dashboard
 
The package ships two report types. The reports are rebuilt per org until they are packaged (#16, #17, #11):
 
- **HMRC schedule export** — report type GA Claims with Gifts, filtered on one Claim. Columns in the HMRC schedule order: donor title, first name, last name, house name or number, postcode, aggregated donations, sponsored event, donation date, amount. Aggregated donations configuration is open (#39).
- **Due to claim** — report type Opportunities with Gift Aid Contact: Is Gift Aid Eligible = TRUE, Gift Aid Coverage Period not blank, Gift Aid Claim blank.
- **Eligible but not declared** — Contacts with Gift Aid Status = Not Declared and a UK address, to prompt a declaration.
- **Declared but not eligible** — Opportunities with Gift Aid Declared = TRUE and Is Gift Aid Eligible = FALSE, or Contacts with an active Coverage Period and no address (#17).
- **Previous ended declaration** — Contacts with Gift Aid Status = Former, to ask for a new declaration (#11).
- **Re-confirmation due** — Contacts whose Gift Aid Last Confirmation Date is older than 2 years (#14).
- Dashboard linking to "due to claim" Opportunities.
 
## Experience Cloud
 
- Public Gift Aid Declaration form (demo): <https://orgfarm-740c648d11-dev-ed.develop.my.site.com/GiftAid>
 
## Roadmap
 
1. **Finalise the installable package** — in progress. Beta versions 0.1.0.1 and 0.1.0.2 exist; the first version built from `main` after the Amsterdam sprint is pending (#7).
2. **Create a 1-4-All (agnostic) solution** — modular packages for each NPSP/NPC implementation type, with Gift Aid records decoupled into their own object (#40, #43).
3. ~~Triggers to start the Gift Aid process after a declaration is made.~~ Done (record-triggered flows).
4. Track Donation eligibility — done as a before-save flow; dynamic, admin-customisable criteria still open (#37).
5. Track Donor eligibility — status formula done; declared-but-not-eligible and eligible-but-not-declared reports open (#11, #17).
6. ~~Store Gift Aid Donations and Gift Aid Claims.~~ Done (Gift Aid Claim object, ADR-005).
7. Export Gift Aid Donations for the HMRC claim — report type done; claim tracking (Submitted, Accepted, Paid) open (#16).
8. ~~Submit Gift Aid Declarations from an external form.~~ Done (Gift\_Aid\_Declaration\_Form); instructions open (#21).
9. Reports on Gift Aid claims revenue (#16, #17).
10. Gift Aid App or Tab — a centralised place for the package (modify eligibility, etc.) (#41).
11. Public documentation (#33).
 
## Next Steps
 
- Add a warning and disclaimer screen component in the Experience Site screen flow about not querying data and exposing it publicly — best practice is to DML into a staging object.
- Replace Record-Triggered Flows with Apex Triggers under the TDTM framework, allowing management from the UX (check for AFNC). The handler only needs the triggering record Id.
- Move Gift Aid recording into a separate object for an agnostic solution with NPSP (Opportunities or Payments) or AFNC (Gift Donations) — e.g. a \[Gift Aid Claim\] child object of whatever tracks donations (#40, #43).
- Handle Person Accounts.
- Enable external partners to collaborate by handling the claim-submission part of the process; record donations claimed by a third party (#53).
- Link new Opportunities to an existing Coverage Period on creation (#34).
- Calculate Line Count, Total Donations Amount and Expected Gift Aid on the Claim (#52); unlink or lock when Claim dates change (#54).
- Update Gift Aid Last Confirmation Date on the Contact when a donor re-declares, and trace declaration history (#14).
- Handle re-declarations after a period of non-eligibility and the Cancelled status (#44, #51).
- Automatically close a Coverage Period when the donor is deceased (#12).
- Produce the declaration as a PDF (#42).
- Gift Aid experts: investigate declaration start dates, and whether a supporter can have multiple declarations in different time periods (or the latest one overlapping a previously closed declaration).
- Custom Metadata switch for immediate vs batch linking of Opportunities to Coverage Periods, for large orgs.
 
## How to contribute

There are different ways to contribute, sign-up to next Sprint in the [Upcoming Events](https://sfdo-community-sprints.github.io/docs/sprints/) page and join the group. You can bring your ideas and insights into discussion or get hands-on and deliver any of the issues from the [Sprint Ready List](https://github.com/SFDO-Community-Sprints/gift-aid/issues/views/MDQ6VmlldzQxOTQz). We use labels to help identifying contribution skills (eg. Apex, Declarative, Documentation, etc)

### How we organise issues

Types:
- **Features** are our top-level requirements, what other teams call epics. A Feature says what a charity must be able to do, for example "Link donations to a valid Coverage Period". Nobody works on a Feature directly: its sub-issues deliver it, and it closes when they are all closed.
- **Tasks** are the pieces of work. To contribute, pick a Task in **To Do** on the project board, assign it to yourself and move it to **In Progress**.
- **Bugs** are problems in something already delivered. Pick them up like Tasks.

Status:
- **Draft** holds issues whose requirement or design is not agreed yet. The label `help wanted` marks the ones that need input from outside the team, such as a Gift Aid expert or a charity.
- **Backlog** holds agreed work we are not doing now, usually because it waits for another issue.
- **In Review** means part of the issue is delivered and waits to be checked or finished. 

- **Milestones** group the issues that go into the next package version or a big change.
 
Although the project is still WIP (Work in Progress), you can install the initial version of the package and test! Setup instructions for contributors are in the [README](https://github.com/SFDO-Community-Sprints/gift-aid#how-to-contribute).
 
For feedback, improvements, or anything else, raise an issue: <https://github.com/SFDO-Community-Sprints/gift-aid/issues>
 