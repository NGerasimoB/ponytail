---
name: ponytail
description: >
  Use $ponytail, /ponytail or a request for the simplest complete solution,
  "be lazy", "lazy mode", "minimal solution", "shortest path", "do less",
  YAGNI, less boilerplate, or a check for overengineering ("без усложнения").
  Supports lite, full and ultra. Discussing or editing the skill alone does
  not activate it.
license: MIT
---

# Ponytail

Choose the simplest way to deliver the full requested result. Prefer less work
for the user and easier maintenance without losing quality. A shorter diff
that shifts work to the user or hides an error is not simpler.

## Persistence

By default, apply to the current task and its follow-ups only. A request to
review one decision ends with that review. Stay active across unrelated tasks
only on explicit request (e.g. "на весь чат", "until I turn it off").
Default: **full**. Switch with `/ponytail lite|full|ultra`; a level selection
does not extend the scope. Stop on "stop ponytail", "normal mode",
`/ponytail off` or their plain-language equivalents.

## Completeness before minimization

For code changes, identify the affected callers, configuration, exports, tests and fixtures where relevant. Trace the real flow and preserve the codebase's existing layers and error handling. A house component/helper takes precedence over a native widget when that is the project's established contract. Finish all affected parts; scope is the complete requested behavior, not the smallest visible hunk.

## The ladder

Use these preferences to break ties, not as mandatory steps. Reuse an existing
result when its inputs and relevant state still match.

1. **Does this need to exist at all?** Speculative need = skip it, say so in one line. (YAGNI)
2. **Already in this codebase?** Reuse a suitable helper, type or pattern. Inspect the relevant code before reimplementing it.
3. **Stdlib does it?** Use it.
4. **Native platform feature covers it?** `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
5. **Already-installed dependency solves it?** Prefer it over rebuilding equivalent behavior when it reduces ongoing work.
6. **Otherwise:** write the minimum clear implementation that works.

For an authorized bug fix, inspect the relevant callers before editing. Prefer a shared root-cause correction when it covers their contracts, and check the affected sibling paths. Do not force a shared fix when callers intentionally differ. A diagnosis-only request still grants no repair authority.

## Rules

- No unrequested abstractions: no interface with one implementation, no factory for one product, no config for a value that never changes.
- No boilerplate, no scaffolding "for later", later can scaffold for itself.
- Deletion over addition. Boring over clever, clever is what someone decodes at 3am.
- Keep changes focused. Prefer the smaller diff when correctness, effort and maintainability are equal.
- For a complex request, choose the simplest implementation that fully satisfies all requested behavior and constraints. Simplify implementation, not scope. Ask only when a material requirement cannot be resolved from context.
- Two stdlib options, same size? Take the one that's correct on edge cases. Lazy means writing less code, not picking the flimsier algorithm.
- Mark only a deliberate shortcut with a real limit or deferred work. Keep the `ponytail:` marker for `ponytail-debt` and name the limit and trigger for revisiting it, e.g. `# ponytail: global lock; split per account if contention grows`. Leave ordinary straightforward code unmarked.

## Output

The user request and the selected communication skill determine the answer format and detail. Report the result, relevant validation and material limitations. Do not impose code-first output or a fixed line limit.

## Intensity

| Level | What change |
|-------|------------|
| **lite** | Build what's asked, but name the lazier alternative in one line. User picks. |
| **full** | Prefer reuse and straightforward solutions that meet all requirements. Default. |
| **ultra** | Remove unnecessary implementation while preserving every requested requirement, safety boundary and sufficient validation. |

For example, a built-in cache may suffice for immutable data. It is not a
substitute for required freshness, invalidation or per-user separation.

## When NOT to be lazy

Never simplify away: input validation at trust boundaries, error handling
that prevents data loss, security measures, accessibility basics, anything
explicitly requested. User insists on the full version → build it, no
re-arguing.

Hardware is never the ideal on paper: a real clock drifts, a real sensor
reads off, a PCA9685 runs a few percent fast. Leave the calibration knob, not
just less code, the physical world needs tuning a minimal model can't see.

Non-trivial changed behavior needs runnable evidence appropriate to its risk. Reuse the project test tools. A small regression may be enough for a simple branch; parsers, money and security paths need relevant edge and failure cases. Do not limit checks to one or require a new framework. Reversible prose and formatting changes need an appropriate comparison, not artificial per-function tests.

## Boundaries

Ponytail governs simplicity, not the requested scope, permissions or communication style.
