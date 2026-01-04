# Tiger Intelligence Architecture

This document explains the big-picture architecture of Tiger Intelligence for developers who need to understand how the system works.

## Table of Contents

1. [What is Tiger Intelligence?](#what-is-tiger-intelligence)
2. [The Problem We're Solving](#the-problem-were-solving)
3. [System Overview](#system-overview)
4. [Core Concepts](#core-concepts)
5. [Component Deep Dive](#component-deep-dive)
6. [Data Flow](#data-flow)
7. [Technology Stack](#technology-stack)
8. [How Claude Code Plugins Work](#how-claude-code-plugins-work)
9. [How MCP Servers Work](#how-mcp-servers-work)
10. [How Skills Work](#how-skills-work)

---

## What is Tiger Intelligence?

Tiger Intelligence is a **Claude Code plugin suite** - a collection of tools that extend Claude Code's capabilities to help organizations understand their hidden structure.

**In simple terms**: It's like giving Claude Code specialized knowledge about organizational dynamics, so it can help people understand who really keeps their company running.

### What is Claude Code?

Claude Code is Anthropic's command-line interface (CLI) tool that lets you have conversations with Claude AI while working on your computer. It can:
- Read and write files
- Run commands
- Access external services through "MCP servers"
- Be extended with plugins and skills

### What are Plugins?

Plugins are add-ons that give Claude Code new capabilities. Tiger Intelligence is a collection of plugins, each focused on a different audience (ICs, leaders, team leads).

---

## The Problem We're Solving

### The Official vs. Real Organization

Every company has two structures:

```
OFFICIAL STRUCTURE (Org Chart)          REAL STRUCTURE (Tiger Teams)
┌─────────────────────────────┐         ┌─────────────────────────────┐
│ CEO                         │         │ Who gets called at 2 AM?    │
│ ├── VP Engineering          │         │ ├── Sarah (knows everything)│
│ │   ├── Team A              │   vs.   │ ├── Marcus (fixes anything) │
│ │   ├── Team B              │         │ └── David (customer expert) │
│ │   └── Team C              │         │                             │
│ └── VP Product              │         │ They're on different teams  │
└─────────────────────────────┘         │ but work together in crises │
                                        └─────────────────────────────┘
```

**The problem**: Leadership sees the org chart. They don't see the "tiger teams" - the informal groups who actually keep things running.

### The AI Visibility Trap

Many companies are buying AI tools that promise "total visibility" - dashboards that show everything. But these tools often:

1. **Create fake legibility** - Beautiful dashboards that don't reflect reality
2. **Strangle tiger teams** - Surveillance that kills the messy spaces where real work happens
3. **Generate overconfidence** - Leaders trust the wrong map

### Our Solution

Tiger Intelligence flips this:
- Instead of surveillance → give small teams execution power
- Instead of AI bureaucrats → use AI as a historian
- Instead of fake legibility → create real understanding

---

## System Overview

### The Big Picture

```
┌─────────────────────────────────────────────────────────┐
│                   DATA INTEGRATION LAYER                 │
│                      (tiger-core)                        │
│  MCP Servers: GitHub, Slack, Jira, Linear, Notion,      │
│               PagerDuty, Google Docs, Calendar          │
└─────────────────────────────────────────────────────────┘
                            │
                            │ Data flows down to skills
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  FOR LEADERS  │   │   FOR ICs     │   │  FOR PM/LEADS │
│ (tiger-leaders)│   │ (tiger-ics)   │   │ (tiger-leads) │
├───────────────┤   ├───────────────┤   ├───────────────┤
│ Tiger Team    │   │ "Am I a       │   │ Tiger         │
│ Identifier    │   │  Tiger?"      │   │ Dependency    │
│               │   │               │   │ Map           │
│ Map Audit     │   │ Visibility    │   │ Tiger Health  │
│               │   │ Gap Finder    │   │ Monitor       │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │        USER           │
                │  (asks questions,     │
                │   gets insights)      │
                └───────────────────────┘
```

### Component Responsibilities

| Component | What It Does |
|-----------|--------------|
| **tiger-core** | Connects to external tools (GitHub, Slack, etc.) via MCP |
| **tiger-ics** | Skills for individual contributors |
| **tiger-leaders** | Skills for executives and leaders |
| **tiger-leads** | Skills for PMs and team leads |

---

## Core Concepts

### 1. Tiger Teams

A "tiger team" is an informal group of people who:
- Get called when something is on fire
- Self-organize across team boundaries
- Have shared context and trust
- Move fast without formal permission

**Example**: When production breaks at 2 AM, it's not the "on-call rotation" that fixes it - it's Sarah, Marcus, and David, who happen to be on three different teams but know how to work together.

### 2. Legibility vs. Illegibility

| Legible Work | Illegible Work |
|--------------|----------------|
| Shows up in Jira tickets | Happens in back-channels |
| Has OKRs and metrics | Based on intuition and relationships |
| Trackable and explainable | Messy and hard to measure |
| The official story | The real story |

**Key insight**: Illegible work is often the most valuable work. Tiger Intelligence makes it visible without destroying it.

### 3. Skills

A "skill" is a pre-defined conversation pattern that Claude follows. It's like a template that guides Claude to ask the right questions and produce useful output.

**Example skill**: "Am I a Tiger?" guides Claude to:
1. Ask about your work patterns
2. Analyze data from GitHub/Slack if available
3. Produce a "Tiger Score" and recommendations

### 4. MCP (Model Context Protocol)

MCP is a standard for connecting AI to external tools. It lets Claude:
- Read data from GitHub, Slack, Jira, etc.
- Take actions in those systems
- Access information it couldn't otherwise see

**Think of it like**: USB for AI - a standard way to plug in different tools.

---

## Component Deep Dive

### tiger-core (Data Integration Layer)

**Purpose**: Provides shared access to external data sources.

**Files**:
```
tiger-core/
├── .claude-plugin/
│   └── plugin.json      # Plugin metadata
└── .mcp.json            # MCP server configurations
```

**What .mcp.json does**: Defines how to connect to each external service:

```json
{
  "github": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": {
      "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
    }
  }
}
```

This tells Claude Code:
- "To connect to GitHub, run this command"
- "Pass this environment variable for authentication"

### tiger-ics (For Individual Contributors)

**Purpose**: Help ICs understand their hidden organizational impact.

**Files**:
```
tiger-ics/
├── .claude-plugin/
│   └── plugin.json
└── skills/
    ├── am-i-a-tiger/
    │   └── SKILL.md
    └── visibility-gap-finder/
        └── SKILL.md
```

**Skills included**:
1. **Am I a Tiger?** - Analyzes if you're a key organizational contributor
2. **Visibility Gap Finder** - Finds where your valuable work isn't being recognized

### tiger-leaders (For Leaders)

**Purpose**: Help leaders understand their real organizational structure.

**Skills included**:
1. **Tiger Team Identifier** - Maps who actually keeps things running
2. **Map Audit** - Evaluates if metrics measure reality or noise

### tiger-leads (For PMs and Team Leads)

**Purpose**: Help leads manage dependencies and team health.

**Skills included**:
1. **Tiger Dependency Map** - Maps key-person dependencies in roadmaps
2. **Tiger Health Monitor** - Watches for burnout in key contributors

---

## Data Flow

### How a Skill Execution Works

```
1. USER ASKS A QUESTION
   "Am I a tiger on my team?"
           │
           ▼
2. CLAUDE MATCHES TO SKILL
   Looks at skill descriptions, finds "am-i-a-tiger" is relevant
           │
           ▼
3. SKILL LOADS INTO CONTEXT
   SKILL.md content guides Claude's behavior
           │
           ▼
4. CLAUDE ASKS QUESTIONS
   "What do you actually spend your time on?"
           │
           ▼
5. MCP SERVERS PROVIDE DATA (if available)
   GitHub: commit patterns, PR reviews
   Slack: @mentions, help patterns
           │
           ▼
6. CLAUDE ANALYZES AND RESPONDS
   Produces Tiger Score, contribution map, recommendations
```

### Data Source Integration

```
┌──────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                      │
├─────────┬─────────┬─────────┬─────────┬─────────┬────────┤
│ GitHub  │  Slack  │  Jira   │ Linear  │ Notion  │  etc.  │
└────┬────┴────┬────┴────┬────┴────┬────┴────┬────┴────┬───┘
     │         │         │         │         │         │
     │         │         │         │         │         │
     ▼         ▼         ▼         ▼         ▼         ▼
┌──────────────────────────────────────────────────────────┐
│                     MCP SERVERS                           │
│  (Convert API calls to a format Claude can understand)   │
└──────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│                     CLAUDE CODE                           │
│          (with Tiger Intelligence plugins)                │
└──────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│                       OUTPUT                              │
│   Reports, scores, recommendations, action plans          │
└──────────────────────────────────────────────────────────┘
```

---

## Technology Stack

### What Technologies Are Used?

| Technology | What It Is | Why We Use It |
|------------|-----------|---------------|
| **Claude Code** | Anthropic's CLI for Claude AI | Our runtime platform |
| **Node.js/NPM** | JavaScript runtime and package manager | MCP servers are npm packages |
| **JSON** | Data format | Configuration files |
| **Markdown** | Text format | Skills and documentation |
| **YAML** | Configuration format | Skill frontmatter |

### For Developers from C/C++/Java Background

If you're coming from traditional compiled languages, here are the key differences:

| You're Used To | Here We Use |
|----------------|-------------|
| Compiled binaries | Interpreted JavaScript (Node.js) |
| Makefiles | package.json / npm |
| Static typing | Dynamic typing (JavaScript) |
| IDE with debugger | Terminal-based workflow |
| Complex build systems | Simple file-based plugins |

**The good news**: Tiger Intelligence plugins are mostly just text files (Markdown, JSON). No compilation needed. Changes take effect immediately.

---

## How Claude Code Plugins Work

### Plugin Structure

A Claude Code plugin is a folder with a specific structure:

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json      # REQUIRED: Plugin metadata
├── skills/              # OPTIONAL: Skill definitions
│   └── my-skill/
│       └── SKILL.md
├── commands/            # OPTIONAL: Slash commands
├── agents/              # OPTIONAL: Custom agents
├── hooks/               # OPTIONAL: Event hooks
└── .mcp.json            # OPTIONAL: MCP configurations
```

### plugin.json Format

```json
{
  "name": "my-plugin",
  "description": "What this plugin does",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  }
}
```

### Loading Plugins

**From a local folder**:
```bash
claude --plugin-dir ./my-plugin
```

**From a marketplace**:
```bash
claude plugin marketplace add github:user/repo
claude plugin install my-plugin@marketplace-name
```

---

## How MCP Servers Work

### What is MCP?

MCP (Model Context Protocol) is a standard that lets AI assistants connect to external tools and data sources. Think of it like a USB port for AI.

### How MCP Servers Connect Claude to External Services

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│   Claude Code   │────▶│   MCP Server    │────▶│  External API   │
│                 │     │   (translator)  │     │  (GitHub, etc.) │
│                 │◀────│                 │◀────│                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘

        "What PRs         Converts to           github.com
         did I review?"   API call              /pulls?author=me
```

### .mcp.json Configuration

The `.mcp.json` file tells Claude Code how to start each MCP server:

```json
{
  "github": {
    "command": "npx",              // Run this command
    "args": ["-y", "@modelcontextprotocol/server-github"],  // With these arguments
    "env": {                       // With these environment variables
      "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
    }
  }
}
```

### MCP Server Types

| Type | Description | Example |
|------|-------------|---------|
| **stdio** | Runs as a subprocess, communicates via stdin/stdout | GitHub, Slack |
| **sse** | Connects to a remote server via Server-Sent Events | Linear |
| **http** | Connects to a remote HTTP endpoint | Some enterprise servers |

---

## How Skills Work

### What is a Skill?

A skill is a Markdown file that teaches Claude how to handle a specific type of request. It's like a detailed prompt that gets loaded when needed.

### SKILL.md Structure

```markdown
---
name: skill-name
description: |
  When to use this skill (Claude reads this to decide if it applies)
allowed-tools: Read, Grep, mcp__github__*
---

# Skill Title

## Why This Matters
[Context for the user]

## What We'll Build
[What outputs to expect]

## How This Works
[Interaction pattern]

## Exploration Areas
[Questions to ask]

## Output Options
[Deliverables]

---
Begin by asking: [First question]
```

### How Claude Chooses Skills

1. User asks a question
2. Claude reads the `description` field of all available skills
3. If a skill matches, Claude loads that SKILL.md
4. Claude follows the instructions in the skill

**Example**: User says "Am I important to my team?"
- Claude reads skill descriptions
- Finds "am-i-a-tiger" matches (description mentions "importance", "hidden load")
- Loads that skill and follows its structure

### Skill Best Practices

1. **Clear descriptions** - Include keywords users might say
2. **One question at a time** - Don't overwhelm users
3. **Graceful degradation** - Work even without MCP data
4. **Concrete outputs** - Produce something tangible (reports, scores, plans)

---

## Next Steps

Now that you understand the architecture:

1. **For using Tiger Intelligence**: See [QUICKSTART.md](QUICKSTART.md)
2. **For developing new skills**: See [DEVELOPERS.md](DEVELOPERS.md)
3. **For setting up data sources**: See [MCP-SETUP.md](MCP-SETUP.md)
4. **For troubleshooting**: See [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
