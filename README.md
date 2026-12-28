# 🎫 Run a ServiceNow Incident Lifecycle

![ServiceNow](https://img.shields.io/badge/ServiceNow-293E40?style=for-the-badge&logo=servicenow&logoColor=62D84E)
![ITSM](https://img.shields.io/badge/ITSM-Incident_Management-0F6CBD?style=for-the-badge)
![Knowledge](https://img.shields.io/badge/Knowledge-Management-2E9E6A?style=for-the-badge)

**Author:** Paril Chaudhary · **Estimated Time:** 1 to 2 hours · **Completed:** December 2026

<!-- Optional: add a video walkthrough link here if you record one -->

## 📋 Table of Contents
- [Objective](#-objective)
- [Architecture Diagram](#-architecture-diagram)
- [Prerequisites](#-prerequisites)
- [Record Names](#-record-names)
- [Step-by-Step Instructions](#-step-by-step-instructions)
  - [Phase 1: Create the Tier 1 and Tier 2 Assignment Groups](#phase-1-create-the-tier-1-and-tier-2-assignment-groups)
  - [Phase 2: Log an Under-Prioritized Payroll Incident](#phase-2-log-an-under-prioritized-payroll-incident)
  - [Phase 3: Triage and Assign Tier 1 Ownership](#phase-3-triage-and-assign-tier-1-ownership)
  - [Phase 4: Escalate to Tier 2 with an Evidence-Rich Handoff](#phase-4-escalate-to-tier-2-with-an-evidence-rich-handoff)
  - [Phase 5: Resolve the Incident and Check the SLAs](#phase-5-resolve-the-incident-and-check-the-slas)
  - [Phase 6: Publish a Knowledge Article](#phase-6-publish-a-knowledge-article)
- [Extension: Resolve a Repeat Issue at Tier 1](#extension-resolve-a-repeat-issue-at-tier-1)
- [Production Notes](#-production-notes)
- [Troubleshooting](#-troubleshooting)
- [Key Concepts](#-key-concepts)
- [Completion Checklist](#-completion-checklist)
- [Next Steps](#-next-steps)

---

## 🎯 Objective
Run one IT incident through its full lifecycle in a ServiceNow Personal Developer Instance (PDI): log it, correct its priority, give it an owner, escalate it from Tier 1 to Tier 2 with clear evidence, resolve it, and turn the fix into a knowledge article that Tier 1 can reuse.

By the end you will have:
- Two assignment groups: a **Tier 1 Service Desk** and a **Tier 2 Network Support** queue
- An incident logged with a deliberately wrong priority and **no owner**
- That priority corrected from **4 - Low** to **2 - High** using impact and urgency
- An escalation from Tier 1 to Tier 2 with **work notes** for the team and **customer comments** for the user
- A resolved incident with a resolution code, resolution notes and the right **SLA** attached
- A published **knowledge article**, and a repeat incident resolved at Tier 1 with it

> **Why a clean incident history matters:** it helps teams track and resolve issues quickly, reuse past solutions, keep communication clear, and prove they are meeting their service targets.

## 🏗️ Architecture Diagram

![Incident lifecycle: two assignment groups, INC0010001 moving from logged to triaged, Tier 1 checks, escalation and resolution, with the SLA change and the published knowledge article](09-architecture.png)

**How to read it:** (1) The incident is logged at Priority 4 - Low with no group or owner. (2) Triage corrects impact and urgency and gives it to the Service Desk. (3) Tier 1 runs its checks and records them in work notes. (4) The Service Desk escalates to Network Support. (5) Tier 2 resolves it, and the fix is published as a knowledge article. Triage also swaps the SLA from the 2-day target to the 8-hour target.

## ✅ Prerequisites
- [x] A ServiceNow Personal Developer Instance (free from the ServiceNow Developer site)
- [x] Signed in as an admin (this run used **System Administrator**)

## ⚙️ Record Names
* **Tier 1 group:** `Lab03 Service Desk`, described as *Tier 1 ownership, triage, communication, and knowledge reuse*
* **Tier 2 group:** `Lab03 Network Support`, described as *Tier 2 VPN and network escalation queue*
* **First incident:** `INC0010001`, *Payroll team cannot connect to VPN before payroll cutoff*
* **Knowledge article:** `KB0010001`, *Restore VPN access after a password change*
* **Repeat incident:** `INC0010002`, *Single employee cannot connect to VPN after password change*

> In a PDI one account plays every role. Here **System Administrator** is the caller, a member of both groups and the assignee, so the lifecycle can be run end to end by one person.

---

## 🚀 Step-by-Step Instructions

### Phase 1: Create the Tier 1 and Tier 2 Assignment Groups
> An **assignment group** is a team queue. Routing a ticket to a group, not just a person, means the right team sees it even when one person is away.

1. Go to **All** → **User Administration** → **Groups** → **New**.
2. **Name:** `Lab03 Service Desk`. **Description:** *Tier 1 ownership, triage, communication, and knowledge reuse*. Save.
3. Open the **Group Members** tab → **Edit…** → add **System Administrator** → Save.
4. Repeat for `Lab03 Network Support` with the description *Tier 2 VPN and network escalation queue*.

✅ **Verify:** each group shows **Group Members (1)** with System Administrator listed.

![Lab03 Service Desk group with one member](01-service-desk-group.png)

![Lab03 Network Support group with one member](02-network-support-group.png)

### Phase 2: Log an Under-Prioritized Payroll Incident
This step creates an intentionally flawed record, the way tickets often arrive: real business urgency in the description, but a low priority and no owner.

1. Go to **All** → **Incident** → **Create New**.
2. Fill in:
   - **Caller:** System Administrator
   - **Channel:** Phone
   - **Category:** Inquiry / Help
   - **Impact:** 3 - Low · **Urgency:** 3 - Low
   - **Short description:** *Payroll team cannot connect to VPN before payroll cutoff*
   - **Description:** *The payroll team reports that several Windows users cannot connect to the corporate VPN after recent password changes. Payroll processing is due soon, and remote staff cannot reach the payroll system.*
3. Leave **Assignment group** and **Assigned to** empty. Submit.

✅ **Verify:** `INC0010001` is saved with **State: New** and **Priority: 4 - Low**.

![INC0010001 logged at Priority 4 - Low with no assignment group](03-incident-new-low.png)

### Phase 3: Triage and Assign Tier 1 Ownership
> **Priority** in ServiceNow is calculated from **Impact** (how many people or how much of the business is affected) and **Urgency** (how fast it needs fixing). You change impact and urgency, and priority follows.

1. Open `INC0010001`.
2. **Impact:** 2 - Medium. Late payroll affects everyone who gets paid, not one user.
3. **Urgency:** 1 - High. The payroll cutoff leaves no room for delay.
4. **State:** In Progress. **Assignment group:** `Lab03 Service Desk`. **Assigned to:** System Administrator.
5. Post a **work note** (internal):
   *Senior triage: impact corrected from one user to the payroll team. Urgency raised because the payroll cutoff is approaching. Service Desk owns initial diagnosis.*
6. Tick **Comments (Customer visible)** and post a **customer comment**:
   *We confirmed that the issue affects multiple payroll users and have prioritized the incident against the payroll deadline. Service Desk is beginning diagnosis now.*
7. **Update.**

✅ **Verify:** **Priority** now reads **2 - High**, and the activity stream shows the field changes (*Impact 2 - Medium was 3 - Low*, *Priority 2 - High was 4 - Low*).

> **My run:** the incident moved from New to In Progress, with the Service Desk as owner and both notes posted at the same time.

![INC0010001 after triage: Priority 2 - High, owned by Lab03 Service Desk](04-incident-triaged.png)

### Phase 4: Escalate to Tier 2 with an Evidence-Rich Handoff
> **Work notes** are for the support team: technical detail, tests run, what was ruled out. **Additional comments** are for the user: plain status updates without jargon. Keeping them apart means Tier 2 gets the evidence and the user gets clarity.

1. Post a **work note** with the Tier 1 checks:
   *Tier 1 checks completed: confirmed current passwords work in browser sign-in, confirmed the issue affects multiple payroll users, and reproduced the VPN failure. No local browser issue or account lockout was found. Business deadline: payroll cutoff today. Escalating to Network Support to review VPN authentication synchronization.*
2. Change **Assignment group** to `Lab03 Network Support`.
3. Post a **customer comment**:
   *Tier 1 confirmed the issue affects multiple payroll users. We have escalated the incident to Network Support and included the payroll deadline and tests completed.*
4. **Update.**

✅ **Verify:** **Assignment group** reads `Lab03 Network Support` and the activity stream shows the Tier 1 work note above the earlier triage notes.

![INC0010001 escalated to Lab03 Network Support with Tier 1 evidence in work notes](05-incident-escalated.png)

### Phase 5: Resolve the Incident and Check the SLAs
1. Open the **Resolution Information** tab.
2. **Resolution code:** Solution provided.
3. **Resolution notes:**
   *Cleared stale VPN credentials after password synchronization, synchronized the affected account, and validated successful VPN access with two payroll users.*
4. Click **Resolve**.
5. Scroll to the **Task SLAs** related list.

✅ **Verify:** **State** is **Resolved**, and the Task SLAs list shows:

| SLA definition | Stage | Business elapsed time |
|---|---|---|
| Priority 4 resolution (2 day) | Cancelled | 8 minutes |
| Priority 2 resolution (8 hour) | Paused | 24 minutes (5.2%), 7 hours 35 minutes left |

> **My run:** both SLAs show the same start time, the moment the incident was first logged. Correcting the priority cancelled the 2-day SLA and attached the 8-hour one, but the 8-hour clock was counted from the original log time. Under-prioritizing a ticket does not buy extra time.

![INC0010001 resolved with Solution provided, and the two Task SLAs](06-incident-resolved-slas.png)

### Phase 6: Publish a Knowledge Article
> A **knowledge article** turns one person's fix into a procedure anyone on the Service Desk can follow.

1. In **Knowledge**, create a new article with the short description *Restore VPN access after a password change*.
2. Write the restoration procedure from the resolution in Phase 5, then publish it.

✅ **Verify:** `KB0010001`, version 1.0, appears under **Articles** → **Published** in the Knowledge Center.

![KB0010001 in the list of published articles](07-published-kb-article.png)

---

## Extension: Resolve a Repeat Issue at Tier 1
With a published article holding the exact fix, a repeat issue does not need Tier 2.

1. Create `INC0010002`:
   - **Short description:** *Single employee cannot connect to VPN after password change*
   - **Description:** *One Windows user cannot connect to VPN after changing the network password. Browser sign-in works and no other users are affected.*
   - **Impact:** 3 - Low · **Urgency:** 2 - Medium (Priority calculates to **4 - Low**: one user, nobody else affected)
   - **Assignment group:** `Lab03 Service Desk`
2. Follow `KB0010001` to fix it.
3. On the **Resolution Information** tab, set **Resolution code:** Solution provided, with the notes:
   *Cleared stale saved VPN credentials and validated successful access with the current network password using the published Service Desk knowledge article.*
4. **Resolve.**

✅ **Verify:** `INC0010002` is **Resolved** by `Lab03 Service Desk`, never reassigned to Network Support, with a single **Priority 4 resolution (2 day)** SLA.

![INC0010002 resolved at Tier 1 using the published article](08-repeat-incident-tier1.png)

---

## 🔐 Production Notes
Things worth knowing before treating this setup as production-ready:

- **One account plays every role.** In a real instance the caller, the Tier 1 analyst and the Tier 2 engineer are different people, and each group has its own members, manager and group email.
- **Routing is manual.** `INC0010001` arrived with no assignment group, and triage fixed it by hand. Production would use assignment rules so tickets land in a queue the moment they are saved.
- **The category is generic.** *Inquiry / Help* tells reporting and routing nothing. A category such as Network with a VPN subcategory would.
- **No service or configuration item is linked.** Linking the VPN service would show every incident against it in one place.
- **The knowledge article was written separately.** The **Knowledge** checkbox on the Resolution Information tab was left unticked; ticking it flags the incident for a knowledge article as part of closing it.

---

## 🛠️ Troubleshooting

| Issue | Likely cause | Fix |
|---|---|---|
| Can't find where to enter the resolution code and notes | They sit on the **Resolution Information** tab, not on the main form | Open the **Resolution Information** tab under the form, next to Notes and Related Records |
| Screenshot doesn't show the latest values | The changes weren't saved yet | Click **Update** (or **Resolve**) first, then capture |
| **Priority** field can't be edited | Priority is calculated from impact and urgency | Change **Impact** and **Urgency** instead |
| A note meant for the user was posted as a work note, or the other way round | The **Comments (Customer visible)** / **Work notes** checkbox was set the wrong way | Check which box is ticked before clicking **Post** |
| The wrong SLA is attached | Priority was wrong when the incident was saved | Correct impact and urgency, update, then check the **Task SLAs** list again |

> The first two rows are the hardest parts of this project: navigating the ServiceNow interface, finding hidden areas like the Resolution Information tab, and saving changes before capturing screenshots.

---

## 📚 Key Concepts

| Term | Definition |
|---|---|
| Incident | An unplanned interruption to a service, or a drop in its quality |
| Impact | How widely the issue affects people or the business |
| Urgency | How quickly the issue needs to be resolved |
| Priority | Calculated from impact and urgency; decides the order of work and the SLA |
| Assignment group | The team queue responsible for a ticket |
| Tier 1 / Tier 2 | First-line Service Desk / specialist team that takes escalations |
| Work notes | Internal notes visible only to the support team |
| Additional comments | Customer-visible updates on the incident |
| SLA | Service Level Agreement: the target time to respond to or resolve a ticket |
| Resolution code | Records how an incident was resolved (here, *Solution provided*) |
| Knowledge article | A published procedure the team can reuse for repeat issues |

## ✅ Completion Checklist
- [ ] `Lab03 Service Desk` and `Lab03 Network Support` groups created, each with a member
- [ ] `INC0010001` logged at Priority 4 - Low with no assignment group
- [ ] Impact and urgency corrected to reach Priority 2 - High, owned by the Service Desk
- [ ] Triage work note and customer comment posted
- [ ] Tier 1 checks recorded and the incident escalated to Network Support
- [ ] `INC0010001` resolved with code **Solution provided** and resolution notes
- [ ] Task SLAs show the 2-day SLA cancelled and the 8-hour SLA attached
- [ ] `KB0010001` published
- [ ] `INC0010002` resolved at Tier 1 using the article

## 🔭 Next Steps
Learn to configure **automated ticket routing** and manage **Service Level Agreements**, so tickets reach the right queue on their own and support teams stay on track.
