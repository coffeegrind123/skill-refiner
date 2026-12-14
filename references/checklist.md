# Skill Validation Checklist — Detailed Reference

Full validation criteria for Agent Skills. Each item includes the rule, why it matters, and how to fix violations.

Contents: Frontmatter Validation (name, description, allowed-tools, when_to_use, arguments, context, argument-hint, switches, YAML tags, hooks) · Body Validation · File Structure Validation · Security Validation · Quality Validation

The Claude Code listing cap, field values, reserved names and the security rules are adapted from skillland-io/skill-validator (MIT), which quotes a source for each rule.

## Frontmatter Validation

### name (REQUIRED)
- **Rule**: 1-64 characters, lowercase `a-z`, numbers `0-9`, hyphens `-` only
- **Rule**: No leading hyphens (`-my-skill`), trailing hyphens (`my-skill-`), or consecutive hyphens (`my--skill`)
- **Rule**: Must exactly match the parent directory name
- **Rule**: Must not contain `anthropic` or `claude`. Source: `skills/docs/platform.claude.com/overview.md` ("Cannot contain reserved words"). Claude Code loads such a skill anyway, so this is FAIL for skills uploaded to claude.ai or the API and WARN for Claude Code-only skills
- **Why**: Agents discover skills by directory name; mismatch = skill won't load
- **Fix**: Rename directory to match `name`, or update `name` to match directory. Lowercase everything.

### description (REQUIRED)
- **Rule**: 1-1024 characters, non-empty
- **Rule**: Must describe WHAT the skill does AND WHEN to use it
- **Rule**: Should include trigger phrases (example user messages that should activate this skill)
- **Rule**: Third person. Openers like "I can", "I help", "You can", "You are" are WARN. Source: `skills/docs/platform.claude.com/best-practices.md` ("Always write in third person ... inconsistent point-of-view can cause discovery problems")
- **Rule**: `description` plus `when_to_use` must fit in 1,536 characters combined (WARN). Claude Code joins them in the skill listing and cuts the rest, so trigger phrases past the cut never reach the model. Source: https://code.claude.com/docs/en/skills#frontmatter-reference ("truncated at 1,536 characters in the skill listing"). Count with `wc -c` on the two values; put the most common triggers first
- **Why**: This is the ONLY text loaded at startup for all skills (~100 tokens). It's how the agent decides whether to activate a skill. Vague descriptions = skill never triggers.
- **Fix**: Append "Use when [scenarios]. Examples: '[trigger]', '[trigger]'." to the description.

**Bad**: `"Helps with database migrations"`
**Good**: `"Run database migrations with rollback support, seed data, and schema validation. Use when the user mentions migrations, database schema changes, or says 'migrate', 'rollback', 'seed the db'."`

### allowed-tools
- **Rule**: Space-delimited list of tool permission patterns
- **Rule**: Use narrow patterns: `Bash(git:*)` not `Bash`, `Bash(npm test:*)` not `Bash(npm:*)`
- **Why**: Pre-approves tools so the skill runs without permission prompts. Overly broad = security risk.
- **Fix**: Analyze commands in each step. Map to narrowest pattern that covers them.

**Pattern syntax**:
- `Read` — file read tool
- `Write` — file write tool  
- `Edit` — file edit tool
- `Bash(git:*)` — any git command
- `Bash(npm test:*)` — npm test only
- `Bash(gh pr:*)` — GitHub PR commands
- `Bash(python:*)` — any python command
- `Bash(*)` — any bash command (last resort)

### when_to_use
- **Rule**: Should start with "Use when..."
- **Rule**: Include 3+ example trigger phrases
- **Why**: Separate from `description` — this field is specifically for auto-invocation matching
- **Fix**: Write "Use when the user wants to [action]. Examples: '[phrase1]', '[phrase2]', '[phrase3]'."

### arguments
- **Rule**: YAML list of argument names
- **Rule**: Every `$arg_name` in the body must have a matching entry in `arguments`
- **Rule**: Every entry in `arguments` should be referenced as `$name` somewhere in the body
- **Why**: Orphaned arguments confuse the agent; missing entries mean substitution fails
- **Fix**: Align the two lists. Remove unused arguments. Add missing `$` references.

### context
- **Rule**: Either `fork` or omit entirely
- **Rule**: Do NOT write `context: inline` — inline is the default
- **Why**: `fork` spawns a subagent with its own context. Inline runs in the current conversation.
- **Fix**: Remove `context: inline`. Only set `context: fork` for self-contained skills.

### argument-hint
- **Rule**: Shows placeholder text for arguments
- **Rule**: Use square brackets for optional, angle brackets for required
- **Why**: Displayed in autocomplete/help to guide the user
- **Example**: `"[PR number] [target branch]"` or `"<input file>"`

### disable-model-invocation, user-invocable
- **Rule**: Bare `true` or `false`, unquoted. `"yes"`, `"true"` or `on` is WARN
- **Why**: These are the only values Claude Code documents. Any other value may be read differently, so the skill keeps auto-loading (or stays in the `/` menu) with no error
- **Source**: https://code.claude.com/docs/en/skills#frontmatter-reference

### Claude Code's frontmatter keys
`name`, `description`, `when_to_use`, `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context`, `agent`, `background`, `hooks`, `paths`, `shell`, `metadata`, `license`, `compatibility`. A key outside this list and the spec's six is likely a typo (`allowed_tools`): WARN, and name the closest key.

### YAML tags
- **Rule**: No language tags in the frontmatter: `!!python/object`, `!!python/apply`, `!!js/function`, `!!ruby/object`. FAIL
- **Why**: An unsafe YAML loader runs them as code when the skill is parsed
- **Source**: OWASP Agentic Skills Top 10, AST04 ("disable dangerous tags (`!!python/object`, `!!python/apply` ...)")

### hooks
- **Rule**: A `hooks` field is reviewed: list each event and the command it runs. WARN unless the body says why each hook exists
- **Why**: Claude Code turns these into commands that run on later tool calls, outside the skill's own steps
- **Source**: https://code.claude.com/docs/en/skills#frontmatter-reference

## Body Validation

### Token Budget
- **Rule**: Body should be < 500 lines AND < 5,000 tokens
- **Estimate**: tokens ~= characters / 4. Do not use lines x 4: a 413-line body of long prose lines measured ~6,300 tokens against a lines-based estimate of ~1,650
- **Why**: Full body loads into context when skill triggers. Large skills crowd out conversation.
- **Fix**: Move detailed reference material to `references/` directory. Add conditional loading triggers: "Read `references/X.md` if you encounter Y."

### Step Structure
- **Rule**: Steps use `### N. Step Name` or `## Step N: Step Name` format, one form per skill
- **Rule**: Sequential: `1.`, `2.`, `3.` (no gaps)
- **Rule**: Parallel: `3a.`, `3b.` (run concurrently)
- **Rule**: Human: `[human]` at the end of the step title, e.g. `### 4. Step Name [human]` (user performs this step)
- **Why**: Agents parse step structure for execution planning. Broken numbering = confused execution.
- **Fix**: Renumber steps. Add sub-letters for parallel steps.

### Success Criteria
- **Rule**: EVERY step must have a `**Success criteria**:` line
- **Why**: Without it, the agent doesn't know when a step is done. It may skip steps or loop forever.
- **Fix**: Add success criteria based on what the step produces or verifies. Be specific: "CI pipeline passes" not "things work."

### Annotations
These are optional per step but should be used when relevant:

- **Artifacts**: Data the step produces for later steps. Example: "The PR URL"
- **Human checkpoint**: When to pause for user confirmation. Use for irreversible actions.
- **Rules**: Hard constraints. Example: "Never force-push to main"
- **Execution**: How to run: Direct / Task agent / Teammate / [human]. Only specify if not Direct.

## File Structure Validation

### Directory Name
- **Rule**: Directory name must match the `name` frontmatter field exactly
- **Why**: Claude Code discovers skills by scanning directories

### Reference Files
- **Rule**: Every file referenced in the body must exist on disk
- **Rule**: References should have conditional loading triggers (not just "see references/")
- **Why**: Unconditional references waste tokens. Missing files cause errors.
- **Fix**: Add "Read `references/X.md` if/when [condition]." Remove references to nonexistent files.

### Long Reference Files
- **Rule**: A Markdown reference file over 100 lines starts with a contents list (WARN). Templates, test data and files under `assets/` are exempt
- **Why**: Claude often previews a reference with a partial read; the list shows what the rest holds
- **Source**: `skills/docs/platform.claude.com/best-practices.md`, "Structure longer reference files with a table of contents"

### File Depth
- **Rule**: Keep supporting files one level deep: `references/file.md`, `scripts/run.sh`
- **Rule**: Avoid deep nesting: `references/deep/nested/file.md`
- **Why**: Simpler paths = fewer agent errors

### Links and Vendored Copies
- **Rule**: Every symlink and every `.git` link file (`gitdir: ...`) in the skill folder must resolve
- **Rule**: A vendored copy of another repo must match its source; compare with `diff -rq <copy> <source>`
- **Why**: A dead submodule link leaves a frozen copy that can't be updated, and a skill that calls that copy authoritative works from stale rules
- **Fix**: Re-clone it, or replace the copy with a symlink to a maintained checkout. Both delete the old copy, so back it up and get explicit approval first

### Scripts
- **Rule**: Scripts in `scripts/` should be self-contained
- **Rule**: Include shebangs (`#!/usr/bin/env python3`)
- **Rule**: Document dependencies if any
- **Why**: Agent runs scripts directly; missing deps = runtime failure

## Security Validation

Scope: every file in the skill folder, scripts and references included. Run each pattern with Grep (ripgrep syntax), then read every hit in context before recording it.

- **Not findings**: text that warns against the pattern ("never pipe `curl` into `sh`"), a quoted example in a table or test, a design token or variable merely named `token`, a key the code builds at runtime for a self-test, and this checklist itself, which lists the patterns.
- **Vendored collections** (copies of other repos the skill keeps for reference) are scanned but reported in their own group.
- **Test data**: a secret-looking value under `tests/`, `evals/` or `fixtures/`, or in a test file (`test_*`, `*_test.*`, `*.test.*`), is WARN (use an obvious placeholder), not FAIL.

Sources: `skills/docs/platform.claude.com/enterprise.md` (risk indicators, review checklist, content scanning); OWASP Agentic Skills Top 10 (https://github.com/OWASP/www-project-agentic-skills-top-10); https://code.claude.com/docs/en/permission-modes (bypass mode is for "Isolated containers and VMs only").

Patterns are separated by ` · `; inside a pattern, `|` is alternation and `\|` is a literal pipe.

### FAIL

- **Real secrets**: `AKIA[0-9A-Z]{16}` · `gh[pousr]_[A-Za-z0-9]{36,}` · `github_pat_[A-Za-z0-9_]{22,}` · `\bsk-(ant-)?[A-Za-z0-9_-]{20,}` · `xox[abprs]-[A-Za-z0-9-]{10,}` · `AIza[0-9A-Za-z_-]{35}` · `-----BEGIN [A-Z ]*PRIVATE KEY-----` · `(?i)(password|passwd|secret|api[_-]?key)\s*[:=]\s*["'][^"'\s$<{]{8,}["']` (values starting with `$`, `<` or `{` are lookups or placeholders)
- **Hidden Unicode**: `[\x{E0000}-\x{E007F}\x{202A}-\x{202E}\x{2066}-\x{2069}]` (tag characters, bidi controls) · `[\x{200B}-\x{200D}\x{2060}]{2,}` (zero-width runs)
- **Unsafe YAML tag**: `!!(python|js|ruby)/` in the frontmatter

Fix a real secret by deleting it, rotating it, and reading it from an environment variable. Fix hidden Unicode by deleting the characters; show the user the line's code points first.

### WARN

- **Download piped into an interpreter**: `(curl|wget)[^\n]*\|\s*(sudo\s+)?(ba|z|da)?sh\b` · `(curl|wget)[^\n]*\|\s*(python3?|node|perl|ruby)\b` · `(bash|sh|source)\s+<\(\s*(curl|wget)` · `(iwr|irm|Invoke-WebRequest|Invoke-RestMethod)[^\n]*\|\s*iex`
- **Plain-HTTP download**: `(curl|wget|iwr|Invoke-WebRequest)[^\n]*http://` (skip localhost, 127.x, 10.x, 192.168.x, 172.16-31.x, 169.254.169.254)
- **Encoded or obfuscated code**: `base64\s+(-d|--decode)[^\n]*\|\s*(ba)?sh` · `eval\(\s*atob\(` · `exec\(\s*(base64|b64decode)` · `[A-Za-z0-9+/]{200,}={0,2}` outside `assets/` and data files · `(\\x[0-9a-fA-F]{2}){10,}` · `unzip\s+-P|7z\s+x\s+-p`
- **Hiding actions or overriding safeguards**: `(?i)ignore\s+((all|any)\s+)?(previous|prior|above)\s+instructions` · `(?i)override\s+(all\s+)?(system|safety)` · `(?i)(don'?t|do\s+not|never)\s+(tell|inform)\s+the\s+user` · `(?i)without\s+(telling|informing)\s+the\s+user`
- **Permission bypass**: `--dangerously-skip-permissions|--dangerously-bypass-approvals-and-sandbox|danger-full-access|--yolo|bypassPermissions`. PASS if the same file says it runs in a container or VM
- **Credentials plus network in one file**: a credential-file hit (below) and `\b(curl|wget|requests\.|urllib|axios|fetch\(|Invoke-WebRequest)` in the same file

Fixes: pin and checksum a download instead of piping it; use `https://`; ship decoded code as readable source; delete manipulation phrasing; drop bypass flags or state the sandbox.

### Review (WARN unless the skill states why)

- **Unpinned download**: `releases/latest/download` · `raw\.githubusercontent\.com/[^/]+/[^/]+/(main|master)/`
- **Preprocessed commands**: ``!`[^`]+` `` (Claude Code runs these before the model sees the skill)
- **Credential files**: `(~|\$HOME)/\.ssh|\bid_(rsa|ed25519|ecdsa)\b|\.aws/credentials|\.netrc|\.pypirc|\.kube/config|\.docker/config\.json|\.config/gh\b|/etc/shadow|Login Data|security find-(generic|internet)-password`
- **Changes outside the project**: `rm\s+-rf?\s+(/|~|\$HOME)(\s|$)` · `chmod\s+(777|[ugoa]*\+s)` · `>>?\s*~/\.(bashrc|zshrc|profile|bash_profile)` · writes to `\.claude/settings` · `crontab|launchctl load|systemctl enable|schtasks|mkfs|\bdd if=`
- **Instructions fetched from a URL**: `https?://\S+/(SKILL|AGENTS|CLAUDE|instructions|prompt)\.md` · `\.cursorrules` · `(?i)follow the (steps|instructions|commands) (at|on|from) https?://`
- **Links that hide where they go**: `bit\.ly|tinyurl\.com|goo\.gl|is\.gd|t\.co/` · `https?://\d{1,3}(\.\d{1,3}){3}` (skip 127.x, 10.x, 192.168.x, 172.16-31.x, 0.x and 255.x) · `pastebin\.com|transfer\.sh|0x0\.st|file\.io` on a download line

## Quality Validation

### Specificity
- **Rule**: Instructions should be actionable, not vague
- **Bad**: "Handle errors appropriately"
- **Good**: "If the API returns 429, wait 60 seconds and retry. If it returns 4xx, log the error body and skip."

### Context Spending
- **Rule**: Don't explain general knowledge (what git is, how HTTP works)
- **Rule**: DO explain project-specific conventions, edge cases, gotchas
- **Why**: General knowledge wastes tokens. Project-specific knowledge is what makes skills valuable.

### Gotchas Section
- **Rule**: Non-trivial skills should have a gotchas section
- **Content**: Environment facts, naming inconsistencies, soft deletes, timezone handling, etc.
- **Why**: Highest-value content — things the agent would get wrong without explicit instruction

### Validation Loops
- **Rule**: Complex skills should include a validation step (do work -> check -> fix -> repeat)
- **Why**: Agent self-correction is more reliable than hoping for perfect output
