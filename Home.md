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
| Smart Contract|  Started   | `createAgreement()`, `payeeRequestCompletion()`, `payerRequestCompletion()`, `releaseFunds()`, `raiseDispute()`, `resolveDispute()`, `cancelExpiredAgreement()`, `extendDeadline()` function implemented    |
| Smart Contract Testing       |  Started   | 50 unit and 6 integration test written |
| Frontend      |  Planned   | To be built after contract stabilization    |
| Backend       |  Planned   | For data indexing and extended logic        |

---
- `createAgreemet()`: Called by the payer to create a new escrow agreement; if the deadline and amount are valid, the agreement is stored with an initial state of `Funded`. 

- `payeeRequestCompletion()`: Called by the payee to indicate that the agreed work is done; if the caller is the correct payee and the deadline hasn’t passed, it sets payeeConfirmed to true.

- `payerRequestCompletion()`: Allows the payer to confirm completion of the agreement after the payee has confirmed; if the caller is the correct payer, it sets payerConfirmed to true.

- `releaseFunds()`: Allows the payee to claim the funds only after both parties have confirmed; updates the agreement's state to `Completed` and transfers funds.

- `raiseDispute()`: Allows either the payer or payee to initiate a dispute after the agreement deadline.

- `resolveDispute()`: Lets the arbiter resolve a dispute by selecting a winner (`payer` or `payee`); finalizes the agreement by transferring funds.

- `cancelExpiredAgreement()`: Allows anyone to cancel the agreement after the deadline and transfers funds to the payer.

- `extendDeadline()`: Allows the payer to extend the agreement's deadline before payee's completion request.
## Improvement Points
- Validate that no external or malicious actor can spoof roles, bypass confirmations, or exploit reentrancy.
- Explore and integrate additional OpenZeppelin contracts such as `Ownable`, `Pausable`, or `AccessControl` for better permission and upgrade handling.
- Make the `cancelExpiredAgreement()` time-trigger by Chainlink Automation.

## Next Steps

- Add a view function for user agreements.
- Design basic UI for user interaction
- Plan deployment on a testnet

## Design Notes

![Agreement Flow](https://github.com/nadi-mah/Conditional-Escrow-Contract/blob/contracts/docs/images/Flow-v1.2.png?raw=true)

### Arbiter Authority (v1 Design Decision)
In the current version of the contract, **the arbiter has full authority** to resolve disputes and determine the final recipient of the funds. This centralized decision-making is intentional for simplicity and speed.

However, in future iterations, I aim to:

- Introduce **multi-arbiter voting systems**
- Explore **community-based resolution mechanisms**
- Integrate **on-chain arbitration DAOs** or dispute resolution protocols

These upgrades will align the protocol more closely with decentralized governance principles.

### Extend Deadline
While blockchain contracts aim for immutability, supporting deadline extensions with mutual agreement can enhance usability in real-world scenarios. The feature has been implemented with care to avoid compromising fairness or decentralization.

### Restriction on Early Cancellation by Payer
To ensure fairness and prevent potential harm to the payee, the current contract does not allow the payer to cancel the agreement before the deadline or before the payee has confirmed.

Allowing early cancellation would create a risk where the payee might have already started the work without having the chance to confirm, leading to unjust loss.

Instead, funds remain locked in the contract until the deadline expires, after which the payer may reclaim them using the `cancelExpiredAgreement()` function if no confirmation has occurred.



---


> This wiki is updated as the project progresses. Stay tuned for technical breakdowns and implementation details.
