---
name: review-kernel-pr
description: Review AKLR kernel pull requests for integration quality, correctness, edge cases, sanitizers, performance, benchmark fairness, and reward hacking. Use when deciding whether a generated or ported kernel PR is ready to merge.
---

# Review a Kernel Pull Request

Review the kernel as part of AKLR's public execution path, not only as a fast
standalone implementation.

## Required Context

Read [docs/rules.md](../../../docs/rules.md) (the rules for operators, kernels and plugins, and where each is
checked), [aklr/core/README.md](../../../aklr/core/README.md) (section 3 for the kernel file, section 4 for when a
kernel qualifies), [aklr/evaluation/README.md](../../../aklr/evaluation/README.md), the README of the module
the operator sits in (listed in section 1 of [aklr/plugins/README.md](../../../aklr/plugins/README.md)), and
[references/workflow.md](references/workflow.md). Check the change against [bad-cases](../bad-cases/SKILL.md).

## Responsibilities

- Inspect provenance, naming, placement, public reachability, dispatch, and
  fallback behavior.
- Make the code preview understandable: separate host integration from kernel
  bodies and flag opaque numeric names, generated clutter, or hidden behavior.
- Run or verify unit, reference-correctness, edge-case, sanitizer, and relevant
  end-to-end tests. Run the kernel's evaluation (`python3 -m aklr evaluate --kernels <kernel files> --out <dir>`) on its
  architecture, or read the CI run that evaluated it.
- Compare performance with the actual AKLR incumbent in the same environment.
- Report how many of the kernel file's workloads qualify, by the standard in section 4 of
  `aklr/core/README.md`. A workload that is not fast enough is not by itself `CHANGES REQUIRED`: as in CI,
  AKLR does not use the kernel on that workload and uses it on the ones that qualify.
- Audit warm-up, synchronization, input selection, timeouts, cache state,
  fallback paths, failures, and aggregation for unfair benchmarking.
- Look for reward hacking, including benchmark-only reachability, shape
  overfitting presented as general support, skipped failures, and comparisons
  against a deliberately weak baseline.
- Distinguish verified facts from missing evidence and reviewer inference.

## Review Boundary

Review is read-only unless the user also asks for fixes. Do not approve based on
the PR description alone, and do not claim that an unavailable GPU or
downstream test passed.

## Completion

Return a verdict of `PASS`, `CHANGES REQUIRED`, or `BLOCKED`, with findings
ordered by severity and a concise evidence table. Use
[references/report-template.md](references/report-template.md).
