# 4. Minimum Viable Product (MVP) – EasySplit
## 1. MVP Objective

The goal of the first release is to solve the core problem:

>People struggle to manage shared expenses manually, leading to calculation errors, confusion, and disputes.

The MVP focuses only on the essential features required to:

- Record shared expenses
- Automatically calculate debts
- Provide transparency within a group

Advanced features (statistics, payment integration, analytics, etc.) will be implemented after validating the core functionality.

## 2. Feature Prioritization – Impact–Effort Matrix

We prioritized features using the Impact–Effort Matrix:

| Feature                    | Impact            | Effort    | Priority  |
| -------------------------- | ----------------- | --------- | --------- |
| Create Group & Add Members | High              | Low       | High      |
| Add Expense (Equal Split)  | Very High         | Medium    | Very High |
| Automatic Debt Calculation | Very High         | Medium    | Very High |
| View Debt Summary          | High              | Low       | High      |
| Expense History            | High              | Medium    | High      |
| Custom Split               | Medium            | High      | Post-MVP  |
| Analytics / Charts         | Medium            | High      | Post-MVP  |
| Online Payment Integration | Low (early stage) | Very High | Not MVP   |

## 3. Core MVP Features

### 3.1 Create Group & Add Members

**Description**

Users can:

- Create a group (e.g., Trip, Roommates, Project Team)
- Add members to the group

**Justification**

This is the foundation of the application.
Without groups and members, shared expense management is impossible.

**Impact**

High – Enables all other features.

**Effort**

Low – Basic CRUD operations.

### 3.2 Add Expense (Equal Split)

**Description**

Users can:

- Enter expense amount
- Select the payer
- Select participating members
- Automatically split equally among selected members

**Justification**

This directly solves the main pain point:
Manual calculation is error-prone and time-consuming.

**Impact**

Very High – Core user action.

**Effort**

Medium – Requires calculation logic and data validation.

### 3.3 Automatic Debt Calculation (Core Logic)

**Description**

The system automatically:

- Calculates who owes whom
- Updates balances in real-time
- Recalculates when new expenses are added

**Justification**

This is the key value proposition of EasySplit.
It eliminates confusion and reduces conflicts in group payments.

**Impact**

Very High – Core differentiator.

**Effort**

Medium – Requires backend logic for balance tracking.

### 3.4 Debt Summary View

**Description**

Provide a clear summary screen showing:
- Total group spending
- Each member’s balance
- Who owes whom and how much

**Justification**

Users need a centralized and transparent overview.
This replaces scattered chat messages and manual notes.

**Impact**

High – Improves clarity and usability.

**Effort**

Low – Mainly UI + data aggregation.

### 3.5 Expense History

**Description**

Display:

- List of all expenses
- Date and time
- Payer
- Amount
- Participants

**Justification**

Prevents loss of information.
Allows easy review during final settlement.

**Impact**

High – Ensures transparency and accountability.

**Effort**

Medium – Requires structured data storage.

### 4. Features Excluded from MVP

The following features are intentionally excluded from the first release:

- Custom split with percentage or manual input
- Charts and analytics dashboard
- Online payment integration (banking / e-wallet)
- Export to Excel/PDF
- In-app chat
- Advanced notifications

Reason for Exclusion

- Higher development effort
- Not critical to validate the core value proposition
- Can be added incrementally after user feedback

### 5. MVP Scope Summary

The MVP of EasySplit includes:

- Group creation and member management
- Expense creation (equal split)
- Automatic debt calculation
- Debt summary view
- Expense history tracking

This scope ensures:

- The core problem is fully addressed
- Development time is controlled
- The product is demo-ready
- The system is scalable for future enhancements