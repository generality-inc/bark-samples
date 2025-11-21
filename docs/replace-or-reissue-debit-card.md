# Replace or Reissue Debit Card SOP

## Step 1: Identification of Debit Card (Action)

**Description:**
Read the article about debit cards @[DOC: Debit Card] . Identify the card in the User’s account. The User will input the last four digits, CVV, and the card’s expiration date in the format MM/YY. With this information, find the “Card ID” in the core. Allow up to three attempts to identify the card, giving the User a chance to retry.

**Script:**
“Could you please input the last four digits of the debit card you currently have, the expiration date (two digits for the month and two digits for the year), and the CVV as printed on your card?”

**Options:**

- **Card Identified**: go to step 3
- **No Card Identified**: go to step 2

## Step 2: Card Not Identified (Solution)

**Description:**
Cannot continue due to failure to identify the card. Place a 30-minute cooldown timer for the User asking the same question.

**Script:**
“Unfortunately, we were not able to identify the card on file. For the security of your account, we need to ask you to contact us later today.”

## Step 3: Is the card in transit? (Action)

**Description:**
Check in the banking core if there is a card reissued or replaced that is in transit (shipped but not delivered).

**Options:**

- **Card in Transit**: go to step 4
- **No Card in Transit**: go to step 6

## Step 4: Card in Transit Claimed Not Received (Action)

**Description:**
Check if the user reported about this specific reissued card not being received before.

**Options:**

- **First Time**: go to step 5
- **User Reported Not Delivered Before**: go to step 7
  - SET **[Reason For Replacement] = Card Not Delivered**

## Step 5: Waiting Time (Solution)

**Description:**
Query the banking core and retrieve the arrival date quoted by the shipper.

**Script:**
Educate the User on reasonable waiting time, confirming that a card is expected to arrive on the quoted date of arrival.

## Step 6: Card Replacement (Action)

**Description:**
Find out why the user wants a new debit card.

**Script:**
“I understand that you need a new debit card. Could you please explain why you need a new one?”

**Options:**

- **Card Expired**: go to step 7
  - SET **[Reason For Replacement] = Card Expired**
- **Card Lost or Misplaced**: go to step 7
  - SET **[Reason For Replacement] = Card Lost or Misplaced**
- **Card Stolen**: go to step 7
  - SET **[Reason For Replacement] = Card Stolen**
- **Card Compromised**: go to step 7
  - SET **[Reason For Replacement] = Card Compromised (Unauthorized Charges)**
- **Card Not Working**: go to step 7
  - SET **[Reason For Replacement] = Card Not Working**
- **Card Damaged or Defective**: go to step 7
  - SET **[Reason For Replacement] = Card Damaged or Defective**

## Step 7: Confirm Delivery Address (Action)

**Description:**
Check the user's residential and mailing addresses in the bank system. Ask the address they want the replacement card to be delivered to. If the user provides an address that is not in the address list of the user in bank system, guide the user through change of address.

**Script:**
Ask the user the address they want the card get delivered to. You should ask for the full street address, city, state, and zip code.

**Options:**

- **User selected existing address for delivery**: go to step 8
- **User provided a new address for delivery**: go to step 11

## Step 8: Check Card Replacement Reason (Condition)

**Conditions:**

- **Card Expired**: go to step 12
  - CHECK **[Reason For Replacement] == Card Expired**
- **Card Lost or Misplaced**: go to step 13
  - CHECK **[Reason For Replacement] == Card Lost or Misplaced**
- **Card Stolen**: go to step 13
  - CHECK **[Reason For Replacement] == Card Stolen**
- **Card Compromised**: go to step 13
  - CHECK **[Reason For Replacement] == Card Compromised**
- **Card Not Working**: go to step 12
  - CHECK **[Reason For Replacement] == Card Not Working**
- **Card Damaged or Defective**: go to step 12
  - CHECK **[Reason For Replacement] == Card Damaged or Defective**
- **Card Not Delivered**: go to step 12
  - CHECK **[Reason For Replacement] == Card Not Delivered**

## Step 11: Change Address (Action)

**Description:**
Update the user's address in the bank system.

**Script:**
Tell the user that the delivery address they provided is not in their address list. Confirm the delivery address they provided, and inform the user that you will make the change of address in the bank system and use this address for the delivery of the replacement card.

**Options:**

- **Continue**: go to step 8

## Step 12: Reissue Card (Solution)

**Description:**
Process a reissue of the card in the banking core and confirm to the User the expected time for receiving the new card.

**Script:**
Educate the User on the reissue process and the timeframe for receiving the reissued card.

## Step 13: Check for Unauthorized Charges (Action)

**Description:**
Find the last 5 completed transactions user had with this card, and ask the user one by one if these transactions are authorized.

**Options:**

- **No Unauthorized Charges**: go to step 14
- **Unauthorized Charges Present**: go to step 15

## Step 14: Card Replaced Confirmation (Solution)

**Description:**
Initiate the replace card process.

**Script:**
Confirm that a new card has been ordered and the expected time for its arrival. Educate the User on the features of the card.

## Step 15: Replace Card and Initiate Charges Dispute SOP (Link)

**Description:**
Initiate the Replace Card Process and then continue with the Debit Card Disputed Charges SOP

**Linked SOP:**
Debit Card- Charge Dispute
