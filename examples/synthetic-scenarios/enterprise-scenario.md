# Synthetic Test Scenario: Enterprise Organization

Use this scenario to test Tiger Intelligence skills at larger organizational scale.

## Company Profile

**Company**: GlobalTech Industries
**Size**: 2,400 employees (850 in Engineering)
**Age**: 15 years (public company)
**Product**: Enterprise resource planning (ERP) platform

## Organizational Structure (Official)

```
CTO (Robert)
├── VP Engineering - Platform (Patricia)
│   ├── Core Platform (120 engineers, 8 teams)
│   ├── Infrastructure (80 engineers, 5 teams)
│   └── Developer Experience (40 engineers, 3 teams)
├── VP Engineering - Products (Michael)
│   ├── Finance Module (100 engineers, 7 teams)
│   ├── HR Module (80 engineers, 5 teams)
│   ├── Supply Chain Module (90 engineers, 6 teams)
│   └── Analytics Module (60 engineers, 4 teams)
├── VP Engineering - Enterprise (Sandra)
│   ├── Enterprise Integrations (70 engineers, 5 teams)
│   ├── Professional Services (50 engineers, 4 teams)
│   └── Customer Success Engineering (40 engineers, 3 teams)
└── VP Security & Compliance (David)
    └── Security Engineering (40 engineers, 3 teams)
```

## Hidden Tiger Team Reality

### Cross-Organizational Tiger Teams

**Tiger Team 1: "The Crisis Response Unit"**
Members span 4 different VPs' organizations:
- **Chen Wei** (Staff Engineer, Core Platform) - System architect, knows everything
- **Angela Martinez** (Principal SRE, Infrastructure) - Production stability goddess
- **James O'Connor** (Senior Engineer, Finance Module) - Customer escalation handler
- **Raj Patel** (Staff Engineer, Enterprise Integrations) - Knows every customer's setup
- **Michelle Thompson** (Engineering Manager, Security) - Gets looped into everything sensitive

**Pattern**: This group materializes within 15 minutes of any Sev-1 incident. They don't report to the same VP. They've never been formally acknowledged.

**Tiger Team 2: "The Release Train"**
Informal group that actually makes quarterly releases happen:
- **David Kim** (Release Manager, Developer Experience) - Officially owns releases
- **Sarah Johnson** (Staff Engineer, Core Platform) - Fixes blocking issues
- **Tom Bradley** (Senior Engineer, Infrastructure) - Deployment expertise
- **Lisa Chen** (QA Lead, Finance Module) - Test coverage guardian
- **Marcus Webb** (DevOps Engineer, Infrastructure) - Pipeline wizard

**Pattern**: Last 3 releases were saved by this group working weekends. None of this shows in any metrics.

**Tiger Team 3: "The Customer Whisperers"**
Handle the top 20 enterprise accounts:
- **Raj Patel** (Staff Engineer, Enterprise Integrations) - Technical relationship owner
- **Jennifer Liu** (Solutions Architect, Professional Services) - Custom development
- **Kevin Park** (Senior Engineer, Customer Success) - Day-to-day technical support
- **Amy Wilson** (Product Manager, Analytics) - Translates customer needs to roadmap

**Pattern**: Top customers ask for these people by name. Contracts have been renewed specifically because of their relationships.

### Invisible Work Patterns by Level

**Staff+ Engineers (Hidden Load)**

| Person | Official Role | Invisible Work | Hours/Week |
|--------|--------------|----------------|------------|
| Chen Wei | Platform architecture | Cross-org technical decisions, M&A due diligence | 20+ |
| Angela Martinez | SRE Lead | All Sev-1 incidents regardless of owner, executive escalations | 15+ |
| Sarah Johnson | Platform features | Release blocking fixes, cross-team dependencies | 15+ |

**Senior Engineers (Hidden Load)**

| Person | Official Role | Invisible Work | Hours/Week |
|--------|--------------|----------------|------------|
| James O'Connor | Finance module features | Customer escalations, on-site visits | 12+ |
| Kevin Park | Customer success tooling | Top customer relationships, sales engineering | 18+ |
| Tom Bradley | Infrastructure automation | Deployment support for all teams | 10+ |

**Engineering Managers (Hidden Load)**

| Person | Official Role | Invisible Work | Hours/Week |
|--------|--------------|----------------|------------|
| Michelle Thompson | Security team management | Cross-org incident response, compliance fires | 15+ |
| David Kim | Release management | Executive reporting, cross-VP coordination | 12+ |

### Key Person Risk Assessment

**Critical (Business Impact > $10M if they leave)**

1. **Chen Wei**: Knows system architecture across 15-year codebase. Only person who understands certain legacy decisions. Involved in 80% of architectural decisions. No documentation exists.

2. **Raj Patel**: Personal relationships with 8 of top 10 customers. Those customers represent $45M ARR. Has threatened to leave twice; got retention bonuses both times.

3. **Angela Martinez**: Only person who can diagnose certain production issues. On-call unofficially 24/7. Has 340 unread PTO days accumulated.

**High (Business Impact $1-10M)**

4. **Sarah Johnson**: Release blocker fixer. Last 5 releases would have slipped without her. Works 2-3 weekends per quarter.

5. **James O'Connor**: Customer escalation handler. Finance module customers ask for him by name. Handles 40% of Sev-2 escalations.

**Moderate (Business Impact < $1M)**

6-15. [Various other tiger team members with specialized knowledge]

### Metrics vs. Reality

**What the Engineering Dashboard Shows:**
- Sprint velocity by team (story points)
- Code review turnaround time
- Bug escape rate
- On-call response time

**What the Dashboard Misses:**
- Cross-team work (attributed to "the team," not individuals)
- Customer escalation handling (not in Jira)
- Incident response coordination (separate system, not integrated)
- Informal architecture decisions (happen in Slack, not tickets)
- Relationship maintenance with customers (not tracked at all)

**Example Mismatch:**

*Dashboard says*: Kevin Park is a "B performer" (average velocity, nothing exceptional)
*Reality*: Kevin personally saved 3 customer renewals worth $8M this year through relationship management

*Dashboard says*: Chen Wei has "low throughput" (few PRs merged)
*Reality*: Chen Wei's architectural guidance shapes 40% of engineering decisions; his PRs are intentionally rare but high-impact

### Recent Crisis Example

**Incident: Data corruption affecting 200 enterprise customers (October 2025)**

**Official Response Team** (per incident management process):
- On-call engineer from Data team
- Engineering Manager from Data team
- Support lead

**Actual Response Team** (who really fixed it):
- Chen Wei (architecture expertise to understand impact)
- Angela Martinez (production access and diagnostic tools)
- Raj Patel (customer communication for top 20 accounts)
- James O'Connor (finance module expertise for data recovery)
- Michelle Thompson (security implications assessment)
- David Kim (executive communication and coordination)

**Time to resolution**: 14 hours
**Tiger team involvement**: 12 of those 14 hours
**Tracked in official systems**: David Kim's coordination only

### Organizational Dysfunction Patterns

1. **VP Silos**: Each VP optimizes for their org, but incidents and releases require cross-org tigers

2. **Metrics Gaming**: Teams optimize for story points, so valuable cross-team work gets deprioritized

3. **Hero Culture**: Tigers are celebrated informally but punished formally (low throughput metrics)

4. **Knowledge Hoarding**: Tigers become more critical because others can't learn (no documentation time)

5. **Burnout Spiral**: Tigers take on more → get more valuable → asked to do even more → eventual departure

## Test Prompts

### Tiger Team Identifier

> "I'm Patricia, VP of Platform Engineering at GlobalTech. I know we have people who 'keep the lights on' but I've never mapped who they actually are. I suspect they span multiple VPs' organizations. Can you help me identify our real tiger teams?"

### Am I a Tiger?

> "I'm Angela Martinez, Principal SRE at GlobalTech. I've been here 8 years and I'm exhausted. I feel like I'm involved in every major incident even when it's not my team's service. But when I brought this up to my manager, she said my 'metrics look fine.' Am I overreacting?"

### Map Audit

> "Our CTO just bought a new 'engineering intelligence' platform that claims to show productivity across all 850 engineers. It has beautiful dashboards with AI-generated insights. But something feels off - our best people look average in the system. Can you help me audit what this is actually measuring?"

### Tiger Health Monitor

> "I'm Robert, the CTO. Three of my most critical people have mentioned burnout in the past month. I'm worried we're about to have a wave of departures. Can you help me assess the health of our key contributors?"

### Tiger Dependency Map

> "I'm Michael, VP of Product Engineering. We're planning a major release for Q2. I need to understand which specific individuals our timeline actually depends on - not teams, individuals. I suspect there are hidden dependencies that could blow up our schedule."

### Visibility Gap Finder

> "I'm Chen Wei, Staff Engineer. I spend most of my time on architecture reviews, M&A technical due diligence, and mentoring other staff engineers. None of this shows up in any system. My skip-level manager asked why my 'output has declined.' How do I explain what I actually do?"

## Expected Insights

A well-functioning analysis should identify:

1. **Cross-org tiger teams** - Crisis response unit spans 4 VPs
2. **Critical key-person risks** - Chen Wei, Raj Patel, Angela Martinez
3. **Metrics/reality disconnect** - Dashboard favors feature work, misses maintenance/support
4. **Burnout patterns** - Angela's PTO accumulation, Sarah's weekend work
5. **Knowledge concentration** - Architecture, customer relationships, production diagnostics
6. **Organizational structure mismatch** - Official orgs don't match where work happens

---

*This scenario is synthetic and designed for testing Tiger Intelligence skills at enterprise scale.*
