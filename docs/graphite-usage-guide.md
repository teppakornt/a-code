# Graphite Usage Guide

Graphite is a command-line tool that simplifies stacked pull request workflows on GitHub. It enables you to create small, focused PRs that build on top of each other, keeping you unblocked while changes are in review.

## Installation

```bash
npm install -g @withgraphite/graphite-cli@stable
```

## Initial Setup

### 1. Initialize Graphite in your repository

```bash
gt init
```

This sets up Graphite and selects your trunk branch (usually `main` or `master`).

### 2. Authenticate with Graphite

```bash
gt auth --token <your-token>
```

Get your token from: https://app.graphite.com/settings/cli

## Core Concepts

| Term | Definition |
|------|------------|
| **Stack** | A sequence of PRs, each building off its parent (e.g., main ← PR1 ← PR2 ← PR3) |
| **Trunk** | The branch that stacks merge into (e.g., `main`) |
| **Downstack** | PRs below the current PR in a stack (ancestors) |
| **Upstack** | PRs above the current PR in a stack (descendants) |

## Core Workflow Commands

### Creating Branches

```bash
# Create a new branch with staged changes
gt create my-feature -m "Add new feature"

# Create with all changes staged automatically
gt create my-feature -m "Add new feature" -a

# Let AI generate branch name and commit message
gt create --ai
```

**Aliases:** `gt c`

### Modifying Branches

```bash
# Amend current branch and restack descendants
gt modify

# Modify with all changes staged
gt modify -a
```

**Aliases:** `gt m`

### Submitting PRs

```bash
# Submit current branch and all downstack branches
gt submit

# Submit entire stack (including upstack)
gt submit --stack

# Submit as draft PRs
gt submit --draft

# Submit and open in browser
gt submit --view

# Dry run to see what would be submitted
gt submit --dry-run
```

**Aliases:** `gt s`, `gt ss` (for `--stack`)

### Syncing with Remote

```bash
# Sync all branches with remote
gt sync

# Force sync without prompts
gt sync --force

# Sync across all configured trunks
gt sync --all
```

### Restacking

```bash
# Restack entire current stack
gt restack

# Restack only downstack branches
gt restack --downstack

# Restack only upstack branches
gt restack --upstack
```

## Stack Navigation

```bash
# View current stack
gt log

# Short form log
gt log short    # alias: gt ls

# Long form (commit history)
gt log long     # alias: gt ll

# Show only current stack
gt log --stack

# Navigate up the stack
gt up

# Navigate down the stack
gt down

# Go to bottom of stack
gt bottom       # alias: gt b

# Go to top of stack
gt top          # alias: gt t

# Interactive checkout
gt checkout
```

## Typical Workflow Example

### Starting a New Feature Stack

```bash
# 1. Start from trunk
git checkout main
gt sync

# 2. Create first PR in stack
gt create feature-api -m "Add API endpoint"
# ... make changes ...
gt submit

# 3. Stack another PR on top
gt create feature-frontend -m "Add frontend for new API"
# ... make changes ...
gt submit --stack

# 4. Stack documentation PR
gt create feature-docs -m "Document new feature"
# ... make changes ...
gt submit --stack
```

### Responding to Review Feedback

```bash
# 1. Navigate to the branch that needs changes
gt checkout feature-api

# 2. Make your changes and amend
gt modify -m "Address review feedback"

# 3. Push updates (restacks automatically)
gt submit --stack
```

### After PRs are Merged

```bash
# Sync will pull latest trunk and clean up merged branches
gt sync
```

## Useful Aliases (Built-in)

| Alias | Command |
|-------|---------|
| `gt c` | `gt create` |
| `gt m` | `gt modify` |
| `gt s` | `gt submit` |
| `gt ss` | `gt submit --stack` |
| `gt ls` | `gt log short` |
| `gt ll` | `gt log long` |
| `gt b` | `gt bottom` |
| `gt t` | `gt top` |

## Configuration

```bash
# Open configuration menu
gt config

# View all aliases
gt aliases --help
```

## Best Practices

1. **Keep PRs small and focused** - Each PR in a stack should do one thing well
2. **Use descriptive branch names** - Makes it easier to navigate stacks
3. **Sync frequently** - Run `gt sync` daily to stay up to date with trunk
4. **Use `--stack` when submitting** - Ensures all dependent PRs are updated
5. **Let Graphite handle rebasing** - Use `gt restack` instead of manual rebases

## Troubleshooting

### Common Issues

**"Branch not tracked by Graphite"**
```bash
gt track  # Track current branch
```

**Conflicts during restack**
```bash
# Resolve conflicts manually, then
gt continue
```

**Need to abort an operation**
```bash
gt abort
```

## Resources

- Documentation: https://graphite.com/docs
- Cheatsheet: https://graphite.com/docs/cheatsheet
- Tutorial Videos: https://www.youtube.com/@withgraphite
- Troubleshooting: https://graphite.com/docs/troubleshooting
- Community Slack: https://community.graphite.com
