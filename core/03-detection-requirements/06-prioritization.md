# Prioritization

## Overview

Earlier lessons in this module produce candidate requirements and the context to judge them: threat relevance from Lesson 3, asset criticality, exposure, and vulnerability state from Lesson 4, and telemetry feasibility from Lesson 5. A detection team rarely has the capacity to build every requirement at once, so it needs a way to decide which to build first. This lesson covers that decision.

Prioritization is a judgment made with incomplete information, and the goal is a priority that is defensible rather than precise: one that another engineer could reach from the same evidence, and that the team can revisit when the evidence changes. Scoring models and ranking methods help, but each has failure modes. The most common errors come from letting one input outweigh the rest, such as a high CVSS score, a threat in the news, or the requirement that is easiest to build.

This lesson also covers a decision that comes before ranking: whether detection is the right investment at all, or whether a preventive control or documented risk acceptance is the better answer. It ends with how to explain priority decisions to stakeholders in terms of the risk they reduce rather than the number of detections built.

## Core Content

### Prioritization inputs

A requirement's priority answers two questions: how much risk it could reduce if it were implemented and operated effectively, and what it would cost to build and maintain. Most prioritization errors come from answering only one of them. A requirement that addresses a large risk but cannot be built with the available telemetry needs different handling from one that addresses a moderate risk and could be built this week, and a ranking that ignores either side directs the team's effort to the wrong place.

#### The risk side

- **Threat relevance:** how likely the targeted behavior is to be used against this organization, based on the threat model and intelligence described in Lesson 3. Intelligence informs this input but does not settle it: the absence of reporting about a behavior does not show that the organization is not at risk from it.
- **Impact:** how much harm the behavior would cause if it succeeded and went undetected, based on the criticality of the assets in scope, including the data they hold and the business processes they support, as described in Lesson 4.
- **Exposure and vulnerability state:** how reachable the affected assets are, and whether a known weakness makes the behavior easier to carry out, also described in Lesson 4.
- **Existing coverage:** how much of the risk is already addressed. A preventive control that reliably blocks the behavior reduces the likelihood that it succeeds, and an existing detection with an effective response reduces how long it goes unnoticed. Either reduces how much a new requirement adds. Check coverage rather than assuming it: a detection mapped to a technique does not necessarily detect every way that technique can be carried out, and a control that is documented as deployed may not be working.

#### The cost side

- **Feasibility:** whether the telemetry the requirement needs exists and is reliable, as assessed in Lesson 5. An infeasible requirement is not simply a low-priority one. The underlying risk still exists, so the gap may need to become a request for new telemetry or a new collection capability, with its own priority and dependencies.
- **Effort:** the engineering time to build, test, and tune the detection, and the ongoing cost of maintaining it and investigating its alerts, including the alerts that turn out to be false positives or benign true positives. Ongoing cost is easy to underestimate. A detection that takes a day to write but produces alerts that each take an hour to triage, several times a week, costs far more over a year than it did to build.

#### Inputs are estimates

Each input comes from a source with gaps: threat intelligence that may not reflect this organization, an inventory that may be out of date, and effort estimates for work that has not been done. The inputs can also overlap. An internet-facing asset may raise both the exposure input and the threat relevance input, but the two describe different things: exposure describes whether an attacker can reach the asset, and threat relevance describes how likely attackers are to use the behavior against the organization. A scoring model that raises both inputs for the same piece of evidence counts it twice. Record the evidence and the confidence behind each input, so that someone else can follow the reasoning and the priority can be revisited when the evidence changes.

### Prioritization approaches

There is no standard method for prioritizing detection requirements. Teams adapt methods from risk management and vulnerability management, and each method makes different tradeoffs between speed, consistency, and accuracy. Most teams use one as their primary method and others as checks.

#### Qualitative tiers

Each requirement is assigned a tier such as high, medium, or low. Tiers are fast to assign and easy to explain to stakeholders. Their weakness is drift: without written criteria for each tier, different engineers assign different tiers to similar requirements, and over time most requirements end up in the highest tier because no one wants to be the person who rated a threat as low. Tiers work best when each one has written criteria, such as "high: known exploitation, and an exposed path to a critical asset," and when the team reviews the distribution periodically.

#### Weighted scoring

Each input is rated on a scale, each rating is multiplied by a weight, and the results are combined into a score. Scoring is consistent and sortable, and it records which inputs drove the result. Its weakness is false precision: the weights and ratings are judgments, and turning them into a number to one decimal place makes them look more objective than they are. How the scores are combined also matters. If ratings are added, a high rating on one input can make up for a near-zero rating on another, so a requirement for a highly exposed asset of little value can outrank one for a less exposed critical asset. A minimum impact threshold can keep low-impact requirements out of the highest priority, and more generally, rules that prevent certain inputs from being offset by others can be applied alongside the score.

#### Decision trees

A decision tree asks a fixed sequence of questions, such as whether the behavior is known to be used, whether the affected assets are exposed, and how severe the impact would be, and each path ends in a priority category. Trees make the reasoning explicit and avoid averaging unrelated inputs together. Their weakness is that the categories are coarse, so many requirements end up in the same category and still need to be ordered within it. CISA's Stakeholder-Specific Vulnerability Categorization (SSVC) is a published example of this approach for vulnerability response. Its structure can be adapted for detection requirements, but its decision points and outcomes would need to be replaced with ones that fit detection.

#### Threat-driven ranking

Requirements are ranked by the evidence that attackers use the targeted behavior, with the most actively used behaviors first. Vulnerability management programs often use a form of this approach, prioritizing vulnerabilities with known exploitation and weighing exposure when deciding the order of remediation. The approach is grounded in what attackers actually do, which makes it hard to argue with. Applied to detection requirements, it has two gaps. It can undervalue behaviors that attackers use after gaining an initial foothold, such as movement from a workstation toward a critical internal system, because those behaviors often have less visible public evidence than the exploitation of an exposed system. And it says nothing about cost, so an expensive requirement and a cheap one with the same threat evidence rank the same.

#### Coverage-gap-driven ranking

The team maps its existing detections against the behaviors in its threat model, and the gaps become candidate requirements. This avoids duplicating work and makes progress measurable as gaps close. Its weakness is that it treats gaps as equally important unless the ranking also uses threat relevance and impact. It also depends on the coverage map being accurate, and coverage maps tend to overstate what is detected, as described in the section on prioritization inputs. A gap is also not automatically a detection requirement: the right response may be new telemetry, a preventive control, or an explicit decision to accept the risk.

#### Combining approaches

The approaches are not mutually exclusive. One workable combination is to assign qualitative tiers using written criteria, draw candidate requirements from threat intelligence and coverage gaps, treat feasibility and effort as constraints within each tier, and decide the build order using urgency and dependencies, as described below. Whatever the combination, write it down, so that two engineers given the same evidence reach the same priority.

#### Priority and sequence

A priority describes how much a requirement matters. The order in which requirements are built also depends on urgency and dependencies, which can change the sequence without changing the priority.

- **Urgency:** some requirements matter most during a limited window. A requirement that compensates for an actively exploited vulnerability on an internet-facing system is most valuable before the vulnerability is patched, so it may be built ahead of a requirement with a similar priority that has no deadline. Its value should be reassessed after remediation, because it may still be useful for detecting attempted exploitation or for investigating whether a compromise happened before the patch.
- **Dependencies:** some requirements cannot start until something else is done, such as a telemetry source being onboarded. A high-priority requirement that depends on a project finishing in three months should be recorded and tracked, not left at the top of the list blocking work that could start now.

### Failure modes

Most prioritization failures do not come from choosing the wrong method. They come from a predictable set of pressures that push any method off course.

- **Headline-driven priority:** a widely reported vulnerability or attack creates pressure from leadership to respond, often as a link and a question: are we exposed? Ignoring the pressure is not the answer, because sometimes the headline is relevant. The answer is a fast, documented assessment against the organization's own environment: is the affected technology present, is the threat relevant to the organization, is it reachable, how critical are the affected assets, and are controls already in place that reduce the risk? A clear answer, in either direction, turns a reaction to the news into a decision based on evidence, and explaining it is covered in the section on stakeholders.
- **One input dominates:** a single input outranks everything else, so the rest of the evidence stops mattering. The most common case is severity: a critical CVSS rating on an isolated system takes priority over a medium rating on an exposed, critical system that attackers are using. The same thing happens with any input used alone, including exploitation evidence without exposure, or exposure without impact.
- **Remediation-only planning:** a risk is assigned to a remediation project, on the assumption that the fix is coming. Remediation projects can run longer than planned, and some stop entirely when they reach a dependency no one had documented. If no interim measure was put in place, the risk remains open for that whole time with nothing watching it. When remediation is planned but not near, decide explicitly whether an interim detection requirement or another compensating control is needed, as described in Lesson 4.
- **Easy over important:** requirements that are quick to build move ahead of harder ones that matter more, because finished work is visible and difficult work is not. Building requirements that are both cheap and valuable is not the problem. The problem is when ease of building replaces risk reduction as the reason for the order, leaving difficult but important gaps unaddressed.
- **Ignoring ongoing cost:** requirements are ranked only on the risk they address, and each is built without regard to the investigation workload it will produce. As alert volume and triage complexity grow, analysts begin to dismiss alerts with less investigation, which reduces the value of every detection, not only the new ones. A requirement that cannot be supported by the team's triage capacity is not finished when it is built.

### Detect, prevent, or accept

Before a requirement is ranked against others, it is worth asking whether detection is the right response to the risk at all. A risk can be reduced, avoided, transferred to another party, or accepted. A detection requirement is one way to reduce a risk, and sometimes it is not the best one.

#### When detection is the right investment

- **Prevention is not possible:** the system cannot support the control, such as a legacy system that cannot run a modern agent, or the control would break something the business depends on.
- **The behavior is sometimes legitimate:** administrators use remote management tools, scripting languages, and privileged accounts as part of normal work. Blocking the behavior would stop that work, but detection can separate expected use from unexpected use using context such as the account, the host, and the time.
- **Prevention may fail or be bypassed:** for critical assets, a detection that notices when a preventive control is disabled or circumvented provides a second layer, as described in the section on failed preventive controls in Lesson 4.

#### When prevention is the better answer

- **The behavior has no legitimate use in the environment:** if nothing the organization does needs the behavior, blocking it may remove the risk more reliably, and with less ongoing effort, than investigating alerts about it.
- **Exposure can be reduced instead:** if a management interface is reachable from the entire corporate network but only a small group of administrators needs it, restricting network access to that group removes most of the risk. Detecting every connection from outside the group would leave the exposure in place and only report on it.
- **Harm follows too quickly:** if the time between the behavior and the resulting harm is shorter than the time the team needs to detect, investigate, and respond, detection alone cannot prevent the harm. A control that acts before or during the behavior is needed.
- **The detection would be too costly to run:** a behavior that is common enough to produce more alerts than the team can investigate may be better addressed by restricting it.

Prevention and detection are not exclusive. A common outcome is to prevent where possible and detect where prevention has exceptions, gaps, or a chance of failing. The detection team often does not own preventive controls, so a decision that prevention is better usually becomes a recommendation to the team that does, tracked like any other dependency. A detection requirement may still be needed until that control is in place.

#### When acceptance is the right answer

Some risks are not worth the cost of reducing. A behavior with low impact on assets of little value, and little evidence that attackers use it, may cost more to detect than the harm it could cause. Acceptance also applies to the residual risk that remains after other controls are in place. Accepting a risk is a legitimate decision, but it has to be a decision: documented, with a reason, an owner, and a date to revisit it. Acceptance should come from the appropriate business or risk owner, following the organization's risk governance process, and depending on the potential impact, it may require approval from senior leadership. A gap that no one decided to accept is not an acceptance. It is an oversight.

Whatever the response, record it with the requirement. A requirement that was set aside in favor of prevention or acceptance should say so and why, so that it can be revisited if the preventive control is never built or the conditions behind the acceptance change.

### Re-prioritization triggers

A priority is correct only for the evidence it was based on. When the evidence changes, some priorities change with it. Re-prioritization happens in two ways: in response to events, and on a schedule that catches changes no event announced.

#### Events that should trigger review

- **New threat intelligence:** reporting that attackers have started using a behavior, or are increasingly targeting the organization's industry or technology, may raise the threat relevance of related requirements. Check whether the reporting applies to the organization's own environment before changing priorities.
- **An incident or near miss:** an attack against the organization, or one that was stopped late, is the most direct evidence of what matters. Review the requirements that could have detected the activity earlier, particularly if the incident exposed a gap in existing coverage.
- **Changes to the environment:** new systems, an acquisition, a move to a cloud platform, or a newly published service changes what is exposed and what is critical.
- **Changes to exposure or vulnerability state:** a vulnerability that becomes known to be exploited raises related requirements, and a remediated vulnerability or closed exposure lowers them, as described in Lesson 4.
- **A dependency is resolved:** a new telemetry source or other completed dependency changes the feasibility of every requirement that was waiting on it, and some of them may now move ahead of requirements that were ranked above them.
- **A change in capacity:** a change in the size of the engineering or triage team changes how much ongoing cost the team can absorb, which affects requirements whose priority depended on effort.

#### Scheduled review

Not every change is announced. Teams that check the status of active work frequently, sometimes several times a week, catch many changes as they happen, but that tracking covers only the items someone is working on. A periodic review of the whole backlog, such as quarterly, catches changes no one reported and requirements whose evidence has quietly gone out of date. The review does not need to re-score everything. It can focus on the requirements at the top of the list, those with the oldest last-reviewed dates, and any requirement whose recorded evidence has a known expiry, such as a remediation date. Recording a last-reviewed date on each requirement is what makes this possible.

#### Avoiding churn

Re-prioritization has a cost. If priorities change faster than work can be finished, engineers start requirements that are moved down before they are complete, and nothing ships. Re-rank only the requirements an event actually affects, and let work that is nearly finished complete, unless the change introduces an urgent risk or makes the work no longer valuable, such as when the asset it protects is decommissioned. When a priority changes, record what changed and why, so that the history of a requirement explains its current place in the list.

### Explaining priority to stakeholders

A priority decision affects people outside the detection team: leaders who own the risk, asset owners whose systems are covered or not, and other teams whose work a requirement depends on. They rarely need the scoring model. They need to know what risk is being addressed, what is not, and why.

#### Describe risk reduction, not detection counts

A count of detections built says little about what the organization can now see. Forty new detections may cover one well-understood behavior many times over while leaving a critical path unmonitored. Describe progress in terms of risk and coverage instead: which behaviors against which assets can now be detected, with what limits, and which cannot yet. For example, "unexpected processes and outbound connections from the internet-facing reporting server are now detected and routed to the on-call responder; movement from workstations to the billing database is not yet covered, and the telemetry it needs is scheduled for next quarter" tells a leader where the organization stands. A number does not.

#### Answering "are we exposed?"

Leadership often asks about a specific threat after seeing it in the news, sometimes with nothing more than a link and that question. A useful answer follows the assessment described in the section on failure modes, and it is given in the same shape each time:

1. **Present:** whether the affected technology or behavior exists in the environment, and where.
2. **Reachable:** whether an attacker could reach it, and by which paths.
3. **Impact:** how critical the affected assets are.
4. **Existing controls:** what already prevents or detects the threat, and how confident the team is that those controls work.
5. **Decision:** what the team will do, such as remediate, add a detection requirement, or take no further action, and why.

An answer of "not present" or "present but not reachable by the paths we assessed" is as valuable as an alarm, because it lets leadership stop worrying about the wrong thing, while stating what was checked rather than implying every path was ruled out. When the evidence is incomplete, say so, and say when a firmer answer will be available.

#### Make the gaps visible

The requirements that are not being built matter to stakeholders as much as those that are. A lower-priority requirement represents risk the organization has not addressed yet, and an accepted risk represents risk an authorized owner has explicitly decided to keep. Report both, with the reason and the date they will be revisited. A leader who knows about a gap can decide to add resources, change the order, or formally accept it. A leader who does not know about it cannot make any of those decisions.

#### Do not overstate what detection provides

A detection requirement that has been built improves the chance of noticing a behavior and responding to it, provided its telemetry is available and reliable, and its alerts are monitored. It does not prevent the behavior, and its value depends on the response behind it. Describing a detection as protection invites leadership to treat the risk as solved and to deprioritize the remediation or preventive control that would actually remove it.

## Examples

The organization, systems, and requirements in these examples are invented for illustration.

### Example 1: Ranking four requirements

A detection team uses written tiers as its primary method, treats feasibility and effort as constraints within a tier, and sets the build order using urgency and dependencies. Its tier criteria are:

- **High:** credible threat evidence, a path an attacker could use to reach the asset, and a critical asset.
- **Medium:** two of those three.
- **Low:** one or none.

Four candidate requirements are on the backlog:

- **A. Exploitation of the remote access gateway.** The gateway is internet-facing and has a vulnerability listed in the CISA Known Exploited Vulnerabilities (KEV) catalog. A patch is scheduled for ten days from now. The gateway provides remote access to critical internal systems, so its compromise could expose several important assets. Endpoint and gateway logs are already collected.
- **B. Misuse of the billing database service account.** The account should sign in only from two application servers and never interactively. Credential misuse is in the team's threat model, any compromised workstation can attempt to use the account, and the database holds customer billing data. Directory sign-in logs are already collected.
- **C. Movement from workstations to the billing database server.** Remote administration from a workstation to the database server is a credible step toward the same data. The network flow records needed to see it are not collected between those segments, and a project to collect them will finish in about three months.
- **D. A scripting technique in recent news.** Leadership asked about an attack technique reported against retailers. The scripting engine it uses is present on all workstations, which are not critical assets. The endpoint protection product already blocks the reported variant, and administrators use the same engine every day, so a broadly scoped detection would produce a high volume of alerts to investigate.

| Requirement | Tier | Feasibility and effort | Urgency or dependency | Outcome |
| --- | --- | --- | --- | --- |
| A | High | Feasible, low effort | Urgent: ten days until the patch | Build first |
| B | High | Feasible, moderate effort | None | Build second |
| C | High | Not feasible yet | Blocked on telemetry for three months | Record as a telemetry dependency, and reassess when it is resolved |
| D | Medium | Feasible, high ongoing cost | None | Recommend restricting the scripting engine on workstations that do not need it, and revisit after that decision |

Requirement C keeps its high tier even though it cannot be built yet. When the telemetry arrives, the team reassesses its priority and its place in the build order against the other active requirements, because the evidence may have changed in three months. Requirement D is not ignored because it came from the news: the assessment shows existing protection against the reported variant and low impact, and the better response is a preventive recommendation to the team that manages workstation configuration. After the patch for A is installed and verified, the team reassesses A's requirement, as described in Lesson 4.

### Example 2: Answering "are we exposed?"

A director forwards a news article about a vulnerability in a managed file transfer product and asks whether the organization is exposed. Within a day, the team replies:

1. **Present:** yes, in two places. One server is used by the finance team to exchange files with vendors, and one is a test instance.
2. **Reachable:** the finance server is reachable from the internet. The test instance is reachable from the internal network, but not directly from the internet.
3. **Impact:** the finance server holds vendor payment files, so it is critical. The test instance holds no production data.
4. **Existing controls:** neither server restricts which addresses can connect. The vendor's advisory describes the behavior that follows exploitation, and the endpoint agent on both servers collects the process telemetry needed to observe it.
5. **Decision:** the vendor patch will be applied to the finance server under an emergency change within 48 hours, and to the test instance in the next maintenance window. Until then, the network team will restrict the finance server to vendor addresses, and a temporary detection requirement covers processes started by the file transfer service that are not part of its normal activity, which the team records first from recent endpoint data. Both measures will be reviewed after the patch is verified.

The reply answers the question in the order leadership needs it, states what was checked, and ends with a decision and a date. If the product had not been present, the same structure would have produced a short answer that closed the question.

## Operational Considerations

### Keeping the backlog in one place

Prioritization only works if the requirements being ranked are visible together. Requirements spread across tickets, chat threads, and individual notes cannot be compared, and the loudest one tends to win. Keep one backlog, and record for each requirement its status (such as proposed, blocked, in progress, implemented, or retired), its tier, the evidence and confidence behind it, its dependencies, the response chosen (detect, prevent, or accept), and its last-reviewed date. A team that cannot produce this list on request does not yet have a prioritization process, only a queue.

### Who decides

The detection team usually owns the prioritization of its engineering backlog, because it understands feasibility, effort, and existing coverage. That prioritization should reflect the organization's risk priorities, which are set with leadership and asset owners. Others contribute evidence: asset owners know business impact, threat intelligence knows attacker behavior, and vulnerability management knows exposure and remediation status. Disagreements are easier to resolve when the criteria are written down, because the discussion becomes about evidence rather than about whose request matters more. Requests from leadership should enter through the same intake as everything else, with the "are we exposed?" assessment as the first step, so that urgent requests are handled quickly without bypassing the process.

### Reserving capacity for unplanned work

Incidents, newly exploited vulnerabilities, and leadership questions arrive without warning. If every hour of capacity is assigned to planned requirements, each urgent request displaces planned work, and high-priority requirements that are not urgent can wait indefinitely. Reserving part of the team's capacity for unplanned work lets urgent requests be handled without disrupting the planned order. If the reserved capacity is regularly exceeded, review whether the allocation reflects actual demand, whether the planned priorities are still appropriate, and whether the team needs more people.

### Aligning with vulnerability management

Detection and vulnerability management teams often prioritize the same risks with different methods and different data. When they disagree about which exposures matter, compensating requirements can end up attached to vulnerabilities that are about to be patched, while long-deferred ones go uncovered. Sharing inputs avoids this: asset inventory and ownership, exposure and reachability, exploitation evidence, remediation status and dates, and risk exceptions with their compensating controls. A compensating requirement's priority should reflect the risk it addresses and how long the compensating control is likely to be needed. A change to the remediation plan, such as a slipped date or an accelerated patch, should trigger a review of the requirement.

### Checking whether prioritization works

The measure of a prioritization process is whether the team worked on the right things, not how many detections it built. Look back periodically. When incidents or near misses occur, check where the behaviors involved were ranked, and whether a high-tier requirement for them was waiting. Track how long high-tier requirements wait before work starts, how long requirements stay blocked on dependencies, and what share of capacity goes to unplanned work. Requirements that stay blocked for a long time often point to a recurring dependency, such as a telemetry gap, that is worth investing in directly. If behaviors that were ranked low repeatedly appear in incidents, review whether the criteria made good use of the threat evidence, exposure, and impact that were known at the time.

## References

- [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), Cybersecurity and Infrastructure Security Agency, n.d. Retrieved 2026-12-05.
- [Stakeholder-Specific Vulnerability Categorization Guide](https://www.cisa.gov/sites/default/files/publications/cisa-ssvc-guide%20508c.pdf), Cybersecurity and Infrastructure Security Agency, n.d. Retrieved 2026-12-05.
- [Common Vulnerability Scoring System, Version 4.0: User Guide](https://www.first.org/cvss/v4.0/user-guide), Forum of Incident Response and Security Teams, 2025.
