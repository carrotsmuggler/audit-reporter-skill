Example: Contract Description

This shows the expected plain-text output format for description mode.

File: src/LendingBroker.sol

Contract: LendingBroker

Summary:
The LendingBroker contract is the main contract in the protocol that handles loans. There are two loan types: dynamic loans with variable rates and fixed-rate loans with fixed rates and durations.

The contract interacts with an exclusive Moolah vault where only the broker can borrow and repay. The vault itself runs at zero interest, and LendingBroker performs the actual interest accounting.

When a user borrows, the contract borrows from the vault on the user account after broker whitelisting. During repayments, interest is retained by the broker and principal is sent back to the vault under the user account. Liquidations are executed through liquidate.

Appendix: Dynamic loans
Dynamic loans denominate debt in shares at the current getRate value. Since getRate increases over time, the same share debt requires higher repayment later.

Rate accrual is handled in RateCalculator. Bot updates ratePerSecond through setRatePerSecond, and getRate compounds from that value. Repayments always clear accrued interest before principal.

Privileged functions:
onMoolahLiquidate
refinanceMaturedFixedPositions
setMarketId

Core invariants:
INV-1: Sum of loan principals reflects total amount borrowed from Moolah.
INV-2: Repayments always allocate value to interest before principal.
INV-3: Every loan position remains at or above minLoan.
