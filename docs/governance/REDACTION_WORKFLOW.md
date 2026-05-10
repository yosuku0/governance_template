# Redaction Workflow

## Requirement

Redaction is required before repository promotion. Raw prompts, raw model outputs, raw runtime logs, raw local work products, secret material, and local secret paths are never promoted in raw form.

## Workflow

1. Identify source material and target artifact.
2. Produce a concise redacted summary.
3. Check for raw prompt text, raw output text, raw runtime logs, credential material, and local secret paths.
4. Record review status.
5. Promote only the redacted artifact after review.

## Failure Handling

Redaction failure stops promotion, isolates the artifact, creates an incident record, and requires Human review.
