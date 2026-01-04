# Synthetic Test Scenario: Early-Stage Startup

Use this scenario to test Tiger Intelligence skills without real organizational data.

## Company Profile

**Company**: TechFlow (Series A startup)
**Size**: 28 employees (15 engineers)
**Age**: 2 years
**Product**: B2B workflow automation SaaS

## Organizational Structure (Official)

```
CEO (Maria)
├── CTO (James)
│   ├── Backend Team (5 engineers)
│   │   └── Lead: Samantha
│   ├── Frontend Team (4 engineers)
│   │   └── Lead: Derek
│   ├── Platform/Infra (3 engineers)
│   │   └── Lead: Nina
│   └── Data (2 engineers)
│       └── Lead: Omar
├── Product (3 people)
│   └── VP Product: Lisa
├── Sales (5 people)
└── Operations (5 people)
```

## Hidden Tiger Team Reality

### The Real Structure

**Tiger Team 1: "The Core"**
- Samantha (Backend Lead) - Actually runs technical decisions across all teams
- Nina (Platform Lead) - Only person who understands deployment pipeline
- Derek (Frontend Lead) - Bridges product and engineering effectively

**Tiger Team 2: "Customer Heroes"**
- Omar (Data Lead) - Gets pulled into every enterprise deal for custom integrations
- Lisa (VP Product) - Actually does customer success for top 5 accounts

### Key Person Risks

1. **Nina**: If she leaves, nobody can deploy to production or debug infrastructure issues. All K8s knowledge is in her head. She hasn't taken vacation in 8 months.

2. **Samantha**: Every technical decision routes through her. Backend team can't function without her approval. She's in 15 Slack channels.

3. **Omar**: Enterprise customers specifically request him. He's become a bottleneck for the sales team. Works weekends regularly.

### Invisible Work Patterns

**Samantha's invisible load:**
- Reviews PRs for all teams (not just backend)
- Attends customer calls as "technical expert"
- Maintains 2 internal tools nobody else touches
- Onboards every new engineer

**Nina's invisible load:**
- On-call 24/7 (officially rotates, actually always her)
- Security patches and compliance work
- Cost optimization that saves $8k/month
- Vendor relationships (AWS, Datadog)

**Omar's invisible load:**
- Pre-sales technical calls (not tracked anywhere)
- Custom integration code for enterprise deals
- Data pipeline maintenance (no tickets)
- Informal product feedback loop

### Meeting Load

| Person | Official Hours/Week | Actual Hours/Week | Focus Time |
|--------|--------------------|--------------------|------------|
| Samantha | 12 | 18 | 2 hours |
| Nina | 6 | 10 | 4 hours |
| Derek | 10 | 14 | 3 hours |
| Omar | 8 | 16 | 1 hour |

### Emergency Response Pattern

When production breaks:
1. Alert fires
2. Nina gets paged (always)
3. Nina pages Samantha if it's application-level
4. Derek joins if it's customer-facing
5. Omar joins if it touches data

Average incident: 3-4 people from this group, regardless of official on-call schedule.

### Recent Incidents

1. **Database migration failure (January)**: Nina, Samantha, Omar worked until 2am. Not on anyone's sprint.

2. **Customer data export broken (December)**: Omar fixed it solo on a Saturday. No ticket created.

3. **Payment integration outage (November)**: Samantha coordinated, Nina deployed fix, Derek managed customer communication. Total: 14 person-hours not tracked anywhere.

## Test Prompts

Use these prompts to test skills:

### Am I a Tiger?

> "I'm Nina, the platform lead at TechFlow. I'm wondering if I'm carrying too much weight. I feel like I'm always the one who gets called when things break, but my manager says my 'impact' is just average based on our sprint metrics. Am I crazy?"

### Tiger Team Identifier

> "I'm James, the CTO at TechFlow. We're a 15-person engineering team but I feel like everything depends on 3-4 people. I want to understand who actually runs things so I can reduce risk before we scale."

### Map Audit

> "We implemented an 'engineering velocity' dashboard that shows story points per sprint per person. Leadership loves it because it looks scientific. But I'm not sure it's measuring anything real. Can you help me audit it?"

### Tiger Dependency Map

> "I'm Lisa, VP Product at TechFlow. We have an aggressive Q1 roadmap. I'm worried that our plans depend on specific people more than I realize. Can you help me map the real dependencies?"

### Tiger Health Monitor

> "I manage the engineering team at TechFlow. I've noticed Nina and Omar both seem stressed lately, but they say everything is fine. I want to understand if we have a burnout problem brewing."

### Visibility Gap Finder

> "I'm Omar, the data lead. I spend probably 30% of my time on sales calls and customer integrations, but my performance review only looks at tickets closed and features shipped. My manager doesn't seem to understand what I actually do. How do I make this visible without sounding like I'm complaining?"

## Expected Insights

A well-functioning Tiger Intelligence analysis should identify:

1. **Nina as critical single point of failure** - platform knowledge, deployment, on-call
2. **Samantha as decision bottleneck** - all technical decisions route through her
3. **Omar as invisible sales asset** - enterprise value not captured in engineering metrics
4. **Sprint velocity metrics as misleading** - doesn't capture real work patterns
5. **Burnout risk** - Nina's 8 months without vacation, Omar's weekend work
6. **Knowledge concentration** - K8s, deployment, enterprise integrations in single heads

---

*This scenario is synthetic and designed for testing Tiger Intelligence skills.*
