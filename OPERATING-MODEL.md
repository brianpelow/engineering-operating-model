# The Engineering Operating Model for the Agentic Era

**Brian Pelow &middot; Version 2.0 &middot; December 2026**

*Version 1.0 (May 2026) is preserved unchanged at [versions/OPERATING-MODEL-v1.0.md](./versions/OPERATING-MODEL-v1.0.md). The changes in this version are listed at the end.*

---

## The Model Is Already Broken

Most engineering operating models in regulated industries rest on three assumptions: productivity scales with headcount, process governs quality, and compliance is performed by specialists at the edge of the organization. None of them holds once agents do a large share of the engineering work. Organizations that keep operating on them will not decline gradually. They will be overtaken when a competitor with a fraction of the headcount ships faster, governs better and costs less.

This document sets out how I build and lead engineering organizations in regulated industries. It is a set of convictions about talent, governance and organizational design, formed in financial services and regulated manufacturing and tested against agentic delivery as it now operates. Version 2.0 adds a fourth conviction and sharpens the second, both drawn from what the past seven months showed.

---

## Conviction One: Talent Density Is the Metric That Matters Most

AI makes capable people more capable, faster. That has a direct consequence for how engineering organizations should be built.

When AI amplifies existing capability, the output gap between an exceptional engineer and an average one widens instead of closing. An exceptional engineer with a well-built harness produces several times the output of an average engineer with the same tools, at higher quality and with better judgment at each decision point. The average engineer still produces more than before, but the distance grows.

The implication is uncomfortable for many regulated institutions. The strongest engineering organization in this era is smaller than its predecessor, more expensive per person and less tolerant of mediocrity. A team of eight exceptional engineers with good tooling will outperform a team of forty average ones, and the institutions that have already made this shift are showing it.

Regulated industries add friction, because headcount has long signaled seriousness to regulators, auditors and boards. Changing that perception is a leadership task, and the technology leader who can show with evidence that a smaller, denser team produces better compliance outcomes has made one of the most important organizational arguments available.

Hire fewer people, pay them more and hold the bar in both directions. A technically brilliant engineer who cannot work with high autonomy and high accountability does as much damage as one without the technical foundation. Because each person now operates at higher leverage, a wrong hire costs more, and the bar has to rise as the team gets smaller.

---

## Conviction Two: Attribution Must Be Verifiable

AI makes it easier to be a bad actor, faster. The same capability that lets one engineer direct thirty agents toward a legitimate outcome lets an insider or an intruder move at the same speed, cover their tracks with the same tooling and operate at a scale that once required a team.

Regulators expect every consequential automated action to trace back to a human decision. An organization that cannot answer "who authorized this?" for any production action, at the speed of an examination, has a control weakness whether or not anything has gone wrong.

In May I argued that attribution must be a design requirement. That remains right, and it is incomplete, because an attribution the actor supplies about itself proves nothing. This portfolio made the point for me. A scan of every commit found that none of the 398 human-eligible commits carried any attribution signal, so the portfolio could not show who or what wrote its own code. Most agent action logs in enterprises today have the same weakness: they record whatever identity the agent presents, inside a record that may be perfectly tamper-evident.

Verifiable attribution has three parts:

- **Agents have their own identities.** Each agent acts under a platform-issued identity scoped to what it is allowed to do, and never under a person's credentials or a shared token.
- **The agent and the authorizing human are recorded separately.** Every consequential action names both the agent that acted and the person whose authority it acted under.
- **Authority is verified at the edge.** The platform checks the grant before the action runs, from the credential it issued, and does not rely on what the agent claims about itself.

The organizational side is unchanged. Every agent, automated process and AI-assisted decision in the delivery lifecycle has a named human owner who is accountable for its behavior, as the engineer who ships faulty code is accountable for the incident. That ownership is visible in the service registry, the deployment pipeline, the on-call rotation and the performance system. This is what keeps the organization governable as the ratio of agents to people grows.

Presented to a board, verifiable attribution is the condition that makes agentic capability trustworthy enough to approve.

---

## Conviction Three: Intent and Judgment Are the Core Engineering Skills

In May I wrote that engineers will become the new product managers. The past seven months have made the claim more precise.

The highest-value engineering work is no longer writing code. It is writing intent: a specification precise enough that agents working inside a governed harness produce the right result, followed by judgment about whether they did. The work starts from a business problem, passes through a written description of the outcome and its constraints, and ends with an engineer who verifies the output, catches what is technically correct and contextually wrong, and owns the result.

That work requires deep domain knowledge. An engineer on a payments platform needs to understand PCI-DSS well enough to tell whether an agent's output complies, even though the agent wrote the code. Domain judgment becomes an explicit hiring criterion alongside technical ability.

The career ladder changes with it. Seniority comes to mean the ability to direct more complex agentic work toward more consequential outcomes with more reliable compliance, and less the ability to write more sophisticated code by hand. The ladder has two tracks of equal standing, so senior engineers can advance on technical judgment without managing people.

Performance measurement follows. Lines of code, pull requests merged, story points and the share of code written by AI measure activity that agents now perform. At the team level, the measures that matter are flow and stability: lead time, change failure rate, rework rate and cost per merged change. At the individual level, they are the quality of the intent an engineer writes, observable as how often agent output is accepted without rework, and the accuracy of their judgment at compliance boundaries, observable in review findings and incidents.

---

## Conviction Four: Every Control Has an Owner Who Proves It Still Works

This conviction is new in version 2.0, and it comes directly from the portfolio.

Every governance control I built was correct on the day it shipped. Several had quietly stopped working within months: a daily regulatory digest that kept citing rescinded guidance, model integrations that went silent when their models were withdrawn, a license check that confirmed files existed without reading them, a metric that was a fixed fraction of another metric, and continuous integration that stayed red for months across twenty repositories. Nothing alerted. Every system looked like it was working.

Controls decay, and decay is silent unless someone is responsible for making it loud. The operating model therefore assigns that responsibility explicitly. The owner of a control, an agent or an automated process is accountable for its correctness on the day it ships and for proving, on a schedule, that it still works.

In practice that means four habits:

- **Fallbacks are labeled.** Any degraded output says it is degraded, to the person reading it.
- **Silence is a signal.** An empty feed, a skipped run or a missing model produces an alert, not a quiet pass.
- **Controls are tested against reality.** Replay drills, restore drills, citation checks against current guidance and red-team exercises run on a calendar and produce a record.
- **Red stays red only briefly.** A failing control or pipeline has an owner and a date, and the date is visible to leadership.

This is an engineering leadership responsibility. A governance function can write the policy, but only the people who build and run the systems can keep them honest.

---

## Small Domain Teams Own Their Agents, and the Platform Team Owns the Road

**Team topology.** Small, stable teams aligned to business domains, owning the full stack of their domain including its agents. Six to eight engineers who understand payments, credit decisioning or regulatory reporting outperform twenty organized around a technology layer. Domain alignment is what makes domain judgment possible, and engineers cannot build it if they rotate every quarter.

**Key-person risk.** Small, dense teams concentrate knowledge, and the loss of one engineer from a team of six is a real event. The mitigations are structural: every agent and control has a named secondary owner, intent and decisions are written down as specifications and decision records the team maintains, and the standards packages and harness content are versioned in the platform instead of held in one person's head.

**The platform team owns what the harness carries.** The harness runtime can be rented, and usually should be, so the institution stays portable as tools change. What the platform team builds and owns is everything that runtime carries and connects to: the service-aware primitives, the standards packages, the reference architectures, the test gates, the model router and meter, and the agent identity service. Domain teams own their intent and their outcomes. The platform team owns the road they travel on.

**The on-call model.** Every agent and automated process in production is in a named engineer's on-call rotation. The engineer on call for an agent owns it: its behavior, its compliance posture, its output quality and its durability checks.

**The agent management layer.** Small teams governing many agents need the fleet to be visible. The service registry shows every agent, its identity, its owner, its purpose, its automation surface and its recent behavior in one view. Agent configurations are versioned so the exact production configuration at any point can be reproduced for examination. Agents in production have service level objectives and error budgets like any service, and behavioral drift triggers alerts with the urgency of a service degradation. Before an agent takes a consequential action, the platform checks the production context it is acting into: remaining error budget, deployments in flight and open incidents. If that check or the identity service cannot answer, the action fails closed and the agent stops and alerts. The on-call engineer can halt any agent by revoking its identity, and that halt is exercised in the same drills as replay and restore. No agent reaches production without passing the same policy checks, producing the same audit trail and having a named owner.

**Review capacity.** When agents double the volume of change, human review becomes the constraint. Review is tiered by risk: low-risk change passes on machine-generated evidence, consequential change gets human review supported by that evidence, and independent reviewers check what the authoring session cannot see. A change's tier is set by the blast radius and control inheritance of the service it touches, as recorded in the service registry, never by the authoring agent. Reviewer capacity is planned like any other capacity, and review wait time and the share of consequential changes reviewed are tracked beside change failure rate, so saturation shows before quality drops.

**The hiring bar.** Raise it every time. Under growth pressure, extend the team's capability with better tooling and agents before adding headcount. One mediocre hire on a team of six pulls the team's standards toward that hire.

**The governance structure.** Compliance is part of the engineering process, expressed as standards packages, enforced in the pipeline and owned by the engineers who build the systems. The compliance specialist's role moves from reviewer to policy author: the person who designs the system that generates the audit package, instead of the person who reads it.

**The leadership model.** Engineering leadership in this era is mostly about maintaining the conditions in which exceptional engineers do their best work: shielding the team from complexity that does not serve it, making talent decisions quickly, translating business context into clear intent, and holding the governance line under speed pressure.

---

## Regulated Leaders Must Absorb Churn and Defend Their Own Standard

**Regulatory relationships are a leadership responsibility.** The technology leader of a regulated institution is effectively a regulated individual, and the design and operation of engineering systems is subject to examination. Building a relationship with supervisors, treating them as stakeholders with a legitimate interest in how systems are governed, is a core leadership competency.

**The regulatory picture is less settled than it was in May.** SR 26-2 replaced SR 11-7 and placed generative and agentic AI outside its scope pending a request for information. The EU delayed its high-risk AI obligations to December 2027 and August 2028. State AI laws are being rewritten year to year. An operating model has to absorb that churn without reorganizing each time. Standards packages that can be updated in one place are the technical answer. Embedded compliance ownership is the organizational one. Where the rules are silent, the institution's own standard governs, and leadership has to be ready to defend it.

**The examination is the most rigorous review an engineering organization will face.** An examiner can ask for the deployment history of any system, evidence that each deployment was authorized, control test results and incident timelines, in a structured form. Meeting that bar comfortably is operational excellence.

---

## Ninety Days Make the Change Credible, and Thirty-Six Make It Real

**The 90-day forcing function.** Five actions make the transformation credible before the 36-month version is under way:

1. Stop backfilling every open role and redirect that budget to the strongest performers.
2. Encode one compliance control as a standards package and show the audit trail it produces.
3. Give every agent and automated process in one domain its own identity and a named owner.
4. Have one domain team deliver one outcome end to end, from written intent through the harness to production.
5. Publish the non-negotiables in writing, so the organization knows what will hold under pressure.

None of these completes the change. Each makes it credible, which is what lets it continue. A leader who cannot do these in 90 days will not do the 36-month version.

**The 36-month view.** In year one, raise talent density through the hiring bar and natural attrition, and stand up the harness content, the model router and agent identity. In year two, have each domain team take ownership of its standards packages and move delivery to the intent-driven flow. In year three, measure performance against the new model: precision of intent, quality of accepted output, compliance accuracy and control durability.

**Communicating through it.** The board needs to hear that this is a capability change that lets the institution run AI at scale under supervision. Supervisors need evidence that governance is getting stronger. The workforce needs honesty.

---

## Every Engineer Deserves Clarity, Investment or an Honest Exit

The question this document has to answer is what happens to the engineers already here. The honest answer is that the transition will not be equally navigable for everyone, and pretending otherwise disrespects the people asking.

Many engineers will thrive, especially those frustrated by process or holding domain knowledge they have never been able to use.

Some will need real investment. Strong technical contributors without domain depth need structured exposure: time inside business functions, paired work with domain experts and explicit coaching in writing intent and judging agent output. This is the most cost-effective talent strategy available, because these engineers already know the systems and the institution. The commitment is eighteen months of structured development with milestones at six and twelve months, honest feedback throughout and real organizational support. Not everyone will take it, and not everyone who takes it will succeed. Everyone deserves the chance.

Some will find the model is not a good fit for what they want from their work. Engineers who draw their satisfaction from technical craft may find directing agents less rewarding than the work they came for. That is an honest mismatch. The right response is to help them find roles where their craft is valued, inside the institution where those roles exist and outside it where they do not, with respect, notice and real support. A leader who cannot have this conversation openly will carry the weight that stalls the transformation.

Ambiguity is the one thing that is not acceptable. Engineers deserve to know what the model requires, what support exists and what the timeline is, to hear honest feedback throughout, and to see their leaders held to the same standard. A leader who asks engineers to build domain judgment while staying purely technical has already lost the transition.

---

## The Advantage Takes Years to Copy

The components of this model are not proprietary. The combination is hard to copy because it takes years to build.

**Talent density.** Exceptional engineers want to work with each other, so real density attracts talent faster than an average organization can. It depends on compensation at the top of the market. Managed on average pay, it reverses, and the best engineers leave first.

**What the harness carries.** Three years of encoding controls as standards packages, with every interpretive decision recorded, builds institutional knowledge that lives in the code, the decision records and the team. A competitor starting today is three years behind, and the gap widens while the early mover keeps improving.

**Domain knowledge in stable teams.** Domain knowledge accumulates slowly and disappears quickly when teams are disrupted. Three years in a stable domain team builds a depth that cannot be hired, and it makes every later AI investment more effective.

---

## Four Commitments Hold Under Any Pressure

Four commitments I hold regardless of pressure, budget or timeline.

**Verifiable attribution.** Every production action has a named human owner, and every agent acts under its own identity with its authority checked at the edge. I will not deploy a system that cannot meet this.

**The talent bar.** The hiring standard does not move under growth pressure. If the right person is not available in time, we extend the timeline or extend the team's capability. We do not lower the bar.

**The governance line.** No deployment that fails the compliance gate proceeds, whatever the business pressure. One exception teaches the organization that exceptions are available, and a gate that opens under pressure has stopped being a gate.

**Evidence that controls still work.** Every control has an owner who proves on a schedule that it still works, and every degraded output says it is degraded. A control nobody tests is a statement of intent, and I will not present one to a board or an examiner as anything more.

---

## Changes in Version 2.0

- Retitled Conviction Two as verifiable attribution and added the three conditions for it, with the portfolio's own attribution findings as evidence.
- Reframed Conviction Three around writing intent and judging output inside a governed harness.
- Added Conviction Four on control durability and a matching non-negotiable.
- Added the platform team's ownership of what the harness carries, key-person risk, review capacity, agent SLOs and agent identity in the agent management layer.
- Updated the regulatory section for SR 26-2, the EU Digital Omnibus and changing state law, and removed an unsupported reference to FFIEC AI guidance.
- Expanded the 90-day forcing function to five actions, adding agent identity and one end-to-end intent-driven delivery.

---

*Brian Pelow is an engineering leader specializing in platform engineering, agentic systems and regulated industry transformation. This document reflects his personal operating philosophy developed through leadership roles in financial services and regulated manufacturing.*
