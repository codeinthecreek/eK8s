# Status: where the work stopped

Development ended at #81. Documentation is complete at #85 (the licence
PR); the repo is public. Lines marked *(inferred)* were not
checked against the tree.

## Now
- #86 (inferred): Go toolchain pins 1.26.10 -> 1.26.11 for GO-2026-6859 (net/http), which failed the weekly govulncheck run from 2026-11-16; after merge the CI workflow is disabled in GitHub (gh workflow disable ci.yml), since the project is shelved; docs/decisions.md entry.

## Next
- No development scheduled. The open backlog is docs/AFTER-FIRST-RUN.md.

## Parked
- driver `TestSandboxTree` fails on go1.27.x (seen on the Arch workstation's go1.27.3, also on origin/main 91fdfe6) and passes on CI's Go 1.26.10: the toolchain's vendored x/crypto under /usr/lib/go/src/vendor/golang.org/x/crypto (TLS ciphers, no argon2) is visible in the sandbox. Not fixed.
- Standing rule for any driver change: gate Details and candidate output can hold pool or fresh passwords, so the driver must never put them into a prompt verbatim, or later mutants could learn pool pairs. The driver's prompt reads lineage records and fitness parameters only, and the orchestrator keeps Details and evidence out of records. See DESIGN.md sec 12 (per-call context) and sec 9 (integrity evidence).

## Recent
- #85 licences before the repo went public: LICENSE (BSD 3-Clause) at the root, upstream Apache-2.0 LICENSE files in deploy/calico/ and deploy/metrics-server/, a README "Licence" section, WORKFLOW.md section 13 counts refreshed
- #84 docs/workflow/ stays the #32 snapshot: WORKFLOW.md section 12 (process changes after #32) and section 13 (retrospective), README "How this was built", decisions.md entry
- #83 run records published in docs/runs/ (run.json, summary.json, attempts.jsonl, stalls.jsonl, run.log of runs 1-4 and run 2's failed first attempt, c0.json of both c0 runs); docs/RESULTS.md and README.md corrected against them
- #82 documentation fixes before the repo goes public (README, RESULTS, STATUS, AFTER-FIRST-RUN, overview, deploy/README)
- #81 results write-up (docs/RESULTS.md), overview and README refresh for runs 1-4 and the c0 results, STATUS cleanup
