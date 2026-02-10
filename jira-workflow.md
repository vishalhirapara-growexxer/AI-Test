# Jira Issue to PR Workflow

Automate the complete workflow from a Jira issue to a GitHub Pull Request.

## Usage

```
/jira-workflow <jira-issue-id>
```

## Example

```
/jira-workflow VD-123
```

## Instructions

When the user invokes this command with a Jira issue ID (provided as $ARGUMENTS):

### Step 1: Validate and Parse Jira Issue

1. Parse the Jira issue ID from $ARGUMENTS (e.g., `VD-123`)
2. Extract the issue prefix (e.g., `VD`) and number (e.g., `123`)
3. Fetch issue details using `mcp__jira__get_issue` with the issue ID. If unavailable, ask user for issue title/description.
4. Fetch all comments using `mcp__jira__list_comments` with the issue ID. The latest comments take precedence over older ones and the original description if there are conflicts.
5. Change the status to "In Progress" and ensure it's assigned to me using `mcp__jira__update_issue`
6. **Add labels** to the issue based on analysis using `mcp__jira__update_issue`:
   - **Priamary Area**: `area:ui`, `area:backend`, `area:db`, `area:infra`, `area:full-stack` — based on affected layers
   - **Flags**: `requires:human-review`, `requires:migration`, `requires:env-change` — based on risk/process needs
   - Add only labels that are relevant; do not over-tag.

### Step 1b: Clarifying Questions

After fetching and analyzing the issue, check for ambiguities or missing information:

1. Review the issue description, acceptance criteria, and comments for:
   - Unclear requirements or conflicting statements
   - Missing edge cases or undefined behavior
   - Unresolved questions from previous comments
   - Scope that could be interpreted multiple ways
2. If there are **no ambiguities**, skip this step and proceed to Step 2
3. If there **are ambiguities**:
   - Compile a numbered list of clarifying questions
   - Present them to the user and ask them to either:
     - **Answer here** — responses will be added to the Jira issue via `mcp__jira__create_comment` (prefixed with `## Clarifying Questions — <date>`)
     - **Update the Jira issue directly** and give a go-ahead to proceed
   - After answers are received, update the issue description in-place with resolved decisions using `mcp__jira__update_issue`
   - Do **not** proceed to Step 2 until all clarifying questions are resolved or user gives explicit go-ahead

### Step 2: Create Feature Branch

1. Ensure we're on the master branch and it's up to date:

   ```bash
   git checkout master
   git pull origin master
   ```

2. Create a new branch following Jira's naming convention which is (all in lower case)
   - Format: `feature/<issue-id>-<short-description-kebab-case>`
   - Example: `feature/vd-127-spike-artifact-editing-does-not-persist-changes`
   ```bash
   git checkout -b <branch-name>
   ```

### Step 3: Create Git Worktree

1. Create the worktree directory structure:

   ```bash
   mkdir -p ../worktrees
   ```

2. Create a worktree for the feature branch:

   ```bash
   git worktree add ../worktrees/<issue-id> <branch-name>
   ```

   - Example: `git worktree add ../worktrees/VD-123 VD-123-add-user-authentication`

3. Change to the worktree directory:
   ```bash
   cd ../worktrees/<issue-id>
   ```
4. Copy a certain files from main project direcotry into the woktree namely: ./env, ./domains, ./data/studio.db so that we can bring backed and frontend over there

### Step 4: Prepare Execution Plan

1. Analyze the Jira issue requirements
2. **Read CLAUDE.md** for project standards, file size limits, security rules, and architecture patterns
3. Explore the codebase to understand:
   - Which files need to be modified
   - What patterns and conventions to follow (check existing patterns in the relevant module)
   - Dependencies and impact analysis
   - **Check file sizes** — if a file you need to modify is already over 250 lines, plan to decompose it as part of the work
4. Create a detailed implementation plan in form of checklist with:
   - Step-by-step implementation tasks
   - Files to create/modify
   - Tests to add/update (unit + e2e where applicable)
   - **Security considerations** (auth, validation, SQL safety, token handling)
   - **Resilience considerations** (retry/timeout for any new external API calls)
   - Potential risks or considerations

5. **Architecture checklist** — verify the plan follows these rules:
   - [ ] No file will exceed 300 lines (routes/components) or 500 lines (services)
   - [ ] All new API endpoints have Zod validation via `validateBody()`
   - [ ] All new external API calls wrapped with `withResilience()` or `withRetry()`
   - [ ] No SQL string interpolation — using Drizzle `sql` tag or `validateIdentifier()`
   - [ ] Multi-step DB operations wrapped in `withTransaction()`
   - [ ] New UI has ErrorBoundary, ARIA attributes, keyboard navigation
   - [ ] Frontend logging uses `clientLogger`, not `console.log`
   - [ ] No tokens/secrets logged in plaintext

6. Present the plan to the user for approval before proceeding

- once approved, Put this implementation plan inside the issue description in Jira using `mcp__jira__update_issue` under a new section - implementation plan and date and time (any iteration gets stacked up as new section)

### Step 5: Implement the Feature

1. Follow the approved execution plan
2. **Follow CLAUDE.md rules strictly during implementation:**
   - Route files: max 300 lines — decompose into directory if needed (see `routes/intents/` pattern)
   - Component files: max 300 lines — decompose into directory (see `components/artifacts/` pattern)
   - Service files: max 500 lines
   - No `console.log` — use pino (server) or clientLogger (frontend)
   - No SQL string interpolation — use Drizzle `sql` tag or `validateIdentifier()`
   - Wrap external API calls with `withResilience()` / `withRetry()` from `lib/resilience.ts`
   - Wrap multi-step DB operations in `withTransaction()` from `db/transaction.ts`
   - Add `<ErrorBoundary>` around new feature UI
   - Add ARIA attributes to new interactive elements
   - Sanitize any user input injected into agent prompts
3. Make incremental commits with clear messages:
   - Use conventional commit format when applicable
   - Reference the Jira issue ID in commits (e.g., `feat(VD-123): add user authentication`)
4. Run tests after each significant change:
   - `npx tsc --noEmit` — verify types
   - `npx vitest run` — unit tests
   - `npx playwright test` — e2e tests (at least run relevant test files)
5. Update the implementation plan section in Jira issue description using `mcp__jira__update_issue` with any changes to plan or status of those which are completed. Update acceptance criteria if there is any change
6. By modifying .env file, Start FE and BE on the port namely 5<<last 3 digt of the issue , prefix 0 if its < 100>>> for FE, and 3<<last 3 digt of the issue , prefix 0 if its < 100>>> for BE
7. Let user test the changes manually and give a goahead. Till he/she clearly gives Ok for the changes, do not create PR
8. Any feedback provided by user should be used to update the implementation plan in Jira using `mcp__jira__update_issue` and log the feedback context via `mcp__jira__create_comment`.

### Step 6: Run Code Review & Quality Gates

1. Get list of all commits in the feature branch:

   ```bash
   git log master..<branch-name> --oneline
   ```

2. **Quality gate checklist** — verify before proceeding:
   - [ ] `npx tsc --noEmit` — zero TypeScript errors
   - [ ] `npx vitest run` — all unit tests pass
   - [ ] `npx playwright test` — all e2e tests pass
   - [ ] No file exceeds size limits (300 lines routes/components, 500 lines services)
   - [ ] No `console.log` in any changed files
   - [ ] No SQL string interpolation in any changed files
   - [ ] All new external API calls have resilience wrappers
   - [ ] All new modals have ARIA attributes
   - [ ] No tokens/secrets logged in plaintext

3. For all commits, run code review using /code-review command:
   - Check for code quality issues
   - Verify adherence to CLAUDE.md conventions
   - Identify potential bugs or security issues
   - **Specifically check**: SQL injection, auth bypass, token exposure, missing validation

4. Fix any issues found during review

### Step 7: Rebase and Push

1. Fetch latest changes from master:

   ```bash
   git fetch origin master
   ```

2. Rebase feature branch onto master:

   ```bash
   git rebase origin/master
   ```

3. Resolve any conflicts if they occur

4. Push the branch to remote:
   ```bash
   git push -u origin <branch-name>
   ```

### Step 8: Create Pull Request

1.Create a PR using GitHub CLI following the PR template 2. Return the PR URL to the user

### Step 9: Cleanup (Optional)

Perform this after user gives a goahead

After PR is merged, the user can clean up:

```bash
# Return to main repository
cd <original-repo-path>

# Remove worktree
git worktree remove ../worktrees/<issue-id>

# Delete local branch
git branch -d <branch-name>
```

3. Post an implementation complete summary to the Jira issue using `mcp__jira__create_comment` with changes in FE, BE, and files changed.
4. Move the issue status to "Review" using `mcp__jira__update_issue`

## Notes

- Jira issue naming convention: `<Team name>-<NUMBER>` (e.g., VD-123, ENG-456)
- Branch naming: `<issue-id>-<short-kebab-description>`
- Worktree location: `../worktrees/<issue-id>/`
- All commits should reference the Jira issue ID
- Tests must pass before creating the PR
- The workflow pauses for user approval at the execution plan step

## Architecture Quick Reference

When implementing, follow these patterns from the codebase:

| Pattern                 | Example                                                     | Where                              |
| ----------------------- | ----------------------------------------------------------- | ---------------------------------- |
| Route decomposition     | `routes/intents/` (8 files)                                 | Backend routes over 300 lines      |
| Component decomposition | `components/artifacts/` (4 files)                           | Frontend components over 300 lines |
| Feature modules         | `features/chat/hooks/useChatOrchestrator.ts`                | Complex UI logic                   |
| Zustand stores          | `stores/workspaceStore.ts`                                  | Shared client state                |
| Resilience wrappers     | `withResilience('fabric-api', fn, config)`                  | External API calls                 |
| Transaction safety      | `withTransaction((tx) => { ... })`                          | Multi-step DB operations           |
| Error boundaries        | `<ErrorBoundary><FeatureComponent /></ErrorBoundary>`       | Every feature area                 |
| Client logging          | `clientLogger.info('message')`                              | Frontend (never console.log)       |
| SQL safety              | `validateIdentifier(schema)`                                | Any dynamic SQL identifiers        |
| Artifact detection      | `import { inferArtifactType } from 'lib/artifact-detector'` | Artifact type logic                |
| Stream processing       | `StreamOrchestrator` in `lib/stream/`                       | SSE event handling                 |

### Jira MCP Tools Reference

All Jira interactions use the Jira MCP server. Never use raw API calls or CLI workarounds.

| Action                                               | MCP Tool                           |
| ---------------------------------------------------- | ---------------------------------- |
| Fetch issue details                                  | `mcp__jira__get_issue`             |
| Fetch issue comments                                 | `mcp__jira__list_comments`         |
| Update issue (status, description, labels, assignee) | `mcp__jira__update_issue`          |
| Add a comment                                        | `mcp__jira__create_comment`        |
| List issue statuses                                  | `mcp__jira__list_issue_statuses`   |
| List issue labels                                    | `mcp__jira__list_issue_labels`     |

