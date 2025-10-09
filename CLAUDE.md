# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a warmup repository for the 10xDevs.pl program, designed to test AI-powered editors and models through practical TypeScript exercises. The primary focus is on the `banking/` module, which implements a banking system with comprehensive test coverage.

## Core Commands

```bash
# Install dependencies
npm install

# Run all tests
npm test

# Run tests in watch mode
npx vitest --watch

# Run specific test file
npx vitest banking/banking.test.ts

# Run tests with coverage
npx vitest --coverage
```

## Architecture

### Banking Module (`banking/`)
The main exercise implements a banking system with three key files:
- `banking.ts` - Core domain logic for account creation and withdrawal processing
- `types.ts` - Shared TypeScript interfaces (`BankAccount`, `WithdrawalRequest`, `WithdrawalResult`, `WithdrawalError`)
- `banking.test.ts` - Vitest test suite covering business rules
- `banking-spec.md` - Polish specification documenting functional requirements

The banking system enforces strict business rules:
- Accounts must have positive initial balances
- Withdrawals validate amount, currency match, and sufficient funds
- All errors return specific codes: `INSUFFICIENT_FUNDS`, `INVALID_AMOUNT`, `ACCOUNT_NOT_FOUND`
- Successful withdrawals return transaction records with remaining balance

### Supporting Directories
- `prompts/` - AI prompt experiments in English and Polish (e.g., `decomposer.md`, `unblocker.md`)
- `charts/` - Mermaid diagram generation tasks (`request.md`)
- `agent-sandbox/` - Legacy code examples for testing AI refactoring
- `docs/` - Static assets

## TypeScript Configuration

The project uses TypeScript 5.8+ with strict mode enabled (`tsconfig.json`). Key conventions from `CONVENTIONS.md` and `.github/copilot-instructions.md`:
- Use `const` over `let` and `var`
- Avoid `any` type
- Strict mode is enforced (forceConsistentCasingInFileNames, strict, skipLibCheck)

## Testing Approach

Vitest is the test runner. Tests follow a nested `describe`/`it` structure mirroring the specification:
- Account creation validates positive balances
- Withdrawal processing covers happy paths and all error conditions
- Error assertions check both `code` and `message` properties

When adding features:
1. Update `banking-spec.md` with new business rules
2. Add test cases in `banking.test.ts` following existing patterns
3. Implement logic in `banking.ts`

## Cursor/Copilot Integration

The repository includes AI editor configurations:
- `.cursor/rules/hooks.mdc` - React Hooks compliance rules (alwaysApply: false)
- `.github/copilot-instructions.md` - TypeScript coding standards
- `.cursor/commands/` - Custom commands for common tasks

## Commit Convention

Follow Conventional Commits pattern from git history:
- `feat:` for new features
- `chore:` for maintenance tasks
- `doc:` for documentation
- Example: `feat: add overdraft guard`

## Project Context

Part of the 10xDevs.pl training program. Students test various AI coding assistants (GitHub Copilot, Cursor, Windsurf, Aider, Cline) against standardized exercises to understand their strengths and limitations.
