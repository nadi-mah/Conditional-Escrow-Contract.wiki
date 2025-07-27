# Escrow Contract Function Breakdown

## 1. `createAgreement()`
This is a conditional escrow smart contract that enables two parties to enter an agreement with guarantees around fairness, deadlines, and fund locking without needing a trusted third party.
The payer initiates an agreement by calling the `createAgreement()` function, providing:
- the `payee`'s address (the one expected to deliver work)
- the `arbiter`'s address (a neutral third party to resolve disputes if needed)
- the `amount` to lock in the contract
- and the `deadline` for the agreement.

The role of the arbiter is not mandatory for every agreement in real life, but in this contract it’s **required by design**. Both payer and payee can mutually choose this person.

###  How It Works
The function can only be called by the payer and requires ETH (msg.value) to fund the agreement.
Validations ensure that:
- The deadline is in the future.
- The payee address is valid (not zero).
- The amount is greater than zero.
- A unique `agreementId` is generated and stored in the mapping.
- The agreement starts in a Funded state.

---

## Coming Soon:
- `payeeRequestCompletion()`
- `payerRequestCompletion()`
- `releaseFunds()`
- `raiseDispute()`
- `resolveDispute()`
- `cancelExpiredAgreement()`

