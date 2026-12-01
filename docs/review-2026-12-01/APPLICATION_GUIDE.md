# main_sandpit: application guide

Review date: 1 December 2026 · repository: `terrillcallum/main_sandpit` · base branch: `master`.

Code snapshot: [`71edd945965215ab3a05a70a61437682f185cb70`](https://github.com/terrillcallum/main_sandpit/commit/71edd945965215ab3a05a70a61437682f185cb70). This is code-derived documentation; deployed behavior and production configuration have not been verified.

## Purpose and implementation status

Java travel-agent coursework containing RunTravelAgent, Holiday and TravelAgent in a single extensionless source listing.

## Start with these source files

- [travelagent](https://github.com/terrillcallum/main_sandpit/blob/71edd945965215ab3a05a70a61437682f185cb70/travelagent)

## Local development

This repository does not contain a Node application manifest. Use the native manifests below to establish the runtime and working directory; no unverified universal start command is assumed.


## Architecture and repository map

| Area | Evidence in this snapshot |
| --- | --- |
| First-party source/config templates | 0 source-like files; 0 available lines |
| Database change history | 0 migration files |
| Supabase handlers | 0 named function directories |
| Test inventory | 0 test/support files (not a pass count) |
| CI workflows | 0 tracked workflow files |

| Source area | Files |
| --- | ---: |

### Routes found in source

These declarations identify navigation/API surfaces. A route declaration alone does not prove authorization, completion or a working user journey. TanStack underscore path segments may be pathless layouts rather than public URL segments.

No supported automatic route declarations were extracted. Inspect the entry points above for native commands, framework routing or embedded pages.

## Configuration and data boundaries

No supported environment-variable reads were extracted. Review the listed manifests and entry points for framework configuration or hardcoded deployment settings.

## Documentation review and maintenance

No README or build instructions exist. The new guide distinguishes this source listing from a runnable project.

Existing documentation index:

No existing Markdown/reStructuredText guide is tracked.

## Verification and operation

See [the code review](CODE_REVIEW.md) for verified defects, exact check results and limits. This snapshot contains 0 test/support paths and 0 CI workflow definitions. Their presence is not evidence of a successful run.


For a release, verify startup, sign-in and role/tenant isolation; exercise a representative create/read/update workflow plus empty/error/retry states; verify stored data and file access with a second identity; and record the exact build and environment. For hardware, financial, email or external integration workflows, use mocks or an isolated test environment first.

## Change and deployment workflow

Work locally in Git. This review is proposed on `codex/code-and-documentation-review-2026-12-01`; it does not change the default branch. After review and merge, the connected application can pick up the approved default-branch change. Per repository-owner instructions, use Lovable only for publishing and migration/edge-function updates. No publishing, migration, edge-function deployment or production data changes were performed for this review.

When implementation changes, update this guide together with route/contract changes. Keep design proposals, automated test results and deployed verification evidence distinguishable.
