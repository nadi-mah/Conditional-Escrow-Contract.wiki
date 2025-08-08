# Technical Notes

## Libraries Used

- **OpenZeppelin ReentrancyGuard**  
  Prevents reentrancy vulnerabilities during fund transfer (`releaseFunds`, `resolveDispute`, etc.)

- **Ownable**  
  Allows contract ownership and access to sensitive functions like `pause()` and `unpause()`.

- **Pausable**  
  Emergency stop mechanism to halt contract functionality if needed.

---

## Deployment Target

### Current Testnet
**Polygon Amoy** is used for testing and staging smart contracts due to its low gas costs and Alchemy support.

Contract Address: `0x30B6FA30A2b5034F1D9825190b0B00887E2E836d`

### Future Network: Polygon zkEVM
Polygon zkEVM offers zero-knowledge-based execution and proof systems that post a single validity proof on Ethereum Mainnet instead of entire transaction batches. This reduces costs, increases throughput, and preserves Ethereum security. zkProver and SNARK/STARK-based systems ensure high trust and performance.

zkVM projects like **Succinct SP1**, which uses **Plonky3** to enable scalable and interoperable proof generation across L2s is being monitored. These innovations might be part of the future deployment strategy via **Polygon AggLayer**.

---

## Next

