# AI-Test Repository

This repository contains workflow definitions for automated development processes.

## Available Commands

### `/jira-workflow <jira-issue-id>`

Automates the complete workflow from a Jira issue to a GitHub Pull Request.

**Usage:**
```
/jira-workflow VD-123
```

**What it does:**
- Fetches Jira issue details and comments
- Creates a feature branch following naming conventions
- Sets up a git worktree for isolated development
- Prepares and executes an implementation plan
- Implements the feature following project standards
- Runs code reviews and quality gates
- Creates a pull request

See `jira-workflow.md` for complete documentation.

## Files

- `jira-workflow.md` - Complete workflow instructions for Jira issue to PR automation

