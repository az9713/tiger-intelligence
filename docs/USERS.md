# Tiger Intelligence User Guide

This guide is for anyone who wants to use Tiger Intelligence to understand organizational dynamics. You don't need any programming experience - just follow along step by step.

## Table of Contents

1. [What is Tiger Intelligence?](#what-is-tiger-intelligence)
2. [Who Is This For?](#who-is-this-for)
3. [Installation](#installation)
4. [Your First Conversation](#your-first-conversation)
5. [Available Skills](#available-skills)
6. [Skill Deep Dives](#skill-deep-dives)
7. [Understanding Your Results](#understanding-your-results)
8. [Tips for Better Results](#tips-for-better-results)
9. [Privacy and Data](#privacy-and-data)
10. [Frequently Asked Questions](#frequently-asked-questions)

---

## What is Tiger Intelligence?

Tiger Intelligence helps you understand how work actually happens in your organization - not just the official org chart, but who really keeps things running.

### The Core Idea

Every organization has two structures:

```
OFFICIAL STRUCTURE               REAL STRUCTURE
(What the org chart shows)       (Who actually does the work)
┌─────────────────────────┐      ┌─────────────────────────┐
│ Neat boxes and lines    │      │ The people who get      │
│ Reporting relationships │  vs  │ called at 2 AM          │
│ Job titles             │      │ Informal "tiger teams"   │
│ Formal processes       │      │ Messy but effective      │
└─────────────────────────┘      └─────────────────────────┘
```

Tiger Intelligence helps you see the real structure.

### What "Tiger" Means

A "tiger" is a key person who:
- Gets called when something breaks
- Knows things nobody else knows
- Keeps systems running that aren't in any documentation
- Works across team boundaries
- Is often underrecognized because their work is "invisible"

**Tiger teams** are the informal groups of these people who come together during crises.

### Why This Matters

- **For ICs**: Understand if you're carrying hidden load and get credit for it
- **For Leaders**: Know who actually keeps your organization running
- **For PMs/Leads**: Identify risks in your roadmap from key-person dependencies

---

## Who Is This For?

Tiger Intelligence has different tools for different roles:

### For Individual Contributors (ICs)

**Are you wondering:**
- "Am I important to my team, even if it doesn't show in metrics?"
- "Why do I feel burned out when my reviews say I'm 'meeting expectations'?"
- "How do I explain what I actually do to my manager?"

**Use**: tiger-ics plugin with "Am I a Tiger?" and "Visibility Gap Finder" skills

### For Leaders and Executives

**Are you wondering:**
- "Who actually runs things around here?"
- "What happens if key people leave?"
- "Are our dashboards measuring reality or just activity?"

**Use**: tiger-leaders plugin with "Tiger Team Identifier" and "Map Audit" skills

### For PMs and Team Leads

**Are you wondering:**
- "Does my roadmap secretly depend on specific people?"
- "Are my key contributors burning out?"
- "How do I reduce key-person risk?"

**Use**: tiger-leads plugin with "Tiger Dependency Map" and "Tiger Health Monitor" skills

---

## Installation

### Prerequisites

You need Claude Code installed on your computer. If you don't have it:

1. **Install Node.js** (required for Claude Code):
   - Go to https://nodejs.org/
   - Download the LTS version
   - Run the installer

2. **Install Claude Code**:
   - Open Terminal (Mac/Linux) or Command Prompt (Windows)
   - Run: `npm install -g @anthropic-ai/claude-code`

3. **Verify it works**:
   - Run: `claude --version`
   - You should see a version number

### Installing Tiger Intelligence

#### Option 1: From GitHub Marketplace (Recommended)

```bash
# Add the Tiger Intelligence marketplace
claude plugin marketplace add github:your-username/tiger-intelligence

# Install the plugin for your role
claude plugin install tiger-ics@tiger-intelligence     # For ICs
claude plugin install tiger-leaders@tiger-intelligence # For Leaders
claude plugin install tiger-leads@tiger-intelligence   # For PM/Leads

# Always install tiger-core (shared data layer)
claude plugin install tiger-core@tiger-intelligence
```

#### Option 2: Clone and Run Locally

```bash
# Download Tiger Intelligence
git clone https://github.com/your-username/tiger-intelligence.git

# Navigate to the folder
cd tiger-intelligence

# Run Claude Code with the plugins
claude --plugin-dir ./plugins/tiger-core \
       --plugin-dir ./plugins/tiger-ics
```

### Verify Installation

```bash
claude
```

Try asking: "What skills do you have?"

Claude should mention Tiger Intelligence skills like "Am I a Tiger?" and others.

---

## Your First Conversation

Let's walk through a complete example.

### Step 1: Start Claude Code

Open your terminal and run:

```bash
claude
```

You'll see a prompt where you can type.

### Step 2: Ask Your Question

Try one of these:

**For ICs:**
```
Am I a tiger on my team?
```

**For Leaders:**
```
Help me identify the tiger teams in my organization.
```

**For PMs/Leads:**
```
Does my roadmap have key-person dependencies?
```

### Step 3: Answer Claude's Questions

Claude will ask questions one at a time. Be honest and specific.

**Example conversation:**

```
You: Am I a tiger on my team?

Claude: Let's start by understanding your role. What's your official job
        title, and what team are you on?

You: I'm a Senior Engineer on the Platform team.

Claude: What do you spend most of your actual time on during a typical week?
        (Not what your job description says, but what you actually do)

You: I spend a lot of time reviewing PRs for other teams, helping people
     debug production issues, and maintaining some internal tools that
     nobody else understands.

Claude: That's interesting. How often do you get pulled into urgent situations
        outside your core responsibilities?

You: Pretty often - maybe 2-3 times a week. I'm usually the first person
     people Slack when something breaks.

[Claude continues asking questions and eventually produces a Tiger Score report]
```

### Step 4: Get Your Report

After gathering enough information, Claude produces a report. For "Am I a Tiger?", you'll get:

- **Tiger Score** (0-100): How much hidden load you're carrying
- **Contribution Map**: What you actually do vs. your job description
- **Visibility Gaps**: Valuable work that isn't being recognized
- **Recommendations**: What to do next

---

## Available Skills

### tiger-ics Skills (For Individual Contributors)

| Skill | What It Does | When to Use |
|-------|--------------|-------------|
| **Am I a Tiger?** | Analyzes if you're carrying hidden organizational load | When you feel underrecognized or want to understand your impact |
| **Visibility Gap Finder** | Finds where your valuable work isn't being seen | Before performance reviews or when advocating for yourself |

### tiger-leaders Skills (For Leaders)

| Skill | What It Does | When to Use |
|-------|--------------|-------------|
| **Tiger Team Identifier** | Maps who actually keeps your organization running | When assessing organizational risk or planning changes |
| **Map Audit** | Evaluates if your dashboards measure reality | When you suspect metrics aren't telling the real story |

### tiger-leads Skills (For PMs/Leads)

| Skill | What It Does | When to Use |
|-------|--------------|-------------|
| **Tiger Dependency Map** | Maps key-person dependencies in your roadmap | During planning, when assessing delivery risk |
| **Tiger Health Monitor** | Monitors burnout risk in key contributors | Regularly, or when you notice warning signs |

---

## Skill Deep Dives

### Am I a Tiger?

**Purpose**: Discover if you're carrying hidden organizational load that isn't reflected in formal metrics.

**What you'll need to answer:**
- Your official role and team
- What you actually spend time on
- How often you get pulled into urgent situations
- Who contacts you for help
- What would happen if you took a 2-week vacation

**What you'll get:**
- **Tiger Score (0-100)**: Higher = more hidden load
- **Contribution Map**: Visualization of your actual work
- **Visibility Gaps**: Work that creates value but isn't recognized
- **Action Plan**: How to make your work more visible

**Example output:**

```
TIGER SCORE: 78/100

HIGH TIGER INDICATORS:
- Frequently pulled into incidents across multiple teams
- Maintains critical internal tools with no documentation
- First point of contact for production debugging

VISIBILITY GAPS:
- 12+ hours/week on PR reviews for other teams (not tracked)
- Informal mentoring of 3 junior engineers (not recognized)
- On-call escalation target regardless of rotation (invisible)

RECOMMENDATIONS:
1. Document the internal tools you maintain
2. Request formal recognition of cross-team PR review work
3. Propose mentoring be added to your responsibilities
```

### Visibility Gap Finder

**Purpose**: Map where your valuable work isn't showing up in formal systems.

**What you'll need to answer:**
- What formal metrics your team uses
- What work you do that doesn't create tickets
- Who benefits from your informal work
- What you're worried about for your next review

**What you'll get:**
- **Gap Analysis**: Work that creates value but isn't tracked
- **Impact Brief**: How to explain your impact in concrete terms
- **Visibility Plan**: Specific steps to make work more visible

### Tiger Team Identifier

**Purpose**: For leaders who want to understand who really runs their organization.

**What you'll need to answer:**
- Your organization's structure
- Who gets called when production breaks
- Who answers questions across teams
- What happened in recent incidents

**What you'll get:**
- **Tiger Team Map**: The informal groups who actually solve problems
- **Key Person Dependencies**: Risks if specific people leave
- **Unofficial Org Chart**: How work actually flows
- **De-risking Recommendations**: How to reduce key-person risk

### Map Audit

**Purpose**: Evaluate if your dashboards and metrics reflect reality.

**What you'll need to answer:**
- What metrics leadership relies on
- What behaviors those metrics incentivize
- Examples where metrics didn't match outcomes
- How easily metrics can be gamed

**What you'll get:**
- **Metric Validity Assessment**: What each metric actually measures
- **Blind Spots**: What important work the metrics miss
- **Gaming Potential**: How metrics could be manipulated
- **Recommendations**: How to improve measurement

### Tiger Dependency Map

**Purpose**: For PMs/leads who want to understand delivery risk.

**What you'll need to answer:**
- Your upcoming roadmap/milestones
- Which work requires specialized knowledge
- Who would you call if each area had problems
- What happens when key people take vacation

**What you'll get:**
- **Dependency Graph**: Visual map of key-person dependencies
- **Risk Areas**: Where individual contributors are critical path
- **Bus Factor Analysis**: What happens if people leave
- **Mitigation Suggestions**: How to reduce dependency

### Tiger Health Monitor

**Purpose**: Track burnout risk in your key contributors.

**What you'll need to answer:**
- Who your key contributors are
- Their recent work patterns
- Warning signs you've noticed
- How workload has changed over time

**What you'll get:**
- **Health Dashboard**: Burnout risk assessment per person
- **Early Warnings**: Signals that need attention
- **Load Distribution**: How work is spread
- **Intervention Suggestions**: What to do about it

---

## Understanding Your Results

### Tiger Score Interpretation

| Score | Meaning | Action |
|-------|---------|--------|
| 0-30 | **Low**: Your work is mostly visible in formal systems | Focus on delivering within your defined role |
| 31-60 | **Medium**: Some hidden load, normal for experienced people | Consider documenting your informal contributions |
| 61-80 | **High**: Significant hidden load not reflected in recognition | Actively work on visibility; risk of burnout |
| 81-100 | **Critical**: Organization depends on you in ways nobody sees | Urgent need to reduce load or increase recognition |

### Red Flags in Results

Watch for these warning signs:

**For Individuals:**
- Tiger Score > 75 with no formal recognition
- More than 20% of time on undocumented work
- Being "the only person who knows" critical systems

**For Leaders:**
- Key person dependencies on more than 3 people
- Tiger teams that span multiple VP organizations
- Dashboards that contradict ground-truth

**For PMs/Leads:**
- Critical path through individuals rather than teams
- Key contributors showing burnout signals
- Roadmap dependent on specific people's availability

---

## Tips for Better Results

### Be Honest

Tiger Intelligence works best when you're candid:
- Don't downplay your contributions
- Don't exaggerate either
- Include the messy, informal work
- Mention work that feels "unimportant"

### Be Specific

Vague answers give vague results:

```
❌ "I help out a lot"
✅ "I review about 15 PRs per week from the infrastructure team"

❌ "People ask me questions"
✅ "I get Slacked 3-5 times per day with production debugging questions"

❌ "I'm in lots of meetings"
✅ "I'm in 4 weekly syncs plus usually 2-3 ad-hoc incident calls"
```

### Connect Data Sources

Tiger Intelligence works better with data. If you can connect:

- **GitHub**: Commit patterns, PR reviews, code ownership
- **Slack**: @mentions, DM patterns, channel activity
- **Jira/Linear**: Ticket assignments, escalations
- **PagerDuty**: On-call patterns, incident involvement
- **Calendar**: Meeting load, focus time

See [MCP-SETUP.md](MCP-SETUP.md) for how to connect these.

### Run Periodically

Your situation changes over time:
- Run "Am I a Tiger?" quarterly
- Run "Tiger Health Monitor" monthly
- Re-map dependencies when roadmap changes

---

## Privacy and Data

### What Data is Accessed

When connected to MCP servers, Tiger Intelligence can access:

| Service | What's Accessed | Why |
|---------|-----------------|-----|
| GitHub | Commits, PRs, reviews | Understand code contribution patterns |
| Slack | Public channels, @mentions | See communication patterns |
| Jira/Linear | Tickets assigned to you | Understand formal workload |
| PagerDuty | On-call history | Identify incident involvement |
| Calendar | Meeting titles, times | Measure meeting load |

### What Data is NOT Accessed

- Private messages (unless you're a participant)
- Password or credentials content
- Financial information
- Personal files outside work systems

### Data Processing

- All analysis happens locally or in your Claude session
- No data is stored by Tiger Intelligence
- Results are only shown to you
- You control what gets shared

### Recommendations

1. **Start without data connections** - Skills work conversationally
2. **Add connections gradually** - One service at a time
3. **Review what's accessed** - Check MCP server documentation
4. **Don't share raw reports** - Summarize findings instead

---

## Frequently Asked Questions

### General Questions

**Q: Do I need technical skills to use this?**

A: No. If you can have a conversation, you can use Tiger Intelligence. Just answer the questions Claude asks.

**Q: Does my manager see my results?**

A: No. Results are only shown to you in your terminal. You decide what to share.

**Q: How accurate is the Tiger Score?**

A: It's a starting point for reflection, not a precise measurement. Use it to identify patterns, not as a definitive score.

**Q: Can I use this without connecting to GitHub/Slack/etc?**

A: Yes! All skills work through conversation. Data connections just provide additional insights.

### For ICs

**Q: Should I share my Tiger Score with my manager?**

A: Consider sharing the insights, not the raw score. "I've identified that I spend 20% of my time on undocumented support work" is more actionable than "My Tiger Score is 72."

**Q: What if my Tiger Score is high but I don't feel burned out?**

A: A high score indicates hidden load, not necessarily problems. Some people thrive as tigers. The question is whether you're being recognized and supported.

**Q: Will this make me look like a complainer?**

A: Tiger Intelligence helps you present facts, not complaints. "Here's the value I provide" is different from "Nobody appreciates me."

### For Leaders

**Q: Should I share the tiger team map with my organization?**

A: Be thoughtful. Naming "tigers" publicly can create:
- Unwanted pressure on those individuals
- Resentment from others
- Gaming behavior
Consider using the insights without publishing the raw map.

**Q: What do I do if key people are at risk of leaving?**

A: Tiger Intelligence identifies the risk. Solutions include:
- Recognition and compensation adjustments
- Knowledge documentation
- Cross-training programs
- Workload rebalancing

**Q: How do I audit dashboards without undermining them?**

A: Frame it as "improving" not "exposing problems." The goal is better measurement, not blame.

### For PMs/Leads

**Q: What if my roadmap is entirely dependent on one person?**

A: This is common and fixable:
- Document their knowledge
- Create pairing opportunities
- Build buffer time for their availability
- Consider scope adjustments

**Q: How do I talk to someone about burnout without being intrusive?**

A: Lead with observation, not diagnosis:
- "I've noticed you've been in a lot of late-night incidents"
- "How are you feeling about your workload?"
- "What would make your work more sustainable?"

---

## Next Steps

### Quick Start

See [QUICKSTART.md](QUICKSTART.md) for specific use cases and examples.

### Troubleshooting

Having problems? Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

### Connecting Data Sources

Want richer insights? See [MCP-SETUP.md](MCP-SETUP.md) for data setup.

### Understanding the System

Curious how it works? See [ARCHITECTURE.md](ARCHITECTURE.md).

### Getting Help

- Check the [FAQ](#frequently-asked-questions) above
- Review [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Open an issue on GitHub
