# Deep Review Checklist

Use this checklist when the artifact is complex, high-risk, or the user asks for a senior/staff-level review.

## Correctness and reliability

- What invariant must always hold?
- What input shape breaks the happy path?
- What happens on partial failure, timeout, retry, cancellation, or duplicate execution?
- Is rollback documented and realistic?
- Is the design idempotent where it needs to be?

## Security and privacy

- What permissions are granted that are broader than necessary?
- Could untrusted input become instructions, code, shell commands, SQL, HTML, or file paths?
- Could secrets, tokens, customer data, or internal context be leaked?
- Does the workflow depend on a supply-chain component that is not pinned, reviewed, or trusted?

## Operations

- How is failure detected?
- Are logs, metrics, traces, or audit events enough to debug incidents?
- Can the change be disabled quickly?
- Does the rollout have a small blast radius?

## AI / agent systems

- Is the skill/prompt trigger too broad?
- Are tool permissions minimized?
- Is there hidden shell execution or dynamic context injection?
- Are irreversible actions gated by explicit human approval?
- Are adversarial examples included in evaluation?

## Product and strategy

- What assumption would make the whole plan fail if false?
- What is the cheapest experiment that would reduce uncertainty?
- What user behavior or team incentive might break the plan?
- What is the reversible version of the decision?
