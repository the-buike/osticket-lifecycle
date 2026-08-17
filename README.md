<p align="center">
  <img src="images/ashgrove-clinic-logo.png" width="100%" alt="Ashgrove Clinic logo banner" />
</p>

# Phase 3: Ticket Lifecycle, Intake to Resolution

BUIKE-HELPDESK, a Bridgeway Technology engagement for Ashgrove Clinic

## Why This Phase Exists

Phase 2 built the structure, roles, departments, teams, SLAs, and help topics. Phase 3 puts that structure under real pressure by running actual tickets through it, submitted the way a stressed or unsure clinic employee would actually submit them, then triaged, escalated, and resolved the way a real MSP support desk would handle them. The goal wasn't a clean run. It was proving the configuration holds up when tickets come in mislabeled, duplicated, or filed under the wrong topic, since that's what actually happens in a live help desk.

## The Scenario

Ashgrove Clinic staff run into three kinds of trouble on the same morning. Dr. Elena Marsh can't reliably reach patient records or log into her account from home, and ends up filing about her issue more than once under different topics because she isn't sure which one fits. Renee Park at the front desk starts getting suspicious emails she can't stop. Tasha Combs gets locked out mid shift. None of it involves broken hardware. All of it needs a human to read the ticket, figure out what's actually going on, and route it correctly, which is the entire point of this phase.

## 1. Adjusting Department Structure and Access

**Path:** Admin Panel > Agents > Departments, then Admin Panel > Agents > Agents

Before any tickets came in, two admin-side changes were made. System Admins was promoted from a sub-department of Support to its own top-level department, since critical outages affecting patient care shouldn't sit nested inside general Support routing. Separately, chibuike okerulu's agent account had its Primary Department changed from Support to System Admins, intended to widen visibility into the higher-severity queue.

<p align="center">
  <img src="images/01-department-toplevel-promotion.png" width="80%" alt="Update Department screen for System Admins" />
</p>

The Update Department screen for System Admins, with the Parent field set to Top-Level Department instead of Support, and the department status shown as Active with chibuike okerulu listed as Manager.

<p align="center">
  <img src="images/02-agents-list-before-change.png" width="80%" alt="Agents list before the department change" />
</p>

The Agents list before the change, showing chibuike okerulu under Support, Devon Ricci under Clinical IT Support, and Marcus Bell under Support.

<p align="center">
  <img src="images/03-agent-access-primary-department-change.png" width="80%" alt="Manage Agent Access tab with Primary Department changed" />
</p>

The Access tab of chibuike's agent profile, with Primary Department switched to System Admins and Access set to All. The Extended Access section below it was left empty at this point, a detail that matters later.

<p align="center">
  <img src="images/04-agents-list-after-change.png" width="80%" alt="Agents list after the department change" />
</p>

The Agents list confirming the change took effect, chibuike okerulu now shows System Admins as his department.

**Why this matters:** changing a Primary Department isn't additive. It replaces visibility rather than extending it. This distinction becomes the root of the visibility problem found a few steps later.

## 2. Tickets Come In

**Path:** Client Portal > Open a New Ticket

With the department changes in place, staff began submitting tickets. Dr. Elena Marsh's situation produced two separate submissions rather than one, which turned out to be realistic rather than accidental.

<p align="center">
  <img src="images/05-client-portal-home.png" width="80%" alt="Client portal home page" />
</p>

The client portal landing page, where any Ashgrove staff member starts when they need to open a ticket or check on one already filed.

<p align="center">
  <img src="images/06-new-ticket-critical-system-outage.png" width="80%" alt="New ticket form with Critical System Outage selected" />
</p>

Dr. Marsh's first ticket, filed correctly under the Critical System Outage help topic, with the issue summary "Can Not access Patient records." This one routes exactly the way it should, straight to System Admins with High priority and the Sev A SLA.

<p align="center">
  <img src="images/07-new-ticket-duplicate-report-a-problem.png" width="80%" alt="New ticket form with Report a Problem selected, duplicate submission" />
</p>

A second ticket from Dr. Marsh, this time filed under Report a Problem with the summary "Can not access my account from home." Same underlying issue, different topic, filed separately rather than as a follow up on the first ticket. This is the kind of duplicate, miscategorized submission a real end user produces when they're not sure which topic actually fits what they're experiencing.

**Why this matters:** the mismatch between what a user picks and what actually happened is normal, not an edge case. Good triage depends on reading the ticket content, not trusting the label a stressed or unfamiliar user assigned to it.

## 3. The Visibility Problem Surfaces

**Path:** Agent Panel > Tickets > Open, logged in as chibuike okerulu

<p align="center">
  <img src="images/08-chibuike-queue-limited-visibility.png" width="80%" alt="chibuike's open ticket queue showing only two tickets" />
</p>

Logged in as chibuike, the Open queue shows only two tickets, the Critical System Outage ticket and a Locked Out ticket from Tasha Combs. Neither of Dr. Marsh's Report a Problem tickets appear, nor does Renee Park's phishing report. That's the direct result of the Primary Department change made earlier. Moving chibuike from Support to System Admins didn't add System Admins on top of Support, it replaced Support entirely, so every ticket still routed to Support dropped out of view.

**Why this matters:** this is exactly the kind of gap that would go unnoticed in a real environment until someone asks why a ticket nobody can find has been sitting unanswered for two days. Catching it here, in a controlled lab, is the value of running the exercise instead of just reading about department scoping.

## 4. Where the Missing Tickets Actually Are

**Path:** Agent Panel, logged in as Devon Ricci, then as Marcus Bell

<p align="center">
  <img src="images/09-devon-login-screen.png" width="80%" alt="Login screen for Devon Ricci" />
</p>

Logging in as Devon Ricci to check his side of things.

<p align="center">
  <img src="images/10-marcus-queue-four-tickets.png" width="80%" alt="Marcus Bell's open ticket queue showing four tickets" />
</p>

Logging in as Marcus Bell tells the real story. His queue holds all four of the tickets missing from chibuike's view, both of Dr. Marsh's account access tickets, Renee Park's phishing report, and the default installation ticket. Every general intake ticket lands with Marcus by default, since he's scoped to Support, the same department chibuike just lost access to.

**Why this matters:** rather than treat this as a bug to patch immediately, it became the basis for a staffing model. Marcus, still new and holding a View Only role, works naturally as Tier 1, first point of contact on anything landing in general Support. He can read, investigate, and document, but not resolve or close, which fits a trainee agent exactly.

## 5. Marcus Documents, Tier 1 Style

**Path:** Individual ticket views, Post Internal Note tab, logged in as Marcus Bell

<p align="center">
  <img src="images/11-marcus-drafting-vpn-note.png" width="80%" alt="Marcus drafting an internal note about possible VPN misconfiguration" />
</p>

On ticket #992421, Marcus drafts an internal note titled "Possible VPN misconfiguration," documenting that the user can't access their account when outside the hospital's network. He can flag the likely cause, but as a View Only agent he can't act on it himself.

<p align="center">
  <img src="images/12-ticket-102542-initial-view.png" width="80%" alt="Ticket 102542 initial view before any notes" />
</p>

Ticket #102542, Dr. Marsh's second submission of the same underlying issue, in its original state before Marcus reviews it.

<p align="center">
  <img src="images/13-ticket-102542-duplicate-note.png" width="80%" alt="Internal note flagging ticket 102542 as a duplicate" />
</p>

Marcus flags #102542 as a duplicate with an internal note reading "Duplicate Ticket created by the same user," rather than working it as a separate issue. That keeps the team from troubleshooting the same problem twice under two different ticket numbers.

<p align="center">
  <img src="images/14-ticket-689365-phishing-note.png" width="80%" alt="Internal note flagging a possible phishing email" />
</p>

On Renee Park's "weird emails" ticket, filed under General Inquiry since nothing else looked like a fit to her, Marcus adds an internal note identifying it as a possible phishing email or account compromise rather than a routine question.

**Why this matters:** this is what a working Tier 1 desk looks like even when the agent can't personally close anything. Marcus's value here is entirely in the notes, catching the duplicate, catching the miscategorized security concern, catching the likely VPN cause, and leaving a clear trail for whoever picks the ticket up next.

## 6. Escalation and Resolution

**Path:** Agent Panel > Tickets > Open, logged in as Devon Ricci

<p align="center">
  <img src="images/15-devon-full-queue-six-tickets.png" width="80%" alt="Devon Ricci's open ticket queue showing all six tickets" />
</p>

Devon's queue shows the full picture, all six open tickets across every department, the Critical System Outage ticket, both of Dr. Marsh's Report a Problem tickets, the phishing report, Tasha's lockout, and the default install ticket. Devon's broader access means nothing routed anywhere gets lost from his view.

<p align="center">
  <img src="images/16-devon-assigned-ticket-with-marcus-note.png" width="80%" alt="Ticket assigned to Devon Ricci with Marcus's note visible in the thread" />
</p>

Devon picks up ticket #992421 and assigns it to himself. The thread shows Dr. Marsh's original message followed by Marcus's internal note flagging the likely VPN misconfiguration, exactly the handoff the Tier 1 to Tier 2 model was built for.

<p align="center">
  <img src="images/17-devon-reply-draft-vpn-fix.png" width="80%" alt="Devon composing a client-facing reply about the VPN certificate fix" />
</p>

Devon's reply to Dr. Marsh, explaining that the root cause was an expired VPN certificate, that a new one has been issued, and giving her three steps to confirm access is restored.

<p align="center">
  <img src="images/18-devon-resolve-and-post-reply.png" width="80%" alt="Ticket status set to Resolved before posting the reply" />
</p>

Ticket status set to Resolved before posting, closing the loop on the client-facing side.

<p align="center">
  <img src="images/19-closed-queue-ticket-resolved.png" width="80%" alt="Closed ticket queue showing the ticket closed by Devon Ricci" />
</p>

The Closed queue confirming ticket #992421 was closed by Devon Ricci, with the four-message thread reflecting the full path from Dr. Marsh's report through Marcus's note to Devon's resolution.

<p align="center">
  <img src="images/20-devon-queue-open-answered-overdue.png" width="80%" alt="Devon's queue dropdown showing Open, Answered, and Overdue counts" />
</p>

Devon's queue dropdown after closing the ticket, six still open, none answered yet, two already overdue. The duplicate ticket, the phishing report, and the Critical System Outage ticket are still sitting in the queue, which is exactly where the next round of triage picks up.

**Why this matters:** resolution isn't the same as intake. Devon's job here was narrower and more senior than Marcus's, take ownership, verify the diagnosis, take corrective action, and communicate clearly with the end user, all while the ticket carries a documented trail of who looked at what and when.

## 7. Confirming the Fix Actually Worked

**Path:** Ticket #992421 thread, Post Internal Note tab, logged in as Devon Ricci

<p align="center">
  <img src="images/21-final-verification-note-vpn-resolved.png" width="80%" alt="Internal note confirming the VPN issue is resolved after closing the ticket" />
</p>

Ten minutes after closing the ticket, Devon adds one more internal note, titled "Vpn issue resolved," confirming that Dr. Marsh now has access to internal patient records. The ticket was already marked Resolved and Closed at this point, so this note exists purely for the internal record, proof that the fix was verified against the actual outcome the user needed, not just assumed to have worked because the certificate was reissued.

**Why this matters:** this is the real end of the lifecycle, not the status change. A ticket can be marked Resolved the moment a fix is applied, but the loop only truly closes once someone confirms the user is actually back to doing what they needed to do. That follow up note is the difference between "we think we fixed it" and "we know we fixed it," and it's the kind of habit that separates a documented, defensible support process from one that just looks tidy in the queue.

## Recap

By the end of this phase:

- System Admins is a top-level department, and the tradeoff of moving an agent's Primary Department instead of extending access was found and understood firsthand
- Three real tickets moved through the system with realistic user behavior, duplicate filing, wrong topic selection, and vague issue summaries
- A two-tier support model emerged naturally from the access structure, Marcus as Tier 1 intake and documentation, Devon as Tier 2 ownership and resolution
- One ticket ran the full lifecycle end to end, submitted, triaged, internally noted, assigned, replied to, resolved, closed, and finally verified with a follow up internal note confirming the user's access was actually restored
- The remaining open tickets, the duplicate, the phishing report, and the Critical System Outage ticket, are left as the natural next round of work

**Next step:** working the remaining tickets, particularly reconciling the duplicate submission and correctly routing the phishing report to wherever security incidents are meant to land.

---

*Bridgeway Technology, Ashgrove Clinic engagement*
