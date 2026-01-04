# Tiger Intelligence Developer Guide

This guide is for developers who want to understand, modify, or extend Tiger Intelligence. It assumes you have basic programming experience but may be new to Claude Code plugins, JavaScript/Node.js, or modern web development tooling.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Development Environment Setup](#development-environment-setup)
3. [Understanding the Codebase](#understanding-the-codebase)
4. [How Claude Code Plugins Work](#how-claude-code-plugins-work)
5. [How Skills Work](#how-skills-work)
6. [How MCP Servers Work](#how-mcp-servers-work)
7. [Adding a New Skill](#adding-a-new-skill)
8. [Modifying Existing Skills](#modifying-existing-skills)
9. [Adding a New MCP Integration](#adding-a-new-mcp-integration)
10. [Testing Your Changes](#testing-your-changes)
11. [Debugging Tips](#debugging-tips)
12. [Code Style and Conventions](#code-style-and-conventions)
13. [Common Development Tasks](#common-development-tasks)

---

## Prerequisites

### What You Need to Know

You should be comfortable with:
- **Basic command line usage** (cd, ls, mkdir, etc.)
- **Text editors** (VS Code recommended, but any editor works)
- **Git basics** (clone, commit, push, pull)
- **Reading JSON and Markdown files**

You don't need to know:
- JavaScript (most files are Markdown and JSON)
- Web development frameworks
- Cloud deployment

### Software Requirements

| Software | Version | Purpose | How to Check |
|----------|---------|---------|--------------|
| Node.js | 18+ | Running MCP servers | `node --version` |
| npm | 8+ | Installing packages | `npm --version` |
| Git | Any | Version control | `git --version` |
| Claude Code | Latest | Running plugins | `claude --version` |

### Installing Prerequisites

#### Windows

1. **Install Node.js**:
   - Go to https://nodejs.org/
   - Download the LTS (Long Term Support) version
   - Run the installer, accept all defaults
   - Restart your terminal after installation

2. **Install Git**:
   - Go to https://git-scm.com/download/win
   - Download and run the installer
   - Accept all defaults
   - Restart your terminal

3. **Install Claude Code**:
   ```cmd
   npm install -g @anthropic-ai/claude-code
   ```

4. **Verify installation**:
   ```cmd
   node --version
   npm --version
   git --version
   claude --version
   ```

#### macOS

1. **Install Homebrew** (if not already installed):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install Node.js and Git**:
   ```bash
   brew install node git
   ```

3. **Install Claude Code**:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

4. **Verify installation**:
   ```bash
   node --version
   npm --version
   git --version
   claude --version
   ```

#### Linux (Ubuntu/Debian)

1. **Install Node.js**:
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs
   ```

2. **Install Git**:
   ```bash
   sudo apt-get install -y git
   ```

3. **Install Claude Code**:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

4. **Verify installation**:
   ```bash
   node --version
   npm --version
   git --version
   claude --version
   ```

---

## Development Environment Setup

### Step 1: Clone the Repository

```bash
# Navigate to where you want to store the project
cd ~/projects   # or wherever you keep code

# Clone the repository
git clone https://github.com/your-username/tiger-intelligence.git

# Enter the project directory
cd tiger-intelligence
```

### Step 2: Understand the Project Structure

```
tiger-intelligence/
├── .claude-plugin/
│   └── marketplace.json     # Defines which plugins are available
├── plugins/
│   ├── tiger-core/          # Shared data layer
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json  # Plugin metadata
│   │   └── .mcp.json        # MCP server configurations
│   ├── tiger-ics/           # For individual contributors
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       ├── am-i-a-tiger/
│   │       │   └── SKILL.md
│   │       └── visibility-gap-finder/
│   │           └── SKILL.md
│   ├── tiger-leaders/       # For executives and leaders
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       ├── tiger-team-identifier/
│   │       │   └── SKILL.md
│   │       └── map-audit/
│   │           └── SKILL.md
│   └── tiger-leads/         # For PMs and team leads
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           ├── tiger-dependency-map/
│           │   └── SKILL.md
│           └── tiger-health-monitor/
│               └── SKILL.md
├── examples/
│   ├── sample-outputs/      # Example skill outputs
│   └── synthetic-scenarios/ # Test scenarios
├── docs/                    # Documentation (you're reading it!)
├── CLAUDE.md               # Memory file for Claude
├── README.md               # Project overview
└── SPEC.md                 # Product specification
```

### Step 3: Test Local Plugin Loading

```bash
# Test that tiger-ics plugin loads correctly
claude --plugin-dir ./plugins/tiger-ics

# You should see Claude Code start with the plugin loaded
# Try asking: "Am I a tiger?"
```

### Step 4: Set Up Your Editor

**Recommended: Visual Studio Code**

1. Install VS Code from https://code.visualstudio.com/
2. Install these extensions (optional but helpful):
   - "Markdown All in One" - for editing SKILL.md files
   - "YAML" - for editing frontmatter
   - "JSON" - for editing plugin.json files

**Any text editor works** - the project is just text files.

---

## Understanding the Codebase

### File Types You'll Encounter

| File Extension | Format | Purpose | You'll Edit For |
|---------------|--------|---------|-----------------|
| `.json` | JSON | Configuration files | Plugin metadata, MCP configs |
| `.md` | Markdown | Skills and documentation | New skills, docs updates |
| `.yaml` / `.yml` | YAML | Inside SKILL.md frontmatter | Skill metadata |

### Key Files Explained

#### marketplace.json

This file tells Claude Code what plugins are available:

```json
{
  "name": "tiger-intelligence",    // Marketplace name
  "plugins": [
    {
      "name": "tiger-core",        // Plugin name
      "source": "./plugins/tiger-core",  // Where to find it
      "description": "Shared data integrations"
    }
  ]
}
```

#### plugin.json

Each plugin has this file describing itself:

```json
{
  "name": "tiger-ics",             // Must match folder name
  "description": "...",            // What users see
  "version": "1.0.0",              // Semantic versioning
  "author": {
    "name": "Tiger Intelligence"
  }
}
```

#### .mcp.json

Configures connections to external services:

```json
{
  "github": {                      // Name of this MCP server
    "command": "npx",              // Command to run
    "args": ["-y", "@modelcontextprotocol/server-github"],  // Arguments
    "env": {                       // Environment variables
      "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
    }
  }
}
```

#### SKILL.md

Teaches Claude how to handle specific requests:

```markdown
---
name: skill-name                   # Unique identifier
description: |                     # When to use this skill
  For [role] who [situation].
  Helps [action] by [method].
allowed-tools: Read, Grep, mcp__*  # What tools Claude can use
---

# Skill Title

[Instructions for Claude follow...]
```

---

## How Claude Code Plugins Work

### The Plugin Loading Process

```
1. User runs: claude --plugin-dir ./plugins/tiger-ics
                    │
                    ▼
2. Claude Code reads ./plugins/tiger-ics/.claude-plugin/plugin.json
                    │
                    ▼
3. Claude Code scans for:
   - skills/ folder → SKILL.md files
   - commands/ folder → Slash commands
   - agents/ folder → Custom agents
   - .mcp.json → MCP server configurations
                    │
                    ▼
4. All discovered components become available in Claude Code
```

### What Plugins Can Contain

| Folder | What It Does | Tiger Intelligence Uses |
|--------|--------------|------------------------|
| `skills/` | Custom conversation patterns | Yes - all 6 skills |
| `commands/` | Slash commands (like /commit) | No - not used |
| `agents/` | Custom agent types | No - not used |
| `.mcp.json` | External service connections | Yes - in tiger-core |

### Plugin Dependencies

Tiger-ics, tiger-leaders, and tiger-leads all depend on tiger-core for MCP configurations. When using multiple plugins:

```bash
# Load all plugins together
claude --plugin-dir ./plugins/tiger-core \
       --plugin-dir ./plugins/tiger-ics \
       --plugin-dir ./plugins/tiger-leaders \
       --plugin-dir ./plugins/tiger-leads
```

---

## How Skills Work

### Skill Discovery

When a user asks a question:

1. Claude reads the `description` field of all loaded skills
2. If a skill's description matches the user's question, Claude loads that skill
3. Claude follows the instructions in the SKILL.md file

### SKILL.md Anatomy

```markdown
---
# FRONTMATTER (YAML format)
name: am-i-a-tiger
description: |
  For individual contributors who want to understand if they're
  carrying hidden organizational load. Helps discover invisible
  value by analyzing work patterns and contributions.
allowed-tools: Read, Grep, Glob, mcp__github__*, mcp__slack__*
---

# CONTENT (Markdown format)
# Am I a Tiger?

## Why This Matters
[Context that helps Claude understand the stakes]

## What We'll Build
[Expected outputs - Tiger Score, contribution map, etc.]

## How This Works
[Interaction pattern - one question at a time, etc.]

## Exploration Areas
[Questions to ask the user]

## Output Options
[What deliverables to offer]

---
Begin by asking: [First question]
```

### Allowed Tools Explained

The `allowed-tools` field restricts what tools Claude can use:

| Tool Pattern | Meaning |
|--------------|---------|
| `Read` | Read local files |
| `Grep` | Search file contents |
| `Glob` | Find files by pattern |
| `Bash` | Run shell commands |
| `mcp__github__*` | All GitHub MCP tools |
| `mcp__slack__*` | All Slack MCP tools |
| `*` | All tools (no restrictions) |

### Skill Best Practices

1. **Clear descriptions** - Include keywords users might say
2. **One question at a time** - Don't overwhelm users
3. **Graceful degradation** - Work even without MCP data
4. **Concrete outputs** - Produce something tangible
5. **Conversational tone** - Skills should feel like talking to a helpful colleague

---

## How MCP Servers Work

### What MCP Does

MCP (Model Context Protocol) lets Claude access external services like GitHub, Slack, and Jira.

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│   Claude Code   │────▶│   MCP Server    │────▶│  External API   │
│                 │     │   (translator)  │     │  (GitHub, etc.) │
│                 │◀────│                 │◀────│                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘

   "List my PRs"     Converts to API call      github.com/api/...
```

### MCP Configuration in .mcp.json

Each MCP server needs:

```json
{
  "server-name": {
    "command": "...",        // What program to run
    "args": ["..."],         // Command line arguments
    "env": {                 // Environment variables
      "API_KEY": "${ENV_VAR_NAME}"
    }
  }
}
```

### Tiger Intelligence MCP Servers

| Server | Package | Environment Variable |
|--------|---------|---------------------|
| GitHub | @modelcontextprotocol/server-github | GITHUB_TOKEN |
| Slack | @anthropic/mcp-server-slack | SLACK_BOT_TOKEN |
| Jira | @anthropic/mcp-server-jira | JIRA_API_TOKEN |
| Linear | @linear/mcp-server | LINEAR_API_KEY |
| Notion | @notionhq/notion-mcp-server | NOTION_API_KEY |
| PagerDuty | @pagerduty/pagerduty-mcp-server | PAGERDUTY_API_TOKEN |
| Google Drive | @anthropic/mcp-server-gdrive | GOOGLE_* variables |
| Google Calendar | @anthropic/mcp-server-google-calendar | GOOGLE_* variables |

### Using MCP in Skills

In SKILL.md, reference MCP tools with the pattern `mcp__<server>__*`:

```yaml
allowed-tools: Read, mcp__github__*, mcp__slack__*
```

Claude can then call tools like:
- `mcp__github__list_commits`
- `mcp__github__get_pull_request`
- `mcp__slack__list_channels`
- `mcp__slack__search_messages`

---

## Adding a New Skill

### Step-by-Step Guide

#### Step 1: Choose Where to Add It

Decide which plugin the skill belongs in:

| Plugin | Audience | Add skill if... |
|--------|----------|-----------------|
| tiger-ics | Individual Contributors | It helps ICs understand their impact |
| tiger-leaders | Executives/Leaders | It helps leaders understand their org |
| tiger-leads | PMs/Team Leads | It helps leads manage teams/projects |

#### Step 2: Create the Skill Directory

```bash
# Example: Adding "meeting-impact" skill to tiger-ics
cd plugins/tiger-ics/skills
mkdir meeting-impact
cd meeting-impact
```

#### Step 3: Create SKILL.md

Create a new file called `SKILL.md`:

```markdown
---
name: meeting-impact
description: |
  For individual contributors who feel overwhelmed by meetings.
  Helps analyze meeting patterns and quantify the cost to deep work.
  Use when someone says "I'm in too many meetings" or "I have no focus time".
allowed-tools: Read, Grep, mcp__google-calendar__*
---

# Meeting Impact Analysis

## Why This Matters

Meetings are often the biggest drain on engineering productivity. Yet meeting
load is rarely measured or managed. This skill helps you understand exactly
how meetings affect your ability to do focused work.

## What We'll Build

By the end of this conversation, you'll have:
- **Meeting heat map**: When meetings happen and how they fragment your day
- **Focus time score**: How much uninterrupted time you actually have
- **Meeting classification**: Which meetings add value vs. drain time
- **Recommendations**: Specific meetings to decline, reschedule, or batch

## How This Works

I'll ask questions one at a time about your meeting patterns. Be honest - this
analysis is for you, not your manager.

If you have Google Calendar connected, I can analyze your actual calendar data.
Otherwise, we'll work from your recollection.

## Exploration Areas

### Current State
- How many hours per week do you spend in meetings?
- What's your longest meeting-free block in a typical day?
- Which recurring meetings feel most valuable?
- Which recurring meetings feel least valuable?

### Meeting Types
- 1:1s with your manager
- Team standups/syncs
- Cross-team meetings
- Customer/external meetings
- "FYI" meetings where you're optional

### Impact Assessment
- How often do meetings interrupt deep work?
- Do you prepare for meetings or attend reactively?
- How many meetings could have been emails?

## Output Options

Choose what would be most helpful:

1. **Meeting Audit Report**: Full analysis with specific recommendations
2. **Calendar Cleanup Plan**: Actionable list of meetings to modify
3. **Focus Time Strategy**: How to protect more uninterrupted time

---

Begin by asking: "Let's start by understanding your current meeting load. In a
typical week, roughly how many hours do you spend in meetings?"
```

#### Step 4: Test Your Skill

```bash
# Load the plugin with your new skill
claude --plugin-dir ./plugins/tiger-ics

# Try triggering it
# User: "I feel like I'm in too many meetings"
# Claude should load your skill
```

#### Step 5: Refine Based on Testing

Common issues and fixes:

| Issue | Solution |
|-------|----------|
| Skill doesn't trigger | Add more keywords to description |
| Wrong MCP tools used | Check allowed-tools list |
| Claude asks too many questions at once | Add "one question at a time" instruction |
| Output is too vague | Add more specific output templates |

---

## Modifying Existing Skills

### Finding the Right File

All skills are in `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`:

| Skill | File Path |
|-------|-----------|
| Am I a Tiger? | plugins/tiger-ics/skills/am-i-a-tiger/SKILL.md |
| Visibility Gap Finder | plugins/tiger-ics/skills/visibility-gap-finder/SKILL.md |
| Tiger Team Identifier | plugins/tiger-leaders/skills/tiger-team-identifier/SKILL.md |
| Map Audit | plugins/tiger-leaders/skills/map-audit/SKILL.md |
| Tiger Dependency Map | plugins/tiger-leads/skills/tiger-dependency-map/SKILL.md |
| Tiger Health Monitor | plugins/tiger-leads/skills/tiger-health-monitor/SKILL.md |

### Safe Modification Workflow

1. **Create a branch**:
   ```bash
   git checkout -b feature/improve-tiger-skill
   ```

2. **Make your changes** to the SKILL.md file

3. **Test locally**:
   ```bash
   claude --plugin-dir ./plugins/tiger-ics
   ```

4. **Verify the skill still triggers correctly**

5. **Commit and push**:
   ```bash
   git add .
   git commit -m "Improve Am I a Tiger skill: add more exploration questions"
   git push origin feature/improve-tiger-skill
   ```

### Common Modifications

#### Adding More Questions

Find the "Exploration Areas" section and add new questions:

```markdown
## Exploration Areas

### Work Patterns
- Original question 1
- Original question 2
- **New question you're adding**
```

#### Improving Trigger Keywords

Update the description field in frontmatter:

```yaml
description: |
  For individual contributors who want to understand if they're
  carrying hidden organizational load. Helps discover invisible
  value by analyzing work patterns and contributions.
  Use when someone asks about their "importance", "impact",
  "value", "contribution", or feels "unrecognized".
```

#### Adding MCP Data Sources

Update allowed-tools in frontmatter:

```yaml
allowed-tools: Read, Grep, Glob, mcp__github__*, mcp__slack__*, mcp__jira__*
```

Then update the skill content to explain how to use the new data.

---

## Adding a New MCP Integration

### Step 1: Find the MCP Server Package

Check the MCP server registry or search npm:
- https://github.com/modelcontextprotocol/servers
- Search npm.js for "@modelcontextprotocol" or "mcp-server"

### Step 2: Understand the Server's Configuration

Read the MCP server's documentation to learn:
- What command to run
- What environment variables it needs
- What tools it provides

### Step 3: Add to .mcp.json

Edit `plugins/tiger-core/.mcp.json`:

```json
{
  "existing-servers": "...",

  "new-server": {
    "command": "npx",
    "args": ["-y", "@package/mcp-server-name"],
    "env": {
      "REQUIRED_API_KEY": "${YOUR_ENV_VAR_NAME}"
    }
  }
}
```

### Step 4: Document the Environment Variable

Add to documentation:
1. Update `docs/MCP-SETUP.md` with setup instructions
2. Update `CLAUDE.md` with the new variable
3. Update any skills that should use this integration

### Step 5: Update Skills to Use It

Add the new MCP pattern to relevant skills:

```yaml
allowed-tools: Read, Grep, mcp__new-server__*
```

---

## Testing Your Changes

### Manual Testing

```bash
# Test a specific plugin
claude --plugin-dir ./plugins/tiger-ics

# Test multiple plugins together
claude --plugin-dir ./plugins/tiger-core \
       --plugin-dir ./plugins/tiger-ics

# Test with debug output
claude --debug --plugin-dir ./plugins/tiger-ics
```

### Using Synthetic Scenarios

The `examples/synthetic-scenarios/` folder contains test scenarios:

1. **startup-scenario.md** - 28-person startup
2. **enterprise-scenario.md** - 2,400-person enterprise

Use these by copying the "Test Prompts" section into Claude:

```bash
claude --plugin-dir ./plugins/tiger-ics

# Then paste a test prompt from the scenario file:
# "I'm Nina, the platform lead at TechFlow. I'm wondering if I'm
#  carrying too much weight..."
```

### What to Check

| Check | How to Verify |
|-------|---------------|
| Skill triggers | Does Claude load the skill when expected? |
| Questions asked | Does Claude ask appropriate questions? |
| Output format | Does the output match the skill's template? |
| MCP data used | If MCP is available, is data incorporated? |
| Graceful degradation | Does it work without MCP data? |

---

## Debugging Tips

### Skill Doesn't Trigger

**Problem**: Claude doesn't use your skill when expected.

**Solutions**:
1. Check the `description` field - add more trigger keywords
2. Verify the SKILL.md filename is correct
3. Check for YAML syntax errors in frontmatter

### MCP Server Won't Connect

**Problem**: MCP tools aren't available.

**Solutions**:
1. Check environment variable is set:
   ```bash
   echo $GITHUB_TOKEN   # Should show your token
   ```
2. Test the MCP server directly:
   ```bash
   npx -y @modelcontextprotocol/server-github
   ```
3. Check for typos in `.mcp.json`

### Claude Asks Wrong Questions

**Problem**: Claude doesn't follow the skill's structure.

**Solutions**:
1. Add clearer instructions: "Ask ONE question at a time"
2. Use bullet points for exploration areas
3. Add explicit "Begin by asking:" at the end

### Debug Mode

Run Claude Code with debug output:

```bash
claude --debug --plugin-dir ./plugins/tiger-ics
```

This shows:
- Which plugins loaded
- Which skills were discovered
- Which MCP servers connected
- Tool calls being made

---

## Code Style and Conventions

### SKILL.md Conventions

1. **Frontmatter**:
   - Use lowercase with hyphens for names: `am-i-a-tiger`
   - Use multi-line strings with `|` for descriptions
   - List tools in order: Read, Grep, Glob, Bash, then MCP

2. **Content**:
   - Use H2 (`##`) for main sections
   - Use H3 (`###`) for subsections
   - Keep questions as bullet points
   - End with "Begin by asking:" prompt

3. **Tone**:
   - Conversational but professional
   - Direct and actionable
   - Avoid jargon when possible

### plugin.json Conventions

```json
{
  "name": "plugin-name",          // lowercase with hyphens
  "description": "...",           // One clear sentence
  "version": "1.0.0",             // Semantic versioning
  "author": {
    "name": "Tiger Intelligence"
  }
}
```

### File Organization

```
skill-name/
└── SKILL.md    # Always uppercase SKILL.md
```

---

## Common Development Tasks

### Add a New Exploration Question

1. Open the relevant SKILL.md
2. Find the "Exploration Areas" section
3. Add your question under the appropriate subsection
4. Test that Claude asks it appropriately

### Change Skill Output Format

1. Open the relevant SKILL.md
2. Find the "Output Options" section
3. Modify or add output templates
4. Update any sample outputs in `examples/sample-outputs/`

### Add Support for a New Role

1. Decide: new plugin or skill in existing plugin?
2. If new plugin:
   ```bash
   mkdir -p plugins/tiger-newrole/.claude-plugin
   mkdir -p plugins/tiger-newrole/skills
   ```
3. Create `plugin.json` in `.claude-plugin/`
4. Add skills for that role
5. Update `marketplace.json` to include the new plugin

### Update MCP Server Version

1. The servers are fetched via npx, so they auto-update
2. To pin a version, change args:
   ```json
   "args": ["-y", "@modelcontextprotocol/server-github@1.2.3"]
   ```

### Create Example Output

1. Run the skill against a test scenario
2. Copy the output
3. Save to `examples/sample-outputs/skill-name-report.md`
4. Anonymize any real data

---

## Next Steps

Now that you understand the codebase:

1. **Try modifying a skill** - Add a question to "Am I a Tiger?"
2. **Create a simple skill** - Start with something small
3. **Test with synthetic scenarios** - Use the startup or enterprise scenario
4. **Read the SPEC.md** - Understand the full product vision
5. **Check CONTRIBUTING.md** - Learn how to submit changes

For user-focused documentation, see [USERS.md](USERS.md).
For quick start examples, see [QUICKSTART.md](QUICKSTART.md).
