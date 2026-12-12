---
name: master-refactor
description: Reassess a project's architecture from its original goals, compare simpler designs and verify the chosen simplification. Use for project-wide complexity reviews, AI-built prototypes accumulating patches, or planning and implementing a leaner v2. For a local cleanup with a settled design, prefer legacy-refactor.
---

# Master refactor

Ask what you would build today with the current requirements and what you now know. Treat the existing system as a candidate that may already be the cheapest viable design.

## Recover the goal

Read the current request and relevant available project conversations, decisions, documentation, tests and recent changes. Prefer original wording over summaries. Give newer decisions more weight when resolving stale assumptions. State any missing context that materially limits the conclusion.

Describe the intended outcome in the user's terms. Separate explicit requirements, inferred goals and accidents of implementation. Flag conflicts and keep explicit constraints in force. A guessed intention never authorizes dropping a feature or changing a contract.

## Trace the cost

Follow a representative user action through input, state, persistence and output, including a failure or retry. Locate the source of truth and every place that copies, translates or reconciles it. Cite concrete paths and symbols. Look for repeated decisions, unused extension points and workarounds that share a cause. Check callers, external consumers and stored data before treating anything as obsolete.

Record a reproducible baseline tied to the problem. Examples include the number of places that must change for one rule, writes per action, or time to complete a workflow. Capture the fixture, command and conditions. Separate measured values, estimates and unknowns. Fewer lines alone do not prove improvement.

## Challenge the design

Rank up to five consequential assumptions by impact and evidence. Identify missing capabilities, behavior that only appears to work, and untested assumptions. For each important gap, give a concrete observation or a check that would resolve it.

Search the repository and its dependencies for existing solutions first. When external evidence could change the decision, research the specific constraint using public documentation, reference implementations and relevant benchmarks. Use generic queries without private details. Check version compatibility and cite sources next to the claims they support. Explain where the comparison breaks down. If research is unavailable, identify what remains unverified.

Compare materially different options under the same constraints. Include keeping the current approach, deleting or reusing an existing mechanism, and changing the underlying model where plausible. Consider migration effort, failure modes, reversibility and future change cost. Explain what would change your recommendation.

For a project-wide review, sketch a clean-sheet design that preserves the required outcomes. Which boundaries, dependencies or data models disappear? Compare a full redesign with reaching the same outcome incrementally. Account for coexistence, data migration, rollback and ongoing maintenance. Keep the redesign hypothetical unless implementation at that scope is authorized.

For example, if three screens synchronize copies of a cart total, check whether the server already supplies the authoritative total. Compare reading it directly with deriving it locally. Test offline edits and price changes before removing a cache that may serve a real requirement.

## Report and act within scope

Lead with the goal and recommendation. Give the ranked findings, alternatives and a staged plan with baseline, expected impact and verification for each step. Group unresolved questions that affect decisions. For an audit or plan, finish with the report. When invoked without a clear request to edit, default to assessment.

Prioritize changes by user impact, confidence, effort and regression risk. Use a table with one row per change and metric. Include priority, proposed change, expected benefit, baseline, estimated target, measured result, verification method and risk. Use consistent units and mark missing results as unmeasured. Keep qualitative benefits explicit when a number would be speculative.

For major refactors, when delegation is authorized and available, ask an independent reviewer to challenge the proposal before scaling it. Supply the requirements, relevant code, baseline and alternatives. Ask for counterexamples, overlooked consumers and a cheaper option. After implementation, have the reviewer check the actual diff and test evidence against the original requirements. Resolve material objections or report outstanding risks and the verdict. If independent review is unavailable, perform a separate critical pass and label it as self-review.

When implementation is requested, continue on independent work while questions remain. Start with one reversible end-to-end change. Capture current behavior with focused checks, remove the underlying cause, then rerun the same checks and measurements. Cover failure paths and compatibility. For subjective comparisons, hide version labels where practical.

Expand only when the slice demonstrates a benefit and preserves required behavior. If evidence contradicts the plan, revise it before repeating the change. Report measured before and after results, regressions, remaining uncertainty and how to roll back. Never claim a target reduction without measurements.
