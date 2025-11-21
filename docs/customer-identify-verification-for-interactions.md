# Customer Identify Verification for Interactions SOP

## Step 1: Search for the User (Action)

**Description:**
Search for the User’s account using their account number or email.

**Script:**
Could I please have your account number or the email address associated with your Bark account?

**Options:**

- **Account Found**: go to step 2
- **No Account Found**: go to step 3

## Step 2: Verify Personal Details (Action)

**Description:**
First, verify that the User’s previously provided given names and family names match the values on the found record. Next, validate the User’s birthday and the last four digits of their Social Security number. Allow up to three attempts for the User to try again in case a mistake is made.

**Script:**
“Can you please confirm your birth date and the last four digits of your Social Security number?”

**Options:**

- **Record Matches User’s Stated Personal Details**: go to step 9
- **At Least One of Full Name, Date of Birth, or SSN Does Not Match**: go to step 5

## Step 3: Validate the Search Query (Action)

**Description:**
Ask the User to validate the email or account number you searched for.

**Script:**
I’m having difficulty locating your profile. Can you please confirm that the email/account number is correct?

**Options:**

- **User Confirms That Current Email/Account Number Is Correct**: go to step 5
- **User Provides a New Email or Account Number **: go to ID (no information)

## Step 5: Profile Not Found (Solution)

**Description:**
Explain to the User that you are not able to validate the account and cannot continue this conversation regarding any account-related matters.

**Script:**
Please use this specific statement with the User: “We are not able at this time to validate your credentials. For the safety of your account, we are not able to discuss further account-related information.”

## Step 9: Two Factor Authentication (Action)

**Description:**
Send a 6 digit two-factor authentication code to the User’s email, and ask them to provide it to verify their identity. If the User indicates that they did not receive the code, instruct them to wait a couple of minutes. The agent may resend the code one more time if the User still does not receive it. If the User provides a code and it fails, read the code back to the User and ask them to validate it.

**Script:**
“I need to verify that I’m speaking with the User before we can proceed. I am sending a two-factor authentication code…”

**Options:**

- **Two-Factor Authentication Succeeds**: go to step 10
- **Two-Factor Authentication Fails**: go to step 11

## Step 10: Accounts in Question and Status (Action)

**Description:**
Ask the User which account(s) they need assistance with. Verify that its status is not closed. If the User has both closed and open accounts, do not mention the closed accounts; focus only on the account the User initially inquired about.

**Options:**

- **User’s Account(s) Found and Status Is Not Closed**: go to step 12
- **Account in Question Is Closed**: go to step 14
- **Account in Question Cannot Be Found**: go to step 13

## Step 11: 2FA Failure (Solution)

**Description:**
Explain to the User that you cannot continue with the request without authentication and suggest that they call back later.

**Script:**
“We are not able at this time to authenticate your identity. For the safety of your account, we invite you to try again later.”

## Step 12: User Successfully Authenticated (Solution)

**Description:**
The User is successfully authenticated. The agent may continue assisting with their original request.

## Step 13: Account Not Found (Solution)

**Description:**
If an account cannot be found, the communication must be interrupted unless the inquiry is solely about basic, publicly available information regarding the bank and its commercial offerings.

## Step 14: Account is Closed (Action)

**Description:**
The agent needs to identify the reason for closure. The important distinctions to be found in bank-core are whether the account is closed due to: the User’s request, zero balance policy, or any other reason including fraud and compliance.

**Options:**

- **User Request**: go to step 15
- **Zero Balance Policy**: go to step 18
- **Other Reasons**: go to step 17

## Step 15: User Request (Solution)

**Description:**
Confirm that the account was closed per the User’s request. No further discussion about the account can continue.

**Script:**
Confirm to the User that the account was closed at their request. Confirm the date of closure and that a personal check with the remaining balance was sent to the address on file on that date.

## Step 17: Closure Other Reasons (Solution)

**Description:**
If any other reason is found in bank core, no reason can be discussed, and no confirmation of closure should be given to avoid any compliance issues.

**Script:**
Follow this guidance: “I apologize for any inconvenience, but we cannot provide additional details beyond what is stated in the notice we sent via regular mail to the address on file.”

## Step 18: Zero Balance Closure (Solution)

**Description:**
The agent can only confirm the zero balance policy; no other conversation regarding the account can continue.

**Script:**
Confirm to the User that the account was closed due to the zero balance policy, and confirm the date of closure. Communication about the closure was sent via regular mail to the address on file.
