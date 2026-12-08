# COBOL Student Account Management System - Documentation

## Overview

This documentation provides a comprehensive guide to the COBOL-based Student Account Management System. The system handles student account operations including viewing balances, crediting accounts, and debiting accounts with built-in validation for sufficient funds.

---

## COBOL Files Documentation

### 1. **main.cob** - Main Program
**Location:** `/src/cobol/main.cob`

**Purpose:**
The main program serves as the entry point for the Student Account Management System. It provides an interactive menu-driven interface for users to access various account operations.

**Key Functions:**
- **Menu Display:** Displays a user-friendly menu with four options (1-4)
- **User Input:** Accepts user choices for different account operations
- **Operation Routing:** Routes user selections to the appropriate operation handler
- **Program Control:** Manages program flow with a continue loop until exit

**Menu Options:**
1. **View Balance (Option 1):** Displays the current account balance
2. **Credit Account (Option 2):** Adds funds to the student account
3. **Debit Account (Option 3):** Withdraws funds from the student account
4. **Exit (Option 4):** Terminates the program

**Key Business Rules:**
- Input validation ensures only choices 1-4 are accepted
- Invalid selections trigger an error message, returning to the menu
- Program continues until user explicitly selects exit (option 4)
- All account operations are delegated to the Operations program

**Data Elements:**
- `USER-CHOICE` (PIC 9): Stores the numeric menu selection (0-9)
- `CONTINUE-FLAG` (PIC X(3)): Controls the program loop (YES/NO)

---

### 2. **operations.cob** - Operations Program
**Location:** `/src/cobol/operations.cob`

**Purpose:**
Handles all account operation logic including balance inquiries, credit transactions, and debit transactions. This program acts as the transaction processor, coordinating with the DataProgram for persistent storage operations.

**Key Functions:**

#### Balance Inquiry (TOTAL)
- Retrieves the current student account balance
- Calls DataProgram with 'READ' operation
- Displays the balance to the user

#### Credit Operation (CREDIT)
- Prompts user to enter the credit amount
- Retrieves current balance from storage
- Adds the credit amount to the existing balance
- Writes the updated balance back to storage
- Displays the new balance

#### Debit Operation (DEBIT)
- Prompts user to enter the debit amount
- Retrieves current balance from storage
- **Validates sufficient funds** (critical business rule)
- If sufficient funds exist: subtracts amount and updates storage
- If insufficient funds: displays error message and prevents transaction
- Displays the new balance on successful debit

**Key Business Rules:**
- **Insufficient Funds Check:** Debit transactions are rejected if the balance is less than the requested debit amount
- **Atomic Operations:** Each transaction (read-modify-write) is handled as a complete operation
- **User Feedback:** All operations provide immediate feedback on success or failure
- **Operation Type Validation:** Operations are identified by specific 6-character codes:
  - `'TOTAL '` - Balance inquiry
  - `'CREDIT'` - Credit transaction
  - `'DEBIT '` - Debit transaction

**Data Elements:**
- `OPERATION-TYPE` (PIC X(6)): Specifies the type of operation to perform
- `AMOUNT` (PIC 9(6)V99): Stores transaction amounts (up to 999,999.99)
- `FINAL-BALANCE` (PIC 9(6)V99): Maintains the current account balance with 2 decimal places

**Interprogram Communication:**
- Receives operation type via LINKAGE SECTION
- Communicates with DataProgram using CALL statements
- Passes operation codes and balance amounts to DataProgram

---

### 3. **data.cob** - Data Program
**Location:** `/src/cobol/data.cob`

**Purpose:**
Manages persistent storage and retrieval of student account balance data. This program acts as the data access layer, providing a simple but reliable interface for reading and writing account balance information.

**Key Functions:**

#### READ Operation
- Retrieves the current balance from persistent storage (`STORAGE-BALANCE`)
- Returns the stored balance value to the calling program
- Used before balance inquiries and transaction calculations

#### WRITE Operation
- Accepts a new balance value from the calling program
- Writes (persists) the balance to storage
- Updates `STORAGE-BALANCE` with the new value
- Used after credit and debit transactions

**Key Business Rules:**
- **Single Source of Truth:** `STORAGE-BALANCE` is the authoritative source for account balances
- **Separation of Concerns:** Data storage is isolated from business logic
- **Operation Integrity:** Operations explicitly state READ or WRITE intent
- **Initial Balance:** Default account balance is initialized to $1,000.00

**Data Elements:**
- `STORAGE-BALANCE` (PIC 9(6)V99): Persistent storage of the student account balance (default: 1000.00)
- `OPERATION-TYPE` (PIC X(6)): Identifies the operation (READ/WRITE)
- `BALANCE` (PIC 9(6)V99): Exchange parameter for balance values via LINKAGE SECTION

**Data Structure:**
- Balance stored with 2 decimal places for currency representation
- Maximum balance supported: 999,999.99 (6 digits + 2 decimals)
- Initial balance: $1,000.00

---

## Program Flow Diagram

```
START (main.cob)
  │
  └─→ Display Menu
       │
       ├─→ User Input (1-4)
       │
       ├─→ EVALUATE USER-CHOICE
       │
       ├─── WHEN 1 (View Balance) ─→ CALL Operations 'TOTAL '
       │                               │
       │                               └─→ CALL DataProgram 'READ'
       │                                   │
       │                                   └─→ Return FINAL-BALANCE
       │
       ├─── WHEN 2 (Credit) ─→ CALL Operations 'CREDIT'
       │                        │
       │                        ├─→ Accept AMOUNT
       │                        ├─→ CALL DataProgram 'READ'
       │                        ├─→ ADD AMOUNT to FINAL-BALANCE
       │                        └─→ CALL DataProgram 'WRITE'
       │
       ├─── WHEN 3 (Debit) ─→ CALL Operations 'DEBIT '
       │                       │
       │                       ├─→ Accept AMOUNT
       │                       ├─→ CALL DataProgram 'READ'
       │                       ├─→ IF BALANCE >= AMOUNT
       │                       │   ├─→ SUBTRACT from FINAL-BALANCE
       │                       │   └─→ CALL DataProgram 'WRITE'
       │                       │
       │                       └─→ ELSE Display "Insufficient Funds"
       │
       └─── WHEN 4 (Exit) ─→ Set CONTINUE-FLAG = 'NO' ─→ STOP RUN
```

---

## Technical Specifications

### Data Types
- **Numeric:** PIC 9(6)V99 for balances and amounts (supports up to 999,999.99)
- **Alphanumeric:** PIC X(6) for operation type codes and control flags
- **Control Flags:** PIC X(3) for 'YES'/'NO' values

### Interprogram Communication
- Uses **CALL statement** for invoking subprograms
- Uses **LINKAGE SECTION** for parameter passing
- Uses **GOBACK** for returning control to calling program

### Operation Codes
| Code | Operation | Purpose |
|------|-----------|---------|
| `READ` | Read Balance | Retrieve current balance from storage |
| `WRITE` | Write Balance | Persist updated balance to storage |
| `TOTAL ` | Total Balance | Display account balance |
| `CREDIT` | Credit Account | Add funds to account |
| `DEBIT ` | Debit Account | Withdraw funds from account |

---

## Business Rules Summary

1. **Initial Balance:** Every student account starts with $1,000.00
2. **Balance Validation:** Debit transactions are only processed if sufficient funds are available
3. **Precision:** All monetary amounts are tracked to the nearest cent (2 decimal places)
4. **Menu Loop:** The system continues to process user selections until explicitly exiting
5. **Error Handling:** Invalid menu selections prompt the user to try again
6. **Insufficient Funds:** Debit operations fail gracefully with an informative message
7. **Immediate Feedback:** All transactions provide immediate confirmation or error messages

---

## Usage Guide

### Starting the Program
Execute the main COBOL program to start the Account Management System. The system will display the main menu.

### Viewing Balance
1. Select option **1** from the main menu
2. The system retrieves and displays your current balance

### Crediting an Account
1. Select option **2** from the main menu
2. Enter the amount to credit (e.g., 100.00)
3. The system processes the credit and displays the new balance

### Debiting an Account
1. Select option **3** from the main menu
2. Enter the amount to debit (e.g., 50.00)
3. If sufficient funds exist, the debit is processed and new balance is displayed
4. If insufficient funds, an error message is displayed

### Exiting the Program
1. Select option **4** from the main menu
2. The program displays a goodbye message and terminates

---

## Future Enhancement Considerations

- **Transaction History:** Add logging of all account transactions
- **Account Validation:** Implement account ID validation for multi-student systems
- **Interest Calculation:** Add automatic interest accrual features
- **Backup Procedures:** Implement data backup mechanisms for financial integrity
- **Audit Trail:** Create detailed audit logs for compliance and security
- **Multi-Account Support:** Extend to handle multiple student accounts
- **Report Generation:** Add account statement and summary report capabilities

---

## Notes

- The system uses fixed-point arithmetic for financial calculations to ensure precision
- All programs follow standard COBOL structured programming practices
- The layered architecture (main → operations → data) provides clear separation of concerns
- Current implementation is single-threaded and processes operations sequentially

---

## Sequence Diagrams - Data Flow

### Complete Application Flow (All Operations)

```mermaid
sequenceDiagram
    actor User
    participant Main as main.cob<br/>(MainProgram)
    participant Ops as operations.cob<br/>(Operations)
    participant Data as data.cob<br/>(DataProgram)
    participant Storage as Account<br/>Storage

    User->>Main: Start Program
    
    loop Menu Loop (Until Exit)
        Main->>User: Display Menu Options
        User->>Main: Select Option (1-4)
        
        alt Option 1: View Balance
            Main->>Ops: CALL 'Operations' 'TOTAL '
            Ops->>Data: CALL 'DataProgram' 'READ'
            Data->>Storage: Retrieve STORAGE-BALANCE
            Storage-->>Data: Return Balance
            Data-->>Ops: Return Balance in FINAL-BALANCE
            Ops->>User: Display "Current balance: X.XX"
            Ops-->>Main: GOBACK
            
        else Option 2: Credit Account
            Main->>Ops: CALL 'Operations' 'CREDIT'
            Ops->>User: Prompt "Enter credit amount: "
            User->>Ops: Enter Amount
            Ops->>Data: CALL 'DataProgram' 'READ'
            Data->>Storage: Retrieve STORAGE-BALANCE
            Storage-->>Data: Return Balance
            Data-->>Ops: Return Balance in FINAL-BALANCE
            Ops->>Ops: ADD Amount TO FINAL-BALANCE
            Ops->>Data: CALL 'DataProgram' 'WRITE'
            Data->>Storage: Update STORAGE-BALANCE with new value
            Storage-->>Data: Confirm Write
            Data-->>Ops: GOBACK
            Ops->>User: Display "Amount credited. New balance: X.XX"
            Ops-->>Main: GOBACK
            
        else Option 3: Debit Account
            Main->>Ops: CALL 'Operations' 'DEBIT '
            Ops->>User: Prompt "Enter debit amount: "
            User->>Ops: Enter Amount
            Ops->>Data: CALL 'DataProgram' 'READ'
            Data->>Storage: Retrieve STORAGE-BALANCE
            Storage-->>Data: Return Balance
            Data-->>Ops: Return Balance in FINAL-BALANCE
            
            alt Sufficient Funds (Balance >= Amount)
                Ops->>Ops: SUBTRACT Amount FROM FINAL-BALANCE
                Ops->>Data: CALL 'DataProgram' 'WRITE'
                Data->>Storage: Update STORAGE-BALANCE with new value
                Storage-->>Data: Confirm Write
                Data-->>Ops: GOBACK
                Ops->>User: Display "Amount debited. New balance: X.XX"
            else Insufficient Funds
                Ops->>User: Display "Insufficient funds for this debit."
            end
            Ops-->>Main: GOBACK
            
        else Option 4: Exit
            Main->>Main: Set CONTINUE-FLAG = 'NO'
            Main->>User: Display "Exiting the program. Goodbye!"
            Main->>Main: STOP RUN
        end
    end
```

### Detailed: View Balance Operation (Option 1)

```mermaid
sequenceDiagram
    participant User
    participant Main as main.cob
    participant Ops as operations.cob
    participant Data as data.cob
    participant Storage as Storage<br/>STORAGE-BALANCE

    User->>Main: Select Option 1
    Main->>Ops: CALL Operations USING 'TOTAL '
    activate Ops
    Ops->>Ops: MOVE 'TOTAL ' TO OPERATION-TYPE
    Ops->>Data: CALL DataProgram USING 'READ', FINAL-BALANCE
    activate Data
    Data->>Data: MOVE 'READ' TO OPERATION-TYPE
    Data->>Storage: Access STORAGE-BALANCE
    activate Storage
    Storage-->>Data: Return current balance value
    deactivate Storage
    Data->>Data: MOVE STORAGE-BALANCE TO FINAL-BALANCE
    Data-->>Ops: GOBACK with FINAL-BALANCE populated
    deactivate Data
    Ops->>Ops: (Balance value now in FINAL-BALANCE)
    Ops->>User: DISPLAY "Current balance: " + FINAL-BALANCE
    Ops-->>Main: GOBACK
    deactivate Ops
    Main->>Main: Return to menu loop
```

### Detailed: Credit Account Operation (Option 2)

```mermaid
sequenceDiagram
    participant User
    participant Main as main.cob
    participant Ops as operations.cob
    participant Data as data.cob
    participant Storage as Storage<br/>STORAGE-BALANCE

    User->>Main: Select Option 2 (Credit)
    Main->>Ops: CALL Operations USING 'CREDIT'
    activate Ops
    Ops->>Ops: MOVE 'CREDIT' TO OPERATION-TYPE
    Ops->>User: DISPLAY "Enter credit amount: "
    User->>Ops: ACCEPT AMOUNT (e.g., 100.00)
    
    Note over Ops: Read Current Balance
    Ops->>Data: CALL DataProgram USING 'READ', FINAL-BALANCE
    activate Data
    Data->>Storage: Retrieve STORAGE-BALANCE
    Storage-->>Data: Return balance
    Data->>Data: MOVE STORAGE-BALANCE TO FINAL-BALANCE
    Data-->>Ops: GOBACK
    deactivate Data
    
    Note over Ops: Calculate New Balance
    Ops->>Ops: ADD AMOUNT TO FINAL-BALANCE
    
    Note over Ops: Write Updated Balance
    Ops->>Data: CALL DataProgram USING 'WRITE', FINAL-BALANCE
    activate Data
    Data->>Data: MOVE FINAL-BALANCE TO STORAGE-BALANCE
    Data->>Storage: Update persistent storage
    Storage-->>Data: Confirm update
    Data-->>Ops: GOBACK
    deactivate Data
    
    Ops->>User: DISPLAY "Amount credited. New balance: " + FINAL-BALANCE
    Ops-->>Main: GOBACK
    deactivate Ops
    Main->>Main: Return to menu loop
```

### Detailed: Debit Account with Validation (Option 3)

```mermaid
sequenceDiagram
    participant User
    participant Main as main.cob
    participant Ops as operations.cob
    participant Data as data.cob
    participant Storage as Storage<br/>STORAGE-BALANCE

    User->>Main: Select Option 3 (Debit)
    Main->>Ops: CALL Operations USING 'DEBIT '
    activate Ops
    Ops->>Ops: MOVE 'DEBIT ' TO OPERATION-TYPE
    Ops->>User: DISPLAY "Enter debit amount: "
    User->>Ops: ACCEPT AMOUNT (e.g., 50.00)
    
    Note over Ops: Read Current Balance
    Ops->>Data: CALL DataProgram USING 'READ', FINAL-BALANCE
    activate Data
    Data->>Storage: Retrieve STORAGE-BALANCE
    Storage-->>Data: Return balance
    Data->>Data: MOVE STORAGE-BALANCE TO FINAL-BALANCE
    Data-->>Ops: GOBACK
    deactivate Data
    
    Note over Ops: Validate Sufficient Funds
    alt FINAL-BALANCE >= AMOUNT
        Ops->>Ops: SUBTRACT AMOUNT FROM FINAL-BALANCE
        
        Note over Ops: Write Updated Balance
        Ops->>Data: CALL DataProgram USING 'WRITE', FINAL-BALANCE
        activate Data
        Data->>Data: MOVE FINAL-BALANCE TO STORAGE-BALANCE
        Data->>Storage: Update persistent storage
        Storage-->>Data: Confirm update
        Data-->>Ops: GOBACK
        deactivate Data
        
        Ops->>User: DISPLAY "Amount debited. New balance: " + FINAL-BALANCE
        
    else FINAL-BALANCE < AMOUNT
        Ops->>User: DISPLAY "Insufficient funds for this debit."
        Note over Ops: Transaction REJECTED<br/>Balance NOT updated
    end
    
    Ops-->>Main: GOBACK
    deactivate Ops
    Main->>Main: Return to menu loop
```

### Data Model & Storage

```mermaid
graph TD
    Main["<b>main.cob</b><br/>(MainProgram)<br/>---<br/>USER-CHOICE: PIC 9<br/>CONTINUE-FLAG: PIC X(3)"]
    
    Ops["<b>operations.cob</b><br/>(Operations)<br/>---<br/>OPERATION-TYPE: PIC X(6)<br/>AMOUNT: PIC 9(6)V99<br/>FINAL-BALANCE: PIC 9(6)V99"]
    
    Data["<b>data.cob</b><br/>(DataProgram)<br/>---<br/>OPERATION-TYPE: PIC X(6)<br/>BALANCE: PIC 9(6)V99<br/>STORAGE-BALANCE: PIC 9(6)V99"]
    
    Storage["<b>Account Storage</b><br/>---<br/>STORAGE-BALANCE: $1,000.00<br/>(Persistent)<br/>Range: $0.00 - $999,999.99"]
    
    Main -->|CALL 'TOTAL '<br/>CALL 'CREDIT'<br/>CALL 'DEBIT '| Ops
    Ops -->|CALL 'READ'/'WRITE'<br/>Pass AMOUNT & BALANCE| Data
    Data -->|Read/Write<br/>STORAGE-BALANCE| Storage
    
    style Main fill:#e1f5ff
    style Ops fill:#f3e5f5
    style Data fill:#e8f5e9
    style Storage fill:#fff3e0
```
