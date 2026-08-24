# PublicEvidenceDispute

Standalone GenLayer Intelligent Contract: two-party dispute settled from a public evidence URL using AI consensus.

## Purpose
Creator opens a dispute with a question and public evidence URL. Defendant joins and stakes. resolve() fetches the page, extracts a structured verdict, and pays the winner (or refunds both on unknown).

## Consensus
Leader + validators independently render the evidence URL and run the same adjudication prompt.
Custom validator (gl.vm.run_nondet_unsafe) accepts only when verdict and confidence match exactly.

## Escrow lifecycle
- add_stake() / join_as_defendant() fund the pot
- resolve() decides and settles
- settle() retries settlement if needed
- unknown verdict refunds both sides

## Deployed (Testnet Bradbury)
0x06ABdC481b892f9297E30c25273fdFf37e036f54

## Methods
- get_dispute()
- add_stake()
- join_as_defendant()
- resolve()
- settle()

## License
MIT
