# Twilio Integration Guide

This guide explains how to configure Twilio with Teleman AI to enable calling features.

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Creating a Twilio Account](#creating-a-twilio-account)
- [Obtaining Twilio Credentials](#obtaining-twilio-credentials)
- [Configuring Twilio in Teleman AI](#configuring-twilio-in-teleman-ai)
- [Purchasing Phone Numbers](#purchasing-phone-numbers)
- [Configuring Webhooks](#configuring-webhooks)
- [Testing Your Configuration](#testing-your-configuration)
- [Troubleshooting](#troubleshooting)

---

## Overview

Twilio is a cloud communications platform that powers Teleman AI's calling features. Integration requires:

- ✅ Twilio account
- ✅ Account SID and Auth Token
- ✅ At least one phone number
- ✅ Webhook configuration
- ✅ Sufficient Twilio balance

**What Twilio Provides:**
- Voice calling infrastructure
- Phone numbers
- Text-to-Speech (TTS)
- Call recording
- DTMF (keypad) support
- Answering Machine Detection (AMD)

---

## Prerequisites

Before you begin:

- [ ] Teleman AI installed and running
- [ ] Admin or Customer access
- [ ] Credit card for Twilio account
- [ ] Public URL for webhooks (with SSL recommended)

---

## Creating a Twilio Account

### Step 1: Sign Up

1. Go to [https://www.twilio.com/try-twilio](https://www.twilio.com/try-twilio)
2. Click **Sign up for free**
3. Fill in your details:
   - First name and last name
   - Email address
   - Password (strong password)
4. Click **Start your free trial**

### Step 2: Verify Your Information

1. **Email Verification**
   - Check your email
   - Click the verification link
   
2. **Phone Verification**
   - Enter your phone number
   - Receive and enter verification code

### Step 3: Complete Onboarding

Twilio will ask about your use case:
- Select **Voice** as your product
- Select **Automated calls** as your use case
- Choose **Node.js** or **PHP** as your language (doesn't matter for our integration)
- Choose **Pay as you go** for pricing

### Step 4: Upgrade Account (Required)

**⚠️ Trial accounts have limitations:**
- Can only call verified numbers
- Limited credits
- "Trial Account" announcement before calls

**To Upgrade:**
1. Go to **Console Dashboard**
2. Click **Upgrade** button
3. Enter billing information
4. Add at least $20 credit (recommended starting amount)

---

## Obtaining Twilio Credentials

### Finding Your Account SID and Auth Token

1. Log in to [Twilio Console](https://console.twilio.com/)
2. Go to **Dashboard** (homepage)
3. Locate **Account Info** section

You'll see:
- **Account SID**: Starts with "AC..." (34 characters)
- **Auth Token**: Click "Show" to reveal (32 characters)

**Example:**
```
Account SID: ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Auth Token: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**🔒 Security Note**: Never share these credentials publicly or commit them to version control.

### API Key (Optional - Advanced)

For enhanced security, you can use API Keys instead of Auth Token:

1. Go to **Account** → **API keys & tokens**
2. Click **Create API key**
3. Enter key name: "Teleman AI"
4. Select **Standard** key type
5. Click **Create API Key**
6. **Save the SID and Secret** (you can't view the secret again!)

---

## Configuring Twilio in Teleman AI

### For Admins (Global Configuration)

Admins can configure global Twilio settings for all users:

1. Log in as Admin
2. Go to **Settings** → **Twilio Configuration**
3. Enter **Global Twilio Credentials**:
   - Account SID
   - Auth Token
4. Click **Test Connection**
5. If successful, click **Save**

**Global Configuration Benefits:**
- All users share the same Twilio account
- Centralized billing
- Easier to manage
- Admin controls all phone numbers

### For Customers (Individual Configuration)

Customers can use their own Twilio accounts:

1. Log in as Customer
2. Go to **Settings** → **Twilio**
3. Click **Add Twilio Configuration**
4. Enter your credentials:
   - **Account SID**: Your Twilio Account SID
   - **Auth Token**: Your Twilio Auth Token
   - **Label**: "My Twilio Account" (optional, for reference)
5. Click **Test Connection**
6. If successful, click **Save**

**Individual Configuration Benefits:**
- Use your own Twilio account
- Separate billing
- Full control over your numbers
- Independent from admin

### Configuration Fields Explained

| Field | Description | Required |
|-------|-------------|----------|
| **Account SID** | Your Twilio Account identifier | ✅ Yes |
| **Auth Token** | Authentication token for API access | ✅ Yes |
| **API Key SID** | Alternative to Auth Token (advanced) | ❌ No |
| **API Secret** | Used with API Key | ❌ No |
| **Label** | Friendly name for this configuration | ❌ No |
| **Status** | Active/Inactive | Auto |

### Testing the Connection

After entering credentials, click **Test Connection**:

**Success:**
```
✅ Connection successful!
Account: Your Company Name
Status: Active
Phone Numbers: 2 available
```

**Failure:**
```
❌ Connection failed
Error: Invalid credentials
```

**Common Error Messages:**

- **"Invalid credentials"**: Check Account SID and Auth Token
- **"Account suspended"**: Verify your Twilio account status
- **"Insufficient permissions"**: Use main account credentials, not subaccount
- **"Network error"**: Check your internet connection

---

## Purchasing Phone Numbers

After configuring Twilio, you need at least one phone number for campaigns.

### Option 1: Purchase Directly from Twilio

**Via Twilio Console:**

1. Log in to [Twilio Console](https://console.twilio.com/)
2. Go to **Phone Numbers** → **Buy a number**
3. Select your country
4. Choose number type:
   - **Local**: Best for specific area codes
   - **Toll-Free**: Professional, nationwide
5. Select capabilities:
   - ✅ Voice (Required)
   - SMS (Optional)
6. Browse available numbers
7. Click **Buy** on your preferred number
8. Confirm purchase

**Costs (USA):**
- Local: ~$1.00/month
- Toll-Free: ~$2.00/month
- Voice calls: ~$0.013/minute

### Option 2: Request Through Teleman AI

**For Customers:**

1. Go to **Phone Numbers**
2. Click **Request New Number**
3. Fill in request form:
   - Country
   - Area code (optional)
   - Number type (Local/Toll-Free)
   - Reason for request
4. Submit request
5. Wait for Admin approval

**For Admins:**

1. Go to **Admin** → **Phone Numbers**
2. Click **Sync Twilio Numbers**
3. Available Twilio numbers appear
4. Assign numbers to users
5. Or purchase new numbers directly

### Configuring Phone Numbers for Campaigns

After purchasing:

1. Go to **Phone Numbers** in Teleman AI
2. Your purchased numbers appear automatically
3. Numbers are now available when creating campaigns

**Phone Number Settings:**
- **Friendly Name**: Give it a recognizable name
- **Assigned To**: Which user owns this number
- **Status**: Active/Inactive
- **Capabilities**: Voice, SMS

---

## Configuring Webhooks

Webhooks allow Twilio to communicate with Teleman AI about call events.

### Required Webhooks

Teleman AI needs webhooks for:

1. **Call Status Updates**: Track call progress
2. **Recording Completed**: Process call recordings
3. **DTMF Input**: Capture keypad presses

### Automatic Webhook Configuration

Teleman AI automatically configures webhooks when you:
- Create a campaign
- Use a phone number
- Make a call

**No manual configuration needed** in most cases.

### Manual Webhook Setup (Advanced)

If automatic configuration fails, set up manually:

**Step 1: Get Webhook URLs**

Your Teleman AI webhook URLs (replace `your-domain.com`):

```
Call Status Callback:
https://your-domain.com/api/twilio/call-status

Recording Callback:
https://your-domain.com/api/twilio/recording

DTMF Callback:
https://your-domain.com/api/twilio/dtmf
```

**Step 2: Configure in Twilio**

1. Go to Twilio Console
2. Navigate to **Phone Numbers** → **Manage Numbers**
3. Click on your phone number
4. Scroll to **Voice Configuration**
5. Set:
   - **A CALL COMES IN**: Webhook → `https://your-domain.com/api/twilio/voice`
   - **HTTP Method**: POST
6. Scroll to **Voice & Fax** → **Status Callback**:
   - URL: `https://your-domain.com/api/twilio/call-status`
   - Method: POST
7. Click **Save**

### Webhook Security

**Enable Webhook Validation:**

In your `.env` file:
```env
TWILIO_VALIDATE_WEBHOOKS=true
```

This ensures only Twilio can send requests to your webhooks.

**SSL Certificate Required:**

Twilio requires HTTPS for production webhooks:
- ✅ `https://your-domain.com/api/twilio/...`
- ❌ `http://your-domain.com/api/twilio/...`

For testing, you can use ngrok:
```bash
ngrok http 80
```

---

## Testing Your Configuration

### Test 1: Verify Credentials

1. Go to **Settings** → **Twilio**
2. Click **Test Connection**
3. Verify success message

### Test 2: Make a Test Call

**Using Softphone:**

1. Go to **Calls** → **Softphone**
2. Enter your own phone number
3. Click **Call**
4. Answer the call
5. Verify you hear the message

**Using Campaign:**

1. Create a test campaign
2. Add only your phone number
3. Use a simple message: "This is a test call"
4. Launch campaign
5. Verify you receive the call

### Test 3: Check Call Logs

1. Go to **Calls** → **Call Logs**
2. Verify your test call appears
3. Check status is "completed"
4. Verify duration is recorded

### Test 4: Verify Recording (if enabled)

1. Enable recording in campaign settings
2. Make a test call
3. Go to **Call Logs**
4. Click on the call
5. Play back recording

### Test 5: Test DTMF (if enabled)

1. Create campaign with DTMF enabled
2. Prompt: "Press 1 to continue"
3. Make test call
4. Press 1 during call
5. Verify DTMF response is recorded

---

## Troubleshooting

### "Authentication Failed" Error

**Possible Causes:**
- Incorrect Account SID or Auth Token
- Expired Auth Token
- Using subaccount credentials

**Solutions:**
1. Re-copy credentials from Twilio Console
2. Ensure no extra spaces in credentials
3. Use main account credentials, not subaccount
4. Regenerate Auth Token if needed

---

### Calls Not Connecting

**Possible Causes:**
- Invalid phone number format
- Insufficient Twilio balance
- Blocked/invalid caller ID
- Geographic restrictions

**Solutions:**
1. Use E.164 format: +1234567890
2. Check Twilio balance: [Console](https://console.twilio.com/)
3. Verify caller ID is a Twilio number
4. Check Twilio's geographic permissions

---

### "429 Too Many Requests" Error

**Cause**: Exceeding Twilio rate limits

**Solutions:**
1. Reduce concurrent calls in campaign settings
2. Enable rate limiting in `config/campaigns.php`
3. Contact Twilio to increase limits
4. Spread calls over longer time period

---

### Webhooks Not Receiving Data

**Possible Causes:**
- Incorrect webhook URL
- Firewall blocking Twilio
- SSL certificate issues
- Application error

**Solutions:**
1. Verify webhook URLs are correct
2. Check firewall allows Twilio IPs
3. Ensure SSL certificate is valid
4. Check `storage/logs/laravel.log` for errors

**Test Webhook:**
```bash
# Test webhook manually
curl -X POST https://your-domain.com/api/twilio/call-status \
  -d "CallSid=CAxxxxxxx" \
  -d "CallStatus=completed"
```

---

### Recording Not Saving

**Possible Causes:**
- Recording not enabled
- Webhook not configured
- Storage permissions
- Twilio recording settings

**Solutions:**
1. Enable recording in campaign settings
2. Verify recording webhook URL
3. Check `storage/app/recordings` permissions
4. Test with single call first

---

### High Call Failure Rate

**Possible Causes:**
- Invalid phone numbers
- Numbers on DNC list
- Carrier blocking
- Poor message quality

**Solutions:**
1. Validate phone numbers before importing
2. Check DNC compliance
3. Use verified caller ID
4. Improve message script (shorter, clearer)
5. Call during appropriate hours

---

### "Insufficient Balance" Error

**Cause**: Twilio account has no funds

**Solutions:**
1. Log in to Twilio Console
2. Add funds to your account
3. Set up auto-recharge
4. Monitor balance regularly

**Auto-Recharge Setup:**
1. Twilio Console → **Billing**
2. Click **Configure Auto-Recharge**
3. Set threshold: $10
4. Set recharge amount: $20
5. Save

---

## Twilio Best Practices

### Cost Optimization

**Monitor Usage:**
- Check Twilio usage dashboard daily
- Set up billing alerts
- Track cost per campaign

**Reduce Costs:**
- Use TTS instead of audio files (no TTS charges from Twilio)
- Keep calls short (under 60 seconds)
- Avoid excessive retries
- Call during off-peak hours (if available)

### Compliance

**TCPA Compliance (USA):**
- Register your numbers with Twilio
- Verify caller ID registration
- Maintain consent records

**International Calling:**
- Enable geographic permissions in Twilio
- Check country-specific regulations
- Verify number formats per country

### Security

**Protect Credentials:**
- Never commit to version control
- Use environment variables
- Rotate Auth Tokens regularly
- Use API Keys for production

**Webhook Security:**
- Always use HTTPS
- Enable signature validation
- Whitelist Twilio IPs (optional)

### Phone Number Management

**Number Hygiene:**
- Release unused numbers to save costs
- Register numbers for compliance
- Use local numbers for local campaigns
- Monitor number reputation

---

## Twilio Pricing Reference

### Voice Costs (USA - Approximate)

| Service | Cost |
|---------|------|
| **Outbound calls** | $0.013/minute |
| **Inbound calls** | $0.0085/minute |
| **Local number** | $1.00/month |
| **Toll-free number** | $2.00/month |
| **Recording** | $0.0025/minute |
| **TTS (Polly)** | $4.00/million characters |

**Example Campaign Cost:**

Campaign with 1,000 calls, average 1 minute each:
- Outbound calls: 1,000 × $0.013 = $13.00
- Recording (optional): 1,000 × $0.0025 = $2.50
- **Total**: ~$15.50

**💡 Tip**: Teleman AI's credit system tracks costs automatically.

---

## Additional Resources

### Twilio Documentation

- [Twilio Console](https://console.twilio.com/)
- [Twilio Voice API](https://www.twilio.com/docs/voice)
- [TwiML Reference](https://www.twilio.com/docs/voice/twiml)
- [Twilio Support](https://support.twilio.com/)

### Teleman AI Resources

- [Campaign Management](../features/CAMPAIGNS.md)
- [Phone Number Management](../features/PHONE_NUMBERS.md)
- [Softphone Guide](../features/SOFTPHONE.md)
- [Credits System](../features/CREDITS.md)

---

## Getting Help

**Twilio Issues:**
- Twilio Support: [support.twilio.com](https://support.twilio.com/)
- Twilio Status: [status.twilio.com](https://status.twilio.com/)

**Teleman AI Issues:**
- Check [Troubleshooting Guide](../TROUBLESHOOTING.md)
- Review [FAQ](../FAQ.md)
- Contact your administrator

---

**Next Steps:**
- [Create Your First Campaign](../features/CAMPAIGNS.md)
- [Import Contacts](../features/CONTACTS.md)
- [Configure Phone Numbers](../features/PHONE_NUMBERS.md)
