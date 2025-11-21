# Debit Card - Payment Troubleshoot SOP

## Step 1: Identify the Error with the User (Action)

**Description:**
Read @[DOC: Debit Card]. Ask the user to describe the specific error message or issue encountered during the debit card payment attempt.

**Script:**
"Could you please describe the error message you saw or what happened when you tried to make the payment with your debit card?"

**Options:**

- **Continue (No Error Details / Transaction Failed / ATM Withdrawal Failed) **: go to step 5

## Step 2: Identify Possible Card Error in the Core (Action)

**Description:**
Review the active debit card section in the banking core to investigate any payment failures. Do not share details from the banking core unless the User independently mentions or confirms them.

**Options:**

- **Fraud Hold**: go to step 6
- **Velocity**: go to step 7
- **Card Expired**: go to step 10
- **Merchant**: go to step 14
- **PIN Error**: go to step 11
- **Network Issue**: go to step 14
- **Funds Unavailable**: go to step 8
- **Daily/Monthly Limits**: go to step 17

## Step 3: No Error Details Provided (Solution)

**Description:**
If the User cannot provide details or identify the card, educate them on common issues and suggest retrying or checking the basics.

**Script:**
Educate the User on common debit card issues such as insufficient funds, expired cards, or network problems. Recommend checking the card’s expiration date, available balance, and attempting the payment again.

## Step 5: Card Identification (Action)

**Description:**
Gather the information to identify the debit card that has a payment problem, last 4 digits of the card number, CVV, and expiration date in the format MM/YY. Allow 3 tries for identification.

**Script:**
“Could you please verify for me the last four digits of the card, CVV, and its expiration date?”

**Options:**

- **Card Not Identified**: go to step 3
- **Card Identified**: go to step 2

## Step 6: Fraud Hold (Action)

**Description:**
If a fraud alert is detected on a transaction, guide the User through the verification process. Determine whether the User can explain the purpose of the transaction. If verified, lift the hold.

**Script:**
Educate the User that a fraud hold has been placed on the transaction. Ask for verification details such as recent transactions or the purpose of the specific transaction in order to lift the hold.

**Options:**

- **Fraud Hold Lifted**: go to step 16
- **Fraud Hold Not Lifted**: go to step 15

## Step 7: Velocity (Solution)

**Description:**
Check if the transaction was declined due to velocity limits.

**Script:**
Explain that velocity checks prevent fraud by limiting transaction frequency or amount. Confirm recent activity and advise the User to wait or request a temporary limit increase.

## Step 8: Funds Unavailable (Solution)

**Description:**
If the balance is low, inform the User that they need to add funds or use alternative payment methods.

**Script:**
Educate the User that the payment failed due to insufficient funds. Suggest transferring money from another account or using an alternative payment method.

## Step 10: Card Expired Solution – New Card SOP (Link)

**Description:**
If the card is expired, no transactions can be processed. Guide the User through the new card reissue process.

**Linked SOP:**
Replace or Reissue Debit Card

## Step 11: Wrong PIN (Action)

**Description:**
Due to an incorrect PIN, the user has to change their PIN. Educate the User about PIN changes and the safety of their account. Self-serve would allow a PIN change, but a manual request would require time to receive a physical letter with a temporary PIN.

**Script:**
Educate the User that multiple incorrect PIN attempts can temporarily lock the card. Suggest resetting the PIN self-serve, or via manual support.

**Options:**

- **Self-Serve**: go to step 12
- **Manual Pin Reset**: go to step 13

## Step 12: Self-Serve PIN Change (Solution)

**Script:**
Thank the user and end chat

## Step 13: Change PIN SOP (Link)

**Description:**
Initiate the Change PIN SOP

**Linked SOP:**
Change PIN

## Step 14: Merchant Error (Solution)

**Description:**
If there are no account issues or the decline is due to the merchant, suggest checking with the merchant or retrying the transaction.

**Script:**
“The issue might be on the merchant’s side or due to a temporary network problem. Please try the payment again later or contact the merchant to confirm.”

## Step 15: Verification Failed or Hold Not Removable (Link)

**Description:**
Verification Failed or Hold Cannot Be Removed Immediately

## Step 16: Fraud Hold Lifted (Solution)

**Description:**
If verification is successful, the hold will be removed.

**Script:**
Confirm that the fraud hold has been lifted. Advise the User to retry the transaction and monitor for any further issues.

## Step 17: Daily/Monthly Limits Exceeded (Solution)

**Description:**
Inform the user that the transaction was declined due to exceeding daily or monthly spending limits.

**Script:**
Educate the User that the daily or monthly limits have been reached. Suggest the user to review account limits on the mobile app and requesting an increase if needed, or waiting until the next period.
