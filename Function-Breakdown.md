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

## 5. `raiseDispute()`
This function allows either the `payer` or the `payee` to raise a dispute after the agreement deadline has **passed**, but only under specific conditions. The main purpose of this function is to give participants a way to hand the agreement to the arbiter when consensus is not reached. Disputes are not always valid, they are rejected if the agreement is in an invalid state.

###  How It Works
A dispute can be raised only if all of the following conditions are met:
- The caller must be either the `payer` or `payee`.
- The current time must be after the agreement’s deadline.
- The agreement must be in the `Funded state.
- Only one of the parties has confirmed the agreement.

If both have confirmed, the agreement is already complete, no dispute is needed.
If neither has confirmed, it means the payee likely didn't deliver; in this case, the payer should call `cancelExpiredAgreement()` to reclaim the funds (no need to involve the arbiter).
If the dispute is valid, the contract moves to the `InDispute` state, and the arbiter is expected to resolve it using the `resolveDispute()` function.

### Additional Notes
The design intentionally prevents raising a dispute when both parties are silent, encouraging the use of `cancelExpiredAgreement()` to reduce arbiter intervention.


## Coming Soon:
- `payeeRequestCompletion()`
- `payerRequestCompletion()`
- `releaseFunds()`
- `resolveDispute()`
- `cancelExpiredAgreement()`

