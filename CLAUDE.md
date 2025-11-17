# CLAUDE.md - AI Assistant Guide for prpo Repository

**Last Updated**: 2025-11-17
**Repository**: Fightyz005/prpo
**Status**: Early stage / Minimal codebase

## Repository Overview

This is an early-stage repository with minimal code structure. The project is in its initial development phase.

### Current State
- **Primary Language**: Not yet determined
- **Build System**: Not yet configured
- **Testing Framework**: Not yet configured
- **Dependencies**: None currently defined

## Repository Structure

```
prpo/
├── .git/               # Git repository metadata
├── README.md           # Project README (minimal)
└── CLAUDE.md          # This file - AI assistant guide
```

### Key Files & Directories (To Be Developed)

As the project evolves, expected structure may include:
- Source code directory (e.g., `src/`, `lib/`, or language-specific)
- Configuration files (package.json, pyproject.toml, Cargo.toml, etc.)
- Test directory (e.g., `tests/`, `test/`, `__tests__/`)
- Documentation directory (e.g., `docs/`)
- Build/dist directory (language-dependent)

## Development Workflows

### Git Branching Strategy

**Important**: All development work should follow this branching convention:

1. **Main Branch**: The primary development branch (to be determined)
2. **Feature Branches**: Must follow the naming convention:
   - Pattern: `claude/claude-md-<session-id>`
   - Example: `claude/claude-md-mi2ke5352tfzra60-01P5ukfpCuMd11fVBbLVF9Aq`
   - Branch names MUST start with `claude/` and end with a matching session ID

### Git Operations Best Practices

#### Pushing Changes
```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Branch name MUST start with 'claude/' or push will fail with 403
# Retry on network errors: up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
```

#### Fetching/Pulling Changes
```bash
# Prefer fetching specific branches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>

# Retry on network failures: up to 4 times with exponential backoff
```

#### Commit Message Conventions

Follow these guidelines for commit messages:

1. **Format**: Clear, descriptive messages focusing on "why" rather than "what"
2. **Style**:
   - Use imperative mood ("Add feature" not "Added feature")
   - First line: concise summary (50-72 characters)
   - Blank line, then detailed explanation if needed
3. **Types**:
   - `feat:` New features
   - `fix:` Bug fixes
   - `refactor:` Code restructuring
   - `docs:` Documentation changes
   - `test:` Test additions/modifications
   - `chore:` Maintenance tasks

Example:
```
feat: add user authentication module

Implements JWT-based authentication with refresh tokens.
Includes middleware for protected routes.
```

### Workflow Steps

1. **Create/Switch to Feature Branch**
   ```bash
   git checkout -b claude/claude-md-<session-id>
   ```

2. **Make Changes**
   - Develop features or fix bugs
   - Test thoroughly
   - Follow code style conventions

3. **Stage and Commit**
   ```bash
   git add <relevant-files>
   git commit -m "descriptive message"
   ```

4. **Push to Remote**
   ```bash
   git push -u origin claude/claude-md-<session-id>
   ```

5. **Create Pull Request** (if applicable)
   - Use `gh pr create` or web interface
   - Provide clear description
   - Reference related issues

## AI Assistant Guidelines

### Task Management

**CRITICAL**: Use TodoWrite tool for all non-trivial tasks:
- Multi-step implementations
- Complex debugging sessions
- Feature development
- Tasks with 3+ distinct steps

**Task States**:
- `pending`: Not yet started
- `in_progress`: Currently working (ONLY ONE at a time)
- `completed`: Finished successfully

**Task Description Format**:
- `content`: Imperative form ("Add authentication")
- `activeForm`: Present continuous ("Adding authentication")

### Code Quality Standards

#### Security Considerations
- Prevent command injection vulnerabilities
- Sanitize all user inputs
- Avoid XSS vulnerabilities
- Prevent SQL injection (parameterized queries only)
- Follow OWASP Top 10 guidelines
- Never commit secrets, credentials, or API keys

#### File Operations
- **Reading**: Use `Read` tool (not `cat`, `head`, `tail`)
- **Editing**: Use `Edit` tool (not `sed`, `awk`)
- **Writing**: Use `Write` tool (not `echo >` or `cat <<EOF`)
- **Searching**: Use `Grep` tool (not `grep` or `rg` commands)
- **Finding Files**: Use `Glob` tool (not `find` or `ls`)

#### Tool Usage Preferences
1. Use specialized tools over bash commands for file operations
2. Run independent tool calls in parallel when possible
3. Use Task tool with `subagent_type=Explore` for codebase exploration
4. Never use bash echo for communication - output text directly

### Codebase Exploration

For understanding repository structure or finding code:
- Use `Task` tool with `subagent_type=Explore`
- Specify thoroughness: "quick", "medium", or "very thorough"
- Examples:
  - "Find all configuration files"
  - "Understand error handling patterns"
  - "Locate API endpoint definitions"

### Code References

When referencing code, use this pattern:
```
file_path:line_number
```

Example: "The authentication logic is in `src/auth.ts:45`"

## Development Environment

### Prerequisites (To Be Determined)

As the project develops, this section will include:
- Required language runtime/compiler versions
- Development tools
- IDE recommendations
- Environment variables
- Local development setup instructions

### Build Commands (To Be Configured)

Placeholder for future build/run commands:
```bash
# Install dependencies
# TBD

# Run development server
# TBD

# Run tests
# TBD

# Build for production
# TBD

# Linting
# TBD
```

## Testing Strategy (To Be Defined)

Future testing guidelines will include:
- Unit testing framework and conventions
- Integration testing approach
- Test file naming and organization
- Code coverage requirements
- Mocking strategies

## Code Style & Conventions (To Be Established)

As code is added, document:
- Naming conventions (variables, functions, classes)
- File/directory naming patterns
- Code formatting rules (prettier, black, rustfmt, etc.)
- Import/module organization
- Comment/documentation standards
- Language-specific idioms

## Common Patterns (To Be Documented)

Future sections may include:
- Error handling patterns
- Logging conventions
- Configuration management
- State management (if applicable)
- API design patterns
- Database interaction patterns

## Debugging & Troubleshooting

### General Approach
1. Read error messages carefully
2. Check recent changes (git diff, git log)
3. Search codebase for similar implementations
4. Verify environment configuration
5. Review relevant documentation

### Common Issues (To Be Populated)

As issues arise and are resolved, document them here for future reference.

## Project-Specific Context

### Business Logic (To Be Added)

Future documentation of:
- Domain models
- Business rules
- User workflows
- Integration points

### Architecture Decisions (To Be Recorded)

Document key architectural choices:
- Why certain technologies were chosen
- Design pattern rationale
- Trade-offs and alternatives considered

## Resources & References

### Documentation Links
- Repository README: `/README.md`
- (Add project-specific documentation as it's created)

### External Resources
- (Add relevant external documentation, APIs, libraries)

## Contributing

### For AI Assistants

When working on this repository:

1. **Always check this file first** for project-specific context
2. **Update this file** when new patterns or conventions are established
3. **Ask for clarification** if requirements are ambiguous
4. **Document decisions** that affect future development
5. **Test thoroughly** before committing
6. **Follow security best practices** at all times
7. **Use TodoWrite** to track multi-step tasks
8. **Never commit directly to main** - always use feature branches

### For Human Developers

This file serves as a guide for AI assistants working on the codebase. Human developers should:
- Keep this file updated as the project evolves
- Document new patterns and conventions
- Provide context that helps AI understand the codebase
- Review AI-generated changes carefully

## Version History

- **2025-11-17**: Initial CLAUDE.md creation for minimal repository state
- (Future updates will be logged here)

---

**Note**: This is a living document. As the `prpo` repository evolves, this file should be updated to reflect:
- New code structure and organization
- Established patterns and conventions
- Technology choices and dependencies
- Testing and deployment processes
- Domain-specific knowledge and business logic

AI assistants should proactively suggest updates to this file when they notice gaps or when new patterns emerge during development.
