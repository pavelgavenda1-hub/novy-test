# CLAUDE.md - AI Assistant Guide

> **Repository Status**: New/Empty Repository
> **Last Updated**: 2025-12-05
> **Branch**: claude/claude-md-mitcnazjjvsnv272-01Dcgu6oY6rKn9ZbVKJ8FwHR

This document provides comprehensive guidance for AI assistants working with this codebase.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Code Conventions](#code-conventions)
5. [Testing Strategy](#testing-strategy)
6. [Deployment Guidelines](#deployment-guidelines)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

---

## Project Overview

### Project Description
<!-- TODO: Add project description when code is added -->
This is a new repository. The project type, technology stack, and purpose should be documented here once initial code is committed.

### Technology Stack
<!-- TODO: Update as dependencies are added -->
- **Language**: TBD
- **Framework**: TBD
- **Build Tool**: TBD
- **Package Manager**: TBD
- **Runtime**: TBD

### Key Dependencies
<!-- TODO: List major dependencies -->
None yet - repository is empty

---

## Repository Structure

```
novy-test/
├── .git/                 # Git version control
└── CLAUDE.md            # This file
```

### Expected Structure (To Be Created)
```
novy-test/
├── src/                 # Source code
├── tests/               # Test files
├── docs/                # Documentation
├── scripts/             # Build/deployment scripts
├── .gitignore           # Git ignore rules
├── README.md            # Project readme
└── CLAUDE.md            # AI assistant guide (this file)
```

---

## Development Workflow

### Branch Strategy

**Current Development Branch**: `claude/claude-md-mitcnazjjvsnv272-01Dcgu6oY6rKn9ZbVKJ8FwHR`

#### Branch Naming Conventions
- `main` / `master` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Urgent production fixes
- `claude/*` - AI assistant work branches

#### Git Operations Best Practices

**Pushing Changes:**
```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Branch names must start with 'claude/' and match session ID
# Retry logic: If push fails due to network errors, retry up to 4 times
# with exponential backoff (2s, 4s, 8s, 16s)
```

**Fetching/Pulling:**
```bash
# Prefer specific branch fetches
git fetch origin <branch-name>
git pull origin <branch-name>

# Apply same retry logic for network failures
```

### Commit Message Guidelines

Format: `<type>(<scope>): <subject>`

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes (formatting, etc.)
- `refactor` - Code refactoring
- `test` - Adding/updating tests
- `chore` - Maintenance tasks

**Example:**
```
feat(auth): add user authentication with JWT
fix(api): resolve race condition in data fetching
docs(readme): update installation instructions
```

### Code Review Process
<!-- TODO: Define when project has multiple contributors -->
1. Create feature branch from main branch
2. Implement changes with tests
3. Run test suite and linting
4. Create pull request with description
5. Address review comments
6. Merge after approval

---

## Code Conventions

### General Principles
1. **Keep it simple** - Avoid over-engineering
2. **YAGNI** - You Aren't Gonna Need It
3. **DRY** - Don't Repeat Yourself (but don't abstract prematurely)
4. **Write self-documenting code** - Clear variable/function names
5. **Comment only when necessary** - When logic isn't self-evident

### Naming Conventions
<!-- TODO: Update based on language/framework chosen -->
- Variables: `descriptiveName`
- Constants: `CONSTANT_NAME`
- Functions: `verbNoun()` (e.g., `getUserData()`)
- Classes: `PascalCase`
- Files: `kebab-case.ext` or `PascalCase.ext` depending on convention

### File Organization
<!-- TODO: Update as codebase grows -->
- Group related functionality together
- Separate concerns (business logic, UI, data access)
- Keep files focused and single-purpose
- Avoid files > 500 lines when possible

### Security Guidelines
⚠️ **Critical Security Rules:**
- Never commit secrets, API keys, or credentials
- Validate all user input at system boundaries
- Use parameterized queries (prevent SQL injection)
- Sanitize output (prevent XSS)
- Implement proper authentication/authorization
- Keep dependencies updated
- Use HTTPS for external communications
- Follow OWASP Top 10 guidelines

---

## Testing Strategy

### Testing Approach
<!-- TODO: Define testing strategy -->
- **Unit Tests**: Test individual functions/components
- **Integration Tests**: Test component interactions
- **E2E Tests**: Test complete user workflows
- **Coverage Target**: TBD (recommend 80%+ for critical paths)

### Running Tests
```bash
# TODO: Add test commands once testing is set up
# npm test
# npm run test:coverage
# npm run test:e2e
```

### Test File Conventions
<!-- TODO: Update based on testing framework -->
- Co-locate tests with source files OR use separate test directory
- Naming: `*.test.ext` or `*.spec.ext`
- Use descriptive test names: `should [expected behavior] when [condition]`

---

## Deployment Guidelines

### Environments
<!-- TODO: Define when deployment is set up -->
- **Development**: Local development environment
- **Staging**: Pre-production testing
- **Production**: Live environment

### Deployment Process
<!-- TODO: Add deployment instructions -->
```bash
# TBD - Add deployment commands
```

### Environment Variables
<!-- TODO: List required environment variables -->
Create a `.env.example` file with all required variables (without values):
```bash
# Example structure:
# API_KEY=
# DATABASE_URL=
# PORT=
```

---

## AI Assistant Guidelines

### When Working on This Codebase

#### 1. Always Read Before Writing
- **NEVER** propose changes to code you haven't read
- Use `Read` tool to examine files before modifications
- Understand context and existing patterns

#### 2. Use TodoWrite Tool
- Use `TodoWrite` for multi-step tasks (3+ steps)
- Mark tasks as `in_progress` before starting
- Mark `completed` immediately after finishing
- Keep only ONE task `in_progress` at a time

#### 3. Tool Usage Priorities
- **File Operations**: Use Read/Edit/Write tools (NOT cat/sed/awk)
- **Search**: Use Grep/Glob tools (NOT grep/find commands)
- **Complex Exploration**: Use Task tool with Explore subagent
- **Parallel Operations**: Call independent tools in single message

#### 4. Code Modification Rules
- Prefer `Edit` over `Write` for existing files
- Never create unnecessary files
- Keep changes focused on the request
- Don't add unrequested "improvements"
- Avoid premature abstractions
- Delete unused code completely (no `_var` or `// removed` comments)

#### 5. Security Awareness
- Never introduce security vulnerabilities
- Validate at system boundaries only (user input, external APIs)
- Trust internal code and framework guarantees
- If you write insecure code, fix it immediately

#### 6. Communication Style
- Be concise and direct
- Output text directly (NOT via echo/bash)
- No emojis unless user requests
- Use GitHub-flavored markdown
- Focus on facts over validation

#### 7. Error Handling Philosophy
- Only add error handling for scenarios that CAN happen
- Don't validate internal code that's guaranteed correct
- No defensive programming for impossible states
- Handle errors at boundaries

### Common Patterns to Follow

#### For Bug Fixes:
1. Read the file with the bug
2. Understand the issue
3. Make minimal fix
4. Don't refactor surrounding code
5. Test the fix

#### For New Features:
1. Understand existing architecture
2. Follow established patterns
3. Keep it simple
4. Add only what's requested
5. Include tests if project has testing

#### For Refactoring:
1. Ensure tests exist first
2. Make changes incrementally
3. Run tests after each step
4. Maintain exact same functionality

---

## Common Tasks

### Setting Up Development Environment
```bash
# TODO: Add setup commands once project structure is defined
# git clone <repo-url>
# cd novy-test
# [install dependencies]
# [run initial setup]
```

### Adding New Features
1. Create feature branch from main
2. Implement feature following conventions
3. Add tests
4. Update documentation
5. Commit with descriptive message
6. Push to feature branch

### Fixing Bugs
1. Identify and reproduce bug
2. Write test that fails
3. Fix the bug
4. Verify test passes
5. Commit fix

### Updating Dependencies
```bash
# TODO: Add dependency update commands
# Check for outdated packages
# Update and test
# Commit changes
```

---

## Troubleshooting

### Common Issues
<!-- TODO: Document as issues arise -->

#### Git Push Failures
- Ensure branch name starts with `claude/`
- Branch must end with matching session ID
- Retry with exponential backoff for network errors
- Check authentication credentials

#### Build Failures
<!-- TODO: Add when build system is set up -->

#### Test Failures
<!-- TODO: Add when tests are set up -->

---

## Project Evolution

This document should be updated as the project evolves:

### When to Update This Document
- [ ] After adding first source files
- [ ] When choosing technology stack
- [ ] After establishing testing framework
- [ ] When defining deployment process
- [ ] After creating CI/CD pipeline
- [ ] When adding new conventions
- [ ] After major architectural changes

### Update Checklist
When updating, ensure you:
1. Update "Last Updated" date at top
2. Fill in TODO sections that are now applicable
3. Add new sections as needed
4. Remove/update outdated information
5. Keep examples current with actual codebase
6. Commit with message: `docs(claude): update CLAUDE.md`

---

## Quick Reference

### Essential Commands
```bash
# Git
git status
git add .
git commit -m "message"
git push -u origin <branch-name>

# TODO: Add project-specific commands
```

### Important Files
- `CLAUDE.md` - This file (AI assistant guide)
- `.gitignore` - Files to ignore in git (TO BE CREATED)
- `README.md` - Project documentation (TO BE CREATED)

### Key Contacts
<!-- TODO: Add maintainers/contacts when applicable -->
- Repository: pavelgavenda1-hub/novy-test
- Platform: GitHub

---

## Notes for AI Assistants

### Repository State: EMPTY/NEW
This repository is currently empty. When first code is added:

1. **Identify Project Type**
   - Read `package.json`, `requirements.txt`, `pom.xml`, etc.
   - Determine language and framework
   - Update "Technology Stack" section

2. **Understand Architecture**
   - Explore directory structure
   - Identify entry points
   - Map dependencies
   - Update "Repository Structure" section

3. **Find Testing Setup**
   - Locate test files
   - Identify testing framework
   - Document how to run tests
   - Update "Testing Strategy" section

4. **Document Build Process**
   - Find build scripts
   - Document build commands
   - Note any special requirements
   - Update "Common Tasks" section

5. **Update This File**
   - Remove "TODO" markers
   - Add concrete examples
   - Include actual commands
   - Commit changes

### Best Practices Reminder
- Read existing code before making changes
- Follow established patterns
- Keep changes minimal and focused
- Use TodoWrite for complex tasks
- Test changes before committing
- Update documentation with code changes

---

**Remember**: This document is a living guide. Keep it updated as the codebase evolves!
