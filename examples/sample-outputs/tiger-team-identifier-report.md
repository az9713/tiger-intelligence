# Tiger Team Identifier - Sample Report

**Generated for**: Engineering Leadership, Acme Corp
**Date**: 2026-01-03
**Data Sources**: GitHub, Slack, PagerDuty, Jira

---

## Executive Summary

Your organization has **3 distinct tiger teams** that handle the majority of high-stakes work. These 11 people (out of 85 engineers) are responsible for resolving 73% of critical incidents and unblocking 68% of cross-team dependencies.

**Key Finding**: Your formal org structure doesn't match where work actually happens. The "Platform Team" on your org chart is not your actual platform capability - it's Sarah, Marcus, and occasionally David from three different teams.

**Top Risk**: Sarah Chen represents a single point of failure for 4 critical systems. If she left, you would lose institutional knowledge that would take 6-12 months to rebuild.

---

## Tiger Team Map

### Tiger Team Alpha: "The Firefighters"
**Domain**: Production incidents, outages, customer-impacting issues

| Name | Title | Team (Official) | Tiger Role |
|------|-------|-----------------|------------|
| Sarah Chen | Staff Engineer | Platform | Incident Commander, System Architect |
| Marcus Webb | Senior SRE | Infrastructure | First Responder, Tooling Expert |
| David Park | Senior Engineer | Payments | Domain Expert, Customer Liaison |

**Pattern**: This group self-organizes within minutes of any P1 incident. They're in 92% of incident Slack channels, regardless of which team "owns" the service.

**How They Formed**: Organically over 18 months. Started when Sarah and Marcus both responded to the August 2024 database outage and realized they work well together.

### Tiger Team Beta: "The Shippers"
**Domain**: Critical feature delivery, deadline-driven work

| Name | Title | Team (Official) | Tiger Role |
|------|-------|-----------------|------------|
| Jennifer Liu | Senior Engineer | Growth | Technical Lead, Velocity Driver |
| Ryan Torres | Engineer | Growth | Implementation, Testing |
| Priya Sharma | Senior Engineer | Data | Data Pipeline Expert |
| Tom Bradley | Engineering Manager | Growth | Air Cover, Stakeholder Management |

**Pattern**: When something absolutely must ship by a date, these four end up driving it - even if it's not their team's project.

**How They Formed**: Grew out of the Q3 2025 product launch. Tom explicitly protects their time from other demands.

### Tiger Team Gamma: "The Fixers"
**Domain**: Technical debt, system reliability, "nobody else will do it"

| Name | Title | Team (Official) | Tiger Role |
|------|-------|-----------------|------------|
| Alex Nakamura | Staff Engineer | Core Services | Architecture, Long-term Thinking |
| Lisa Montgomery | Senior Engineer | Platform | Implementation, Documentation |
| Kevin O'Brien | Senior Engineer | Infrastructure | Automation, Tooling |
| Chris Martinez | Engineer | Core Services | Testing, Edge Cases |

**Pattern**: They tackle problems that don't fit in any team's roadmap but will eventually cause outages. Often work on "20% time" that's really 40%.

**How They Formed**: Alex started pulling people in for reliability work. Lisa and Kevin joined because they cared about system health.

---

## Risk Assessment

### Critical Risk: Sarah Chen

**Bus Factor**: Sarah is involved in:
- 4 of your 6 critical services (payment-gateway, auth-service, api-gateway, rate-limiter)
- 73% of P1 incident resolutions
- Architecture decisions for 3 upcoming projects
- Mentoring 4 junior engineers

**Knowledge Concentration**:
- Only person who understands auth-service v1 → v2 migration plan
- Maintains mental model of system interactions nobody else has
- Knows which "temporary" workarounds are load-bearing

**Departure Impact**: If Sarah left tomorrow:
- P1 resolution time would increase by estimated 2-3x for 6 months
- Auth migration would stall or need to be re-planned
- 4 mentees would lose their primary technical guide
- Institutional knowledge gap would be severe

**Mitigation Priority**: **URGENT**

### High Risk: Marcus Webb

**Bus Factor**: Marcus owns:
- All production monitoring and alerting
- Incident response tooling
- On-call training program
- Kubernetes cluster knowledge

**Departure Impact**:
- Monitoring would degrade within weeks without maintenance
- New engineers wouldn't know how to handle incidents
- K8s cluster changes would become risky

**Mitigation Priority**: **HIGH**

### Moderate Risk: Jennifer Liu + Team Beta

**Concern**: Team Beta is effective but fragile. They depend on Tom providing air cover. If Tom leaves or gets reassigned, the team loses its protection and may disperse.

**Mitigation Priority**: **MEDIUM**

---

## Protection Check

### Are You Helping or Hurting Your Tigers?

| Question | Assessment |
|----------|------------|
| Are tigers recognized in performance reviews? | **Partially** - Sarah and Marcus got strong reviews, but incident work isn't formally tracked |
| Do processes support or hinder them? | **Mixed** - They often skip processes to move fast, which works but isn't sustainable |
| Do dashboards reflect their work? | **No** - Your velocity metrics don't capture incident response, cross-team work, or reliability improvements |
| Are they burning out? | **Warning signs** - Sarah hasn't taken vacation in 4 months, Marcus has highest off-hours commit rate |

### What Your Dashboards Say vs. Reality

**Dashboard says**: Team Alpha has "average" velocity (they close fewer sprint tickets)
**Reality**: They're your most valuable engineers - just doing work that doesn't generate tickets

**Dashboard says**: Kevin O'Brien is "underperforming" (low PR count)
**Reality**: He's automating infrastructure that will save 100 engineering hours/month

---

## De-risking Plan

### Immediate (Next 2 Weeks)

1. **Document auth-service migration plan** - Sarah writes it down, Lisa reviews
2. **Shadow program for incidents** - Every P1, someone shadows Sarah or Marcus
3. **Tom formally protects Team Beta** - Make it official, not informal

### Short-term (Next Quarter)

4. **Cross-train Marcus's monitoring knowledge** - Kevin is best candidate
5. **Create incident response runbooks** - Tiger Team Alpha documents their patterns
6. **Recognize invisible work in reviews** - Add "organizational contribution" dimension

### Medium-term (Next 6 Months)

7. **Develop Tiger Team Gamma's successor** - They need a junior member learning the work
8. **Formalize Tiger Team structure** - Consider making incident response a real rotation
9. **Reduce Sarah's scope** - She's carrying too much; something needs to transfer

---

## Organizational Insights

### The Real Org Chart

Your official org chart shows 8 teams with clear boundaries. Your actual org chart shows:
- **Tiger Team Alpha** spans 3 official teams but operates as one unit
- **Tiger Team Beta** is mostly Growth but pulls in Data when needed
- **Tiger Team Gamma** is invisible to org structure but critical to reliability

### Why This Matters

1. **Resource allocation is wrong** - You're investing in teams, but value comes from tiger teams
2. **Metrics are misleading** - Sprint velocity doesn't capture where work happens
3. **Risk is concentrated** - 11 people carry weight meant for 85
4. **Succession is weak** - Tigers aren't developing replacements

---

## Recommendations for Leadership

1. **Acknowledge tiger teams exist** - Stop pretending the org chart is reality
2. **Protect, don't formalize** - Tigers work because they're informal; don't bureaucratize them
3. **Invest in knowledge transfer** - Make it someone's job to reduce bus factor
4. **Fix your metrics** - Add organizational contribution to performance tracking
5. **Watch for burnout** - Your best people are carrying too much

---

*Generated by Tiger Intelligence / Tiger Team Identifier skill*
