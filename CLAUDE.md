# CLAUDE.md

> **Purpose**: This document provides essential context about the `mumi` project for AI assistants (particularly Claude) to understand the codebase structure, development workflows, and key conventions.

## Table of Contents
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Technology Stack](#technology-stack)
- [Development Environment](#development-environment)
- [Development Workflow](#development-workflow)
- [Code Conventions](#code-conventions)
- [Testing Strategy](#testing-strategy)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)
- [Key Files and Directories](#key-files-and-directories)

---

## Project Overview

**Project Name**: mumi
**Repository**: Batuhan231/mumi
**Status**: 🚧 Initial setup phase

### What is this project?
*[To be filled: Brief description of what mumi does and its purpose]*

### Key Features
*[To be filled: List of main features and capabilities]*

### Target Audience
*[To be filled: Who uses this project?]*

---

## Repository Structure

```
mumi/
├── .git/                   # Git configuration
├── CLAUDE.md              # This file - AI assistant guidance
└── [To be added as project develops]
```

### Directory Conventions
*[To be filled as the project structure develops]*

Example structure to follow:
- `src/` - Source code
- `tests/` - Test files
- `docs/` - Documentation
- `scripts/` - Build and utility scripts
- `config/` - Configuration files

---

## Technology Stack

### Programming Languages
*[To be filled: e.g., TypeScript, Python, Rust, Go]*

### Frameworks & Libraries
*[To be filled: e.g., React, Express, FastAPI, etc.]*

### Build Tools
*[To be filled: e.g., npm, cargo, poetry, etc.]*

### Runtime Environment
*[To be filled: e.g., Node.js version, Python version, etc.]*

---

## Development Environment

### Prerequisites
*[To be filled: List required tools and versions]*
```bash
# Example:
# - Node.js >= 18.0.0
# - Python >= 3.11
# - Docker (optional)
```

### Setup Instructions
```bash
# 1. Clone the repository
git clone http://127.0.0.1:30122/git/Batuhan231/mumi
cd mumi

# 2. Install dependencies
# [To be filled based on package manager]

# 3. Configure environment
# [To be filled: Environment variables, config files]

# 4. Run development server
# [To be filled: Start command]
```

### Environment Variables
*[To be filled: List required environment variables]*
```bash
# Example:
# API_KEY=your_api_key
# DATABASE_URL=connection_string
# DEBUG=true
```

---

## Development Workflow

### Branch Strategy

**Main Branch**: *[To be determined: main/master]*
- Protected branch
- Requires PR review
- Always deployable

**Feature Branches**:
- Format: `claude/feature-name-{sessionId}`
- Example: `claude/add-claude-documentation-8PDqW`
- Create from main branch
- Delete after merging

**Branch Naming Convention**:
- For Claude/AI: `claude/{description}-{sessionId}`
- For features: `feature/{description}`
- For fixes: `fix/{description}`
- For documentation: `docs/{description}`

### Git Commit Guidelines

**Commit Message Format**:
```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples**:
```bash
feat: add user authentication system
fix: resolve memory leak in data processor
docs: update API documentation
refactor: simplify configuration loading
```

### Pull Request Process

1. **Create feature branch** from main
2. **Make changes** with clear commits
3. **Run tests** and ensure they pass
4. **Push to remote**:
   ```bash
   git push -u origin claude/{feature-name}-{sessionId}
   ```
5. **Create PR** with:
   - Clear title and description
   - Link to related issues
   - Test plan
   - Screenshots/demos (if applicable)
6. **Review and merge** after approval

### Code Review Guidelines

- Check for code quality and clarity
- Verify tests are included
- Ensure documentation is updated
- Look for security vulnerabilities
- Confirm adherence to project conventions

---

## Code Conventions

### General Principles

1. **Clarity over Cleverness**: Write readable, maintainable code
2. **DRY (Don't Repeat Yourself)**: Avoid code duplication
3. **SOLID Principles**: Follow object-oriented design principles
4. **Security First**: Always consider security implications
5. **Performance**: Optimize only when necessary, measure first

### Naming Conventions

*[To be filled based on language choice]*

**Example for JavaScript/TypeScript**:
- Variables/Functions: `camelCase`
- Classes/Interfaces: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Private members: `_prefixedCamelCase`
- Files: `kebab-case.ts` or `PascalCase.tsx` (for components)

**Example for Python**:
- Variables/Functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Private members: `_prefixed_snake_case`
- Files: `snake_case.py`

### Code Style

*[To be filled: Specific style guide reference]*
- Indentation: *[2 spaces / 4 spaces / tabs]*
- Line length: *[80 / 100 / 120 characters]*
- Linter: *[ESLint / Pylint / Clippy]*
- Formatter: *[Prettier / Black / rustfmt]*

### Documentation Requirements

- **Public APIs**: Must have comprehensive documentation
- **Complex Logic**: Inline comments explaining "why", not "what"
- **Functions**: Document parameters, return values, and side effects
- **Modules**: README or header comment explaining purpose

---

## Testing Strategy

### Test Types

1. **Unit Tests**: Test individual functions/methods
2. **Integration Tests**: Test component interactions
3. **End-to-End Tests**: Test complete user workflows
4. **Performance Tests**: Measure and validate performance

### Testing Framework
*[To be filled: e.g., Jest, Pytest, Cargo test]*

### Running Tests

```bash
# Run all tests
# [To be filled: test command]

# Run specific test file
# [To be filled: specific test command]

# Run with coverage
# [To be filled: coverage command]

# Run in watch mode
# [To be filled: watch command]
```

### Test Coverage Requirements
*[To be filled: e.g., minimum 80% coverage]*

### Writing Tests

- **Arrange-Act-Assert** pattern
- Clear test names describing what is tested
- One assertion per test (when possible)
- Use test fixtures for common setup
- Mock external dependencies

---

## Common Tasks

### Adding a New Feature

1. Create feature branch
2. Implement feature with tests
3. Update documentation
4. Run full test suite
5. Create pull request

### Fixing a Bug

1. Write a failing test that reproduces the bug
2. Fix the bug
3. Verify test passes
4. Check for similar issues
5. Create pull request

### Updating Dependencies

```bash
# [To be filled: dependency update commands]
# Example:
# npm update
# npm audit fix
```

### Building for Production

```bash
# [To be filled: build commands]
# Example:
# npm run build
# cargo build --release
```

### Deployment

*[To be filled: Deployment process and commands]*

---

## Troubleshooting

### Common Issues

#### Issue: *[To be filled]*
**Symptoms**: *[Description]*
**Solution**: *[Steps to resolve]*

#### Issue: Build Failures
**Symptoms**: Build fails with errors
**Solution**:
1. Clear cache/build artifacts
2. Reinstall dependencies
3. Check for version conflicts

#### Issue: Test Failures
**Symptoms**: Tests fail unexpectedly
**Solution**:
1. Run tests in isolation
2. Check for race conditions
3. Verify test environment setup

### Getting Help

- **Documentation**: Check `/docs` directory
- **Issues**: Search existing GitHub issues
- **Contributing**: See CONTRIBUTING.md (if available)
- **Contacts**: *[To be filled: team contacts or channels]*

---

## Key Files and Directories

*[To be filled as project develops]*

### Configuration Files

- **`.gitignore`**: Files to exclude from version control
- **`[package.json|Cargo.toml|pyproject.toml]`**: Project metadata and dependencies
- **`.env.example`**: Example environment variables

### Important Source Files

*[To be filled: List critical files and their purposes]*

### Documentation

- **`README.md`**: Project introduction and quick start
- **`CLAUDE.md`**: This file - AI assistant guidance
- **`CONTRIBUTING.md`**: Contribution guidelines
- **`LICENSE`**: Project license
- **`CHANGELOG.md`**: Version history

---

## Notes for AI Assistants

### Best Practices When Working on This Project

1. **Always read files before editing**: Never propose changes to code you haven't read
2. **Use the TodoWrite tool**: Track tasks and progress for complex work
3. **Run tests after changes**: Verify nothing breaks
4. **Follow conventions**: Adhere to established patterns in the codebase
5. **Security awareness**: Watch for vulnerabilities (XSS, injection, etc.)
6. **Minimize changes**: Only change what's necessary for the task
7. **No over-engineering**: Keep solutions simple and focused
8. **Document as you go**: Update docs when code changes

### AI-Specific Guidelines

- **Branch naming**: Always use `claude/{description}-{sessionId}` format
- **Commit before push**: Always commit changes before pushing
- **Push with -u flag**: Use `git push -u origin <branch-name>` for new branches
- **Network retries**: Retry git operations up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- **No destructive operations**: Never force push to main/master without explicit user permission
- **Context is unlimited**: Use automatic summarization for long conversations

### Task Workflow

1. **Plan**: Use TodoWrite to plan multi-step tasks
2. **Research**: Read relevant files and understand context
3. **Implement**: Make changes following conventions
4. **Verify**: Run tests and checks
5. **Commit**: Create clear, descriptive commits
6. **Push**: Push to feature branch
7. **PR**: Create pull request when complete

### Security Considerations

- Never commit secrets or credentials
- Validate input at system boundaries
- Use parameterized queries (prevent SQL injection)
- Sanitize output (prevent XSS)
- Follow principle of least privilege
- Keep dependencies updated

---

## Project Evolution

This document should be updated as the project grows. Key milestones to document:

- [ ] Initial technology stack chosen
- [ ] First feature implementation
- [ ] Testing framework established
- [ ] CI/CD pipeline configured
- [ ] First production deployment
- [ ] API documentation published

---

**Last Updated**: 2026-01-12
**Document Version**: 1.0.0
**Maintained By**: Project maintainers and AI assistants

---

## Quick Reference

### Essential Commands
```bash
# Setup
# [To be filled]

# Development
# [To be filled]

# Testing
# [To be filled]

# Building
# [To be filled]

# Git operations
git checkout -b claude/feature-name-{sessionId}
git add .
git commit -m "type: description"
git push -u origin claude/feature-name-{sessionId}
```

### Important Paths
- Config: *[To be filled]*
- Source: *[To be filled]*
- Tests: *[To be filled]*
- Docs: *[To be filled]*

---

*This document is a living guide. Please keep it updated as the project evolves.*
