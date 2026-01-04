# Tiger Intelligence Troubleshooting Guide

Having problems? This guide covers common issues and their solutions.

## Table of Contents

1. [Quick Diagnostics](#quick-diagnostics)
2. [Installation Problems](#installation-problems)
3. [Plugin Loading Issues](#plugin-loading-issues)
4. [Skill Problems](#skill-problems)
5. [MCP Server Issues](#mcp-server-issues)
6. [Data and Results Problems](#data-and-results-problems)
7. [Performance Issues](#performance-issues)
8. [Platform-Specific Issues](#platform-specific-issues)
9. [Getting Help](#getting-help)

---

## Quick Diagnostics

Before diving into specific issues, run these quick checks:

### Check 1: Claude Code Works

```bash
claude --version
```

**Expected**: Version number displayed
**If it fails**: Reinstall Claude Code with `npm install -g @anthropic-ai/claude-code`

### Check 2: Plugins Load

```bash
claude --debug --plugin-dir ./plugins/tiger-core
```

**Expected**: Debug output showing plugin loaded
**If it fails**: Check plugin path and structure

### Check 3: Environment Variables Set

```bash
# Check a specific variable (example: GitHub)
echo $GITHUB_TOKEN   # macOS/Linux
echo %GITHUB_TOKEN%  # Windows cmd
$env:GITHUB_TOKEN    # Windows PowerShell
```

**Expected**: Your token value
**If empty**: Set the variable (see [MCP-SETUP.md](MCP-SETUP.md))

### Check 4: Node.js Available

```bash
node --version
npm --version
```

**Expected**: Version numbers (Node 18+, npm 8+)
**If it fails**: Install Node.js from https://nodejs.org/

---

## Installation Problems

### "npm not found" or "node not found"

**Problem**: Node.js isn't installed or isn't in your PATH.

**Solution (Windows)**:
1. Download Node.js from https://nodejs.org/
2. Run installer, check "Add to PATH"
3. Restart terminal
4. Verify: `node --version`

**Solution (macOS)**:
```bash
# Install Homebrew if needed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Node.js
brew install node

# Verify
node --version
```

**Solution (Linux)**:
```bash
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify
node --version
```

### "claude: command not found"

**Problem**: Claude Code isn't installed or isn't in PATH.

**Solution**:
```bash
# Install/reinstall Claude Code
npm install -g @anthropic-ai/claude-code

# If still not found, npm global bin might not be in PATH
# Find npm global bin:
npm bin -g

# Add that path to your shell config
```

### Permission Errors During Installation

**Problem**: "EACCES" errors when installing npm packages.

**Solution (Don't use sudo)**:
```bash
# Fix npm permissions
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Now install
npm install -g @anthropic-ai/claude-code
```

### Clone Fails

**Problem**: `git clone` doesn't work.

**Solution**:
1. Check Git is installed: `git --version`
2. If not installed:
   - Windows: https://git-scm.com/download/win
   - macOS: `brew install git`
   - Linux: `sudo apt install git`

---

## Plugin Loading Issues

### "Plugin not found" Error

**Problem**: Claude Code can't find the plugin.

**Causes and solutions**:

1. **Wrong path**:
   ```bash
   # Make sure you're in the right directory
   pwd  # Shows current directory

   # List contents to verify plugin exists
   ls ./plugins/tiger-core
   ```

2. **Missing plugin.json**:
   ```bash
   # Check plugin.json exists
   ls ./plugins/tiger-core/.claude-plugin/plugin.json
   ```

3. **Typo in path**:
   ```bash
   # These are different!
   --plugin-dir ./plugins/tiger-core    # Correct
   --plugin-dir ./plugin/tiger-core     # Wrong (plugin vs plugins)
   --plugin-dir ./plugins/tiger_core    # Wrong (dash vs underscore)
   ```

### Plugin Loads But Skills Don't Appear

**Problem**: Plugin loads but "Am I a Tiger?" skill isn't available.

**Solution**:
1. Check skills folder exists:
   ```bash
   ls ./plugins/tiger-ics/skills/
   # Should show: am-i-a-tiger, visibility-gap-finder
   ```

2. Check SKILL.md files exist:
   ```bash
   ls ./plugins/tiger-ics/skills/am-i-a-tiger/
   # Should show: SKILL.md
   ```

3. Check SKILL.md has valid frontmatter:
   ```bash
   head -20 ./plugins/tiger-ics/skills/am-i-a-tiger/SKILL.md
   # Should start with ---
   ```

### Multiple Plugin Conflicts

**Problem**: Loading multiple plugins causes issues.

**Solution**: Load tiger-core first:
```bash
claude --plugin-dir ./plugins/tiger-core \
       --plugin-dir ./plugins/tiger-ics
```

---

## Skill Problems

### Skill Doesn't Trigger

**Problem**: You ask "Am I a tiger?" but Claude doesn't use the skill.

**Solutions**:

1. **Verify plugin is loaded**:
   ```bash
   claude --debug --plugin-dir ./plugins/tiger-ics
   # Look for "Loaded skill: am-i-a-tiger" in output
   ```

2. **Try alternate phrasings**:
   - "Am I a tiger on my team?"
   - "Help me discover if I'm carrying hidden load"
   - "Analyze my organizational impact"

3. **Check skill description** in SKILL.md - it might need more trigger keywords

### Wrong Skill Triggers

**Problem**: A different skill activates instead of the one you want.

**Solution**: Be more specific in your request. Include keywords from the skill you want:
- For "Am I a Tiger?": mention "tiger", "hidden load", "organizational impact"
- For "Visibility Gap Finder": mention "visibility", "recognition", "performance review"

### Claude Asks Too Many Questions at Once

**Problem**: Claude asks 5 questions instead of one at a time.

**Solution**: This is a skill design issue. The SKILL.md file should contain:
```
Ask ONE question at a time. Wait for the response before proceeding.
```

Check if this instruction is present in the skill.

### Output Format is Wrong

**Problem**: Report doesn't match expected format.

**Solution**:
1. Check the "Output Options" section in SKILL.md
2. Request a specific format: "Give me the Tiger Score report format"
3. If format is consistently wrong, the SKILL.md may need updating

---

## MCP Server Issues

### "MCP server failed to start"

**Problem**: Claude can't start an MCP server.

**Diagnostic**:
```bash
# Test the MCP server directly
npx -y @modelcontextprotocol/server-github
# Should start without immediate error
# Press Ctrl+C to stop
```

**Common causes**:

1. **Missing environment variable**:
   ```bash
   echo $GITHUB_TOKEN  # Should show your token
   ```

2. **npm/npx not working**:
   ```bash
   npx --version  # Should show version
   ```

3. **Network issue**:
   ```bash
   # Can you reach npm?
   npm ping
   ```

### "Invalid token" or "401 Unauthorized"

**Problem**: MCP server starts but authentication fails.

**Solutions**:

1. **Token expired**: Regenerate the token in the service's settings

2. **Wrong token format**:
   - GitHub: Starts with `ghp_` or `github_pat_`
   - Slack: Starts with `xoxb-`
   - Linear: Starts with `lin_api_`

3. **Copy error**: Re-copy the token, check for:
   - Leading/trailing spaces
   - Missing characters
   - Wrong variable name

### "Rate limit exceeded"

**Problem**: Too many API requests.

**Solution**:
1. Wait 15-60 minutes before trying again
2. Reduce frequency of queries
3. Check if authenticated (authenticated requests have higher limits)

### MCP Works But Returns Empty Data

**Problem**: No error, but no results either.

**Solutions by service**:

**GitHub**:
- Does the token have access to the repository?
- Is the repository private? Token needs `repo` scope.

**Slack**:
- Is the bot added to the channels you're searching?
- Go to channel → Settings → Integrations → Add apps

**Notion**:
- Did you share pages with the integration?
- Each page must be explicitly shared

**PagerDuty**:
- Is your user associated with the incidents?
- Check time range in your query

### "Cannot connect to server"

**Problem**: MCP server can't reach the external service.

**Solutions**:

1. **Check internet connection**:
   ```bash
   ping github.com
   ```

2. **Corporate proxy**: May need to configure proxy settings
   ```bash
   export HTTP_PROXY=http://proxy:port
   export HTTPS_PROXY=http://proxy:port
   ```

3. **Firewall**: May need to allowlist API endpoints

---

## Data and Results Problems

### Tiger Score Seems Wrong

**Problem**: Score doesn't match your self-assessment.

**Understand**: The Tiger Score is based on the information provided. If it seems off:

1. **Provide more detail**: Vague answers give inaccurate scores
2. **Connect data sources**: MCP provides quantitative input
3. **Consider blind spots**: You might not see all your hidden load

The score is a starting point for discussion, not a precise measurement.

### Results Don't Match Reality

**Problem**: Analysis contradicts what you know to be true.

**Solutions**:

1. **Correct the misunderstanding**: Tell Claude when something is wrong
2. **Provide context**: "Actually, those commits were from a script, not manual work"
3. **Check data source**: Is the MCP pulling correct data?

### Recommendations Don't Fit My Situation

**Problem**: Generic recommendations that don't apply.

**Solution**: Provide more context about constraints:
- "I can't change my on-call rotation because..."
- "My manager doesn't have visibility into..."
- "Our culture doesn't allow..."

Claude will adjust recommendations based on your constraints.

---

## Performance Issues

### Claude Code Runs Slowly

**Problem**: Long delays between responses.

**Solutions**:

1. **MCP timeout**: First MCP call takes longer (server startup)
2. **Large data**: Queries returning lots of data take time
3. **Network latency**: Check your internet connection

### Out of Memory Errors

**Problem**: System runs out of memory.

**Solutions**:

1. **Close other applications**
2. **Load fewer plugins**: Start with just what you need
3. **Query less data**: Narrow time ranges in requests

### Too Many MCP Calls

**Problem**: Analysis takes very long due to many API calls.

**Solution**: Be specific in your queries:
- Instead of: "Analyze all my GitHub activity"
- Try: "Analyze my GitHub activity from the last 2 weeks"

---

## Platform-Specific Issues

### Windows

#### Line Ending Issues

**Problem**: "Invalid SKILL.md" errors on Windows.

**Solution**: Configure Git to use correct line endings:
```bash
git config --global core.autocrlf input
```

#### Path Issues

**Problem**: Paths with spaces don't work.

**Solution**: Use quotes around paths:
```cmd
claude --plugin-dir "C:\Users\My Name\tiger-intelligence\plugins\tiger-core"
```

#### PowerShell vs CMD

**Problem**: Commands work in CMD but not PowerShell (or vice versa).

**Environment variables differ**:
```powershell
# PowerShell
$env:GITHUB_TOKEN = "your_token"

# CMD
set GITHUB_TOKEN=your_token

# To set permanently (PowerShell)
[Environment]::SetEnvironmentVariable("GITHUB_TOKEN", "your_token", "User")
```

### macOS

#### Zsh vs Bash

**Problem**: Environment variables not persisting.

**Solution**: Add variables to correct file:
- If using Zsh (default on newer macOS): `~/.zshrc`
- If using Bash: `~/.bashrc` or `~/.bash_profile`

#### Security Gatekeeper

**Problem**: "Cannot be opened because the developer cannot be verified"

**Solution**:
1. System Preferences → Security & Privacy
2. Click "Open Anyway" for the blocked application

### Linux

#### Permission Issues

**Problem**: Can't run npx or access certain files.

**Solutions**:

```bash
# Fix npm global permissions
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

#### Missing Libraries

**Problem**: "Error: Cannot find module..."

**Solution**:
```bash
# Clear npm cache and reinstall
npm cache clean --force
npm install -g @anthropic-ai/claude-code
```

---

## Getting Help

### Before Asking for Help

Gather this information:

1. **Your environment**:
   ```bash
   node --version
   npm --version
   claude --version
   ```

2. **Error message**: Copy the exact error

3. **What you tried**: List troubleshooting steps already attempted

4. **Minimal reproduction**: Simplest way to trigger the issue

### Where to Get Help

1. **GitHub Issues**: https://github.com/your-username/tiger-intelligence/issues
   - Search existing issues first
   - Include environment info and reproduction steps

2. **Documentation**:
   - [ARCHITECTURE.md](ARCHITECTURE.md) - System overview
   - [MCP-SETUP.md](MCP-SETUP.md) - Data connections
   - [DEVELOPERS.md](DEVELOPERS.md) - Technical details

### Reporting a Bug

When creating a GitHub issue:

```markdown
## Bug Description
[Clear description of the issue]

## Steps to Reproduce
1. Run `claude --plugin-dir ./plugins/tiger-ics`
2. Ask "Am I a tiger?"
3. [What happens]

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Environment
- OS: [Windows 11 / macOS 14 / Ubuntu 22.04]
- Node.js: [version from `node --version`]
- Claude Code: [version from `claude --version`]
- Plugins loaded: [tiger-core, tiger-ics]

## Error Message
```
[Paste exact error message here]
```

## Additional Context
[Any other relevant information]
```

### Feature Requests

For feature requests, create a GitHub issue with:

```markdown
## Feature Description
[What you'd like to see]

## Use Case
[Why this would be valuable]

## Suggested Implementation
[Optional: How you think it could work]
```

---

## Still Stuck?

If you've tried everything in this guide:

1. **Search GitHub Issues** - Someone may have had the same problem
2. **Create a new issue** - Include all the debugging info you've gathered
3. **Check Claude Code docs** - The issue might be Claude Code itself, not Tiger Intelligence

Remember: The more detail you provide, the faster we can help!
