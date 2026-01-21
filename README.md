# AI Dev Tools

A suite of AI-powered development utilities designed to streamline software development workflows. This collection of specialized agents, commands, and skills extends Claude Code's capabilities to handle complex, multi-step development processes.

## Overview

AI Dev Tools provides an orchestrated system of specialized AI components for:

- **Codebase exploration** - Understand existing patterns, locate files, and analyze how code works
- **Tech design creation** - Generate comprehensive technical designs with Notion integration
- **Implementation planning** - Break down features into reviewable, implementable PRs
- **Code review** - Automated PR reviews for quality and architecture alignment
- **Development workflows** - Streamlined commits, standups, and project management

## Directory Structure

```
ai-dev-tools/
├── agents/           # Specialized sub-agents for focused tasks
│   ├── tech-design/  # Tech design creation & task management
│   ├── jira/         # Jira ticket handling
│   └── cl/           # Codebase locator & analyzer agents
├── commands/         # User-facing orchestration commands
│   ├── cl/           # Core development commands
│   └── jira/         # Jira integration commands
├── skills/           # Reusable capabilities with domain knowledge
└── rules/            # Development guidelines and patterns
```

## Components

### Agents

Modular agents that handle specific, focused tasks:

| Agent | Purpose |
|-------|---------|
| **fe-codebase-explorer** | Analyzes codebase to identify patterns, components, and relevant files |
| **codebase-locator** | Finds WHERE files and components live in a codebase |
| **codebase-analyzer** | Explains HOW specific code works with file:line references |
| **codebase-pattern-finder** | Finds examples of existing patterns for consistency |
| **notion-tech-design-creator** | Creates structured Notion pages for tech designs |
| **task-splitter** | Decomposes features into 5-10 PR-sized implementation tasks |
| **tech-design-task-writer** | Converts tasks into detailed implementation guides |
| **pr-code-reviewer** | Reviews PRs for code quality and architecture |
| **jira-issue-investigator** | Deep investigates Jira issues for implementation |

### Commands

High-level workflows that orchestrate multiple agents:

| Command | Description |
|---------|-------------|
| **create-fe-tech-design** | End-to-end workflow to create a complete tech design in Notion |
| **research_codebase** | Comprehensive codebase research with parallel sub-agents |
| **create_plan** | Creates implementation plans from feature requirements |
| **implement_plan** | Guides implementation following the approved plan |
| **standup** | Generates morning standup reports with Jira/GitHub activity |
| **describe_pr** | Generates PR descriptions and documentation |
| **commit** | Structured commit workflows |

### Skills

Specialized capabilities extending Claude's abilities:

| Skill | Description |
|-------|-------------|
| **skill-creator** | Guide for creating effective skills |
| **catchup** | Reads all changed files in current git branch |
| **review-plan** | Deep review of tech designs and implementation plans |
| **acceptance-testing** | Write three-layer acceptance tests |
| **mixpanel-analytics** | Implement Mixpanel analytics tracking |
| **chrome-debug** | Chrome DevTools debugging automation |

## Key Workflows

### Create a Frontend Tech Design

```
create-fe-tech-design →
  Phase 1: Gather requirements
  Phase 2: Explore codebase (fe-codebase-explorer)
  Phase 3: Create Notion page (notion-tech-design-creator)
  Phase 4: Split into tasks (task-splitter)
  Phase 5: Write task details (tech-design-task-writer)
```

**Result:** Complete Notion tech design with databases, tasks, and testing plans

### Research a Codebase Question

```
research_codebase →
  Parallel spawn:
    - codebase-locator (WHERE are things?)
    - codebase-analyzer (HOW do they work?)
    - codebase-pattern-finder (examples?)
    - web-search-researcher (external resources?)
  → Synthesize findings
```

**Result:** Comprehensive documentation of findings with file:line references

### Implement a Feature

```
create_plan → review_plan → implement_plan → iterate_plan
```

**Result:** Structured, reviewable implementation following an approved plan

## Architectural Principles

1. **Specialized Agents** - Each agent has a narrow, well-defined purpose
2. **Parallel Execution** - Sub-agents run in parallel to maximize efficiency
3. **Documentation-First** - Agents document what exists, not what should be
4. **Codebase Context** - Every workflow validates against the actual codebase
5. **Reusable Patterns** - Task types, test patterns, and conventions are well-documented

## Usage

These tools are designed to work with Claude Code. Invoke commands using slash notation:

```
/create-fe-tech-design
/research_codebase
/standup
/commit
```

Agents are typically spawned automatically by commands but can be invoked directly when needed.

## Integrations

- **Notion** - Tech designs and databases via MCP
- **Jira** - Ticket management via MCP
- **GitHub** - PR management via CLI
- **Mixpanel** - Analytics tracking patterns

## License

MIT
