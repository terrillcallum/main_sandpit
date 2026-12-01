# main_sandpit: code review

Date: 1 December 2026 · repository: `terrillcallum/main_sandpit` · base: `master` · snapshot: [`71edd945965215ab3a05a70a61437682f185cb70`](https://github.com/terrillcallum/main_sandpit/commit/71edd945965215ab3a05a70a61437682f185cb70).

## Code review scope

Repository-wide source/configuration/documentation inventory, syntax checks described below, and manual static examination of the entry points and risk areas cited in this report. The snapshot has 2 tracked files and 0 first-party source-like files. This is a broad static review, not a claim that every execution path has been exhaustively audited.

Manually examined anchors:

- [travelagent](https://github.com/terrillcallum/main_sandpit/blob/71edd945965215ab3a05a70a61437682f185cb70/travelagent)

## Findings

Priorities: **P1** high impact or release-blocking under the stated trigger; **P2** actionable correctness/reliability/security gap; **P3** lower-impact improvement. Findings below are confirmed from source unless stated otherwise. Production exploitability and deployment state are not asserted.

### 1. [P1] Source listing cannot compile as committed

**Evidence:** [travelagent:1](https://github.com/terrillcallum/main_sandpit/blob/71edd945965215ab3a05a70a61437682f185cb70/travelagent#L1).

The file starts with Markdown and an unmatched comment terminator, repeats package declarations and contains three public top-level classes in one extensionless file. A fresh checkout has no compilable Java entry point.

**Recommended change:** Split the classes into matching .java files under week1, retain one package declaration per file, and add a build command.

**Regression check:** Compile the three files and run week1.RunTravelAgent.

### 2. [P2] Formatting an empty agent throws

**Evidence:** [travelagent:91](https://github.com/terrillcallum/main_sandpit/blob/71edd945965215ab3a05a70a61437682f185cb70/travelagent#L91).

toString indexes positions 0, 1 and 2 unconditionally. The provided t2 has no holidays, so printing it throws IndexOutOfBoundsException; agents with one or two holidays fail too.

**Recommended change:** Iterate over the holidays collection and define empty output.

**Regression check:** Format agents with zero, one, two and three holidays.

## Documentation review

No README or build instructions exist. The new guide distinguishes this source listing from a runnable project.

The accompanying [application guide](APPLICATION_GUIDE.md) adds snapshot identity, entry points, source/route inventory, declared commands, configuration names, database/function inventory where present, existing-document links and the owner-approved development workflow. Existing documents are retained so the review does not erase requirements or historical evidence.

## Checks performed

- Tracked-file and manifest inventory: completed against `71edd945965215ab3a05a70a61437682f185cb70`.
- Python AST parsing: 0 available first-party Python files checked without importing or executing them.
- Strict JSON parsing: 0 available JSON files checked (files over 3 MB, binaries and absent sparse assets excluded).
- Source inspection: findings traced to the cited implementation; no live exploit requests or real credentials were used.

The Python/JSON parsing checks above found no syntax error in the checked files. This says nothing about JavaScript/TypeScript compilation, SQL validity, dependency compatibility or runtime behavior.

Application dependencies were not installed and a full build/lint/test suite was not run for this repository. Declared test commands are inventoried in the guide; they are not reported as passing.

## Coverage limits and follow-up

- Review inputs are the Git snapshot and tracked documentation, not deployed databases, secret stores or current infrastructure.
- Large media/model binaries, generated build outputs and vendored dependency implementations were not reviewed. Dependency vulnerability advisories and license compliance were not audited.
- Database migrations were inspected as source inventory, not applied or replayed; effective policies, grants, triggers and cross-tenant behavior need isolated database tests.
- Browser/native-device UX, accessibility, performance and complete end-to-end workflows were not exercised unless an explicit check above says otherwise.
- Prioritize the findings above, add their regression checks and then run the project build/lint/test suite on the documented supported runtime. Retest external workflows using fixtures or approved test services.

## Branch contents

Documentation only: `docs/review-2026-12-01/APPLICATION_GUIDE.md` and `docs/review-2026-12-01/CODE_REVIEW.md`. No runtime fixes are included. This lets the review findings and proposed documentation be assessed independently before implementation changes.
