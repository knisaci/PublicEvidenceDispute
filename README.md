# PublicEvidenceDispute

Standalone GenLayer Intelligent Contract: two-party dispute settled from a public evidence URL via AI consensus.

## Escrow unwind (steward feedback)

Unresolved open/funded states can no longer lock funds forever:

- cancel_open() — creator cancels if defendant never funded; recorded creator stake is returned
- request_cancel() — both parties must agree; then each recorded stake is returned
- cancel_expired() — after expires_unix, either party can unwind and return recorded stakes

Payouts and refunds use emit_transfer.

## Consensus
Leader + validators independently render the evidence URL.
Custom validator accepts only when verdict and confidence match.

## Deployed (Testnet Bradbury)
0x4A7050418a9dFe41709400FbC85F8C8A1f593aE6

## Methods
- get_dispute()
- add_stake()
- join_as_defendant()
- resolve()
- settle()
- cancel_open()
- request_cancel()
- cancel_expired()

## License
MIT
