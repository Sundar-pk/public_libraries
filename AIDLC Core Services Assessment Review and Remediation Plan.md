# AIDLC Core Services: Assessment Review and Remediation Plan

Nov 29, 2026 · @Meenakshi Sundaram

The framework scores 51% across 77 controls. The most serious gaps are one root problem: the control files (policy, kill switch, audit) can be changed or bypassed by the same process they are meant to govern.

## Scorecard

Observability is the weakest domain at 28%; Guardrails is the strongest at 63%. Score = MET 1, PARTIAL 0.5, others 0, as computed by the assessment kit. It is a rough guide, not a certification.

| Domain | Score | MET | PARTIAL | NOT\_MET | NOT\_FOUND |
| --- | --- | --- | --- | --- | --- |
| Guardrails (16) | 63% | 8 | 4 | 3 | 1 |
| Kill switch (11) | 50% | 4 | 3 | 2 | 2 |
| Policy and skill switch (9) | 50% | 3 | 3 | 2 | 1 |
| Telemetry and AI economics (10) | 50% | 3 | 4 | 1 | 2 |
| Audit logs (10) | 50% | 3 | 4 | 1 | 2 |
| Observability (9) | 28% | 2 | 1 | 1 | 5 |
| Cross-cutting (12) | 54% | 4 | 5 | 1 | 2 |
| **Overall (77)** | **51%** | 27 | 24 | 11 | 15 |

The Observability MET count was not visible in the shared screens; it is inferred from the nine controls.

## Five root causes

Most of the 50 gaps trace back to five causes, so fixing the cause closes several controls at once.

1. **The control plane is writable by the thing it controls.** Policy, kill-switch state, guardrail config and the audit directory are plain files any process can edit (G-12, K-01, K-06, P-04, A-04, X-02). One agent with shell access can clear the kill switch or loosen policy.
2. **Default is allow, and failures fail open.** An unmatched policy rule allows (P-08, `policy.js:73`), audit-write failure lets the call proceed (A-04, A-05), kill-switch state that cannot be read creates a fresh empty state and reports not stopped (K-04, \`killswitch.js:29-32\`, confirmed), and a missing guardrail config is not blocked (G-09).
3. **Humans are not identified.** The actor field is a string. Nobody can show which named person cleared the kill switch or approved a gate (A-06, K-08, G-15, X-11).
4. **Detection is shallow.** Secrets and commands are matched as plain text only: no decoding, normalisation or split-string handling (G-10), no bank-specific data patterns (G-04), thin post-LLM command checks (G-06).
5. **There is no operational layer.** Custom JSONL only, with no standard traces or metrics, health checks, dashboards, alerts or SIEM feed (O-02 to O-05, O-07, A-09, T-09). The framework records events but nobody can watch it run.

## Remediation plan

Do wave 1 first: it is mostly small changes and removes the ways the other controls can be switched off. Effort is my estimate: S under 2 days, M 3 to 10 days, L over 2 weeks.

### Wave 1: this sprint (protect the control plane, fail closed)

| # | Fix | Closes | Effort |
| --- | --- | --- | --- |
| 1 | Change the policy default from allow to deny (`policy.js:73`) and add tests for the no-match case | P-08, P-05 | S |
| 2 | Fail closed everywhere: unreadable kill-switch state stops work; a guard error, timeout or missing config means DENY; audit-write failure blocks critical actions (env-configurable) | K-04, G-09, A-05, X-08 | M |
| 3 | Protect control files: owned by a service account, mode 444, agent write to policy, kill-switch, guardrail and audit paths denied in the tool hook, SHA-256 manifest checked at load | G-12, K-06, P-04, X-02, A-04 | M |
| 4 | Fix double counting in the estimate-and-correct step (`plugin.js:282-310`) and add a regression test | T-06 | M |
| 5 | Change `redact()` to log rule ID plus a hash prefix instead of the first and last 4 characters | G-13, A-03 | S |

### Wave 2: next 30 days (identity, detection, accountability)

| # | Fix | Closes | Effort |
| --- | --- | --- | --- |
| 6 | Named human identity: `approver` required on kill-switch `clear()` and on every gate approval, taken from the logged-in user or SSO token, written to audit | A-06, K-08, X-11 | M |
| 7 | Add an ESCALATE verdict that pauses the run, writes a pending request and waits for a named approver | G-15 | M |
| 8 | Input normaliser before scanning (NFKC, zero-width removal, base64 and hex decode to depth 2, multi-line and split-string join) with a bypass test corpus | G-10 | M |
| 9 | Add JWT, Artifactory and bank data patterns (account and customer IDs) with an action per pattern | G-03, G-04 | M |
| 10 | Post-LLM checks on shell tool arguments (destructive commands, pipe-to-shell), network host allowlist, resolved-path check against the workspace | G-06, G-07 | M |
| 11 | Treat file, Jira and tool output as untrusted: tag it and scan it separately | G-08 | M |
| 12 | Capture policy, agent and skill versions and a config snapshot at run start, and add them to every audit and telemetry event | O-08, A-10, P-03 | M |
| 13 | Hard stops on per-run and per-application budgets; add application and team to every event | T-02, T-04 | M |
| 14 | Audit events for human gate decisions, policy changes, skill loads and config changes | A-01 | M |
| 15 | Run `verifyChain()` on a schedule and alert on failure | A-08 | S |
| 16 | Kill-switch notification and a status command; per-agent and per-application scope (only run and factory exist today); documented propagation time and in-flight call handling; end-to-end drill and a runbook | K-02, K-05, K-10, K-11 | M |

### Wave 3: 60 to 90 days (operate and prove it)

| # | Fix | Closes | Effort |
| --- | --- | --- | --- |
| 17 | OpenTelemetry traces and a Prometheus-compatible metrics endpoint, a health check, and metrics for the Qwen endpoint (latency, errors, throughput, queue) | O-02, O-03, O-07 | L |
| 18 | Operator dashboard (active runs, blocked actions, kill-switch state, spend), SLOs, alerts with an on-call owner, anomaly alerts for cost spikes | O-04, O-05, T-09 | L |
| 19 | Audit retention and clock sync, restricted log access, SIEM forwarding by syslog or webhook, links to Jira and merge requests | A-07, A-09, T-10 | L |
| 20 | Trusted skill registry with pinned versions; unreviewed skills do not load | P-06 | L |
| 21 | Environment-specific config (dev, pilot, production) with review through CODEOWNERS | X-04 | M |
| 22 | Supply chain: install from Artifactory, pin transitive versions, vulnerability scan in CI; installer integrity check, upgrade path, rollback and secrets-cleanup check | X-05, X-06 | M |
| 23 | Integration tests between core service and adapters, end-to-end lifecycle test, failure-mode tests | X-07, X-08 | M |
| 24 | Owners and runbooks per core service; data residency record agreed with data governance; pilot feedback loop in Jira; log rotation and sampling; value metrics (time saved, rework, override rate) | X-09, X-10, X-12, O-09, T-08 | M |

## Where the assessor was too generous

The local Qwen model marked nine controls MET that its own finding text contradicts. Re-scoring them lowers the overall figure from 51% to roughly 45%; treat the lower number as the honest baseline for management.

| Control | Model said | I would say | Why |
| --- | --- | --- | --- |
| K-01 Human-only kill switch | MET | PARTIAL, HIGH | "Human-only" is documented, not enforced; the state file is writable (G-12) |
| G-03 Credential breadth | MET | PARTIAL | Its own finding lists JWT and Artifactory patterns as missing |
| G-05 Defined actions | MET | PARTIAL | The default verdict is ALLOWED, which feeds the fail-open problem |
| G-13 No leakage in guard logs | MET | PARTIAL | Redaction keeps the first and last 4 characters, which exposes short passwords |
| A-03 No payload or secrets in audit | MET | PARTIAL | Same redaction behaviour |
| A-08 Integrity check | MET | PARTIAL | `verifyChain()` exists but nothing runs it |
| T-07 Telemetry privacy | MET | PARTIAL | No retention policy defined |
| X-01 Bypass analysis | MET | PARTIAL | All routes use the guards, but anything that can edit the guard files bypasses them |
| X-06 Install and upgrade | MET | PARTIAL | Its finding lists missing integrity check, upgrade path, rollback and cleanup check |
| G-14 Tests | MET | Verify | Confirm a CI pipeline actually runs the 73 tests |
| A-05, G-09 | MEDIUM risk | HIGH | Fail-open on audit failure and on missing config is a bank-level risk |

Separately, several cross-cutting findings (X-03 to X-07) cite `file:1`, meaning a whole file rather than a line. Spot-check those before relying on them.

K-07 (authorisation and audit) is also PARTIAL: the history records the actor only as the word "human", and it lives in the same writable state file (K-06), so anyone with write access can edit the record of who cleared the switch. Fix: write history to the hash-chained audit log with a named approver.

## Build detail for the wave 1 fixes

These are sketches written without seeing your source, so adapt names and file paths to `packages/core-service/core/`.

**Fix 1: deny by default.** In `policy.js` where no rule matches (line 73), return a deny verdict and record the reason.

```js
// policy.js: end of evaluate()
return { effect: 'DENY', ruleId: 'default-deny', reason: 'no matching rule' };
```

**Fix 2: fail closed.** Wrap every guarded call so any error becomes a denial, and treat an unreadable kill-switch state as stopped.

```js
function isStopped() {
  try { return JSON.parse(fs.readFileSync(STATE_FILE, 'utf8')).stopped === true; }
  catch { return true; } // cannot read state: stop, never continue
}

async function guarded(call, ctx) {
  try {
    if (isStopped()) return deny('kill-switch');
    const verdict = await runGuards(ctx);
    const logged = audit.write(verdict, ctx);          // must return true
    if (!logged && ctx.critical) return deny('audit-unavailable');
    return verdict.allow ? call() : deny(verdict.ruleId);
  } catch (e) { return deny('guard-error'); }
}
```

**Fix 3: protect the control files.**

1. Create a service account that owns `policy.json`, `kill-switch.json`, guardrail config and the audit directory; set mode 444 on config and 750 on audit, with agents running as a different user.
2. In the tool hook, deny any agent write or shell command whose target path is in that protected list.
3. Keep `control-manifest.json` with the SHA-256 of each protected file, signed or stored where agents cannot write; verify it when core-service loads and fail closed on a mismatch.
4. Add CODEOWNERS and branch protection on those paths so changes are reviewed.

This is the single change that makes the rest of the controls trustworthy, because without it any agent with shell access can undo them.

**Fix 4: telemetry double counting.** In the estimate-and-correct step (`plugin.js:282-310`), key each call by a call ID. Write the estimate as a provisional record and have the provider's actual usage replace it, never add to it. Test with a retried call and a streamed call.

**Fix 5: masking.** Log `{ ruleId, hashPrefix: sha256(value).slice(0, 8), length }` instead of any part of the value.

## Limits and open questions

This review rests on photos of the Qwen-generated findings, not the source code, so it is a second opinion on an automated first pass.

- **Not all findings were visible.** Kill-switch K-01 to K-11 are now all covered. Some guardrail details are still cut off at the screen edge.
- **Line numbers are unverified.** The validator proves a cited file and line exist, not that they show the claimed behaviour. Spot-check the HIGH findings before acting.
- **Nothing was tested live.** Evasion, failure modes and performance were read from code, not exercised.
- **Telemetry reviewed is from test runs only**, per the assessor's own note.

Questions for the team:

1. Is kill-switch fail-open on an unreadable state file intentional? I assume not.
2. Which authentication source gives approvers a real identity: SSO, the OS user, or Jira?
3. Which SIEM endpoint and which log retention period does the bank require?
4. Is NexusIQ or another scanner the approved vulnerability tool? The model suggested NexusIQ; I have not confirmed it.
5. What kill-switch propagation time is acceptable, and who may clear it?
6. Do dev, pilot and production need separate configurations now, given 18 developers are already on the pilot build?

After wave 1, rerun the assessment kit on the new commit and compare the scores.
