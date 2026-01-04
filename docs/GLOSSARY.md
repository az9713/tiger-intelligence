# Tiger Intelligence Glossary

This glossary defines all terms used in Tiger Intelligence. If you encounter an unfamiliar term, look it up here.

---

## A

### AI Slop
Low-quality AI-generated content that looks authoritative but hasn't been validated. Example: A dashboard with impressive-looking metrics that nobody debugged or verified.

### allowed-tools
A field in SKILL.md that specifies which tools Claude can use when executing the skill. Example: `allowed-tools: Read, Grep, mcp__github__*`

---

## B

### Bus Factor
The number of people who would need to leave before a project or system fails. A bus factor of 1 means if one specific person leaves, everything breaks. Tiger Intelligence helps identify and reduce bus factor risks.

### Burnout Signals
Patterns that indicate a person is becoming exhausted or disengaged. Tiger Intelligence looks for: off-hours commits, vacation avoidance, increasing meeting load, declining code quality.

---

## C

### Claude Code
Anthropic's command-line interface (CLI) for interacting with Claude AI. It runs in your terminal and can read files, run commands, and use plugins. Tiger Intelligence extends Claude Code with organizational intelligence.

### CLI (Command Line Interface)
A text-based interface for interacting with a computer. You type commands and see text output. Claude Code is a CLI tool.

### Contribution Map
An output from Tiger Intelligence skills that shows what you actually do (as opposed to your job description). Reveals hidden load-bearing work.

---

## D

### Dashboard
A visual display of metrics and data. Tiger Intelligence warns about "Potemkin dashboards" that look informative but don't reflect reality.

### Data Integration Layer
The tiger-core plugin that connects to external services (GitHub, Slack, etc.) via MCP servers. It's the foundation that other plugins build on.

---

## E

### Environment Variable
A value stored in your computer's environment that programs can read. Tiger Intelligence uses environment variables for sensitive credentials like API keys. Example: `export GITHUB_TOKEN=ghp_xxxx`

---

## F

### Fake Legibility
The appearance of understanding without the substance. AI makes it cheap to generate dashboards and reports that feel authoritative but haven't been validated against reality.

### Frontmatter
The YAML section at the top of a SKILL.md file, enclosed in `---` markers. Contains metadata like name, description, and allowed-tools.

---

## G

### Gaming
Manipulating metrics to look good without actually improving outcomes. Example: Splitting tickets into smaller pieces to inflate "velocity" numbers. Tiger Intelligence's Map Audit skill helps detect gaming.

### Graceful Degradation
When a skill works even without all data sources available. If you don't have Slack connected, skills still work using conversation and any data that is available.

---

## H

### Hidden Load
Work that creates value but doesn't show up in formal metrics. Examples: incident response, mentoring, cross-team coordination, maintaining undocumented tools.

---

## I

### IC (Individual Contributor)
A person who does hands-on work rather than managing others. The tiger-ics plugin is designed for ICs.

### Illegible Work
Work that doesn't fit neatly into formal systems. Back-channel conversations, intuitive decisions, relationship maintenance, quick fixes. Often the most valuable work is illegible.

### Impact Brief
A short summary of someone's contributions, suitable for performance reviews. Tiger Intelligence skills can generate these automatically.

---

## J

### JSON (JavaScript Object Notation)
A text format for storing data. Plugin configuration files (plugin.json, marketplace.json) use JSON format.

```json
{
  "name": "example",
  "version": "1.0.0"
}
```

---

## K

### Key Person Risk
The risk that too much knowledge or capability is concentrated in one person. If they leave, things break. Tiger Intelligence helps identify and mitigate key person risks.

---

## L

### Legibility
Making work visible and understandable to others. Tiger Intelligence philosophy: legibility should follow work (come after), not dictate it (come before).

### Legible Work
Work that shows up in formal systems - tickets, OKRs, roadmaps. Trackable and explainable. Contrasted with illegible work.

---

## M

### Magnifying-Glass Company
An organization that uses AI primarily for visibility, scoring, and oversight. Contrasted with tiger-team company. Tiger Intelligence advocates for the tiger-team model.

### Map Audit
A Tiger Intelligence skill that evaluates whether a metric or dashboard measures reality or generates noise.

### Marketplace
A collection of plugins that can be installed together. Tiger Intelligence is distributed as a marketplace containing four plugins.

### MCP (Model Context Protocol)
A standard for connecting AI assistants to external tools. Like "USB for AI" - a standard interface for plugging in different services.

### MCP Server
A program that implements MCP to connect to a specific service. Example: The GitHub MCP server translates Claude's requests into GitHub API calls.

### Metrics
Quantitative measurements used to evaluate performance. Tiger Intelligence warns about metrics that can be gamed or don't reflect actual outcomes.

---

## N

### NPM (Node Package Manager)
A package manager for JavaScript/Node.js. MCP servers are typically installed via npm. Command: `npx` runs npm packages without installing them permanently.

### Node.js
A JavaScript runtime that runs on your computer (not in a browser). MCP servers are Node.js programs.

---

## O

### Off-Hours Work
Work done outside normal business hours (evenings, weekends, holidays). Tiger Intelligence tracks off-hours activity as a potential burnout signal or indicator of tiger status.

### Org Chart
The official organizational structure showing reporting relationships. Tiger Intelligence reveals the "real" org chart - who actually does the work.

---

## P

### Plugin
An add-on that extends Claude Code's capabilities. Tiger Intelligence consists of four plugins: tiger-core, tiger-ics, tiger-leaders, tiger-leads.

### plugin.json
A configuration file that defines a plugin's metadata (name, description, version, author).

### Potemkin Village
Something that appears substantial but is actually a facade. Named after fake villages allegedly built to impress Catherine the Great. Tiger Intelligence warns about "Potemkin dashboards" and "Potemkin metrics."

### PR (Pull Request)
A request to merge code changes in version control systems like GitHub. Tiger Intelligence analyzes PR patterns to understand who does what work.

### Proof List
A list of concrete evidence of someone's contributions. Used for performance reviews or making invisible work visible.

---

## Q

### Quick Win
A simple, fast success that builds momentum. The QUICKSTART guide provides quick wins to help new users get started.

---

## R

### Real Legibility
Understanding that comes from genuine analysis of what's happening, as opposed to fake legibility that just looks like understanding.

---

## S

### Sev-1 / P1
A high-severity incident, typically meaning production is down or customers are significantly impacted. Tiger Intelligence looks at who responds to Sev-1s to identify tigers.

### Skill
A Markdown file (SKILL.md) that teaches Claude how to handle a specific type of request. Tiger Intelligence includes 6 skills across 3 plugins.

### SKILL.md
The file format for defining skills. Contains YAML frontmatter (metadata) and Markdown content (instructions).

### Sprint
A fixed time period (typically 2 weeks) in agile development. Sprint velocity (work completed per sprint) is a common metric that Tiger Intelligence warns can be gamed.

### SSE (Server-Sent Events)
A technology for one-way real-time communication from server to client. Some MCP servers (like Linear) use SSE connections.

### Staff Engineer
A senior technical role focused on architecture, mentoring, and cross-team work. Staff engineers often carry significant hidden load.

### stdio
Standard input/output - the basic way programs communicate via text streams. Most MCP servers use stdio to communicate with Claude Code.

---

## T

### Tiger
A key person who keeps an organization running, especially during crises. Named for the informal "tiger teams" that form to solve urgent problems.

### Tiger Health
The wellbeing and sustainability of key contributors. Tiger Intelligence monitors for burnout signals.

### Tiger Intelligence
This project! A Claude Code plugin suite for understanding organizational dynamics.

### Tiger Score
A quantified assessment of how much someone is a "tiger" - carrying hidden organizational load.

### Tiger Team
An informal group of trusted people who self-organize to solve problems. They often span official team boundaries and work together during crises.

### Tiger-Team Company
An organization that uses AI to amplify execution power in small groups, rather than for surveillance. The model Tiger Intelligence advocates for.

### Tool
In Claude Code, a capability that Claude can use - like reading files, running commands, or calling MCP servers.

---

## U

### Unofficial Org Chart
The real network of who does what work and who depends on whom. Revealed by looking at emergency response patterns and informal communication.

---

## V

### Velocity
A measure of how much work a team completes per sprint. Commonly gamed by splitting work into smaller tickets.

### Visibility
How well work shows up in formal systems. Tiger Intelligence helps make invisible work visible without destroying what made it valuable.

### Visibility Gap
The difference between work that creates value and work that shows up in metrics. Tiger Intelligence helps identify and address visibility gaps.

### Visibility Plan
A strategy for making important work visible to the right people, without becoming a self-promoter.

---

## W

### War Room
A physical or virtual space where people gather during a crisis. Tiger Intelligence looks at who participates in war rooms to identify tigers.

### Work Reconstructor
A concept from Nate Jones: using AI as a historian to document what happened after messy work is done, rather than forcing work into pre-defined structures.

---

## Y

### YAML (YAML Ain't Markup Language)
A human-readable data format used for configuration. SKILL.md files use YAML frontmatter.

```yaml
---
name: example-skill
description: What this skill does
---
```

---

## Numbers & Symbols

### @ (At-mention)
A notification in Slack or other tools. @mentions are a signal of who people go to for help.

### ${VARIABLE}
Syntax for referencing an environment variable. In `.mcp.json`, `${GITHUB_TOKEN}` means "use the value of the GITHUB_TOKEN environment variable."

---

## Acronyms

| Acronym | Meaning |
|---------|---------|
| API | Application Programming Interface |
| CLI | Command Line Interface |
| IC | Individual Contributor |
| JSON | JavaScript Object Notation |
| MCP | Model Context Protocol |
| NPM | Node Package Manager |
| OKR | Objectives and Key Results |
| PM | Product Manager or Project Manager |
| PR | Pull Request |
| SRE | Site Reliability Engineer |
| SSE | Server-Sent Events |
| YAML | YAML Ain't Markup Language |
