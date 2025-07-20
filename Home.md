# Decentralized Conditional Escrow Platform

**Author:** Nadia Mahyaee  
**Start Date:** July 7, 2025  

---

## Project Overview

This is a decentralized escrow smart contract platform designed to enable secure, trustless, and conditional fund transfers between two parties, with an optional arbiter involved. The funds are locked in a smart contract until predefined conditions are met.

The project will include:

- A Solidity-based smart contract
- A backend layer (planned)
- A user-friendly frontend (planned)

---

## Current Progress

| Component     | Status       | Notes                                      |
|---------------|--------------|--------------------------------------------|
| Smart Contract|  Started   | `createAgreement()`, `payeeRequestCompletion()`, `payerRequestCompletion()`, `releaseFunds()` function implemented    |
| Smart Contract Testing       |  Started   | 19 unit test written |
| Frontend      |  Planned   | To be built after contract stabilization    |
| Backend       |  Planned   | For data indexing and extended logic        |

---
- `createAgreemet()`: Called by the payer to create a new escrow agreement; if the deadline and amount are valid, the agreement is stored with an initial state of `Funded`. 

- `payeeRequestCompletion()`: Called by the payee to indicate that the agreed work is done; if the caller is the correct payee and the deadline hasn’t passed, it sets payeeConfirmed to true.

- `payerRequestCompletion()`: Allows the payer to confirm completion of the agreement after the payee has confirmed; if the caller is the correct payer, it sets payerConfirmed to true.

- `releaseFunds()`: Allows the payee to claim the funds only after both parties have confirmed; updates the agreement's state to `Completed` and transfer funds.

## Improvement Points
- Standardize test naming with `test_<Condition>_<ExpectedOutcome>` for clarity.
- Avoid `vm.warp()` going backwards in time, use realistic forward time progression.
- Reduce duplication in test setup using reusable helper functions like `createTestAgreement()`.
- Validate that no external or malicious actor can spoof roles, bypass confirmations, or exploit reentrancy.

## Next Steps

- Add `raiseDispute()` function
- Add Integration test for full agreement lifecycle from creation -> confirmations -> completion/release/dispute
- Design basic UI for user interaction
- Plan deployment on a testnet

---


> This wiki is updated as the project progresses. Stay tuned for technical breakdowns and implementation details.
