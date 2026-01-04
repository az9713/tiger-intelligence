# MCP Server Setup Guide

This guide walks you through connecting Tiger Intelligence to external data sources using MCP (Model Context Protocol) servers.

## Table of Contents

1. [What is MCP?](#what-is-mcp)
2. [Do I Need MCP?](#do-i-need-mcp)
3. [Prerequisites](#prerequisites)
4. [Quick Setup Overview](#quick-setup-overview)
5. [GitHub Setup](#github-setup)
6. [Slack Setup](#slack-setup)
7. [Jira Setup](#jira-setup)
8. [Linear Setup](#linear-setup)
9. [Notion Setup](#notion-setup)
10. [PagerDuty Setup](#pagerduty-setup)
11. [Google Drive Setup](#google-drive-setup)
12. [Google Calendar Setup](#google-calendar-setup)
13. [Verifying Connections](#verifying-connections)
14. [Environment Variable Management](#environment-variable-management)
15. [Troubleshooting](#troubleshooting)

---

## What is MCP?

MCP (Model Context Protocol) is a way to connect AI tools like Claude to external services. Think of it like plugging in a USB device - once connected, Claude can read data from that service.

```
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│               │     │               │     │               │
│  Claude Code  │────▶│  MCP Server   │────▶│   GitHub      │
│               │     │  (translator) │     │   API         │
└───────────────┘     └───────────────┘     └───────────────┘

You ask:              MCP server           Returns:
"Who reviewed my      converts this to     PR review data
 PRs last week?"      GitHub API calls
```

**Why MCP matters for Tiger Intelligence**: Without MCP, skills rely entirely on your answers. With MCP, skills can analyze actual data from your tools.

---

## Do I Need MCP?

**Short answer**: No. All Tiger Intelligence skills work without MCP.

**When to skip MCP**:
- You want to try Tiger Intelligence quickly
- You don't have admin access to create API tokens
- You're just exploring your situation through conversation

**When to set up MCP**:
- You want quantitative analysis (commit patterns, review counts)
- You want to verify your intuitions with data
- You have access to create API tokens

**Recommendation**: Start without MCP. If you find Tiger Intelligence useful, add data connections later.

---

## Prerequisites

Before setting up any MCP server, you need:

### Node.js (Required)

MCP servers run on Node.js. Check if it's installed:

```bash
node --version
```

If not installed:
- **Windows/Mac**: Download from https://nodejs.org/
- **Linux**: `sudo apt install nodejs npm`

### Environment Variable Knowledge

MCP servers use environment variables for credentials. You should know how to:
- Set environment variables on your system
- Keep credentials secure

See [Environment Variable Management](#environment-variable-management) for details.

---

## Quick Setup Overview

Tiger Intelligence supports 8 MCP servers. Here's a quick reference:

| Service | Difficulty | What It Provides |
|---------|------------|------------------|
| GitHub | Easy | Commits, PRs, reviews, code ownership |
| Slack | Medium | @mentions, channel activity, DMs |
| Jira | Medium | Tickets, assignments, sprints |
| Linear | Easy | Issues, projects, cycles |
| Notion | Easy | Pages, databases, wiki content |
| PagerDuty | Medium | Incidents, on-call schedules |
| Google Drive | Hard | Document ownership, collaboration |
| Google Calendar | Hard | Meeting patterns, scheduling |

**Start with GitHub** - it's the easiest and provides the most value for Tiger Intelligence.

---

## GitHub Setup

### Difficulty: Easy
### Time: 5 minutes

GitHub integration lets Tiger Intelligence analyze:
- Commit patterns and frequency
- Pull request reviews (who reviews your code, who asks you)
- Code ownership and contribution patterns
- Off-hours activity

### Step 1: Create a Personal Access Token

1. Go to https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Give it a name: "Tiger Intelligence"
4. Set expiration (90 days recommended)
5. Select these scopes:
   - `repo` (Full control of private repositories)
   - `read:org` (Read org membership)
   - `read:user` (Read user profile)
6. Click "Generate token"
7. **Copy the token immediately** - you won't see it again!

### Step 2: Set Environment Variable

#### Windows (Command Prompt)
```cmd
setx GITHUB_TOKEN "ghp_your_token_here"
```
Then restart your terminal.

#### Windows (PowerShell)
```powershell
[Environment]::SetEnvironmentVariable("GITHUB_TOKEN", "ghp_your_token_here", "User")
```
Then restart your terminal.

#### macOS/Linux
Add to your shell config file (`~/.bashrc`, `~/.zshrc`, etc.):
```bash
export GITHUB_TOKEN="ghp_your_token_here"
```
Then run `source ~/.bashrc` (or restart terminal).

### Step 3: Verify It Works

```bash
# Start Claude with GitHub enabled
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Then ask:
# "Show me my recent GitHub activity"
```

If it works, you'll see your recent commits, PRs, and reviews.

---

## Slack Setup

### Difficulty: Medium
### Time: 15 minutes
### Requires: Slack workspace admin access (or permission to create an app)

Slack integration lets Tiger Intelligence analyze:
- @mentions (who asks you for help)
- Channel activity (where you spend time)
- DM patterns (who reaches out privately)
- Response patterns (how quickly you respond)

### Step 1: Create a Slack App

1. Go to https://api.slack.com/apps
2. Click "Create New App" → "From scratch"
3. Name: "Tiger Intelligence"
4. Select your workspace
5. Click "Create App"

### Step 2: Configure OAuth Scopes

1. In the left sidebar, click "OAuth & Permissions"
2. Scroll to "Bot Token Scopes"
3. Add these scopes:
   - `channels:history` - View messages in public channels
   - `channels:read` - View basic channel info
   - `groups:history` - View messages in private channels
   - `groups:read` - View basic private channel info
   - `im:history` - View direct message history
   - `mpim:history` - View group DM history
   - `users:read` - View user info
   - `search:read` - Search messages

### Step 3: Install to Workspace

1. Scroll to top of "OAuth & Permissions" page
2. Click "Install to Workspace"
3. Review permissions and click "Allow"
4. Copy the "Bot User OAuth Token" (starts with `xoxb-`)

### Step 4: Get Your Team ID

1. Open Slack in a web browser
2. Your workspace URL looks like: `https://app.slack.com/client/T01234567/...`
3. The `T01234567` part is your Team ID

### Step 5: Set Environment Variables

```bash
export SLACK_BOT_TOKEN="xoxb-your-token-here"
export SLACK_TEAM_ID="T01234567"
```

### Step 6: Verify It Works

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Ask: "Search Slack for recent @mentions of me"
```

---

## Jira Setup

### Difficulty: Medium
### Time: 10 minutes

Jira integration lets Tiger Intelligence analyze:
- Ticket assignments and workload
- Sprint velocity and patterns
- Escalations and cross-team work
- Time spent in different areas

### Step 1: Create an API Token

1. Go to https://id.atlassian.com/manage-profile/security/api-tokens
2. Click "Create API token"
3. Name: "Tiger Intelligence"
4. Click "Create"
5. Copy the token

### Step 2: Get Your Jira URL and Email

- Your Jira URL looks like: `https://yourcompany.atlassian.net`
- Use the email address you log into Jira with

### Step 3: Set Environment Variables

```bash
export JIRA_URL="https://yourcompany.atlassian.net"
export JIRA_EMAIL="your-email@company.com"
export JIRA_API_TOKEN="your-api-token-here"
```

### Step 4: Verify It Works

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Ask: "Show my recent Jira tickets"
```

---

## Linear Setup

### Difficulty: Easy
### Time: 5 minutes

Linear integration lets Tiger Intelligence analyze:
- Issue assignments and completion
- Project progress
- Cycle velocity
- Cross-team collaboration

### Step 1: Create an API Key

1. Go to Linear settings → API → Personal API keys
2. Click "Create key"
3. Name: "Tiger Intelligence"
4. Copy the key

### Step 2: Set Environment Variable

```bash
export LINEAR_API_KEY="lin_api_your_key_here"
```

### Step 3: Verify It Works

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Ask: "Show my recent Linear issues"
```

---

## Notion Setup

### Difficulty: Easy
### Time: 10 minutes

Notion integration lets Tiger Intelligence analyze:
- Documentation ownership
- Wiki contributions
- Knowledge base patterns

### Step 1: Create an Integration

1. Go to https://www.notion.so/my-integrations
2. Click "New integration"
3. Name: "Tiger Intelligence"
4. Select your workspace
5. Click "Submit"
6. Copy the "Internal Integration Token" (starts with `secret_`)

### Step 2: Share Pages with Integration

Notion integrations can only access pages explicitly shared with them:

1. Open a Notion page you want accessible
2. Click "Share" in the top right
3. Click "Invite"
4. Search for "Tiger Intelligence"
5. Click to add it

Repeat for all pages you want Tiger Intelligence to access.

### Step 3: Set Environment Variable

```bash
export NOTION_API_KEY="secret_your_key_here"
```

### Step 4: Verify It Works

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Ask: "Show pages from my Notion workspace"
```

---

## PagerDuty Setup

### Difficulty: Medium
### Time: 10 minutes

PagerDuty integration lets Tiger Intelligence analyze:
- Incident involvement
- On-call patterns
- Response times
- Escalation frequency

### Step 1: Create an API Key

1. Go to PagerDuty → Configuration → API Access Keys
2. Click "Create New API Key"
3. Description: "Tiger Intelligence"
4. Click "Create Key"
5. Copy the key

### Step 2: Set Environment Variable

```bash
export PAGERDUTY_API_TOKEN="your_api_key_here"
```

### Step 3: Verify It Works

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Ask: "Show my recent PagerDuty incidents"
```

---

## Google Drive Setup

### Difficulty: Hard
### Time: 30 minutes
### Requires: Google Cloud Console access

Google Drive integration lets Tiger Intelligence analyze:
- Document ownership
- Collaboration patterns
- Shared document activity

### Step 1: Create a Google Cloud Project

1. Go to https://console.cloud.google.com/
2. Create a new project (or select existing)
3. Name: "Tiger Intelligence"

### Step 2: Enable the Drive API

1. Go to "APIs & Services" → "Library"
2. Search for "Google Drive API"
3. Click on it, then click "Enable"

### Step 3: Create OAuth Credentials

1. Go to "APIs & Services" → "Credentials"
2. Click "Create Credentials" → "OAuth client ID"
3. Application type: "Desktop app"
4. Name: "Tiger Intelligence"
5. Click "Create"
6. Download the JSON file

### Step 4: Get Refresh Token

This step requires running an OAuth flow:

1. Set your credentials:
   ```bash
   export GOOGLE_CLIENT_ID="your_client_id"
   export GOOGLE_CLIENT_SECRET="your_client_secret"
   ```

2. Run the OAuth flow (varies by MCP server implementation)
3. Complete authentication in browser
4. Copy the refresh token

### Step 5: Set Environment Variables

```bash
export GOOGLE_CLIENT_ID="your_client_id"
export GOOGLE_CLIENT_SECRET="your_client_secret"
export GOOGLE_REFRESH_TOKEN="your_refresh_token"
```

---

## Google Calendar Setup

### Difficulty: Hard
### Time: 30 minutes (or 5 minutes if you already did Drive)

Google Calendar integration lets Tiger Intelligence analyze:
- Meeting patterns
- Focus time availability
- 1:1 frequency
- War room/crisis meeting patterns

### Step 1: Enable Calendar API

If you already set up Google Drive, you can reuse that project:

1. Go to "APIs & Services" → "Library"
2. Search for "Google Calendar API"
3. Click "Enable"

### Step 2: Use Same Credentials

If you already have Drive credentials, you can use them for Calendar too. Just ensure the Calendar API is enabled on the same project.

### Step 3: Set Environment Variables

Same as Google Drive:
```bash
export GOOGLE_CLIENT_ID="your_client_id"
export GOOGLE_CLIENT_SECRET="your_client_secret"
export GOOGLE_REFRESH_TOKEN="your_refresh_token"
```

---

## Verifying Connections

### Check All Connections at Once

Run this test to see which MCP servers are working:

```bash
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Then ask:
# "Test all my data connections and tell me which ones work"
```

Claude will try each MCP server and report status.

### Individual Verification Commands

| Service | Test Question |
|---------|--------------|
| GitHub | "Show my recent GitHub commits" |
| Slack | "Search Slack for my recent @mentions" |
| Jira | "Show my assigned Jira tickets" |
| Linear | "List my Linear issues" |
| Notion | "Show pages from Notion" |
| PagerDuty | "Show my recent incidents" |
| Google Drive | "List my recent Google Drive documents" |
| Google Calendar | "Show my calendar for this week" |

---

## Environment Variable Management

### Where to Set Variables

Environment variables should be set in your shell configuration so they persist across terminal sessions.

#### macOS/Linux

Add to `~/.bashrc` (Bash), `~/.zshrc` (Zsh), or `~/.profile`:

```bash
# Tiger Intelligence MCP Configuration
export GITHUB_TOKEN="ghp_xxx"
export SLACK_BOT_TOKEN="xoxb-xxx"
export SLACK_TEAM_ID="Txxx"
export JIRA_URL="https://yourcompany.atlassian.net"
export JIRA_EMAIL="you@company.com"
export JIRA_API_TOKEN="xxx"
export LINEAR_API_KEY="lin_api_xxx"
export NOTION_API_KEY="secret_xxx"
export PAGERDUTY_API_TOKEN="xxx"
export GOOGLE_CLIENT_ID="xxx"
export GOOGLE_CLIENT_SECRET="xxx"
export GOOGLE_REFRESH_TOKEN="xxx"
```

After editing, run:
```bash
source ~/.bashrc  # or ~/.zshrc
```

#### Windows

Use System Properties:
1. Press Win + X, select "System"
2. Click "Advanced system settings"
3. Click "Environment Variables"
4. Under "User variables", click "New"
5. Add each variable and value

Or use PowerShell:
```powershell
[Environment]::SetEnvironmentVariable("GITHUB_TOKEN", "ghp_xxx", "User")
```

### Keeping Credentials Secure

**DO**:
- Use environment variables (not hardcoded in files)
- Limit token scopes to what's needed
- Rotate tokens periodically
- Revoke tokens you're not using

**DON'T**:
- Commit tokens to Git repositories
- Share tokens with others
- Use overly permissive token scopes
- Leave tokens active after leaving a job

### Using a `.env` File (Optional)

For convenience during development, you can use a `.env` file:

1. Create `.env` in your project root:
   ```
   GITHUB_TOKEN=ghp_xxx
   SLACK_BOT_TOKEN=xoxb-xxx
   # etc.
   ```

2. Add `.env` to `.gitignore`:
   ```
   echo ".env" >> .gitignore
   ```

3. Load before running:
   ```bash
   source .env && claude --plugin-dir ./plugins/tiger-core
   ```

**Warning**: Never commit `.env` files to version control!

---

## Troubleshooting

### MCP Server Won't Start

**Symptom**: Claude says it can't connect to a service.

**Solutions**:
1. Check environment variable is set:
   ```bash
   echo $GITHUB_TOKEN  # Should show your token
   ```

2. Check Node.js is installed:
   ```bash
   node --version  # Should show version
   ```

3. Test the MCP server directly:
   ```bash
   npx -y @modelcontextprotocol/server-github
   # Should start without error
   ```

### Invalid Token Error

**Symptom**: "Invalid authentication" or "401 Unauthorized"

**Solutions**:
1. Token may be expired - regenerate it
2. Token may have wrong scopes - check permissions
3. Token may have been copy-pasted incorrectly - no trailing spaces?

### No Data Returned

**Symptom**: MCP connects but returns empty results.

**Solutions**:
1. For Notion: Did you share pages with the integration?
2. For GitHub: Does the token have access to the repos you're querying?
3. For Slack: Is the bot installed in the channels you're searching?

### Permission Denied

**Symptom**: "You don't have permission to access this resource"

**Solutions**:
1. Check token scopes - may need additional permissions
2. For company accounts, admin may need to authorize the app
3. Some data may require elevated permissions

### Rate Limiting

**Symptom**: "Rate limit exceeded" or requests failing after many queries

**Solutions**:
1. Wait a few minutes before trying again
2. GitHub: Authenticated requests have higher limits
3. Slack: Reduce frequency of queries

### Need More Help?

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for comprehensive troubleshooting, or open an issue on GitHub.
