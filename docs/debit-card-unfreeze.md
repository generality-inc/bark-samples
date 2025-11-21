# Debit Card Unfreeze SOP

## Step 1: Identify Card (Action)

**Description:**
Read the article @[DOC: Debit Card] . Identify the card in the User’s account. The User will input the last four digits, CVV, and the card’s expiration date in the format MM/YY. With this information, find the “Card ID” in the core. Allow up to three attempts to identify the card, giving the User a chance to retry.

**Script:**
Follow precise instructions for data collection.“Could you please input the last four digits of the debit card you want to unfreeze, the expiration date (two digits for the month and two digits for the year), and the CVV as printed on your card?”

**Options:**

- **No Card Identified**: go to step 5
- **Card Identified**: go to step 2

## Step 2: Debit Card Status (Action)

**Description:**
Determine the status of the card in the banking core and record it as a variable.

**Options:**

- **Card Closed**: go to step 3
- **Card Frozen**: go to step 4
- **Card Active**: go to step 3

## Step 3: No Need to Unfreeze (Solution)

**Description:**
After identifying the card and verifying that its status is either open or closed, confirm to the User that an unfreeze is not necessary.

**Script:**
Confirm to the User that unfreeze is not necessary because the card is already in a status that does not require freezing, and confirm the correct status.

## Step 4: Unfreeze Card (Solution)

**Description:**
Remove the temporary freeze on the card on the core and communicate it to the Visa circuit.

**Script:**
Confirm to User that the card is currently unfrozen and can be used right away.

## Step 5: No Card Found (Solution)

**Description:**
Since the card cannot be identified, this will be the end of the interaction.

**Script:**
Confirm to the User that, at the moment, it is not possible to identify the card. Ask if it is possible to continue with another question.
