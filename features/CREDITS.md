# Credits and Pricing System Guide

Complete guide to understanding and managing the credits and pricing system in Teleman AI.

## 📋 Table of Contents

- [Overview](#overview)
- [How Credits Work](#how-credits-work)
- [For Customers - Using Credits](#for-customers---using-credits)
- [For Admins - Managing Credits](#for-admins---managing-credits)
- [Pricing Rules](#pricing-rules)
- [Transactions](#transactions)
- [Credit Packages](#credit-packages)
- [Low Balance Alerts](#low-balance-alerts)
- [Best Practices](#best-practices)

---

## Overview

Teleman AI uses a credit-based system to track usage and manage costs. Credits are consumed when making calls through campaigns or the softphone.

### Key Concepts

**Credits** - Virtual currency used to pay for calls and services within Teleman AI. Separate from your Twilio balance.

**Pricing Rules** - Admin-defined rates that determine how many credits are charged for different services.

**Transactions** - Records of credit additions, deductions, and usage history.

**Balance** - Current available credits for a user account.

### Why Credits?

- ✅ **Centralized Billing** - Admin controls all costs
- ✅ **Usage Tracking** - Monitor spending per user/campaign
- ✅ **Profit Margin** - Admins can mark up Twilio costs
- ✅ **Prepaid Model** - Users purchase credits upfront
- ✅ **Flexible Pricing** - Different rates for different services
- ✅ **Budget Control** - Set spending limits per user

---

## How Credits Work

### Credit Flow

```
Admin adds credits → Customer balance → Campaign uses credits → Transaction recorded
```

**Step by Step:**

1. **Admin adds credits** to Customer account
2. **Customer creates campaign** with contacts
3. **Campaign makes calls** automatically deducting credits
4. **Each call** deducts credits based on:
   - Call duration
   - Recording (if enabled)
   - Other features used
5. **Transaction log** records all credit usage
6. **Balance updates** in real-time

### What Consumes Credits?

Credits are deducted for:

| Service | Typical Cost | Notes |
|---------|--------------|-------|
| **Outbound Calls** | Per minute | Based on call duration |
| **Call Recording** | Per minute | If recording enabled |
| **Text-to-Speech** | Per character | For TTS campaigns |
| **Phone Number Rental** | Per month | If charged to user |
| **SMS Messages** | Per message | If SMS features used |

**Note**: Actual costs are configured by Admin in Pricing Rules.

---

## For Customers - Using Credits

### Viewing Your Credit Balance

**Method 1: Dashboard**
1. Log in to Teleman AI
2. Your credit balance is displayed prominently on the dashboard
3. Shows: Current balance, recent usage

**Method 2: Profile Settings**
1. Go to **Settings** → **Profile**
2. View detailed credit information:
   - Current balance
   - Total credits purchased
   - Total credits used
   - Available balance

**Method 3: Top Navigation Bar**
- Credit balance displayed in the top bar
- Updates in real-time
- Color-coded:
  - 🟢 Green: Healthy balance
  - 🟡 Yellow: Low balance warning
  - 🔴 Red: Critical low balance

### Understanding Your Balance

**Current Balance Example:**

```
Credit Balance: $125.50
├── Total Purchased: $200.00
├── Total Used: $74.50
└── Available: $125.50
```

**Balance Information:**
- **Current Balance**: Credits available to use right now
- **Total Purchased**: All credits ever added to your account
- **Total Used**: All credits consumed (lifetime)
- **Available**: Same as current balance

### Checking Credit Usage

**View Transactions:**

1. Go to **Settings** → **Credits** or **Billing**
2. Click **Transaction History**
3. View all credit transactions:
   - Date and time
   - Type (Added, Deducted, Refunded)
   - Amount
   - Description
   - Balance after transaction

**Filter Transactions:**
- By date range
- By type (additions, deductions)
- By campaign
- Export to CSV/Excel

**Example Transaction Log:**

| Date | Type | Amount | Description | Balance |
|------|------|--------|-------------|---------|
| Nov 11, 2025 10:30 AM | Deduction | -$12.50 | Campaign: Black Friday 2025 | $125.50 |
| Nov 11, 2025 09:15 AM | Deduction | -$3.25 | Softphone call to +1234567890 | $138.00 |
| Nov 10, 2025 2:00 PM | Addition | +$100.00 | Credit purchase | $141.25 |

### Estimating Campaign Costs

**Before Launching:**

Calculate estimated cost:

```
Estimated Cost = (Number of contacts × Average call duration × Rate per minute)
```

**Example Calculation:**

```
Campaign: Appointment Reminders
- Contacts: 500
- Average duration: 45 seconds (0.75 minutes)
- Rate: $0.015/minute

Estimated Cost = 500 × 0.75 × $0.015 = $5.63
```

**Built-in Cost Estimator:**

When creating a campaign:
1. Add all contacts
2. Configure call settings
3. System displays estimated cost
4. Shows if you have sufficient balance
5. Warning if balance is low

**Cost Breakdown Example:**

```
Campaign Cost Estimate:
├── 500 contacts × $0.015/min × 0.75 min = $5.63
├── Recording: 500 × $0.003/min × 0.75 min = $1.13
└── Total Estimated Cost: $6.76

Your Balance: $125.50 ✅ Sufficient
```

### What Happens When Credits Run Out?

**During Campaign:**

1. **Campaign pauses automatically** when balance reaches $0
2. **Notification sent** to your email
3. **Dashboard alert** shows low/no balance
4. **Remaining contacts** are not called
5. **Campaign status** changes to "Paused - Insufficient Credits"

**Resuming After Adding Credits:**

1. Admin adds credits to your account
2. Go to paused campaign
3. Click **Resume Campaign**
4. Campaign continues from where it stopped

**Prevention:**

- Enable low balance alerts
- Set alert threshold (e.g., alert when balance < $10)
- Monitor balance before launching campaigns
- Estimate costs before launching

### Requesting Credits

**If Admin manages credits:**

1. Go to **Settings** → **Credits**
2. Click **Request Credits** (if available)
3. Fill in request form:
   - Amount needed
   - Reason/purpose
   - Project/campaign name
4. Submit request
5. Wait for Admin approval

**If self-service enabled:**

1. Go to **Settings** → **Credits**
2. Click **Purchase Credits**
3. Select package or enter custom amount
4. Complete payment
5. Credits added automatically

**⚠️ Note**: Credit purchasing options depend on your system configuration.

---

## For Admins - Managing Credits

### Admin Credit Management Dashboard

**Access:**
1. Log in as Admin
2. Go to **Admin** → **Credit Management**

**Dashboard Shows:**
- Total credits in circulation
- Credits used today/week/month
- Revenue generated
- Top spending users
- Low balance users
- Recent transactions (all users)

**Metrics Example:**

```
System-Wide Credit Overview:
├── Total Credits Issued: $50,000
├── Total Credits Used: $32,500
├── Credits in User Balances: $17,500
├── Revenue This Month: $5,250
└── Active Users: 45
```

### Adding Credits to User Accounts

**Method 1: Individual User**

1. Go to **Admin** → **Users**
2. Click on a user
3. Go to **Credits** tab
4. Click **Add Credits**
5. Enter amount: e.g., $100.00
6. Add note: "Monthly credit allocation"
7. Click **Add Credits**
8. User balance updates immediately
9. User receives notification

**Method 2: Bulk Credit Addition**

1. Go to **Admin** → **Credit Management**
2. Click **Bulk Add Credits**
3. Select users (or upload CSV)
4. Enter amount per user
5. Add note
6. Preview changes
7. Confirm addition
8. All users receive credits simultaneously

**CSV Format for Bulk Addition:**

```csv
user_email,amount,note
john@example.com,100.00,Monthly allocation
jane@example.com,50.00,New customer bonus
bob@example.com,200.00,Premium package
```

### Deducting Credits

**Manual Deduction:**

1. Go to user's credit management
2. Click **Deduct Credits**
3. Enter amount to deduct
4. Add reason: "Correction for duplicate charge"
5. Confirm deduction
6. User balance reduced
7. Transaction recorded

**When to Deduct:**
- Corrections for overcharges
- Penalties or adjustments
- Refunding to re-credit properly
- Account cleanup

### Viewing All Transactions

**System-Wide Transaction Log:**

1. Go to **Admin** → **Credit Management**
2. Click **All Transactions**
3. View complete transaction history

**Filter Options:**
- By user
- By date range
- By transaction type
- By amount range
- By campaign

**Export Options:**
- CSV export
- Excel export
- PDF report
- Date range selection

**Transaction Details Include:**
- User name and email
- Date and time
- Type (Manual Add, Campaign Deduction, Refund)
- Amount
- Description
- Admin who performed action (if manual)
- Campaign details (if campaign-related)
- Balance before and after

### Monitoring User Balances

**Low Balance Users:**

1. Go to **Admin** → **Credit Management**
2. Click **Low Balance Alert**
3. View users with balance below threshold
4. Take action:
   - Contact user
   - Add credits
   - Send reminder email

**Balance Alerts Dashboard:**

```
Low Balance Users (< $10):
├── john@example.com: $5.25 (Active campaigns: 2)
├── jane@example.com: $8.50 (Active campaigns: 0)
└── bob@example.com: $2.10 (Active campaigns: 1) ⚠️ Critical
```

**Automated Actions:**
- Set system to pause campaigns at $0
- Send email alerts at custom thresholds
- Notify admins of critical balances

---

## Pricing Rules

### What are Pricing Rules?

Pricing rules define how much credits are charged for different services. Admins configure these rates to:
- Cover Twilio costs
- Add profit margin
- Offer different rates for different user tiers
- Incentivize certain behaviors

### Configuring Pricing Rules

**Access Pricing Settings:**

1. Log in as Admin
2. Go to **Admin** → **Settings** → **Pricing Rules**
3. View current pricing configuration

**Default Pricing Rules:**

| Service | Twilio Cost | Your Rate | Profit Margin |
|---------|-------------|-----------|---------------|
| **Outbound Calls** | $0.013/min | $0.015/min | $0.002/min (15%) |
| **Inbound Calls** | $0.0085/min | $0.010/min | $0.0015/min (18%) |
| **Call Recording** | $0.0025/min | $0.003/min | $0.0005/min (20%) |
| **TTS (per 1000 chars)** | $0.004 | $0.005 | $0.001 (25%) |
| **SMS (per message)** | $0.0075 | $0.010 | $0.0025 (33%) |

**⚠️ Note**: Costs shown are examples. Actual Twilio costs vary by country.

### Creating a Pricing Rule

1. Click **Add Pricing Rule**
2. Configure rule details:

**Basic Information:**
- **Service Type**: Outbound Call, Recording, TTS, SMS
- **Rule Name**: "Standard Outbound Calling"
- **Description**: "Default rate for outbound calls"
- **Status**: Active/Inactive

**Pricing Configuration:**
- **Base Cost**: $0.013 (your Twilio cost)
- **Markup Type**: 
  - Percentage (e.g., 15%)
  - Fixed amount (e.g., +$0.002)
- **Final Rate**: $0.015 (auto-calculated)
- **Currency**: USD, EUR, GBP, etc.

**Advanced Options:**
- **User Tier**: Apply to specific user levels
  - All Users
  - Premium Users Only
  - Enterprise Users Only
- **Geographic Region**: Different rates for different countries
- **Volume Discounts**: Lower rate for high usage

**Example Rule Configuration:**

```
Rule: Premium Outbound Calls
├── Service: Outbound Calls
├── Base Cost: $0.013/minute
├── Markup: 10% (Premium tier discount)
├── Final Rate: $0.0143/minute
├── Applies To: Premium tier users
└── Status: Active
```

### Volume-Based Pricing

**Configure Tiered Pricing:**

Create rules that decrease cost with higher usage:

```
Outbound Call Pricing Tiers:
├── 0-1,000 minutes: $0.015/min
├── 1,001-5,000 minutes: $0.014/min
├── 5,001-10,000 minutes: $0.013/min
└── 10,001+ minutes: $0.012/min
```

**Setup:**
1. Create pricing rule
2. Enable "Volume Tiers"
3. Add tier ranges
4. Set rate for each tier
5. System automatically applies correct tier

### User-Specific Pricing

**Custom Rates for Specific Users:**

1. Go to **Admin** → **Users**
2. Select user
3. Go to **Pricing** tab
4. Enable "Custom Pricing"
5. Override default rates
6. Set custom rates:
   - Outbound: $0.012/min (discount)
   - Recording: $0.002/min (discount)
7. Save custom pricing

**When to Use:**
- VIP customers
- High-volume users
- Promotional pricing
- Partner agreements

### Calculating Profit

**System Tracks:**
- Twilio actual cost (from API)
- Credits charged to user
- Profit per transaction

**Profit Dashboard:**

```
Monthly Profit Report:
├── Total Credits Sold: $10,000
├── Actual Twilio Costs: $7,500
├── Gross Profit: $2,500
├── Profit Margin: 25%
└── Top Profitable Users: [List]
```

**Export Reports:**
- Monthly profit reports
- Per-user profitability
- Per-campaign profitability
- Twilio cost vs. revenue comparison

---

## Credit Packages

### Creating Credit Packages

Admins can create predefined credit packages for easy purchasing:

**Access:**
1. Go to **Admin** → **Credit Management** → **Packages**
2. Click **Create Package**

**Package Configuration:**

**Basic Details:**
- **Package Name**: "Starter Pack"
- **Description**: "Perfect for small campaigns"
- **Credit Amount**: $50.00
- **Price**: $50.00 (or discounted price)
- **Discount**: 0% (or promotional discount)

**Advanced Options:**
- **Bonus Credits**: Give extra credits (e.g., Buy $50, get $55)
- **Validity Period**: Credits expire after X days (optional)
- **User Tier**: Available to specific user levels
- **Limit**: Max purchases per user per month
- **Status**: Active/Inactive

**Example Packages:**

```
Package: Starter Pack
├── Credits: $50
├── Price: $50
├── Bonus: $5 (10% extra)
├── Total Credits: $55
└── Best for: Small businesses

Package: Business Pack
├── Credits: $200
├── Price: $200
├── Bonus: $30 (15% extra)
├── Total Credits: $230
└── Best for: Regular campaigns

Package: Enterprise Pack
├── Credits: $1,000
├── Price: $1,000
├── Bonus: $200 (20% extra)
├── Total Credits: $1,200
└── Best for: Large operations
```

### Managing Packages

**View All Packages:**
- List of active packages
- Sales statistics per package
- Most popular packages
- Revenue per package

**Edit Package:**
- Update pricing
- Change bonus credits
- Enable/disable package
- Set promotional periods

**Delete Package:**
- Deactivate (recommended)
- Or permanently delete
- Historical purchases preserved

---

## Transactions

### Transaction Types

**1. Credit Addition (Manual)**
- Admin manually adds credits
- Description: "Monthly allocation" or "Credit purchase"
- Increases balance
- Positive amount

**2. Credit Deduction (Manual)**
- Admin manually deducts credits
- Description: "Correction" or "Adjustment"
- Decreases balance
- Negative amount

**3. Campaign Usage**
- Automatic deduction during campaigns
- Description: "Campaign: [Name]"
- Linked to specific campaign
- Decreases balance

**4. Softphone Call**
- Automatic deduction for manual calls
- Description: "Call to [Number]"
- Linked to call log
- Decreases balance

**5. Refund**
- Credits returned to user
- Description: "Refund for [Reason]"
- Increases balance
- Marked as refund type

**6. Package Purchase**
- User purchases credit package
- Description: "Package: [Name]"
- Includes bonus credits
- Increases balance

### Transaction Details

Each transaction records:

**Core Information:**
- Transaction ID (unique)
- User ID and name
- Date and time
- Type (as above)
- Amount (positive or negative)

**Context Information:**
- Description/note
- Campaign ID (if applicable)
- Call ID (if applicable)
- Package ID (if applicable)
- Admin user ID (if manual)

**Balance Tracking:**
- Balance before transaction
- Balance after transaction
- Running total

**Metadata:**
- IP address (if web transaction)
- Payment method (if purchase)
- Payment reference ID
- Tax amount (if applicable)

### Viewing Transaction Details

**As Customer:**
1. Go to **Settings** → **Credits**
2. Click on any transaction
3. View full details:
   - Date and time
   - Amount
   - Description
   - Related campaign/call
   - Balance impact

**As Admin:**
1. Go to **Admin** → **Credit Management** → **Transactions**
2. Search/filter transactions
3. Click on transaction
4. View complete details including:
   - User information
   - Admin who performed action
   - Full audit trail
   - Related records

### Exporting Transactions

**Customer Export:**
1. Go to transaction history
2. Select date range
3. Click **Export**
4. Choose format (CSV/Excel/PDF)
5. Download file

**Admin Export:**
1. Go to all transactions
2. Apply filters:
   - Date range
   - User(s)
   - Transaction type
   - Amount range
3. Click **Export**
4. Select fields to include
5. Choose format
6. Download comprehensive report

**Export Includes:**
- All transaction details
- User information
- Campaign/call references
- Running balances
- Totals and subtotals

---

## Low Balance Alerts

### For Customers

**Enable Low Balance Alerts:**

1. Go to **Settings** → **Profile**
2. Scroll to **Credit Settings**
3. Enable "Low Balance Alert"
4. Configure settings:

**Alert Settings:**
- **Threshold Amount**: $10.00 (alert when balance falls below)
- **Alert Method**: 
  - ✅ Email notification
  - ✅ Dashboard notification
  - ✅ In-app popup
- **Frequency**: 
  - Once per day
  - Once per hour
  - Every alert condition

**Example Alert:**

```
⚠️ Low Balance Alert

Your credit balance is low: $8.50

This may not be enough for your active campaigns:
- Campaign "Black Friday 2025": Est. $15 remaining
- Campaign "Follow-ups": Est. $5 remaining

Action Required:
1. Contact your admin to add credits
2. Pause non-critical campaigns
3. Monitor usage closely

[Request Credits] [View Campaigns]
```

### For Admins

**System-Wide Low Balance Monitoring:**

1. Go to **Admin** → **Credit Management**
2. Click **Low Balance Dashboard**

**Dashboard Shows:**
- Users with balance below threshold
- Active campaigns at risk
- Estimated time until balance depleted
- Recommended credit additions

**Alert Configuration:**

**Admin Settings:**
1. Go to **Admin** → **Settings** → **Credit Alerts**
2. Configure system-wide alerts:

**Global Thresholds:**
- Critical: $5 (pause campaigns)
- Warning: $20 (send email)
- Info: $50 (dashboard notice)

**Automated Actions:**
- ✅ Auto-pause campaigns at $0
- ✅ Email admin when user < $5
- ✅ Email user at configured threshold
- ✅ Dashboard notifications

**Notification Template:**

Customize email template:
```
Subject: Low Balance Alert - {user_name}

Dear {user_name},

Your credit balance is currently ${balance}, which is below your 
configured threshold of ${threshold}.

Active Campaigns: {campaign_count}
Estimated remaining runtime: {estimated_hours} hours

Please add credits to continue your campaigns.

[Add Credits] [View Balance]
```

---

## Best Practices

### For Customers

**1. Monitor Balance Regularly**
- Check balance before launching campaigns
- Review transaction history weekly
- Enable low balance alerts
- Set appropriate alert thresholds

**2. Estimate Costs Before Launching**
- Use built-in cost estimator
- Add 20% buffer for safety
- Test with small batch first
- Monitor actual vs. estimated costs

**3. Budget Management**
- Allocate credits per campaign
- Track ROI per campaign
- Identify cost-effective strategies
- Optimize call durations

**4. Prevent Interruptions**
- Maintain minimum balance ($20+ recommended)
- Request credits in advance
- Don't rely on last-minute additions
- Schedule credit purchases monthly

**5. Track Usage Patterns**
- Review monthly usage
- Identify peak usage periods
- Plan credit purchases accordingly
- Optimize for cost efficiency

### For Admins

**1. Fair Pricing**
- Cover Twilio costs
- Add reasonable profit margin (15-25%)
- Offer volume discounts
- Be transparent about rates

**2. Proactive Credit Management**
- Monitor low balance users
- Reach out before $0 balance
- Offer credit packages
- Automate credit additions if possible

**3. Accurate Pricing Rules**
- Update pricing when Twilio changes rates
- Test pricing calculations
- Verify profit margins
- Document pricing strategy

**4. User Communication**
- Notify of pricing changes
- Explain credit system clearly
- Provide usage reports
- Offer cost-saving tips

**5. System Monitoring**
- Track total credits in circulation
- Monitor revenue vs. costs
- Identify high-usage users
- Detect unusual usage patterns

**6. Reporting and Analytics**
- Generate monthly financial reports
- Track profit margins
- Analyze user spending patterns
- Optimize pricing based on data

---

## Troubleshooting

### Campaign Paused Due to Insufficient Credits

**Problem**: Campaign stopped mid-execution

**Solution**:
1. Admin adds credits to user account
2. User goes to campaign
3. Clicks "Resume Campaign"
4. Campaign continues

**Prevention**:
- Enable low balance alerts
- Monitor balance before launch
- Maintain minimum buffer

---

### Credits Not Deducting

**Problem**: Campaign running but balance not decreasing

**Possible Causes**:
- Pricing rules not configured
- Queue workers not processing
- Database issue

**Solutions**:
1. Check pricing rules are active
2. Verify queue workers running
3. Check transaction log for errors
4. Contact admin/support

---

### Incorrect Credit Deductions

**Problem**: Charged wrong amount

**Check**:
1. View transaction details
2. Check pricing rule applied
3. Verify call duration
4. Review campaign settings

**If Error**:
1. Contact admin
2. Request manual adjustment
3. Admin refunds incorrect amount
4. Admin corrects pricing rule

---

### Cannot Purchase Credits

**Problem**: Purchase button not working

**Possible Causes**:
- Payment gateway not configured
- Admin-managed credits only
- Account restricted

**Solutions**:
1. Check if self-service enabled
2. Request credits from admin
3. Verify account status
4. Contact support

---

## Related Documentation

- [Campaign Management](CAMPAIGNS.md) - Creating campaigns
- [Admin Dashboard](../admin/ADMIN_DASHBOARD.md) - Admin features
- [User Management](../admin/USER_MANAGEMENT.md) - Managing users
- [Pricing Configuration](../admin/PRICING_CONFIGURATION.md) - Detailed pricing setup

---

**Need Help?** Contact your system administrator or check the [FAQ](../FAQ.md).

**Last Updated**: November 11, 2025
