# REQ-040 local pre-review fixes

On 2026-12-07 human-001 supplied a local PR #84 pre-review explicitly marked
non-independent and instructed: “Fix all findings.” This record attributes the
findings to that report and the fixes/verification to generator-001. It is not
an independent evaluator signature or acceptance. REQ-040 remains
`req_impl / generator-001`, all six ACs unchecked, all four TCs draft, and
[PR #84](https://github.com/rushwing/ai-family/pull/84) draft.

Implementation: `de5775c99a0de996be9fa1f8ee7e22e38d28fec9`, based on the prior
handoff `9bf5320`. The original [provenance](REQ-040-artifact-provenance.json)
and [handoff](REQ-040-runtime-implementation.md) remain historical evidence for
`57f36ac`; their counts/hashes do not describe this revision.

## Findings and disposition

| Finding | Disposition |
| --- | --- |
| F1 — POST-only audit omitted unsupported methods | Removed the method filter at the two exact paths. Authenticated and anonymous GET/PUT/PATCH/DELETE/HEAD/OPTIONS/TRACE/CONNECT now append started plus denied/405; unrelated paths remain outside home audit. Initial database/permission/insert failures also prevent GET delegation. |
| F2 — HTTP terminal status optional | Python validation and named PostgreSQL CHECK require status for confirmation/execution terminal events; the existing 100–599 bound remains. Started forbids status; task terminal events may omit it. Real-PG tests bypass Python to check SQL enforcement. Fresh schemas validate the constraint. Upgrade adds it NOT VALID, preserving legacy null-status rows without inventing a historical result while rejecting new invalid rows, including after migration repetition. |
| F3 — private stores could serialize credentials | PostgresHomeAudit and PostgresConfirmStore now reject state export, reduce/reduce_ex, shallow/deep copy and every pickle protocol with fixed TypeError text. Source and installed normal/optimized tests verify refusal. |
| F4 — oversight attribution | Kept the privacy choice and documented pseudonymous callable oversight. Both callable projections omit family_member_id; approved oversight supplies cross-row correlation, not direct member attribution. The trusted database reader role can SELECT raw RLS metadata and its DSN must stay private. Added an explicit projection regression. |
| F5 — audit subclasses accepted | Audit injection now requires exact type identity, matching the guard/state composition convention. Source and installed tests reject subclasses. |
| F6 — owner/superuser capabilities | No code change required. Application/kid/reader append-only privileges remain tested. Production DSNs must have no ownership, superuser, BYPASSRLS or DDL powers. A migration/test owner is not certified as a production runtime identity. |
| F7 — internal invalid record ValueError | No code change required. Invalid internal events remain programmer errors, rejected before database access; middleware generates the finite valid vocabulary. Existing invalid-event tests now supply a valid status so another error cannot mask their intended check. |
| F8 — task correlation and uncertain/consumed semantics | No code change required. Task terminal events still support no HTTP status. Existing correlation/restart, lone-started unknown outcome, consumed confirmation and no-dispatch regressions remain required. |

## Verification boundaries

The live manifest retains all previous 232 identities and adds 78 regression
identities: 310 required, including 161 audit cases. The final local source run
on Linux aarch64 / CPython 3.12.12 / PostgreSQL 17.12 reports **389 passed,
14 skipped**, zero failures/errors. All 310 required cases passed with no skips.
The 14 existing skips are the external Goal write (nine) and JWT (five) suites.
Actual RS256 signatures use fixture JWKS retrieval and fictional identities.

Ruff, strict guard/audit mypy, eight required-result gate regressions,
21 planning regressions, two Harness-link regressions, three Goal legacy-route
tests, repository governance and requirements checks passed locally.

Direct and sdist-derived installed packages passed four audit runs with
**56 checks each** and four guard runs with **19 checks each**, outside checkout
under normal and optimized Python. All 40 local distribution/dependency hashes
were verified. SQL migrations remain supplied from the checkout.

[CI run 47774738885](https://github.com/rushwing/ai-family/actions/runs/47774738885)
passed **14 jobs**, with two path-filtered skips. Its MCP job on Linux x86_64 /
CPython 3.12.16 / PostgreSQL 16 reports the same **389 passed / 14 skipped**,
310 required including 161 audit passing without skips, eight gate regressions,
strict lint/types, three legacy-route tests and four installed audit/guard
runs of 56/19 checks each. The tested merge `0b300730c6304f0f7c71a85f71746bb620c27d9e`
has exactly the implementation tree `a172f428ee56748204d997e1bdd8bab2624ae644`;
its parents are base `3146281` and implementation `de5775c`.

[Review-fix provenance](REQ-040-review-fixes-provenance.json) pins 15 source
hashes, the local/CI JUnit hashes, all required case identities, and both
40-file local/CI distribution sets. The CI ZIP digest matched GitHub metadata;
its 40 file hashes and all required JUnit identities were rechecked locally.
Installed CI provenance retains its actual merge SHA rather than relabeling
those packages as a different commit. Original pre-review evidence stays intact.

No live IdP/HA/device, production authority, task/outbox, physical dispatch,
deployment, full REQ-003/004 completion or Feature/Stage acceptance is claimed.
