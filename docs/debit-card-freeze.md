# Step 1: Reason for Freeze (Action)

**Description:**
Read the article about @[DOC: Debit Card]. You need to understand why the User requires a freeze on the card.
The User can request a freeze at any time, and the main reasons are:
- Temporary voluntary freeze for no specific reason
- Travel, wanting to block the card when it will not be used
- The card is lost or misplaced
- The card has unrecognized transactions

**Script:**
Ask the User for the reason for the freeze and identify the intent. The User may request a freeze at any time.

**Options:**
- **Temporary Voluntary Freeze**: go to step 2
  - SET **[Reason for Freeze] = Temporary Voluntary Freeze**
- **Travel**: go to step 2
  - SET **[Reason for Freeze] = Travel**
- **Unrecognized Transactions **: go to step 2
  - SET **[Reason for Freeze] = Unrecognized Transactions**
- **Lost**: go to step 9
  - SET **[Reason for Freeze] = Lost**

# Step 2: Identify Card (Action)

**Description:**
Read the article @[DOC: Debit Card]. Read to the user the debit cards they have in their checking account, and find out which one they want to freeze.

**Options:**
- **Card Identified**: go to step 3
- **No Card Identified**: go to step 8

# Step 3: Debit Card Status (Action)

**Description:**
Determine the status of the card in the bank system.

**Options:**
- **Card Closed**: go to step 4
- **Card Frozen**: go to step 4
- **Card Active**: go to step 5

# Step 4: No Need to Freeze (Solution)

**Description:**
After identifying the card and verifying that it is either in a frozen or closed status, confirm to the User that a freeze is not necessary.

**Script:**
Confirm to the User that no freeze is necessary since the card is already in a status that doesn’t require freezing, and confirm the correct status.

# Step 5: Reason for Freeze (Condition)

**Conditions:**
- **Temporary Voluntary Freeze**: go to step 6
  - CHECK **[Reason for Freeze] == Temporary Voluntary Freeze**
- **Travel**: go to step 6
  - CHECK **[Reason for Freeze] == Travel**
- **Unrecognized Transactions **: go to step 7
  - CHECK **[Reason for Freeze] == Unrecognized Transactions**

# Step 6: Confirm Freeze (Solution)

**Description:**
In the banking core, confirm the freeze of the card.

**Script:**
Confirm to the User that the card is now frozen and can be reactivated with a simple request.

# Step 7: Unrecognized Transaction (Solution)

**Description:**
Freeze the card and tell the user that you will initiate the charge dispute process and you will get back to the user as soon as possible.

**Script:**
"I’ve gone ahead and frozen your card, and I’ve also initiated the charge dispute process. We’ll get back to you as soon as possible with an update."

# Step 8: No Card Found (Solution)

**Description:**
Since the card cannot be identified, this will be the end of the interaction.

**Script:**
Confirm to the User that it is not possible to identify the card at the moment. Ask if it is possible to continue with another question.

# Step 8: No Card Found (Solution)

**Description:**
Since the card cannot be identified, this will be the end of the interaction.

**Script:**
Confirm to the User that it is not possible to identify the card at the moment. Ask if it is possible to continue with another question.

# Step 9: Freeze or Replace (Action)

**Description:**
Confirm if the User prefers a new card or wants to wait.

**Script:**
Ask the User if they would prefer to try locating the card before freezing it, or to proceed with replacing the card. If the User opts to replace the card, confirm to them that you will start this process.

**Options:**
- **User wants to try locating the card before freezing**: go to step 6
- **User wants to proceed with replacing the card**: go to step 10

# Step 10: Replace Card (Link)

**Description:**
Initiate the SOP to replace the card with the context reason: Lost and Prefer to replace card.

**Linked SOP:**
Replace or Reissue Debit Card
