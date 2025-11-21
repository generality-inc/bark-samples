# Activate Just-Received Card SOP

## Step 1: Debit Card Activation Identification (Action)

**Description:**
Identify in the banking core if a not-yet-activated debit card is present in the User’s account.

**Options:**

- **Debit Card Needs Activation**: go to step 3
- **Debit Card Already Activated**: go to step 2

## Step 2: Card Already Active (Action)

**Script:**
Confirm to the User that the card is already activated and can be used. Ask if the User is still having trouble using the card.

**Options:**

- **No Further Help Needed**: go to step 6
- **Troubleshooting**: go to step 7

## Step 3: Customer Education (Action)

**Description:**
Identify the Activation Policy for the Specific Card

**Script:**
Explain to the User the ways to automatically activate the card based on documentation. Inquire if the User still wants to activate it during the conversation.

**Options:**

- **User Satisfied with Knowledge Transfer**: go to step 4
- **Continue Agent Activation Flow**: go to step 5

## Step 4: User Satisfied with knowledge Transfer (Solution)

**Description:**
Communicate with user

## Step 5: Agent Activation Flow (Action)

**Description:**
To activate the card, the agent will need to collect the expiration date in the format MM/YY, the CVV, and the last 4 digits of the card. The agent can allow up to 3 attempts for the User to input the correct information. If the User is unable to do so, the authentication is unsuccessful.

**Script:**
Ask the User to please verify the last 4 digits of the debit card for activation, the expiration date in the format MM/YY, and the CVV on the back of the card. Allow the User up to 3 attempts to enter it correctly, asking them to try again without revealing the correct information.

**Options:**

- **Unsuccessful Authentication**: go to step 8
- **Successful Authentication**: go to step 6

## Step 6: Card Activated (Solution)

**Description:**
Confirm card is activated!

## Step 7: Debit Card Troubleshoot SOP (Link)

**Description:**
Initiate the debit card troubleshoot SOP to identify the reason for the debit card failure the User is experiencing.

**Linked SOP:**
Debit Card - Payment Troubleshoot

## Step 8: Unsuccessful Authentication (Solution)

**Description:**
The flow cannot continue for safety reasons. The user will need to open a new chat after 30 minutes.

**Script:**
Communicate to the User that you were not able to complete the authentication at this time, and clearly explain that, for the safety of the account, it will be possible to try again in 30 minutes.
