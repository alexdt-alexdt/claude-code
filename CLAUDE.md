# CLAUDE.md - AI Assistant Guide

**Last Updated:** 2026-01-11
**Repository:** claude-code
**Purpose:** Learning and development workspace for Claude Code

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Current State](#current-state)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Git Conventions](#git-conventions)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Best Practices](#best-practices)
8. [Future Considerations](#future-considerations)

---

## Repository Overview

### Purpose
This repository serves as a dedicated workspace for learning and developing with Claude Code. It's designed to:
- Experiment with Claude Code capabilities
- Develop Claude-related features and integrations
- Learn best practices for AI-assisted development
- Test and prototype Claude Code workflows

### Repository Metadata
- **Owner:** alexdt-alexdt
- **Created:** January 2026
- **Primary Use:** Claude Code learning and development
- **Current Stage:** Early initialization

---

## Current State

### Repository Status (as of 2026-01-11)

**Files Present:**
- `README.md` - Basic repository description
- `.git/` - Git version control metadata
- `CLAUDE.md` - This documentation file

**Not Yet Present:**
- No source code files
- No build configuration
- No package management files
- No CI/CD pipelines
- No testing infrastructure
- No `.gitignore` file

**Active Branch:**
- `claude/add-claude-documentation-v7nnk` (feature branch for documentation)

### What This Means
This is a **greenfield repository** - a blank slate ready for new development. AI assistants working here should expect to:
- Establish project structure based on requirements
- Create configuration files as needed
- Define coding conventions with the first code contributions
- Set up development tooling incrementally

---

## Codebase Structure

### Current Directory Layout

```
claude-code/
├── .git/              # Git metadata
├── README.md          # Repository description
└── CLAUDE.md          # AI assistant documentation (this file)
```

### Anticipated Structure

As the repository evolves, consider organizing by:

```
claude-code/
├── docs/              # Documentation and guides
├── src/               # Source code (language-dependent)
├── tests/             # Test files
├── scripts/           # Utility and build scripts
├── examples/          # Example code and demonstrations
├── .github/           # GitHub workflows and templates
├── .gitignore         # Git ignore patterns
├── README.md          # User-facing documentation
└── CLAUDE.md          # AI assistant guide
```

### Language Conventions

**Not Yet Determined** - Will be established with first code contributions.

Potential languages for Claude Code development:
- **Python** - For Claude API integration, scripting
- **TypeScript/JavaScript** - For Node.js tools, web interfaces
- **Bash/Shell** - For automation scripts
- **Go/Rust** - For CLI tools and performance-critical components

---

## Development Workflows

### Getting Started (For New Contributors)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd claude-code
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b claude/<descriptive-name>
   ```

3. **Make your changes**
   - Add code, documentation, or configurations
   - Follow conventions established in existing files
   - Keep changes focused and atomic

4. **Commit and push**
   ```bash
   git add .
   git commit -m "Descriptive commit message"
   git push -u origin claude/<branch-name>
   ```

### Testing Workflow

**To Be Established** - No testing infrastructure currently exists.

When implementing tests:
- Place test files adjacent to source code or in a `tests/` directory
- Use appropriate testing frameworks for the chosen language
- Aim for meaningful test coverage on core functionality
- Document how to run tests in README.md

### Build Process

**To Be Established** - No build system currently configured.

When implementing builds:
- Choose build tools appropriate to the language/framework
- Document build commands clearly
- Consider using task runners (Make, npm scripts, etc.)
- Set up automated builds via CI/CD when ready

---

## Git Conventions

### Branch Naming

**Current Pattern:** `claude/<descriptive-name>-<session-id>`

Examples:
- `claude/add-claude-documentation-v7nnk`
- `claude/implement-api-wrapper-x9k2m`
- `claude/fix-auth-bug-p4r8n`

**Guidelines:**
- Use descriptive, kebab-case names
- Prefix feature branches with `claude/`
- Keep names concise but meaningful
- Include session IDs for tracking (auto-generated)

### Commit Messages

**Format:**
```
<type>: <short description>

<optional longer description>
<optional footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation only
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks
- `perf:` - Performance improvements

**Examples:**
```
feat: add Claude API integration module

docs: update CLAUDE.md with current repository state

fix: resolve authentication timeout issue
```

### Pushing Changes

**Critical Requirements:**
1. Always push to feature branches: `git push -u origin <branch-name>`
2. Branch names MUST start with `claude/` and include matching session ID
3. Never force push without explicit permission
4. If push fails with network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### Pull Request Process

**When creating PRs:**
1. Ensure all changes are committed and pushed
2. Provide clear PR title and description
3. Reference related issues if applicable
4. Include test results or validation steps
5. Request review before merging

---

## AI Assistant Guidelines

### Core Principles

1. **Read Before Modifying**
   - Always read existing files before making changes
   - Understand context and existing patterns
   - Respect established conventions

2. **Minimal Necessary Changes**
   - Avoid over-engineering solutions
   - Don't add features beyond requirements
   - Keep solutions simple and focused
   - Only refactor when explicitly requested

3. **Security Awareness**
   - Check for common vulnerabilities (XSS, injection, etc.)
   - Never commit secrets, credentials, or API keys
   - Validate user inputs at system boundaries
   - Follow OWASP best practices

4. **Proactive Task Management**
   - Use TodoWrite tool for multi-step tasks
   - Mark tasks in_progress before starting
   - Complete tasks immediately after finishing
   - Keep only one task in_progress at a time

### When Working in This Repository

**DO:**
- ✅ Check if files exist before creating new ones
- ✅ Use specialized tools (Read, Edit, Write) over bash
- ✅ Read CLAUDE.md before starting work
- ✅ Update CLAUDE.md when establishing new conventions
- ✅ Commit changes with clear, descriptive messages
- ✅ Push to the designated feature branch
- ✅ Ask for clarification when requirements are unclear

**DON'T:**
- ❌ Create files unnecessarily (prefer editing existing)
- ❌ Add backwards-compatibility hacks for unused code
- ❌ Over-engineer simple solutions
- ❌ Push to main/master without permission
- ❌ Skip git hooks (--no-verify) unless explicitly requested
- ❌ Commit secrets or sensitive data
- ❌ Make assumptions about missing information

### File Operations Preferences

**Always prefer:**
- `Read` tool over `cat/head/tail`
- `Edit` tool over `sed/awk`
- `Write` tool over `echo >/cat <<EOF`
- `Glob` tool over `find/ls`
- `Grep` tool over `grep/rg`

### Task Management Protocol

**For multi-step tasks:**
1. Use TodoWrite to create task list
2. Break complex tasks into smaller steps
3. Mark tasks as in_progress before starting
4. Complete tasks immediately after finishing
5. Keep exactly ONE task in_progress at a time

**Task States:**
- `pending` - Not yet started
- `in_progress` - Currently working on
- `completed` - Finished successfully

---

## Best Practices

### Code Quality

**When adding code to this repository:**

1. **Follow Language Idioms**
   - Use conventional patterns for the language
   - Follow community-standard style guides
   - Prefer readable code over clever code

2. **Documentation**
   - Add comments only where logic isn't self-evident
   - Keep docstrings concise and meaningful
   - Update README.md with setup/usage instructions

3. **Error Handling**
   - Validate at system boundaries (user input, external APIs)
   - Trust internal code and framework guarantees
   - Don't handle errors that can't happen

4. **Testing**
   - Write tests for core functionality
   - Don't test framework behavior
   - Keep tests focused and fast

### Security Practices

1. **Never Commit Secrets**
   - Use environment variables for credentials
   - Add `.env` files to `.gitignore`
   - Use secret management tools for production

2. **Input Validation**
   - Sanitize user inputs
   - Validate data types and ranges
   - Escape outputs properly

3. **Dependencies**
   - Keep dependencies updated
   - Review security advisories
   - Use lock files for reproducibility

### Performance Considerations

1. **Optimize When Necessary**
   - Don't prematurely optimize
   - Profile before optimizing
   - Document performance-critical sections

2. **Resource Management**
   - Clean up resources (files, connections)
   - Consider memory usage for large datasets
   - Use appropriate data structures

---

## Future Considerations

### Potential Additions

As this repository grows, consider adding:

1. **Development Infrastructure**
   - `.gitignore` - Ignore build artifacts, dependencies, secrets
   - CI/CD pipelines - Automated testing and deployment
   - Pre-commit hooks - Code quality checks
   - EditorConfig - Consistent editor settings

2. **Documentation**
   - API documentation (if applicable)
   - Architecture decision records (ADRs)
   - Contributing guidelines
   - Code of conduct

3. **Tooling**
   - Linters and formatters (ESLint, Prettier, Black, etc.)
   - Type checkers (TypeScript, mypy, etc.)
   - Security scanners
   - Dependency updaters

4. **Project Structure**
   - Modular architecture
   - Clear separation of concerns
   - Configuration management
   - Logging and monitoring

### Migration Path

When transitioning from empty repository to active project:

1. **First Code Addition**
   - Choose primary language(s)
   - Set up package manager
   - Create initial directory structure
   - Add `.gitignore`

2. **Testing Setup**
   - Choose testing framework
   - Create test directory
   - Set up CI pipeline
   - Document test commands

3. **Build Configuration**
   - Set up build tools
   - Configure output directories
   - Add build scripts
   - Document build process

4. **Documentation Updates**
   - Update README.md with setup instructions
   - Document API endpoints/usage
   - Add code examples
   - Keep CLAUDE.md current

---

## Updating This Document

**When to update CLAUDE.md:**
- New conventions are established
- Project structure changes significantly
- New tools or workflows are introduced
- AI assistants encounter recurring issues
- Repository purpose or scope changes

**How to update:**
1. Read the current version
2. Make targeted edits with Edit tool
3. Update the "Last Updated" date
4. Commit with message: `docs: update CLAUDE.md with <changes>`
5. Keep this document accurate and helpful

---

## Quick Reference

### Essential Commands

```bash
# Start new feature
git checkout -b claude/<feature-name>

# Check status
git status

# Stage and commit
git add .
git commit -m "feat: descriptive message"

# Push to remote
git push -u origin claude/<branch-name>

# View recent commits
git log --oneline -10
```

### Important Files to Check

- `README.md` - User-facing documentation
- `CLAUDE.md` - This file (AI assistant guide)
- `.gitignore` - Ignored files (when created)
- Configuration files (package.json, tsconfig.json, etc.)

### Getting Help

- Review this CLAUDE.md file first
- Check existing code for patterns
- Ask the user for clarification when unclear
- Don't make assumptions about missing requirements

---

**Remember:** This repository is for learning and development. Experiment freely, but always follow best practices and maintain clear documentation for future contributors.
