## Backend API Endpoints for Decentralized Conditional Escrow
- RESTful API for Managing Agreements, Disputes, and Fund Releases in a Web3 Escrow System

---
1. Get All Agreements of a Specific Payer
- Method: `GET`
- Endpoint: `/agreements/payer/:payerAddress`
- Description: Returns all agreements where the given address is the payer

2. Get All Agreements of a Specific Payee
- Method: `GET`
- Endpoint: `/agreements/payee/:payeeAddress`
- Description: Returns all agreements where the given address is the payee.

3. Get All Agreements of a Specific Arbiter
- Method: `GET`
- Endpoint: `/agreements/arbiter/:arbiterAddress`
- Description: Returns all agreements where the given address is the arbiter.

4. Post an Agreement
- Method: `POST`
- Endpoint: `/agreements`
- Description: Creates a new agreement in the database.

5. Get the Details of a Specific Agreement
- Method: `GET`
- Endpoint: `/agreements/:id`
- Description: Fetches detailed information about a specific agreement.

6. Request Completion by Payer
- Method: `PUT`
- Endpoint: `/agreements/:id/request-completion-payer`
- Description: Marks payer's request to complete the agreement.

7. Request Completion by Payee
- Method: `PUT`
- Endpoint: `/agreements/:id/request-completion-payee`
- Description: Marks payee's request to complete the agreement.

8. Release Funds by Payee
- Method: `PUT`
- Endpoint: `/agreements/:id/release-funds`
- Description: Releases funds to payee.

9. Raise Dispute by Payee
- Method: `PUT`
- Endpoint: /agreements/:id/raise-dispute-payee
- Description: Payee raises a dispute.

10. Raise Dispute by Payer
- Method: `PUT`
- Endpoint: `/agreements/:id/raise-dispute-payer`
- Description: Payer raises a dispute.

11. Resolve Dispute by Arbiter
- Method: `PUT`
- Endpoint: `/agreements/:id/resolve-dispute`
- Description: Arbiter resolves a dispute.

12. Cancel Expired Agreement
- Method: `PUT`
- Endpoint: `/agreements/:id/cancel-expired`
- Description: Cancels agreement after expiration.

13. Extend Duration Request by Payer
- Method: `PUT`
- Endpoint: `/agreements/:id/extend-duration`
- Description: Payer requests an extension of the agreement's deadline