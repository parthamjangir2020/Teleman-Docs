# Credit Top-Up & Payment Guide

## Overview

The **Credit Top-Up** feature allows customers to add credits to their account balance using secure online payment methods. Credits are required to use services like making calls, running campaigns, and purchasing phone numbers.

### What is Credit Top-Up?

Credit top-up is the process of adding funds (credits) to your Teleman AI account. Once added, these credits can be used immediately for:
- ✅ Making outbound calls via Softphone
- ✅ Running automated calling campaigns
- ✅ Sending SMS messages
- ✅ Purchasing phone numbers
- ✅ Using AI message generation

### Why Top Up Credits?

**Pay-As-You-Go Model:**
- Only pay for what you use
- No monthly subscriptions
- Flexible credit amounts
- Instant availability after payment
- Secure payment processing

---

## Getting Started

### Accessing the Top-Up Page

**Method 1: From Dashboard**
1. Log in to your account
2. Click **Credits** in the sidebar
3. Click **Top Up Now** button

**Method 2: From Credit Balance Widget**
1. Look for credit balance display (top right)
2. Click on the balance
3. Click **Top Up** button

**Method 3: Direct URL**
```
https://your-domain.com/credit/top-up
```

**Method 4: Low Balance Alert**
- When your balance falls below threshold
- Click **Top Up** in the alert banner
- Redirects to top-up page

### Prerequisites

Before topping up:
1. ✅ **Active account** - Must be logged in
2. ✅ **Valid email** - For payment receipts
3. ✅ **Payment method** - Credit/debit card, digital wallet
4. ✅ **Minimum amount** - $5.00 USD minimum

---

## Step-by-Step Top-Up Process

### Step 1: View Current Balance

**Balance Card Displays:**
```
Current Balance
Your available credits

$142.93
```

**What This Shows:**
- Current available credit balance
- Amount you can spend right now
- Updated in real-time after payment

### Step 2: Select Amount

You have two options for selecting the top-up amount:

#### Option A: Preset Amounts (Quick Select)

**Available Preset Options:**
- $10 - Basic usage (small campaigns, testing)
- $25 - Regular usage (medium campaigns)
- $50 - Heavy usage (large campaigns)
- $100 - Business usage (multiple campaigns)
- $250 - Enterprise usage (high volume)
- $500 - Premium usage (very high volume)

**How to Select:**
1. Click on any preset amount button
2. Button highlights when selected
3. Amount automatically populates

#### Option B: Custom Amount

**For Specific Needs:**
1. Look for **Custom Amount** field
2. Enter your desired amount
3. Minimum: $5.00
4. Maximum: $10,000.00
5. Can include cents (e.g., $37.50)

**Examples:**
- $15.00 - For estimated campaign cost
- $75.00 - To reach specific balance goal
- $237.50 - Exact amount needed

### Step 3: Review Total

**Summary Display:**
```
Amount to add: $100.00
```

**What's Included:**
- Exact amount to be charged
- No hidden fees
- Full amount added to your balance
- 100% goes to credits (no processing fee deducted)

### Step 4: Proceed to Payment

**Click "Proceed to Payment" Button**

What happens:
1. System creates secure checkout session
2. Redirects to payment processor (Stripe)
3. Leave this window open
4. Complete payment in new window

**Payment Button States:**
- ✅ **Enabled** - Amount is valid (≥ $5.00)
- ❌ **Disabled** - Amount too low or invalid
- ⏳ **Loading** - Processing checkout session

### Step 5: Complete Payment on Stripe

**You'll Be Redirected To:**
- Secure Stripe Checkout page
- Encrypted connection (HTTPS)
- Stripe's secure payment form

**On Stripe Checkout Page:**

1. **Enter Payment Information:**
   - Card number
   - Expiration date (MM/YY)
   - CVC code (3-4 digits on back)
   - Billing ZIP code

2. **Choose Payment Method:**
   - Credit card (Visa, Mastercard, Amex, Discover)
   - Debit card
   - Apple Pay (if available)
   - Google Pay (if available)
   - Link payment (if configured)

3. **Review Order Details:**
   ```
   Credit Top-Up
   Amount: $100.00
   Email: your@email.com
   ```

4. **Click "Pay" Button:**
   - Payment processes in real-time
   - Takes 2-5 seconds typically
   - Do not refresh or close window

### Step 6: Payment Processing

**Processing Indicators:**
- ⏳ Loading spinner
- "Processing payment..." message
- Secure connection icon

**Wait For:**
- Payment confirmation
- Automatic redirect
- Success message

**Do NOT:**
- ❌ Refresh the page
- ❌ Click back button
- ❌ Close the window
- ❌ Submit payment twice

### Step 7: Payment Confirmation

**If Payment Succeeds:**

1. **Redirected to Success Page:**
   ```
   ✅ Payment Successful!
   
   Your credits have been added to your account.
   
   Amount Paid: $100.00
   New Balance: $242.93
   Transaction ID: txn_abc123xyz
   ```

2. **What Happens:**
   - Credits added instantly to your account
   - Email receipt sent to your inbox
   - Transaction logged in history
   - Balance updated everywhere

3. **Next Steps:**
   - View updated balance on dashboard
   - Check transaction in Credit History
   - Start using credits immediately

**If Payment Fails:**

1. **Redirected to Cancel/Failure Page:**
   ```
   ❌ Payment Cancelled
   
   Your payment was not completed.
   No charges were made to your card.
   
   [Try Again] [Contact Support]
   ```

2. **Common Reasons:**
   - Insufficient funds
   - Card declined by bank
   - Incorrect card details
   - Payment cancelled by user
   - Network timeout

3. **What to Do:**
   - Check card details and try again
   - Use different payment method
   - Contact your bank
   - Contact support if issue persists

---

## Payment Methods Accepted

### Credit Cards

**Supported Brands:**
- ✅ Visa
- ✅ Mastercard
- ✅ American Express
- ✅ Discover
- ✅ Diners Club
- ✅ JCB

**Requirements:**
- Must have sufficient funds
- Must support international transactions (if outside US)
- Must not be expired
- CVV/CVC code required

### Debit Cards

**Accepted:**
- ✅ Visa Debit
- ✅ Mastercard Debit
- ✅ Any debit card with card number

**Note:**
- Funds deducted immediately
- Check account balance before paying
- Some banks may decline online payments (contact bank)

### Digital Wallets

**If Enabled by Admin:**
- ✅ Apple Pay - For iOS/Mac users with saved cards
- ✅ Google Pay - For Android users with saved cards
- ✅ Link by Stripe - One-click payment method

**Benefits:**
- Faster checkout (saved payment info)
- More secure (tokenized payments)
- One-click purchasing
- No need to enter card details

### International Payments

**Currency:**
- All payments processed in USD
- Your bank converts if paying in other currency
- Conversion rate set by your bank
- May include foreign transaction fee (check with bank)

**International Cards:**
- ✅ Accepted from most countries
- ✅ 3D Secure supported
- ⚠️ Some countries restricted by Stripe
- ⚠️ Bank may flag as international purchase

---

## Pricing & Fees

### Top-Up Amounts

**Minimum:** $5.00 USD  
**Maximum:** $10,000.00 USD per transaction  
**Increment:** Any amount (can include cents)

**Examples:**
- Minimum: $5.00 ✅
- Standard: $50.00 ✅
- Large: $500.00 ✅
- Custom: $73.47 ✅

### Processing Fees

**Customer Pays:**
```
Top-Up Amount: $100.00
Processing Fee: $0.00 (absorbed by platform)
Credits Added: $100.00
```

**No Hidden Fees:**
- ✅ No processing fee charged to customer
- ✅ No service fee
- ✅ No transaction fee
- ✅ 100% of payment goes to credits

**Note:** Payment processor fees are absorbed by the platform. You receive the full amount you pay as credits.

### Credit Value

**1 Credit = $1.00 USD**

**What You Can Do With Credits:**

| Amount | Approximate Usage |
|--------|-------------------|
| $10 | ~650 minutes of calls (USA) OR 100 SMS messages |
| $25 | ~1,650 minutes OR 250 SMS messages |
| $50 | ~3,300 minutes OR 500 SMS + small campaign |
| $100 | ~6,650 minutes OR medium campaign (500 contacts) |
| $250 | Large campaign (1,500 contacts) + extra usage |
| $500 | Enterprise usage (3,000+ contacts multiple campaigns) |

*Actual usage depends on call duration, destination, and pricing rules set by admin.*

---

## Transaction History

### Viewing Your Transactions

After topping up, view transaction details:

**Navigate To:**
1. Click **Credits** in sidebar
2. Click **Transaction History** tab
3. View all credit additions

**Transaction Record Shows:**
```
Date: Nov 11, 2025 2:30 PM
Type: Credit (Addition)
Amount: +$100.00
Description: Credit top-up via Stripe
Status: Completed
Payment ID: pi_3Abc123xyz
Balance After: $242.93
```

### Transaction Details

Each top-up transaction includes:

**Basic Information:**
- ✅ Date and time
- ✅ Transaction type (Credit/Debit)
- ✅ Amount added
- ✅ Description
- ✅ Current status

**Payment Information:**
- ✅ Payment gateway (Stripe)
- ✅ Payment ID (for reference)
- ✅ Payment method (last 4 digits)
- ✅ Currency (USD)

**Balance Information:**
- ✅ Balance before transaction
- ✅ Balance after transaction
- ✅ Net change amount

### Exporting Transactions

**Export Options:**
1. Go to **Transaction History**
2. Click **Export** button
3. Choose format (CSV, Excel, PDF)
4. Download file

**Export Includes:**
- All transactions
- Filtered by date range
- Complete details
- For accounting/bookkeeping

---

## Email Receipts

### What You Receive

After every successful top-up:

**Email Receipt Contains:**
```
Subject: Payment Receipt - $100.00 Credit Top-Up

Dear [Your Name],

Thank you for your payment!

Amount Paid: $100.00
Payment Method: Visa ending in 4242
Transaction ID: txn_abc123xyz
Date: November 11, 2025 at 2:30 PM

Your credits have been added to your account.
New Balance: $242.93

View Transaction: [Link]
Dashboard: [Link]

Questions? Contact support@example.com
```

**Receipt Includes:**
- Payment confirmation
- Amount paid
- Payment method used
- Transaction ID for records
- Date and time
- Updated balance
- Links to dashboard

### Receipt Storage

**Where to Find:**
- ✅ Your email inbox
- ✅ Stripe customer portal
- ✅ Transaction history in app
- ✅ Downloadable PDF from history

**For Tax/Accounting:**
- Save email receipts
- Export transaction history
- Download invoices from Stripe portal
- Records kept indefinitely in app

---

## Security & Safety

### Payment Security

**Stripe Security:**
- 🔒 **PCI DSS Level 1** - Highest security certification
- 🔒 **TLS 1.2+ Encryption** - All data encrypted in transit
- 🔒 **Tokenization** - Card details never stored on our servers
- 🔒 **3D Secure** - Extra verification for high-value transactions
- 🔒 **Fraud Detection** - AI-powered fraud prevention

**Your Data:**
- ❌ We **NEVER** see your full card number
- ❌ We **NEVER** store CVV codes
- ❌ We **NEVER** have access to your card
- ✅ Only Stripe stores payment information (encrypted)

### Safe Payment Practices

**Before Paying:**
1. ✅ Verify you're on the correct website
2. ✅ Check for HTTPS/padlock in address bar
3. ✅ Confirm amount before submitting
4. ✅ Use secure internet connection (not public WiFi)

**During Payment:**
1. ✅ Never share CVV code with anyone
2. ✅ Keep your payment window private
3. ✅ Don't save card on public computers
4. ✅ Complete payment in one session

**After Payment:**
1. ✅ Save email receipt
2. ✅ Verify balance updated
3. ✅ Check bank statement matches
4. ✅ Report unauthorized charges immediately

### Privacy

**What We Collect:**
- Transaction amount
- Transaction date/time
- Payment status
- Transaction ID
- Last 4 digits of card (from Stripe)

**What We DON'T Collect:**
- ❌ Full card number
- ❌ CVV/CVC code
- ❌ Card expiration date
- ❌ Cardholder name from card

---

## Troubleshooting

### Payment Not Processing

**Problem:** "Proceed to Payment" button does nothing

**Solutions:**
1. **Check Amount:**
   - Must be at least $5.00
   - Must be a valid number
   - No special characters except decimal point

2. **Check Internet:**
   - Ensure stable connection
   - Try refreshing page
   - Clear browser cache

3. **Check Browser:**
   - Use modern browser (Chrome, Firefox, Edge)
   - Enable JavaScript
   - Disable ad blockers temporarily
   - Try incognito/private mode

4. **Check Payment Gateway:**
   - Payment system may be temporarily down
   - Contact support if persists
   - Try again in a few minutes

### Card Declined

**Problem:** Payment fails with "Card declined" error

**Solutions:**
1. **Verify Card Details:**
   - Card number entered correctly
   - Expiration date not passed
   - CVV code correct
   - Billing ZIP code matches card

2. **Check with Bank:**
   - Sufficient funds available
   - Card not blocked/frozen
   - International transactions enabled
   - Online payments enabled

3. **Common Decline Reasons:**
   - Insufficient funds
   - Exceeded daily limit
   - Incorrect card details
   - Bank fraud protection triggered
   - Card expired

4. **What to Do:**
   - Contact your bank/card issuer
   - Ask them to approve transaction
   - Try different card
   - Try lower amount first

### Payment Stuck on Processing

**Problem:** Payment page shows "Processing..." for more than 1 minute

**Solutions:**
1. **Wait Patiently:**
   - Can take up to 30 seconds
   - Don't refresh or close window
   - Network delays can occur

2. **After 2 Minutes:**
   - Check your email for receipt
   - Check credit balance in app
   - Check bank statement

3. **If Still Stuck:**
   - Close payment window
   - Check if balance updated
   - Check transaction history
   - Contact support with transaction ID

4. **Avoid:**
   - ❌ Don't click "Pay" again
   - ❌ Don't refresh payment page
   - ❌ Don't close without checking balance

### Credits Not Added

**Problem:** Payment successful but balance not updated

**Solutions:**
1. **Refresh Dashboard:**
   - Hard refresh: Ctrl+Shift+R (Windows) / Cmd+Shift+R (Mac)
   - Close and reopen browser
   - Log out and log back in

2. **Check Transaction History:**
   - Go to Credits → Transaction History
   - Look for recent "Credit" transaction
   - Status should be "Completed"

3. **Wait for Processing:**
   - Can take 1-2 minutes in rare cases
   - Webhook notification may be delayed
   - Check again in 5 minutes

4. **If Still Not Added:**
   - Check email receipt
   - Note transaction ID
   - Contact support with:
     - Transaction ID
     - Amount paid
     - Date/time of payment
     - Email receipt screenshot

### Double Charge

**Problem:** Charged twice for one top-up

**Solutions:**
1. **Check Carefully:**
   - Look at transaction IDs (different = separate transactions)
   - Check amounts (may be from different times)
   - Verify dates

2. **Check Bank Statement:**
   - Pending charges vs. completed charges
   - Authorization holds vs. actual charges
   - May show twice temporarily

3. **If Truly Doubled:**
   - Contact support immediately
   - Provide both transaction IDs
   - Request refund for duplicate
   - Include bank statement screenshot

4. **Prevention:**
   - Don't click "Pay" multiple times
   - Don't refresh during processing
   - Wait for confirmation before retrying

---

## Best Practices

### For Cost Management

1. ✅ **Monitor Usage Regularly**
   - Check balance weekly
   - Review transaction history
   - Understand your spending patterns

2. ✅ **Top Up Proactively**
   - Don't wait until balance is $0
   - Top up when below 20% of usual balance
   - Prevents campaign interruptions

3. ✅ **Use Preset Amounts**
   - Faster checkout
   - Commonly used amounts
   - Easy to remember

4. ✅ **Set Low Balance Alerts**
   - Get notified when low
   - Prevents unexpected depletion
   - Time to top up before running out

5. ✅ **Estimate Before Campaigns**
   - Calculate expected cost
   - Top up sufficient amount
   - Add 10-20% buffer

### For Security

1. ✅ **Use Secure Connection**
   - Only top up on trusted networks
   - Avoid public WiFi for payments
   - Check for HTTPS connection

2. ✅ **Verify Payment Page**
   - Check URL is legitimate
   - Look for Stripe branding
   - Confirm secure connection

3. ✅ **Keep Records**
   - Save all email receipts
   - Download transaction history monthly
   - Match with bank statements

4. ✅ **Monitor Account**
   - Review transactions regularly
   - Report unauthorized activity
   - Check balance frequently

5. ✅ **Use Strong Password**
   - Protect your account
   - Enable 2FA if available
   - Never share credentials

### For Budgeting

1. ✅ **Track Spending**
   - Export monthly reports
   - Categorize usage (calls, SMS, etc.)
   - Identify cost patterns

2. ✅ **Set Budgets**
   - Decide monthly credit budget
   - Stick to allocated amount
   - Adjust based on actual needs

3. ✅ **Optimize Usage**
   - Review high-cost activities
   - Optimize campaign settings
   - Use cost-effective options

4. ✅ **Plan Ahead**
   - Anticipate large campaigns
   - Budget for seasonal variations
   - Top up in advance

---

## Frequently Asked Questions

### How long does it take for credits to appear?

**Instant** - Credits appear within seconds after successful payment. If delayed more than 2 minutes, refresh your dashboard or contact support.

### What's the minimum top-up amount?

**$5.00 USD** - This is the minimum single transaction amount. No maximum limit per transaction (up to $10,000).

### Can I get a refund?

**Yes, under certain conditions:**
- Unused credits within 30 days
- Duplicate/erroneous charges (immediate)
- Service not as described
- Contact support to request refund
- Refunds process within 5-10 business days

### Is my payment information safe?

**Absolutely** - We use Stripe, a PCI DSS Level 1 certified payment processor. We never see or store your card details. All transactions are encrypted.

### Can I top up for another user?

**No** - Each user must top up their own account. Admins can manually add credits to user accounts if needed for business purposes.

### What happens if my payment fails?

**No charges** - Failed payments don't deduct funds. You can try again immediately with the same or different payment method. Check card details and balance.

### Can I use PayPal or other methods?

**Currently Stripe only** - We currently support credit/debit cards via Stripe. Other payment methods may be added in the future (contact support to request).

### Do credits expire?

**No expiration** - Credits remain in your account indefinitely. They don't expire and can be used anytime.

### Can I transfer credits to another account?

**No** - Credits are non-transferable between accounts. Each account's credits are separate.

### What if I'm charged but credits not added?

**Contact support immediately** with:
- Transaction ID from email receipt
- Amount paid
- Date/time of payment
- Screenshot of bank charge
We'll investigate and add credits or refund within 24 hours.

---

## Related Documentation

- [Credits & Pricing](CREDITS.md) - Complete credits system guide
- [Transaction History](../user-guide/TRANSACTION_HISTORY.md) - Viewing and exporting transactions
- [Payment Settings](../user-guide/PAYMENT_SETTINGS.md) - Managing payment methods
- [Low Balance Alerts](../user-guide/LOW_BALANCE_ALERTS.md) - Setting up notifications
- [Billing FAQ](../FAQ.md#credits--billing) - Common billing questions

---

## Need Help?

### Support Contact

**Payment Issues:**
- Email: billing@example.com
- Response time: Within 4 hours
- Include transaction ID

**Technical Issues:**
- Email: support@example.com
- Include error messages/screenshots

**Emergency:**
- For urgent payment problems
- Contact support immediately
- Provide transaction proof

---

**Last Updated:** November 11, 2025  
**Version:** 1.0  
**Applies To:** Teleman AI v1.x
