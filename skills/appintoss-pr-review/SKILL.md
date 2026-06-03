---
name: appintoss-pr-review
description: Review Toca/appintoss pull requests or local diffs for Apps-in-Toss platform compliance, TDS/Granite constraints, React Native code quality, cache/date/session correctness, test coverage, and verification integrity. Use when the user asks for a review, code quality check, platform compliance review, 앱인토스 규약 점검, PR review, or similar review of Toca/appintoss changes.
---

# Apps-in-Toss PR Review

Use this skill to review Toca/appintoss changes with a code-review stance. Prioritize bugs, platform rejection risks, behavioral regressions, and missing tests. Do not edit code unless the user explicitly asks for fixes.

## Review Target

1. Identify the target:
   - If the user names a PR, inspect it with `gh pr view <n> --json ...` and `gh pr diff <n>`.
   - If no PR is named, review `git diff origin/main...HEAD`.
   - Also run `git status --short --branch`; if local uncommitted changes exist, separate them from the PR/committed diff.
2. Prefer `gh` CLI for GitHub. If `gh auth status` fails due to keychain/sandbox quirks, retry normally in this environment before falling back to browser automation.
3. Do not stage, commit, merge, push, or rewrite branches during a review unless the user specifically requests that action.

## Context To Read

Read only what is needed for the changed surface:

- `AGENTS.md` instructions already in context or at repo root, especially language, testing, GitHub, and Apps-in-Toss rules.
- Changed files and their nearby call sites.
- Relevant tests for changed behavior.
- `docs/pillars.md` or numbered docs only when the diff touches product contracts, platform constraints, ads, stats, storage, or learning/session behavior.
- `PROGRESS.md` only to understand recent release/test context or to check whether claimed validation is consistent.

## Platform Checklist

Check these Apps-in-Toss/Toca constraints before general code style:

- Use TDS components first for non-game UI; avoid introducing unsupported custom UI where TDS exists.
- Keep file-based routing under `/pages/`.
- Do not introduce banned terms such as "포인트", "출금", "인출", or cash-out wording.
- Do not call `@apps-in-toss/framework` native APIs in render functions, Zustand `set` callbacks, or module bodies except the allowed app-initialization import/require pattern.
- Native calls such as Storage, login, ads, game center, or event logging must be in `useEffect` or event handlers.
- Do not add expo native modules (`expo-sqlite`, `expo-asset`, `expo-file-system`, etc.).
- Do not show entry-immediate bottom sheets, interstitials, or other review-rejection ad patterns.
- Keep top navigation icons monotone and avoid Toast inside modals.
- Use design tokens, not hardcoded colors; keep spacing on the 4px scale.
- For ads, verify frequency limits, reward semantics, and no removed ad IDs/revenue paths are reintroduced.

## Code Quality Checklist

Look for high-signal defects:

- Session/result counters that double count, race, or derive totals from stale React state.
- Date boundaries, especially UTC vs KST service day behavior.
- Storage/cache fallback that can reuse stale data across days, users, app versions, or content versions.
- API failure handling that silently changes user-visible limits or progress.
- Idempotency around study session completion, analytics events, rewards, and offline queue replay.
- Server/client contract drift in request/response shapes.
- Tests that assert only happy paths while missing the reported regression.
- Verification claims in PR body that do not match the current diff or local/CI output.
- Local uncommitted changes that make local validation unrepresentative of the PR.

## Commands

Run or inspect as appropriate:

```bash
git status --short --branch
git diff origin/main...HEAD --stat
git diff origin/main...HEAD --check
gh pr view <n> --json state,isDraft,mergeStateStatus,reviewDecision,statusCheckRollup,headRefName,baseRefName,url
npm --prefix toca run qa:platform
npm --prefix toca run typecheck
npm --prefix server run typecheck
cd toca && npx vitest run
cd server && npm run test
```

Run the full test set when the diff touches `toca/src/`, shared server behavior, storage/cache, session statistics, ads, authentication, or platform rules. If tests are skipped, state why.

## Output Format

Respond in Korean unless the user explicitly asks otherwise.

Start with findings, ordered by severity. For each finding, include:

- severity label such as `[P1]`, `[P2]`, or `[P3]`
- clickable file reference with line number when reviewing local files
- concise explanation of the bug/risk and the concrete scenario that triggers it
- suggested fix direction when useful

After findings, include:

- `질문/가정` only if relevant.
- `검증` with commands run and outcomes.
- If there are no findings, say that clearly and mention remaining risk or test gaps.

Keep summary secondary. Do not bury findings under a long narrative.
