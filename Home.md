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
| Smart Contract|  Started   | `createAgreement()` and `payeeRequestCompletion()` function implemented    |
| Smart Contract Testing       |  Started   | 8 unit test written using  |
| Frontend      |  Planned   | To be built after contract stabilization    |
| Backend       |  Planned   | For data indexing and extended logic        |

---
- `createAgreemet()`: Called by the payer to create a new escrow agreement; if the deadline and amount are valid, the agreement is stored with an initial state of Funded. 

- `PayeeRequestCompletion()`: Called by the payee to indicate that the agreed work is done; if the caller is the correct payee and the deadline hasn’t passed, it sets payeeConfirmed to true.


## Next Steps

- Add more unit tests
- Implement functions for fund release, payer completion, and dispute handling 
- Design basic UI for user interaction
- Plan deployment on a testnet

---


> This wiki is updated as the project progresses. Stay tuned for technical breakdowns and implementation details.
