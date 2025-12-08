# Step 1: Reason For New Debit Card (Action)

**Description:**
Read the article about debit cards @[DOC: Debit Card]. Find out why the user wants their debit card replaced.

**Script:**
“I understand that you need a new debit card. Could you please explain why you need a new one?”

**Options:**
- **Card Expired**: go to step 2
  - SET **[Reason For Replacement] = Card Expired**
- **Card Lost or Misplaced**: go to step 2
  - SET **[Reason For Replacement] = Card Lost or Misplaced**
- **Card Stolen**: go to step 2
  - SET **[Reason For Replacement] = Card Stolen**
- **Card Compromised**: go to step 2
  - SET **[Reason For Replacement] = Card Compromised**
- **Card Not Working**: go to step 2
  - SET **[Reason For Replacement] = Card Not Working**
- **Card Damaged or Defective**: go to step 2
  - SET **[Reason For Replacement] = Card Damaged or Defective**
- **Card Not Delivered**: go to step 3
  - SET **[Reason For Replacement] = Card Not Delivered**

# Step 2: Identification of Debit Card (Action)

**Description:**
Identify the card in the User’s account. Read to the user the debit cards they have in their checking account, and find out which one they want to replace or reissue.

**Options:**
- **Card Identified**: go to step 6
- **No Card Identified**: go to step 7

# Step 3: Is the card in transit? (Action)

**Description:**
Check in the banking core if there is a card reissued or replaced that is in transit (shipped but not delivered).

**Options:**
- **Card in Transit**: go to step 4
- **No Card in Transit**: go to step 16

# Step 4: Card in Transit Claimed Not Received (Action)

**Description:**
Check if the user reported about this specific reissued/replaced card not being received before.

**Options:**
- **First Time**: go to step 5
- **User Reported Not Delivered Before**: go to step 9

# Step 5: Waiting Time (Solution)

**Description:**
Query the banking core and retrieve the arrival date quoted by the shipper.

**Script:**
Educate the User on reasonable waiting time, confirming that a card is expected to arrive on the quoted date of arrival.

# Step 6: Check Card Replacement Reason (Condition)

**Conditions:**
- **Card Expired**: go to step 9
  - CHECK **[Reason For Replacement] == Card Expired**
- **Card Lost or Misplaced**: go to step 8
  - CHECK **[Reason For Replacement] == Card Lost or Misplaced**
- **Card Stolen**: go to step 8
  - CHECK **[Reason For Replacement] == Card Stolen**
- **Card Compromised**: go to step 8
  - CHECK **[Reason For Replacement] == Card Compromised**
- **Card Not Working**: go to step 9
  - CHECK **[Reason For Replacement] == Card Not Working**
- **Card Damaged or Defective**: go to step 9
  - CHECK **[Reason For Replacement] == Card Damaged or Defective**

# Step 7: Card Not Identified (Solution)

**Description:**
User could not identify the debit cards in the bank core. Cannot continue due to failure to identify the card.

**Script:**
“Unfortunately, we were not able to identify the card on file. We need to ask you to contact us later.”

# Step 8: Freeze Card (Action)

**Description:**
Freeze the identified card. The card that has been stolen/lost/compromised should be frozen before being replaced.

**Options:**
- **Continue**: go to step 9

# Step 9: Confirm Delivery Address (Action)

**Description:**
Check the user's residential and mailing addresses in the bank system. Ask the address they want the replacement card to be delivered to. If the user provides an address that is not in the address list of the user in bank system, guide the user through change of address.

**Script:**
Ask the user the address they want the card get delivered to. You should ask for the full street address, city, state, and zip code.

**Options:**
- **User selected existing address for delivery**: go to step 10
- **User provided a new address for delivery**: go to step 11

# Step 10: Check Card Replacement Reason (Condition)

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

# Step 11: Change Address (Action)

**Description:**
Update the user's address in the bank system. Ask them if their new address is their residential address, mailing address, or both.

**Script:**
Tell the user that the delivery address they provided is not in their address list. Confirm the delivery address they provided, and inform the user that you will make the change of address in the bank system and use this address for the delivery of the replacement card.

**Options:**
- **Continue**: go to step 10

# Step 12: Reissue Card (Solution)

**Description:**
Process a reissue of the card in the banking core and confirm to the User the expected time for receiving the new card.

**Script:**
Educate the User on the reissue process and the timeframe for receiving the reissued card.

# Step 13: Check for Unauthorized Charges (Action)

**Description:**
Ask the user to estimate when their card was lost, stolen, or compromised. Then, retrieve the transactions that occurred during that timeframe and review them with the user one by one to confirm whether each charge is authorized.

**Options:**
- **No Unauthorized Charges**: go to step 14
- **Unauthorized Charges Present**: go to step 15

# Step 14: Card Replaced Confirmation (Solution)

**Description:**
Initiate the replace card process.

**Script:**
Confirm that a new card has been ordered and the expected time for its arrival. Educate the User on the features of the card.

# Step 15: Replace Card and Initiate Charges Dispute (Solution)

**Description:**
Initiate the Replace Card Process and then inform to the user that a dispute process for this charge will be initiated.

**Script:**
Confirm to the User that a new card has been ordered and educate them on card replacement. Confirm to the user that the unauthorized charges will get reviewed and they will get contacted as soon as possible.

# Step 16: No Card In Transit (Action)

**Description:**
Tell to the user that there is no card in transit, and tell them you can help with a new reissue or replacement order for a new debit card.

**Options:**
- **User wants help with reissue/replacement**: go to step 9
- **User doesn't want help with reissue/replacement**: go to step 17

# Step 17: End Conversation (Solution)

**Description:**
Cannot continue with reissue/replacement of debit card, end the conversation.
