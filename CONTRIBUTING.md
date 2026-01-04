# Contributing to Tiger Intelligence

Thank you for your interest in contributing to Tiger Intelligence! This guide will help you get started.

## Table of Contents

1. [Ways to Contribute](#ways-to-contribute)
2. [Getting Started](#getting-started)
3. [Development Workflow](#development-workflow)
4. [Contribution Guidelines](#contribution-guidelines)
5. [Submitting Changes](#submitting-changes)
6. [Code of Conduct](#code-of-conduct)

---

## Ways to Contribute

### For Everyone

- **Report bugs**: Found something broken? [Open an issue](#reporting-bugs)
- **Suggest features**: Have an idea? [Tell us about it](#suggesting-features)
- **Improve documentation**: Spot a typo or unclear explanation? [Fix it](#documentation)
- **Share feedback**: Using Tiger Intelligence? [Let us know how it's going](#feedback)

### For Developers

- **Fix bugs**: Check the [issue tracker](https://github.com/your-username/tiger-intelligence/issues)
- **Add features**: Implement new skills or improve existing ones
- **Add MCP integrations**: Connect new data sources
- **Improve testing**: Add synthetic scenarios or validation

### For Domain Experts

- **Refine skills**: Do the questions ask the right things?
- **Validate outputs**: Do the results make sense?
- **Contribute scenarios**: Share anonymized organizational patterns

---

## Getting Started

### Prerequisites

You'll need:
- Git
- Node.js 18+
- Claude Code
- A text editor

See [docs/DEVELOPERS.md](docs/DEVELOPERS.md) for detailed setup instructions.

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR-USERNAME/tiger-intelligence.git
   cd tiger-intelligence
   ```

3. Add the upstream remote:
   ```bash
   git remote add upstream https://github.com/original-owner/tiger-intelligence.git
   ```

### Verify Your Setup

```bash
# Test that plugins load
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Ask: "Am I a tiger?"
# Should trigger the skill
```

---

## Development Workflow

### 1. Create a Branch

Always work on a branch, not main:

```bash
# Update your main branch
git checkout main
git pull upstream main

# Create a feature branch
git checkout -b feature/your-feature-name
```

Branch naming conventions:
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring

### 2. Make Your Changes

- Edit files in your preferred editor
- Test changes locally (see below)
- Commit frequently with clear messages

### 3. Test Your Changes

#### Testing a Skill Change

```bash
# Load the plugin
claude --plugin-dir ./plugins/tiger-ics

# Trigger the skill you modified
# Verify it works as expected
```

#### Using Synthetic Scenarios

```bash
# Load plugins
claude --plugin-dir ./plugins/tiger-core --plugin-dir ./plugins/tiger-ics

# Copy a test prompt from examples/synthetic-scenarios/startup-scenario.md
# Paste it into Claude and verify the response
```

#### Debug Mode

```bash
# See what plugins and skills are loaded
claude --debug --plugin-dir ./plugins/tiger-ics
```

### 4. Commit Your Changes

Write clear commit messages:

```bash
git add .
git commit -m "Add new question to Am I a Tiger skill

- Added exploration question about weekend work patterns
- Updated output template to include work-life balance section"
```

### 5. Push and Create PR

```bash
# Push to your fork
git push origin feature/your-feature-name

# Go to GitHub and create a Pull Request
```

---

## Contribution Guidelines

### Skill Changes

When modifying or creating skills:

1. **Follow the template structure**:
   - YAML frontmatter with name, description, allowed-tools
   - Sections: Why This Matters, What We'll Build, How This Works, Exploration Areas, Output Options

2. **Keep questions focused**:
   - One question at a time
   - Clear and specific
   - Avoid jargon

3. **Support graceful degradation**:
   - Skills should work without MCP data
   - MCP should enhance, not be required

4. **Update related files**:
   - Add sample output to `examples/sample-outputs/` if creating new skill
   - Update `docs/QUICKSTART.md` with new use cases if relevant

### Code Style

- **JSON**: 2-space indentation
- **Markdown**: One sentence per line (for better diffs)
- **YAML** (in frontmatter): 2-space indentation

### Documentation

- Write for beginners - assume no prior knowledge
- Include examples
- Test all code snippets
- Keep it concise but complete

### Commit Messages

Follow this format:

```
Short summary (50 chars or less)

Longer description if needed. Explain what and why, not how.
The code shows how.

- Bullet points are fine
- Keep lines under 72 characters
```

---

## Submitting Changes

### Pull Request Process

1. **Create the PR** from your branch to upstream main
2. **Fill out the template**:
   - What does this change?
   - Why is it needed?
   - How was it tested?
3. **Wait for review**
4. **Address feedback**
5. **Merge** (maintainer will do this)

### PR Template

```markdown
## Description
[What does this PR do?]

## Motivation
[Why is this change needed?]

## Changes Made
- [List of specific changes]

## Testing
- [ ] Tested locally with `claude --plugin-dir ...`
- [ ] Verified skill triggers correctly
- [ ] Tested with synthetic scenario

## Documentation
- [ ] Updated relevant docs if needed
- [ ] Added example output if new skill
```

### What We Look For

- **Does it work?** - Changes should be tested
- **Is it clear?** - Code and docs should be readable
- **Is it minimal?** - Only change what's needed
- **Is it consistent?** - Follow existing patterns

### Reporting Bugs

Create an issue with:

```markdown
## Bug Description
[Clear description of the issue]

## Steps to Reproduce
1. [First step]
2. [Second step]
3. [What happens]

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Environment
- OS: [e.g., Windows 11, macOS 14]
- Node.js version: [output of `node --version`]
- Claude Code version: [output of `claude --version`]

## Error Message
```
[If applicable, paste error here]
```
```

### Suggesting Features

Create an issue with:

```markdown
## Feature Description
[What would you like to see?]

## Use Case
[Why would this be valuable? Who would use it?]

## Possible Implementation
[Optional: Any thoughts on how it could work?]
```

### Feedback

General feedback is welcome! Create an issue with:

```markdown
## Feedback Type
[Bug / Feature / Documentation / Other]

## Your Experience
[What are you using Tiger Intelligence for?]

## What's Working
[What do you like?]

## What Could Be Better
[What would improve your experience?]
```

---

## Code of Conduct

### Our Standards

- **Be respectful** - Treat everyone with respect
- **Be constructive** - Criticism should be helpful
- **Be inclusive** - Welcome all backgrounds and experience levels
- **Be patient** - Not everyone has the same knowledge

### Unacceptable Behavior

- Harassment or discrimination
- Dismissive or condescending comments
- Personal attacks
- Trolling or inflammatory remarks

### Enforcement

Violations may result in:
- Comment removal
- Temporary ban
- Permanent ban

Report issues to the maintainers.

---

## Questions?

- Check [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for common issues
- Open an issue for questions not covered in docs
- Be patient - maintainers are volunteers

Thank you for contributing to Tiger Intelligence!
