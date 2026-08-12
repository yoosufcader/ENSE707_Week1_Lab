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

## Activity 4 – QA vs QC

### Quality Assurance vs Quality Control

Quality Assurance (QA) is focused on preventing defects by improving
the processes used to develop software. It involves establishing
standards, procedures, guidelines, and practices that help developers
produce higher-quality software. QA is therefore mainly proactive and
process-oriented.

Quality Control (QC) is focused on identifying defects in the actual
software product. It involves activities such as testing, inspecting
results, identifying failures, and verifying that the software meets
its requirements. QC is therefore mainly reactive and product-oriented.

In simple terms, QA aims to prevent defects from occurring, while QC
aims to detect defects that already exist.

### Classification of Activities

1. **Writing coding standards for money calculations – QA**

   This is QA because coding standards establish a process that
   developers should follow to help prevent defects in financial
   calculations.

2. **Running unit tests for withdrawal behaviour – QC**

   This is QC because the implemented withdrawal functionality is
   being tested to identify whether it behaves correctly.

3. **Reviewing requirements for ambiguity – QA**

   This is QA because reviewing requirements early helps prevent
   misunderstandings and defects before implementation begins.

4. **Testing negative deposit input – QC**

   This is QC because the existing software is being tested with an
   invalid input to determine whether it handles the situation correctly.

5. **Analysing repeated transaction defects – QA**

   This is QA because the purpose is to identify why defects repeatedly
   occur and improve the development process to prevent similar defects
   in the future.

6. **Reporting a failed test case – QC**

   This is QC because a defect or failure has been identified while
   testing the software and is being documented.

7. **Creating a checklist for financial validation rules – QA**

   This is QA because the checklist establishes a process developers
   and testers can follow to help ensure important validation rules
   are consistently considered.

8. **Retesting after fixing withdrawal logic – QC**

   This is QC because the software is being tested again to verify that
   the identified defect has been successfully fixed.

### Discussion Question

**Why is writing tests not enough to guarantee quality?**

Writing tests alone cannot guarantee software quality because tests
mainly help identify defects in implemented software. Quality also
depends on having clear requirements, appropriate development
processes, coding standards, reviews, documentation, security,
maintainability, and other quality practices.

Tests may also fail to cover every possible scenario. Therefore,
software quality requires both Quality Assurance activities that help
prevent defects and Quality Control activities that help detect defects.

## Activity 7 – Improve the Code

The BankAccount class was improved by adding validation and clearer
business rules.

The following improvements were made:

1. The account holder name cannot be empty or whitespace.
2. The opening balance cannot be negative.
3. Deposits must be greater than zero.
4. Withdrawals must be greater than zero.
5. A withdrawal greater than the available balance is rejected.
6. A failed withdrawal does not change the account balance.
7. Transaction fees are rounded to two decimal places.

Before the changes, the withdrawal test failed because the program allowed
a withdrawal greater than the available balance. After improving the
Withdraw method, all three unit tests passed.

These changes improve correctness, reliability, maintainability, and
testability because the expected behaviour and validation rules are now
more clearly defined in the code.

## Activity 8 – Additional Testing and Quality Improvements

Four additional unit tests were added to check invalid and boundary inputs:

1. Negative opening balance.
2. Negative deposit amount.
3. Negative withdrawal amount.
4. Correct transaction fee calculation.

After adding the additional tests, all seven unit tests passed.

The improved code supports several software quality attributes:

- **Correctness:** Invalid transactions are handled according to the defined rules.
- **Reliability:** The account behaves consistently for both valid and invalid inputs.
- **Maintainability:** Validation rules are clearly implemented in the relevant methods.
- **Testability:** The behaviour of each operation can be verified through unit tests.
- **Security:** Validation reduces the risk of invalid financial operations.
- **User trust:** Preventing incorrect balances and invalid transactions increases confidence in the system.

## Activity 9 – Stakeholder and Quality Reflection

### 1. Who are the stakeholders for this small banking system?

The stakeholders include bank staff who use the system, customers whose
accounts are being managed, software developers who build and maintain
the system, testers or QA staff who verify its quality, and the bank
management responsible for ensuring the system is reliable and suitable
for use.

### 2. What does quality mean to each stakeholder?

For bank staff, quality means the system is easy to use and produces
correct results.

For customers, quality means their account balances and transactions are
accurate, secure, and reliable.

For developers, quality means the code is maintainable, understandable,
and easy to improve.

For testers and QA staff, quality means the system behaves according to
the requirements and defects can be identified and verified.

For bank management, quality means the system is dependable and does not
create unnecessary financial or operational risk.

### 3. Which defects were detected through testing?

Testing identified that the original withdrawal logic allowed users to
withdraw more money than was available in the account. This caused the
balance to become negative while the method still returned true.

Additional testing also checked invalid cases such as negative opening
balances, negative deposits, and negative withdrawals.

### 4. Which defects could have been prevented through QA activities?

Several defects could have been prevented through clearer requirements,
coding standards, validation rules, code reviews, and development
checklists.

For example, a requirement stating that withdrawals cannot exceed the
available balance could have prevented the overdraft defect before the
testing stage.

### 5. How did Copilot help?

Copilot helped generate possible unit test ideas, particularly boundary
cases and invalid inputs such as negative deposits, overdrafts, and
negative opening balances.

The suggestions were reviewed before implementation rather than being
accepted automatically.

### 6. What Copilot suggestion did you reject or modify, and why?

Some suggested tests made assumptions about behaviour that was not
clearly defined in the original requirements, such as exactly how zero
values should be handled.

These suggestions were not treated as final requirements because test
expectations should be based on clearly defined system behaviour rather
than assumptions.

### 7. What is the difference between QA and QC in this lab?

QA activities in this lab focused on preventing defects through practices
such as reviewing requirements, defining coding standards, and creating
validation rules.

QC activities focused on detecting defects in the actual software by
running unit tests, observing failures, and retesting after the code was
fixed.

In simple terms, QA helped prevent problems, while QC helped identify and
verify problems in the implemented software.