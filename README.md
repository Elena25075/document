# Document

Updates documentation after code changes by reading actual code, not trusting existing docs.

## Usage

```
/document
```

Use after making code changes to update CHANGELOG and relevant documentation.

## What It Does

1. **Identifies changes** - Checks git diff for modified files
2. **Verifies implementation** - Reads actual code (doesn't trust existing docs)
3. **Updates CHANGELOG.md** - Adds entries under Unreleased section
4. **Asks when uncertain** - Doesn't guess about intent

## Documentation Style

- Concise over grammatically perfect
- Practical examples over theory
- Accurate (code verified)
- Current (matches implementation)

## CHANGELOG Categories

- **Added** - New features
- **Changed** - Changes to existing features
- **Fixed** - Bug fixes
- **Security** - Security improvements
- **Removed** - Removed features

## Key Principle

**Never trust existing documentation.** Always read the actual code to understand current behavior before updating docs.
