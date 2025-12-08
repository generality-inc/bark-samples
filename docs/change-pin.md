# Step 1: Identify Card (Action)

**Description:**
Read the article @[DOC: Debit Card] . Identify the card in the User’s account. The User will input the last four digits, CVV, and the card’s expiration date in the format MM/YY. With this information, find the “Card ID” in the core. Allow up to three attempts to identify the card, giving the User a chance to retry.

**Script:**
Follow precise instructions for data collection.“Could you please input the last four digits of the debit card you want to change PIN, the expiration date (two digits for the month and two digits for the year), and the CVV as printed on your card?”

**Options:**
- **Card Identified**: go to step 3
- **No Card Identified**: go to step 2

# Step 2: Card Not Identified (Solution)

**Description:**
Since the card was not identified, this process could not continue.

**Script:**
“For the safety and protection of your account, we are not able to proceed until we can verify your account information. We invite you to try again at a later time.”

# Step 3: Card Activated (Action)

**Description:**
Was the card activated?

**Options:**
- **Card Activated**: go to step 4
- **Card Pending Activation**: go to step 5

# Step 4: PIN Education (Action)

**Description:**
Educate the User about PIN changes and the safety of their account. Self-serve would allow a PIN change, but a manual request would require time to receive a physical letter with a temporary PIN.

**Script:**
After education, ask the User if they would like to continue with the other method for PIN changes, or if they are okay with the waiting time to receive a new PIN via traditional mail.

**Options:**
- **Continue Manual**: go to step 6
- **Self-Serve**: go to step 7

# Step 5: Card Not Activated (Link)

**Description:**
Initiate the debit card activation flow. After the card is activated, continue from STEP 4

**Linked SOP:**
Activate Just-Received Card

# Step 6: Confirm Delivery Address (Action)

**Description:**
Check the user's residential and mailing addresses in the bank system. Confirm if they want the PIN letter to be delivered to one of these addresses. If the user wants to change their mailing address, guide them to the Change Address SOP. At the end of that SOP, come back to this SOP and continue from step 8.

**Script:**
Ask the user the address they want the PIN letter get delivered to. You should ask for the full street address, city, state, zip code, and country.

**Options:**
- **User selected existing address for delivery**: go to step 9
- **User provided a new address for delivery**: go to step 8

# Step 7: Self-Serve (Solution)

**Script:**
Thank the User.

# Step 8: Change Address (Action)

**Description:**
Update the user's address in the bank system. Ask them if their new address is their residential address, mailing address, or both.

**Script:**
Tell the user that the delivery address they provided is not in their address list. Confirm the delivery address they provided, and inform the user that you will make the change of address in the bank system and use this address for the delivery of the replacement card.

**Options:**
- **Continue**: go to step 9

# Step 9: PIN Letter Delivery Confirmation (Solution)

**Description:**
Procure a new PIN in the core. The process will create and ship a new temporary code to the user's given address.

**Script:**
Confirm to the User that a bank letter with a temporary PIN for the debit card is being shipped, and inform about the expected delivery date.
