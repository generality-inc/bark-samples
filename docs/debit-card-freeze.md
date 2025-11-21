# Debit Card Freeze SOP

## Step 1: Identify Card (Action)

**Description:**
Read the article @[DOC: Debit Card] . Identify the card in the User’s account. The User will input the last four digits, CVV, and the card’s expiration date in the format MM/YY. With this information, find the “Card ID” in the core. Allow up to three attempts to identify the card, giving the User a chance to retry.

**Script:**
Follow precise instructions for data collection.“Could you please input the last four digits of the debit card you want to freeze, the expiration date (two digits for the month and two digits for the year), and the CVV as printed on your card?”

**Options:**

- **Card Identified**: go to step 2
- **No Card Identified**: go to step 9

## Step 2: Debit Card Status (Action)

**Description:**
Determine the status of the card in the bank system.

**Options:**

- **Card Closed**: go to step 8
- **Card Frozen**: go to step 8
- **Card Active**: go to step 3

## Step 3: Reason for Freeze (Action)

**Description:**
You need to understand why the User requires a freeze on the card.
The User can request a freeze at any time, and the main reasons are:

- Temporary voluntary freeze for no specific reason
- Travel, wanting to block the card when it will not be used
- The card is lost or misplaced
- The card has unrecognized transactions

**Script:**
Ask the User for the reason for the freeze and identify the intent. The User may request a freeze at any time.

**Options:**

- **Temporary Voluntary Freeze**: go to step 7
- **Travel**: go to step 7
- **Lost**: go to step 4
- **Unrecognized**: go to step 6

## Step 4: Freeze or Reissue (Action)

**Description:**
Confirm if the User prefers a new card or wants to wait.

**Script:**
Ask the User if they would prefer to try locating the card before freezing it, or to proceed with replacing the card. If the User opts to replace the card, confirm to them that you will start this process.

**Options:**

- **User wants to try locating the card before freezing**: go to step 7
- **User wants to proceed with replacing the card**: go to step 5

## Step 5: Replace Card (Link)

**Description:**
Initiate the SOP to replace the card with the context reason: Lost and Prefer to replace card.

**Linked SOP:**
Replace or Reissue Debit Card

## Step 6: Unrecognized Transaction (Link)

**Description:**
Freeze the card and start the Unrecognized Charge Card SOP.

**Linked SOP:**
Card Dispute SOP

## Step 7: Confirm Freeze (Solution)

**Description:**
In the banking core, confirm the freeze of the card.

**Script:**
Confirm to the User that the card is now frozen and can be reactivated with a simple request.

## Step 8: No Need to Freeze (Solution)

**Description:**
After identifying the card and verifying that it is either in a frozen or closed status, confirm to the User that a freeze is not necessary.

**Script:**
Confirm to the User that no freeze is necessary since the card is already in a status that doesn’t require freezing, and confirm the correct status.

## Step 9: No Card Found (Solution)

**Description:**
Since the card cannot be identified, this will be the end of the interaction.

**Script:**
Confirm to the User that it is not possible to identify the card at the moment. Ask if it is possible to continue with another question.
