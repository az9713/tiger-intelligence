# Tiger Intelligence Quick Start Guide

Get started with Tiger Intelligence in minutes. This guide provides hands-on examples you can try right away.

## Table of Contents

1. [30-Second Setup](#30-second-setup)
2. [Your First Win](#your-first-win)
3. [Use Case 1: Discover Your Hidden Impact](#use-case-1-discover-your-hidden-impact)
4. [Use Case 2: Prepare for Performance Review](#use-case-2-prepare-for-performance-review)
5. [Use Case 3: Explain Your Job to Your Manager](#use-case-3-explain-your-job-to-your-manager)
6. [Use Case 4: Identify Your Organization's Tigers](#use-case-4-identify-your-organizations-tigers)
7. [Use Case 5: Audit a Suspicious Dashboard](#use-case-5-audit-a-suspicious-dashboard)
8. [Use Case 6: Assess Key Person Risk](#use-case-6-assess-key-person-risk)
9. [Use Case 7: Check Your Team's Burnout Risk](#use-case-7-check-your-teams-burnout-risk)
10. [Use Case 8: Map Roadmap Dependencies](#use-case-8-map-roadmap-dependencies)
11. [Use Case 9: Document Messy Work After a Crisis](#use-case-9-document-messy-work-after-a-crisis)
12. [Use Case 10: Plan Knowledge Transfer](#use-case-10-plan-knowledge-transfer)
13. [Use Case 11: Advocate for a Promotion](#use-case-11-advocate-for-a-promotion)
14. [Use Case 12: Reduce Your Own Tiger Load](#use-case-12-reduce-your-own-tiger-load)
15. [What's Next](#whats-next)

---

## 30-Second Setup

### Already have Claude Code?

```bash
# Run with Tiger Intelligence plugins
claude --plugin-dir /path/to/tiger-intelligence/plugins/tiger-core \
       --plugin-dir /path/to/tiger-intelligence/plugins/tiger-ics
```

### Don't have Claude Code?

```bash
# 1. Install Claude Code
npm install -g @anthropic-ai/claude-code

# 2. Clone Tiger Intelligence
git clone https://github.com/your-username/tiger-intelligence.git

# 3. Run it
cd tiger-intelligence
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics
```

### Choose Your Plugin

| Your Role | Plugin to Load |
|-----------|---------------|
| Individual Contributor | tiger-ics |
| Leader / Executive | tiger-leaders |
| PM / Team Lead | tiger-leads |

---

## Your First Win

Let's get you a quick win in under 5 minutes.

> **See a real example**: View an [actual test run transcript](https://gisthost.github.io/?bda76c838b3cb0786333867f96bd0a52/index.html) or read the [annotated test run](../examples/test-runs/am-i-a-tiger-test-run.md).

### Step 1: Start Claude with Tiger Intelligence

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics
```

### Step 2: Ask the Magic Question

Type:
```
Am I a tiger on my team?
```

### Step 3: Answer 4-5 Questions

Claude will ask questions like:
- What's your role?
- What do you actually spend time on?
- How often do you get pulled into urgent situations?
- What would break if you took vacation?

### Step 4: Get Your Tiger Score

In under 5 minutes, you'll have:
- A Tiger Score (0-100)
- A map of your hidden contributions
- Specific recommendations

**That's it!** You now know something valuable about your organizational role.

---

## Use Case 1: Discover Your Hidden Impact

**Scenario**: You feel like you do more than your metrics show, but you can't articulate it.

**Time**: 10 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics
```

Then say:
```
I want to understand if I'm carrying hidden organizational load that isn't
reflected in my formal metrics.
```

### Questions You'll Answer

1. What's your official role and team?
2. What do you actually spend your time on?
3. How often do you get pulled into urgent situations?
4. Who contacts you when things break?
5. What would happen if you took 2 weeks off?

### What You'll Learn

- **Tiger Score**: A 0-100 measure of hidden load
- **Contribution Map**: What you actually do vs. job description
- **Hidden Work Inventory**: Specific tasks that aren't tracked

### Example Insight

> "You spend approximately 20% of your time on cross-team PR reviews that
> aren't tracked anywhere. This creates significant value but isn't
> reflected in your velocity metrics."

---

## Use Case 2: Prepare for Performance Review

**Scenario**: Your review is coming up and you want to make sure your real contributions are recognized.

**Time**: 15 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics
```

Then say:
```
My performance review is coming up. Help me identify where my valuable
work isn't being recognized so I can address it.
```

### Questions You'll Answer

1. What metrics does your team use?
2. What work do you do that doesn't create tickets?
3. Who benefits from your informal work?
4. What are you most worried about for your review?

### What You'll Get

- **Visibility Gap Analysis**: Work that creates value but isn't tracked
- **Impact Brief**: Concrete talking points for your review
- **Evidence Collection Plan**: How to document your contributions

### Example Output

```
VISIBILITY GAPS IDENTIFIED:

1. CROSS-TEAM SUPPORT (High Impact, Zero Visibility)
   - 15 hours/week helping Infrastructure team
   - Not reflected in any Jira tickets
   - Recommendation: Request formal liaison role or tracking

2. MENTORING (Medium Impact, Low Visibility)
   - Weekly sessions with 2 junior engineers
   - Only visible through their improved output
   - Recommendation: Propose mentorship program

3. INCIDENT RESPONSE (High Impact, Partial Visibility)
   - On 80% of Sev-1 incidents regardless of rotation
   - Shows in PagerDuty but not linked to performance
   - Recommendation: Include incident stats in review
```

---

## Use Case 3: Explain Your Job to Your Manager

**Scenario**: Your manager doesn't understand what you actually do, and your 1:1s feel disconnected from reality.

**Time**: 10 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics
```

Then say:
```
Help me create a clear picture of what I actually do, so I can explain
it to my manager who seems to think I'm working on different things.
```

### What You'll Get

- **Role Reality Map**: Comparison of job description vs. actual work
- **Time Allocation**: Where your hours actually go
- **Translation Guide**: How to explain technical/invisible work

### Example Conversation Starter

Claude might help you prepare something like:

> "Based on my analysis, here's what my week actually looks like:
> - 40% Feature work (what's in Jira)
> - 25% Cross-team support (not tracked)
> - 20% Incident response (in PagerDuty, not linked to me)
> - 15% Code review and mentoring
>
> The feature work is what we discuss in our 1:1s, but it's less than
> half of my actual contribution."

---

## Use Case 4: Identify Your Organization's Tigers

**Scenario**: You're a leader who suspects everything depends on a few key people, but you don't know who they are.

**Time**: 20 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-leaders
```

Then say:
```
I'm a VP of Engineering. I think our organization depends on a few key
people who aren't formally recognized. Help me identify who they are.
```

### Questions You'll Answer

1. When production breaks at 2 AM, who actually fixes it?
2. Who do people go to when they're stuck, regardless of team?
3. Who was involved in your last major incident?
4. What would happen if [specific person] left?

### What You'll Get

- **Tiger Team Map**: Informal groups who actually solve problems
- **Key Person Dependencies**: Who the org can't function without
- **Risk Assessment**: What happens if key people leave
- **De-risking Recommendations**: How to reduce dependency

### Example Output

```
TIGER TEAMS IDENTIFIED:

TEAM 1: "Crisis Response Unit" (Forms during incidents)
Members: Sarah (Platform), Marcus (SRE), David (Customer Eng)
Pattern: These 3 show up together on 90% of Sev-1 incidents
Risk: None report to the same manager; work is invisible

TEAM 2: "Release Train" (Makes releases actually ship)
Members: Jennifer (Release), Tom (Infrastructure), Lisa (QA)
Pattern: Last 4 releases were saved by this group
Risk: Tom is single point of failure for deployment

KEY PERSON RISKS:
- Sarah: Only person who understands authentication system
- Marcus: All K8s knowledge in his head
- Tom: No one else can do production deployments
```

---

## Use Case 5: Audit a Suspicious Dashboard

**Scenario**: Leadership loves a new "productivity dashboard" but you suspect it's measuring the wrong things.

**Time**: 15 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-leaders
```

Then say:
```
We have a new engineering dashboard that leadership uses to evaluate
teams. I'm worried it's measuring activity instead of outcomes. Help
me audit it.
```

### Questions You'll Answer

1. What metrics does the dashboard show?
2. Can these metrics be gamed?
3. Give an example where a "green" dashboard didn't match reality
4. What important work doesn't show up on the dashboard?

### What You'll Get

- **Metric Validity Assessment**: What each metric actually measures
- **Blind Spot Analysis**: Important work the dashboard misses
- **Gaming Potential**: How metrics could be manipulated
- **Recommendations**: How to improve measurement

### Example Output

```
DASHBOARD AUDIT RESULTS:

METRIC: Story Points Completed Per Sprint
- What it measures: Volume of pre-planned work
- What it misses: Incident response, unplanned work, cross-team help
- Gaming potential: HIGH - Split stories into smaller pieces
- Validity: LOW for measuring actual value delivery

METRIC: Code Review Turnaround Time
- What it measures: Speed of approving PRs
- What it misses: Quality of reviews, knowledge sharing
- Gaming potential: MEDIUM - Quick approvals without review
- Validity: MEDIUM - speed matters but isn't everything

BLIND SPOTS:
- Cross-team collaboration (invisible)
- Customer escalation handling (separate system)
- Technical debt reduction (no stories created)
- Mentoring and onboarding (completely invisible)
```

---

## Use Case 6: Assess Key Person Risk

**Scenario**: You're a new leader and want to understand what breaks if specific people leave.

**Time**: 15 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-leaders
```

Then say:
```
I'm new to this organization. I need to understand which individuals
we depend on most, and what would break if they left.
```

### Questions You'll Answer

1. Who's been here the longest on critical systems?
2. Who gets asked questions by everyone?
3. What systems have single owners?
4. When was the last time each critical person took vacation?

### What You'll Get

- **Key Person Inventory**: Who knows what
- **Dependency Analysis**: What depends on each person
- **Vacation Test Results**: What happens when they're away
- **Risk Mitigation Plan**: How to reduce dependency

### Example Output

```
KEY PERSON RISK ASSESSMENT

CRITICAL RISK (Organization-wide impact):
┌────────────────────────────────────────────────────────────┐
│ Person: Angela Martinez (Senior SRE)                       │
│ Tenure: 6 years                                            │
│ Critical Knowledge:                                        │
│   - Entire Kubernetes configuration                        │
│   - Production deployment process                          │
│   - Vendor relationships (AWS, Datadog)                    │
│ Last vacation: 340 days ago                                │
│ If they leave: Production deployments stop                 │
│ Mitigation urgency: IMMEDIATE                              │
└────────────────────────────────────────────────────────────┘

HIGH RISK (Team-level impact):
[Additional people listed...]
```

---

## Use Case 7: Check Your Team's Burnout Risk

**Scenario**: You lead a team and worry some people might be burning out.

**Time**: 15 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-leads
```

Then say:
```
I'm worried about burnout on my team. Help me assess who might be at
risk and what I can do about it.
```

### Questions You'll Answer

1. Who are your key contributors?
2. Have you noticed changes in their behavior?
3. How has their workload changed recently?
4. Who's been doing the most off-hours work?

### What You'll Get

- **Burnout Risk Assessment**: Per-person analysis
- **Warning Signs Detected**: Specific signals
- **Workload Analysis**: How work is distributed
- **Intervention Suggestions**: What to do

### Example Output

```
BURNOUT RISK ASSESSMENT

HIGH RISK:
┌────────────────────────────────────────────────────────────┐
│ Name: Kevin Park                                           │
│ Role: Senior Engineer                                      │
│ Warning Signs:                                             │
│   - Off-hours commits: 12 in past 2 weeks                  │
│   - Weekend work: 3 of last 4 weekends                     │
│   - PTO used: 2 days in past 6 months                      │
│   - Incident involvement: Up 40% from baseline             │
│                                                            │
│ Recommended Actions:                                       │
│   1. Have direct conversation about workload               │
│   2. Identify work that can be delegated                   │
│   3. Enforce PTO before end of quarter                     │
│   4. Review if they're being pulled into too many things   │
└────────────────────────────────────────────────────────────┘
```

---

## Use Case 8: Map Roadmap Dependencies

**Scenario**: You're planning next quarter and want to know if your plans secretly depend on specific people.

**Time**: 20 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-leads
```

Then say:
```
I'm planning our Q2 roadmap. Help me understand which specific people
our plans actually depend on, not just teams.
```

### Questions You'll Answer

1. What are your major initiatives?
2. For each, who has the expertise to do it?
3. Who would you call if each area had problems?
4. What happens when key people take vacation?

### What You'll Get

- **Dependency Map**: Which people each initiative depends on
- **Critical Path Analysis**: Single points of failure
- **Risk Assessment**: What happens if people are unavailable
- **Mitigation Strategies**: How to reduce dependencies

### Example Output

```
ROADMAP DEPENDENCY MAP

Initiative: Payment System Migration
├── Backend work: 60% depends on Sarah Chen
│   └── Risk: HIGH - she's only one who knows legacy system
├── Database migration: 100% depends on Omar Hassan
│   └── Risk: CRITICAL - no one else can do this
└── Testing: Split across team (LOW risk)

Initiative: Analytics Dashboard v2
├── Data pipeline: Marcus Webb only
│   └── Risk: HIGH - specific knowledge required
├── Frontend: Shared knowledge (LOW risk)
└── PM coordination: Split (LOW risk)

RECOMMENDATION: Delay Payment Migration until Omar
cross-trains at least one other person on database work.
Current plan has unacceptable key-person risk.
```

---

## Use Case 9: Document Messy Work After a Crisis

**Scenario**: Your team just heroically saved a major incident, but none of it will show up in any system.

**Time**: 15 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-leads
```

Then say:
```
We just finished resolving a major incident. The official post-mortem
won't capture what really happened. Help me document the real story.
```

### Questions You'll Answer

1. What triggered the incident?
2. Who was actually involved (not just who was "on-call")?
3. Walk through the timeline - what decisions were made?
4. What would you do differently?

### What You'll Get

- **Timeline Reconstruction**: What actually happened
- **Contribution Documentation**: Who did what
- **Decision Log**: Key choices and their rationale
- **Lessons Learned**: Insights for next time

### Example Output

```
INCIDENT RECONSTRUCTION

Incident: Customer database corruption
Duration: 14 hours
Official team: 3 people (on-call + managers)
Actual team: 8 people across 4 different orgs

TIMELINE:
02:15 - Alert fires, on-call engineer responds
02:30 - Escalates to Sarah Chen (not on-call but needed)
02:45 - Sarah pages Marcus Webb (infrastructure expertise)
03:00 - Angela joins (production access)
[detailed timeline continues...]

UNRECOGNIZED CONTRIBUTIONS:
- Sarah Chen: 6 hours leading technical response
- Marcus Webb: Identified root cause at 04:30
- David Kim: Customer communication (prevented 3 cancellations)

RECOMMENDATION: Include in next perf cycle for all 8
actual responders, not just official 3.
```

---

## Use Case 10: Plan Knowledge Transfer

**Scenario**: A key person is leaving (or might leave) and you need to capture what they know.

**Time**: 20 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-leads
```

Then say:
```
One of our key engineers is leaving next month. Help me plan how to
capture their knowledge before they go.
```

### Questions You'll Answer

1. What systems do they own?
2. What do people ask them about?
3. Who currently depends on their expertise?
4. What documentation exists today?

### What You'll Get

- **Knowledge Inventory**: What they know that others don't
- **Dependency Map**: Who needs their knowledge
- **Transfer Plan**: Step-by-step knowledge capture
- **Documentation Gaps**: What needs to be written

### Example Output

```
KNOWLEDGE TRANSFER PLAN

Person Leaving: Angela Martinez
Departure: 30 days

CRITICAL KNOWLEDGE (Must transfer):
1. Kubernetes cluster configuration
   - Current docs: None
   - Transfer to: Tom Bradley
   - Sessions needed: 3 pairing sessions (4 hours each)

2. Production deployment process
   - Current docs: Outdated wiki
   - Transfer to: Jennifer Liu + Sarah Chen
   - Sessions needed: 2 walkthroughs + 2 supervised deployments

3. AWS account management
   - Current docs: Partial
   - Transfer to: Infrastructure team
   - Sessions needed: 1 overview + credential handoff

TIMELINE:
Week 1: Kubernetes deep dives (Tom)
Week 2: Deployment training (Jennifer, Sarah)
Week 3: AWS handoff + documentation review
Week 4: Shadow deployments + final knowledge checks
```

---

## Use Case 11: Advocate for a Promotion

**Scenario**: You want a promotion but your manager doesn't see your full contribution.

**Time**: 15 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics
```

Then say:
```
I want to make a case for promotion. Help me document my actual impact
in a way my manager will understand.
```

### Questions You'll Answer

1. What's your current level and target level?
2. What does the next level require?
3. What work have you done that meets those requirements?
4. What invisible work isn't being counted?

### What You'll Get

- **Level Gap Analysis**: Current vs. required
- **Evidence Portfolio**: Proof of level-appropriate work
- **Visibility Fixes**: How to make hidden work count
- **Promotion Narrative**: Story to tell your manager

### Example Output

```
PROMOTION CASE: Senior Engineer → Staff Engineer

REQUIREMENTS FOR STAFF:
✅ Technical leadership across teams
✅ Mentoring other engineers
⚠️  Project ownership (documented)
❌ Architectural influence (visibility problem)

YOUR ACTUAL IMPACT:
- Architectural reviews: 15 in past quarter (not tracked)
- Cross-team PR reviews: 120 (counted as "velocity hit")
- Mentoring: 3 engineers (informal, not credited)
- Incident leadership: 5 major incidents (in PagerDuty only)

VISIBILITY PROBLEM:
Your architectural influence is real but invisible.
Reviews happen in Slack, not in any tracked system.

RECOMMENDATIONS:
1. Propose architecture review process (formalizes your work)
2. Request architecture decision records (ADRs)
3. Compile incident leadership metrics from PagerDuty
4. Ask mentees to document your contributions
```

---

## Use Case 12: Reduce Your Own Tiger Load

**Scenario**: You've realized you're a tiger and want to reduce your load without dropping things.

**Time**: 20 minutes

### What to Do

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics
```

Then say:
```
I think I'm carrying too much hidden load. Help me figure out how to
reduce it without things breaking.
```

### Questions You'll Answer

1. What hidden work do you do?
2. Who else could do each type of work?
3. What would it take to train someone?
4. What can you just stop doing?

### What You'll Get

- **Load Inventory**: Everything you're carrying
- **Delegation Analysis**: Who could take what
- **Training Plan**: How to transfer knowledge
- **Stop Doing List**: Things that can just end

### Example Output

```
TIGER LOAD REDUCTION PLAN

Current hidden load: ~20 hours/week

DELEGATE (High impact, others can learn):
┌─────────────────────────────────────────────────────────────┐
│ Task: Cross-team PR reviews (8 hrs/week)                    │
│ Can train: Sarah (frontend), Tom (backend)                  │
│ Training time: 2 weeks of pair reviews                      │
│ Risk: Temporary quality dip                                 │
│ Action: Propose PR review rotation to manager               │
└─────────────────────────────────────────────────────────────┘

AUTOMATE (Recurring manual work):
- Deployment health checks (2 hrs/week) → Write script
- Customer report generation (1 hr/week) → Automated dashboard

DOCUMENT (Knowledge in your head):
- K8s troubleshooting steps → Runbook
- Customer escalation contacts → Shared doc

STOP DOING (Low value):
- Weekly FYI meeting (1 hr/week) → Request async update
- Legacy system babysitting (3 hrs/week) → Propose deprecation

Expected time savings after 30 days: 12 hours/week
```

---

## What's Next

### Connect Your Data

Tiger Intelligence works better with data connections. See [MCP-SETUP.md](MCP-SETUP.md) to connect:
- GitHub (commit patterns, PR reviews)
- Slack (@mentions, help patterns)
- Jira/Linear (ticket assignments)
- PagerDuty (incident involvement)
- Calendar (meeting load)

### Go Deeper

- **Full User Guide**: [USERS.md](USERS.md)
- **Understanding Results**: [USERS.md#understanding-your-results](USERS.md#understanding-your-results)
- **Tips for Better Results**: [USERS.md#tips-for-better-results](USERS.md#tips-for-better-results)

### Having Problems?

Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues and solutions.

### Want to Contribute?

See [CONTRIBUTING.md](../CONTRIBUTING.md) for how to improve Tiger Intelligence.
