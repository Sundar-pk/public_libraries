# Wave 1 remediation tasks for Qwen (OpenCode)

Paste this whole file into OpenCode, or save it as `aidlc-assessment/REMEDIATE.md` and say:
"Read aidlc-assessment/REMEDIATE.md and do Task R1 only. Stop when it is done."
Then repeat for R2, R3 and so on. One task per session keeps the small model accurate.

## Rules for every task
1. Work on a new git branch named `remediate/<task-id>`. Never commit to main.
2. Change only what the task names. Do not refactor, rename or reformat other code.
3. Read the files named in the task first (200 lines at a time). If a line number is off, find the right place by searching for the quoted code, and say so.
4. Add or update tests for the new behaviour, including the failure case. Run `npm test`. All tests must pass. If a test that passed before now fails, stop and report it instead of editing the test to pass.
5. Never print or log a secret value.
6. Finish with: files changed, tests added, test result, and anything you were unsure about. Do not start the next task.
7. A human reviews and merges. These are security controls, so do not mark anything done without passing tests.

## R1. Default deny in policy (closes P-08, P-05)
Files: `packages/core-service/core/policy.js` (around line 73), its test file.
Problem: when no policy rule matches, `evaluate()` returns allow.
Change: when no rule matches, return `{ effect: "DENY", ruleId: "default-deny", reason: "no matching rule" }` in the same shape the function already returns. Keep every existing rule working. If the shipped `policy.json` relied on the old default, add explicit allow rules for the tools and LLM calls it needs, and list them in your report.
Tests: no-match is denied; a matching allow rule still allows; the denial is written to audit with `ruleId` `default-deny`.

## R2. Fail closed on the kill switch (closes K-04)
Files: `packages/core-service/core/killswitch.js` (lines 29 to 44), its tests.
Problem: if the state file is missing or unreadable, the code creates a fresh empty state and reports "not stopped", so all calls go through. Saving state also fails silently (line 44).
Change:
- If the state file cannot be read or parsed, `isStopped()` returns true (stopped) and records one audit event `killswitch-state-unreadable` per process start.
- Add one explicit first-run path: a missing file is created only by `ctl.js init`, not by normal calls.
- If saving state fails, throw an error to the caller instead of ignoring it.
Tests: missing file means stopped; corrupt JSON means stopped; `init` creates a valid file and the system runs; a write failure surfaces an error.

## R3. Fail closed in guardrails and audit (closes G-09, A-05)
Files: `packages/core-service/core/guardrails.js` (around lines 35 to 62), `packages/core-service/core/audit.js` (lines 105 to 115), tests.
Problem: guardrails directory creation failure is ignored (guardrails.js:42), and an audit write failure lets the call proceed (audit.js:110-112).
Change:
- Wrap the guarded call so any exception, timeout or missing config produces a DENY verdict with `ruleId` `guard-error`.
- Make `audit.write()` return true or false. For calls marked critical (tool execution, kill switch changes, policy changes), a false result denies the call with `ruleId` `audit-unavailable`. Non-critical calls continue but increment a counter that is logged at the next success.
- A config switch `AUDIT_FAIL_MODE=open|closed`, default `closed`.
Tests: guard throws means deny; audit write fails on a critical call means deny; non-critical call continues; default mode is closed.

## R4. Stop logging parts of secrets (closes G-13, A-03)
Files: the `redact()` function (search for it under `packages/core-service/core/`), tests.
Problem: `redact()` keeps the first 4 and last 4 characters of a value, which exposes short secrets.
Change: replace the output with `{ ruleId, hashPrefix, length }` where `hashPrefix` is the first 8 hex characters of SHA-256 of the value. Update every caller and every test that expected partial text. Never log the value or any part of it.
Tests: output contains no character of the original value; two different values give different hash prefixes; length is correct.

## R5. Telemetry double counting (closes T-06)
Files: `packages/core-service/core/plugin.js` (lines 282 to 310), `telemetry.js`, tests.
Problem: the estimate-then-correct step can count one call twice, and retries and streamed calls are not handled.
Change:
- Give every LLM call a `callId` (use the existing run ID plus a counter or a UUID).
- Write the estimate as a record with `provisional: true` and the `callId`.
- When the provider reports actual usage, write one `final` record for the same `callId`. Reports must count the final record if present, otherwise the provisional one, never both.
- A retry gets a new `callId` and a `retryOf` field.
Tests: estimate then correction counts once; a call with no actual usage counts the estimate once; a retry is counted as its own call; the per-skill and per-story totals match a hand-calculated example.

## R6. Protect the control files (closes G-12, K-06, P-04, X-02, A-04 in part)
Files: the tool hook in `adapters/opencode/plugin/plugin.js` (near lines 73 and 148) and `adapters/claude-code/hooks/pre-tool-use.js` (near line 58), a new `packages/core-service/core/integrity.js`, tests.
Problem: policy, kill-switch state, guardrail config and the audit directory can be written by any process, including the agent.
Change:
- Define a list `PROTECTED_PATHS`: `policy.json`, `kill-switch.json`, the guardrail config, and the audit directory, resolved to absolute real paths (resolve symlinks).
- In both adapters' tool hook, deny any file write, edit, delete, move, or shell command whose target resolves inside `PROTECTED_PATHS`. Check shell commands for redirects (`>`, `>>`, `tee`), `rm`, `mv`, `cp`, `chmod`, `sed -i`.
- `integrity.js`: compute SHA-256 of the policy and guardrail config files, compare with `control-manifest.json`, and on a mismatch or a missing manifest return a DENY for everything with `ruleId` `control-integrity`. Add `ctl.js seal` to write the manifest, to be run only by a human.
- Do NOT change file ownership or permissions in code. Instead write the commands for an operator to run (service account ownership, mode 444 for config, 750 for audit) in `docs/operations/Protect-Control-Files.md`.
Tests: an agent write to a protected path is denied; a path with `..` or a symlink into a protected folder is denied; a normal workspace write is allowed; a modified policy file causes a deny; sealing fixes it.

## After each task
Reply with the report in rule 6. A human will review the diff. Then, once R1 to R6 are merged, rerun the assessment kit on the new commit.
