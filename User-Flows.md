# 5. User Flows - EasySplit

This document outlines the user interaction flows for the three most critical features of the EasySplit MVP. These flows represent the **Setup**, the **Action**, and the **Result** — the complete lifecycle of a shared expense.

---

## 1. Create Group & Add Members (Feature 3.1)

**Type:** The Setup  
**Description:** This is the entry point. A user cannot use the app without first establishing a context (the group).
<p align="center">
<img src="https://github.com/user-attachments/assets/2734931f-9f1a-463f-b91a-4ac4c0307d60" width="400"/>
</p>

### Step-by-Step Interaction

1. **Initiate:** The user opens the app and taps the primary "Create Group" button.  
2. **Define:** The user names the group (e.g., "Ski Trip") and selects a category (optional).  
3. **Populate:** The user adds members. In an MVP, this is usually done by selecting contacts or typing names manually.  
4. **Confirm:** The user reviews the list and hits "Create."  
5. **Success:** The system initializes the database entry, and the user is dropped directly into the empty Group Dashboard, ready to add expenses.

---

## 2. Add Expense & Equal Split (Feature 3.2)

**Type:** The Action  
**Description:** This is the most frequent action. The flow must be frictionless to encourage users to log expenses immediately.


<p align="center">
  <img src="https://github.com/user-attachments/assets/60905415-9b65-44e6-9c85-8dd0eca6d5d8" width="400"/>
</p>


### Step-by-Step Interaction

1. **Trigger:** Inside the group, the user taps the prominent "Add Expense" (+ button).  
2. **Input:** The user types the cost (e.g., "$100") and what it was for (e.g., "Grocery Run").  
3. **Payer Selection:** The app defaults to "You paid," but the user can change this if they are logging it on behalf of someone else.  
4. **Split Logic:** The app defaults to "Split Equally" among all group members. The user can uncheck members who didn't participate.  
5. **Validation:** The system divides the amount by the number of selected participants.  
6. **Commit:** The user saves the expense, triggering the backend debt calculation.

---

## 3. Debt Summary View (Feature 3.4)

**Type:** The Result  
**Description:** This provides the "truth" of the application. It translates raw data into actionable insights (who owes whom).

<p align="center">
  <img src="https://github.com/user-attachments/assets/a4480ed4-42a1-4678-9503-68ecc9a188c2" width="400"/>
</p>



### Step-by-Step Interaction

1. **Navigation:** The user navigates from the "Activity" tab to the "Balances" tab.
2. **Overview:** The system displays a high-level summary of all group members alongside their calculated net balances (e.g., Alice: +$50, Bob: -$50).  
3. **Drill Down:** The user selects (taps on) a specific member's profile to view their detailed debt breakdown.  
4. **Clarity:** The system presents the simplified debt relationships, explicitly stating who owes whom and the exact amount (e.g., "Bob owes Alice $25"). 
5. **Resolution (External):** The user utilizes this presented information to settle debts manually outside the application (e.g., via bank transfer or cash).

---
