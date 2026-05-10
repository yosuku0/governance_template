# Safety Template

## Hard Bans

1. Do not store credential values, private keys, seeds, or production credentials in the repository.
2. Do not store local secret paths in the repository.
3. Do not grant AI systems final approval authority.
4. Do not connect research output directly to production execution.
5. Do not publish raw prompts, raw model outputs, raw runtime logs, or raw incident evidence.
6. Do not add deployment, signing, transfer, production write, or provider integration code unless separately approved.
7. Do not allow AI to modify risk limits, allowlists, or security policy without Human review.

## Stop Rule

If a change crosses these bans, stop the work, isolate the artifact, create an incident record, and require Human review.
