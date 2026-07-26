# Case Study: Using GitHub Issue #961 as a Warden SSOT

This case study documents the pattern that motivated OpenWarden.

## Public reference

- Repository: [`Q00/ouroboros`](https://github.com/Q00/ouroboros)
- Issue: [`#961 — Meta SSOT: AgentOS roadmap sequencing (#920–#960)`](https://github.com/Q00/ouroboros/issues/961)

## Context

The project had many related AgentOS roadmap issues and PRs active at once. Some represented accepted implementation slices, some were folded into older canonical issues, some were blocked by gates, and some were directionally related but too broad to implement directly.

Without a single review surface, agents could easily keep opening more issues or PRs, even when the right action was to pause, consolidate, or route work into a narrower canonical surface.

Issue #961 became the **single source of truth** for that roadmap sequence.

## How #961 was used

The issue body carried:

- the current roadmap tracks;
- which issues survived as canonical representatives;
- which issues were closed or folded into other surfaces;
- dependency tiers;
- gate conditions before default behavior changes;
- links to merged PRs and active follow-up lanes;
- notes about what should not be started yet.

A Warden-style agent could periodically read the issue and answer:

1. What is the project trying to do now?
2. Which open issues are actually canonical?
3. Which work is blocked by a gate?
4. Which PRs already landed and should not be duplicated?
5. Which suggestions are directionally related but should not become a new roadmap layer?
6. What is the smallest safe next action?

## Warden behavior in practice

For #961, the Warden loop looked like this:

1. **Read #961** as the canonical roadmap sequencing document.
2. **Inspect active GitHub surfaces**: open issues, PRs, recent comments, and relevant labels.
3. **Classify work**:
   - `aligned`: narrow PRs that matched a canonical issue and had evidence;
   - `needs-review`: proposals that might fit but needed a human decision;
   - `drifting`: work that created another surface instead of updating the canonical one;
   - `misaligned`: broad implementation attempts against a meta issue;
   - `blocked`: work waiting for baseline metrics, observation evidence, or a gate.
4. **Act narrowly** by adding review notes, updating the SSOT, or recommending that work be routed into a narrower issue.
5. **Report state** in a short human-readable note.

## Example Warden review note

```markdown
## Warden review — AgentOS roadmap

### Bottom line
#961 remains the roadmap SSOT. New implementation should route through the remaining canonical issues instead of opening another broad AgentOS substrate surface.

### Aligned work
- Narrow PRs linked to the accepted Track C surfaces — they preserve the existing sequencing.
- Baseline evidence updates — they support the hard gates before default behavior changes.

### Needs review
- External control-plane suggestions — directionally relevant, but should not become dependencies unless the existing policy gates cannot cover the need.

### Cancelled or should stop
- Direct implementation against #961 — the issue is a roadmap/meta SSOT, not a single bounded implementation task.

### Recommended next action
1. Pick the next narrow slice from an open canonical issue.
2. Record evidence back into #961 when a gate changes state.
```

## What the pattern prevented

The #961 Warden loop helped prevent:

- duplicate implementation of already-merged PR slices;
- broad PRs against a meta roadmap issue;
- new architecture layers created from comments without review;
- premature default flips before baseline or observation gates;
- loss of project context when humans returned after many agent actions.

## General lesson

A meta issue can become more than a TODO list. With a Warden role, it becomes an operating surface:

- humans define the direction;
- agents inspect and classify work;
- evidence changes the state;
- drift is paused before it becomes architecture;
- the next action stays small and reviewable.
