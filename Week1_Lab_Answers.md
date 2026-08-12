# ENSE707 – Week 1 Lab
## Activity 3 – Identify Quality Issues

### 1. What happens if the opening balance is negative?

A negative opening balance is accepted because there is no validation
to prevent it. This could result in an invalid account state.

### 2. What happens if a deposit amount is negative?

A negative deposit is accepted and reduces the account balance because
the Deposit method does not check that the amount is positive.

### 3. What happens if a withdrawal amount is greater than the balance?

The withdrawal is allowed even when there are insufficient funds,
causing the balance to become negative. The Withdraw method also
returns true even though the account has insufficient funds.

### 4. Is the transaction fee calculation clearly documented?

No. The code calculates a 2% transaction fee, but the fee rate and
business rule are not documented or explained.

### 5. Is the class easy to test?

The class is relatively easy to test because its methods are small
and the balance can be read publicly. However, testing would reveal
several missing validation rules and unclear expected behaviours.

### 6. What functional requirements are missing?

Some missing functional requirements include:
- Whether negative opening balances are allowed.
- Whether deposits must be greater than zero.
- Whether withdrawals must be greater than zero.
- Whether withdrawals can exceed the available balance.
- What should happen when a withdrawal fails.
- How transaction fees should be calculated and when they apply.

### 7. What non-functional quality attributes are relevant?

Relevant quality attributes include reliability, security,
maintainability, testability, and correctness. These are especially
important for financial software where calculations and transactions
need to behave consistently and accurately.