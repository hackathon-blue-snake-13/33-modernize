# Account Management System - Test Plan

## Document Overview
This test plan covers all business logic and functionality of the COBOL-based Account Management System. The system manages a bank account with operations for viewing balance, crediting, and debiting funds.

**System Initial State:** Account balance starts at 1000.00

---

## Test Cases

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-001 | Display main menu options | System started | 1. Launch the application | Main menu is displayed with options: 1. View Balance, 2. Credit Account, 3. Debit Account, 4. Exit | | | |
| TC-002 | View current account balance | System started, account balance = 1000.00 | 1. Select option "1. View Balance" from main menu | Current balance of 1000.00 is displayed to the user | | | |
| TC-003 | Credit account with valid positive amount | Account balance = 1000.00 | 1. Select option "2. Credit Account" 2. Enter amount: 500.00 | System displays "Amount credited. New balance: 001500.00" and balance is updated to 1500.00 | | | |
| TC-004 | Credit account with zero amount | Account balance = 1000.00 | 1. Select option "2. Credit Account" 2. Enter amount: 0.00 | System displays "Amount credited. New balance: 001000.00" and balance remains 1000.00 | | | |
| TC-005 | Credit account with large amount | Account balance = 1000.00 | 1. Select option "2. Credit Account" 2. Enter amount: 999999.99 | System displays "Amount credited. New balance: 1000999.99" and balance is updated correctly | | | |
| TC-006 | Debit account with valid amount (sufficient funds) | Account balance = 1000.00 | 1. Select option "3. Debit Account" 2. Enter amount: 300.00 | System displays "Amount debited. New balance: 000700.00" and balance is updated to 700.00 | | | |
| TC-007 | Debit account with exact balance amount | Account balance = 1000.00 | 1. Select option "3. Debit Account" 2. Enter amount: 1000.00 | System displays "Amount debited. New balance: 000000.00" and balance is updated to 0.00 | | | |
| TC-008 | Debit account with insufficient funds | Account balance = 500.00 | 1. Select option "3. Debit Account" 2. Enter amount: 600.00 | System displays "Insufficient funds for this debit." and balance remains 500.00 | | | |
| TC-009 | Debit account with zero amount | Account balance = 1000.00 | 1. Select option "3. Debit Account" 2. Enter amount: 0.00 | System displays "Amount debited. New balance: 001000.00" and balance remains 1000.00 | | | |
| TC-010 | Exit application | System running with any balance | 1. Select option "4. Exit" | Program displays "Exiting the program. Goodbye!" and application terminates | | | |
| TC-011 | Invalid menu selection | System at main menu | 1. Enter invalid choice: 5 | System displays "Invalid choice, please select 1-4." and returns to main menu | | | |
| TC-012 | Invalid menu selection with non-numeric input | System at main menu | 1. Enter invalid choice: "ABC" | System handles invalid input and either rejects it or converts to 0, displays error message | | | |
| TC-013 | Multiple sequential credit operations | Account balance = 1000.00 | 1. Credit 200.00 (balance = 1200.00) 2. Credit 300.00 (balance = 1500.00) 3. Credit 150.00 (balance = 1650.00) | Each credit operation succeeds, balance updates correctly to 1650.00 | | | |
| TC-014 | Multiple sequential debit operations | Account balance = 1000.00 | 1. Debit 100.00 (balance = 900.00) 2. Debit 200.00 (balance = 700.00) 3. Debit 300.00 (balance = 400.00) | Each debit operation succeeds, balance updates correctly to 400.00 | | | |
| TC-015 | Mixed credit and debit operations | Account balance = 1000.00 | 1. Credit 500.00 (balance = 1500.00) 2. Debit 300.00 (balance = 1200.00) 3. Credit 200.00 (balance = 1400.00) 4. Debit 400.00 (balance = 1000.00) | All operations succeed in sequence, final balance is 1000.00 | | | |
| TC-016 | View balance after credit operation | Account balance = 1000.00 | 1. Credit 250.00 (balance = 1250.00) 2. Select "1. View Balance" | System displays current balance as 001250.00 | | | |
| TC-017 | View balance after debit operation | Account balance = 1000.00 | 1. Debit 150.00 (balance = 850.00) 2. Select "1. View Balance" | System displays current balance as 000850.00 | | | |
| TC-018 | Debit operation with amount exceeding maximum field size | Account balance = 1000.00 | 1. Select option "3. Debit Account" 2. Enter amount exceeding PIC 9(6)V99 format | System handles overflow gracefully or rejects input | | | |
| TC-019 | Credit operation with decimal precision | Account balance = 1000.00 | 1. Credit 123.45 | System correctly handles decimal values, balance = 1123.45 | | | |
| TC-020 | Debit operation with decimal precision | Account balance = 1000.00 | 1. Debit 234.56 | System correctly handles decimal values, balance = 765.44 | | | |
| TC-021 | Debit just below balance with decimals | Account balance = 1000.50 | 1. Debit 999.50 | System allows debit, balance = 001.00 | | | |
| TC-022 | Debit just above balance with decimals | Account balance = 1000.50 | 1. Debit 1000.51 | System rejects debit with insufficient funds message | | | |
| TC-023 | Menu loop functionality | System running | 1. Select option 1 2. Return to menu 3. Select option 2 4. Return to menu 5. Select option 4 (Exit) | Each operation completes and returns to menu, except option 4 which exits | | | |
| TC-024 | Data persistence between operations | Account balance = 1000.00 | 1. Credit 500.00 (balance = 1500.00) 2. Exit to menu 3. Select different operation 4. View balance | Balance shows updated value of 1500.00, confirming persistence | | | |
| TC-025 | Boundary test: Maximum debit at balance zero | Account balance = 0.00 | 1. Debit 1.00 | System displays insufficient funds error, balance remains 0.00 | | | |
| TC-026 | Debit from zero balance | Account balance = 0.00 | 1. Debit 0.00 | System displays "Amount debited. New balance: 000000.00", balance remains 0.00 | | | |
| TC-027 | Credit to zero balance | Account balance = 0.00 | 1. Credit 500.00 | System displays "Amount credited. New balance: 000500.00", balance updated to 500.00 | | | |
| TC-028 | Negative balance prevention (debit boundary) | Account balance = 100.00 | 1. Debit 100.01 | System rejects with insufficient funds, balance remains 100.00 | | | |
| TC-029 | Maximum field value test | Account balance = 999999.99 | 1. View balance | System correctly displays 999999.99 without truncation or error | | | |
| TC-030 | Minimum field value test | Account balance = 0.00 | 1. View balance | System correctly displays 000000.00 | | | |

---

## Test Summary

**Total Test Cases:** 30

**Categories Covered:**
- **Menu Navigation & Input Validation:** TC-001, TC-011, TC-012, TC-023
- **View Balance Operations:** TC-002, TC-016, TC-017, TC-029, TC-030
- **Credit Operations:** TC-003, TC-004, TC-005, TC-013, TC-019, TC-027
- **Debit Operations:** TC-006, TC-007, TC-008, TC-009, TC-014, TC-020, TC-021, TC-022, TC-025, TC-026, TC-028
- **Exit Functionality:** TC-010
- **Complex Scenarios:** TC-015, TC-018, TC-024
- **Data Persistence & Boundary Conditions:** TC-024, TC-025, TC-026, TC-027, TC-028

---

## Notes for Node.js Implementation

When converting this COBOL application to Node.js, ensure:

1. **State Management:** Implement in-memory or persistent storage for account balance (similar to DataProgram's STORAGE-BALANCE)
2. **Input Validation:** Validate all numeric inputs and menu selections
3. **Error Handling:** Implement checks for insufficient funds before debit operations
4. **Data Types:** Use proper decimal/currency types (e.g., decimal.js or BigDecimal equivalent) to handle monetary values with precision
5. **Menu Loop:** Implement REPL or CLI interface to handle continuous menu selection
6. **API Layer:** Consider creating service layer with methods: getBalance(), creditAccount(), debitAccount()

---

## Test Execution Notes

- Tests should be executed in isolation and in sequence to verify state management
- Each test should start with known balance state
- Decimal precision (cents) should be validated in all monetary operations
- Edge cases (zero balance, maximum values) are critical for financial applications

