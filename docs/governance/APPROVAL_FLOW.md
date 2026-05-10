# Approval Flow

## Approval Record

Use `research/ledgers/approval-record.md` or an equivalent ledger to record approval_type, requested_by, approver, approval_scope, linked_pr, linked_phase_gate, decision, conditions, and timestamp.

## Outcomes

- Approve: proceed within the named scope.
- Edit: return for bounded changes.
- Reject: stop or return to planning.
- Hold: pause until blockers are resolved.

## Non-Delegation

AI systems may prepare recommendations and approval requests, but Human approvers retain final authority for sensitive decisions.
