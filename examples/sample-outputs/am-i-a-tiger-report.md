# Am I a Tiger? - Sample Report

**Generated for**: Alex Chen, Senior Software Engineer
**Date**: 2026-01-03
**Data Sources**: GitHub, Slack (Jira unavailable)

---

## Tiger Score: 78/100 (High Tiger)

You are almost certainly a tiger on your team. Your contribution patterns show significant load-bearing work that extends well beyond your official role.

---

## Tiger Score Breakdown

| Dimension | Score | Evidence |
|-----------|-------|----------|
| Emergency Response | 85/100 | Present in 8/10 recent incident channels, 3 weekend escalations |
| Knowledge Hub | 90/100 | Most @mentioned engineer on team, PR reviews span 4 services |
| Cross-Boundary Work | 70/100 | Commits in 3 repos outside your area, but focused scope |
| Off-Hours Load | 65/100 | 18% of commits outside core hours, moderate but notable |
| Go-To Factor | 80/100 | "Ask Alex" appears 23 times in Slack in past month |

---

## Contribution Map

### What Your Job Description Says
- Backend engineer on Payments team
- Own payment processing service
- Participate in on-call rotation

### What You Actually Do
- **Primary**: Backend engineering on Payments (matches title)
- **Hidden Load 1**: De facto incident commander for payment-related outages
- **Hidden Load 2**: Onboarding buddy for 3 new engineers this quarter
- **Hidden Load 3**: Maintain 2 internal tools nobody else understands
- **Hidden Load 4**: Bridge between Payments and Platform teams (attend both standups)
- **Hidden Load 5**: Documentation owner for payment integration guide

---

## Invisible Work Inventory

### High-Value Invisible Work
1. **Incident Response Leadership** (8 incidents, ~40 hours)
   - You're often first responder and coordinator
   - Not reflected in any tickets or sprint work

2. **Cross-Team Translation** (~5 hours/week)
   - Attend Platform standup, relay context to Payments
   - No formal role, but team depends on this

3. **Legacy System Knowledge** (unquantifiable)
   - Only person who understands payment-gateway-v1
   - Gets questions routed to you constantly

### Moderate-Value Invisible Work
4. **Tool Maintenance** (~3 hours/week)
   - payment-debugger and txn-replay tools
   - No owner, no roadmap, but everyone uses them

5. **Informal Mentoring** (~4 hours/week)
   - 3 new engineers, daily questions
   - Not formally assigned as mentor

---

## Visibility Gap Analysis

### What Shows in Formal Systems
- Sprint velocity: Average (you're not closing more tickets than peers)
- PR count: Above average (but reviews aren't weighted)
- On-call metrics: Average response time

### What Doesn't Show
- Incident coordination (no metric captures this)
- Cross-team work (attributed to "the team")
- Tool maintenance (no tickets)
- Onboarding load (informal)
- Knowledge transfer (happens in DMs)

### Gap Severity: **High**

Your formal metrics underrepresent your actual contribution by approximately 40%. This matters because:
- Performance review may not reflect your real impact
- If you leave, multiple things will break that aren't documented
- You're carrying load that isn't visible to resourcing decisions

---

## Risk Assessment

### Bus Factor
If you left tomorrow:
- **payment-gateway-v1**: No one else can debug it
- **Incident coordination**: Team would struggle for 2-3 months
- **Platform relationship**: Information flow would break
- **Internal tools**: Would slowly rot

### Burnout Indicators
- Off-hours work: Moderate (18%) but stable
- Vacation: You took 5 days in past 6 months (below healthy)
- Meeting load: 15 hours/week (on higher end)
- Interrupt frequency: High (based on Slack DM patterns)

**Assessment**: You're sustainable for now, but the load is creeping up. The invisible work compounds.

---

## Visibility Strategy

### Immediate Actions (This Week)
1. **Document payment-gateway-v1** - Even a basic runbook reduces bus factor
2. **Mention incident coordination in next 1:1** - Make manager aware of time spent

### Medium-Term (This Quarter)
3. **Formalize tool ownership** - Get payment-debugger on a roadmap or deprecate it
4. **Request mentoring recognition** - If you're onboarding 3 people, that should be visible
5. **Track cross-team hours** - Just note them for a month to quantify

### For Performance Review
6. **Prepare impact brief** - Use the data from this report
7. **Quantify incident response** - "Coordinated 8 incidents, average resolution 2 hours"
8. **Name the invisible work** - Make it legible to your manager

### What NOT to Do
- Don't become a self-promotion machine
- Don't refuse invisible work (it's valuable and valued by peers)
- Don't assume leadership knows - they probably don't

---

## One-Paragraph Impact Brief

*For performance reviews or career conversations:*

> Beyond my core payments work, I've become a critical part of our incident response (coordinating 8 outages this quarter), maintain two internal tools the team depends on daily, and serve as the bridge between Payments and Platform teams. I've also onboarded 3 new engineers and remain the only person who can debug our legacy payment gateway. This work doesn't show in sprint metrics but represents roughly 40% of my actual contribution.

---

## Proof List

1. **Incident Coordination**: Slack records show I was first responder and coordinator for payment-outage-jan-15, payment-outage-jan-22, payment-gateway-degraded-feb-01, and 5 others. Average time-to-resolution when I coordinated: 1.8 hours.

2. **Knowledge Hub**: I'm the most @mentioned engineer on #payments-eng (147 mentions in 30 days). Typical pattern: "Ask Alex" appears when anyone has questions about payment flows, gateway integration, or debugging tools.

3. **Bus Factor**: payment-gateway-v1 has 94% of commits from me over the past year. No documentation exists. I'm the only person who has successfully debugged a gateway timeout in production.

---

*Generated by Tiger Intelligence / Am I a Tiger? skill*
