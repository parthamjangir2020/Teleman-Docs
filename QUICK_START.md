# Quick Start Guide

Get up and running with Teleman AI in minutes! This guide will walk you through your first campaign from start to finish.

## 📋 What You'll Learn

In this guide, you'll:
- ✅ Configure your Twilio account
- ✅ Import your first contacts
- ✅ Create and launch a campaign
- ✅ Monitor campaign progress
- ✅ View analytics and results

**Time Required**: Approximately 20-30 minutes

---

## Prerequisites

Before you begin, ensure:

- [ ] Teleman AI is installed and running
- [ ] You have login credentials (Admin or Customer role)
- [ ] You have a Twilio account (or will create one)
- [ ] You have a credit card for Twilio
- [ ] You have a list of phone numbers to call

**Don't have these yet?** Check the [Installation Guide](INSTALLATION.md).

---

## Step 1: First Login (5 minutes)

### 1.1 Access Teleman AI

Open your browser and navigate to your Teleman AI URL:
```
https://your-domain.com
```

### 1.2 Log In

Enter your credentials created during installation:
- **Email**: Your admin email
- **Password**: Your admin password

Click **Sign In**.

### 1.3 Explore the Dashboard

You'll see the main dashboard with:
- **Sidebar Navigation**: Access all features
- **Dashboard Widgets**: Statistics and quick actions
- **Top Bar**: Search, notifications, profile menu

**First-time users**: The dashboard may be empty. That's normal!

---

## Step 2: Configure Twilio (10 minutes)

### 2.1 Create Twilio Account

If you don't have a Twilio account:

1. Go to [https://www.twilio.com/try-twilio](https://www.twilio.com/try-twilio)
2. Sign up for a free trial
3. Verify your email and phone
4. **Upgrade your account** (trial accounts have limitations)
5. Add at least $20 credit

### 2.2 Get Twilio Credentials

1. Log in to [Twilio Console](https://console.twilio.com/)
2. On the dashboard, find **Account Info**
3. Copy your:
   - **Account SID** (starts with "AC...")
   - **Auth Token** (click "Show" to reveal)

### 2.3 Configure in Teleman AI

1. In Teleman AI, go to **Settings** → **Twilio**
2. Click **Add Configuration** (or **Configure Twilio**)
3. Enter your credentials:
   - Paste **Account SID**
   - Paste **Auth Token**
4. Click **Test Connection**
5. If successful ✅, click **Save**

**💡 Tip**: Keep your Twilio Console open in another tab for easy reference.

### 2.4 Get a Phone Number

You need a phone number to make calls:

**Option A: Purchase from Twilio**
1. In Twilio Console, go to **Phone Numbers** → **Buy a number**
2. Select your country (e.g., United States)
3. Choose **Local** or **Toll-Free**
4. Find a number you like
5. Click **Buy**

**Option B: Request in Teleman AI** (if Admin-managed)
1. Go to **Phone Numbers**
2. Click **Request Number**
3. Fill in the request form
4. Wait for Admin approval

After purchasing, the number will automatically appear in Teleman AI within a few minutes.

**Verify**: Go to **Phone Numbers** in Teleman AI and confirm your number is listed.

---

## Step 3: Import Contacts (5 minutes)

### 3.1 Prepare Your Contact List

Create a CSV file with your contacts. Here's a simple example:

**contacts.csv**
```csv
phone,first_name,last_name,email
+1234567890,John,Doe,john@example.com
+1987654321,Jane,Smith,jane@example.com
+1555123456,Bob,Johnson,bob@example.com
```

**Important CSV Rules:**
- `phone` column is **required**
- Use international format: `+1234567890`
- Save as CSV (comma-separated values)

**💡 Quick Test**: Start with just 2-3 contacts (including your own number) for testing.

### 3.2 Import Contacts

1. Go to **Contacts** → **Import Contacts**
2. Click **Choose File** and select your CSV
3. Click **Upload**
4. **Map columns**:
   - Match CSV columns to contact fields
   - At minimum, map the `phone` column
5. Click **Preview Import**
6. Review the contacts
7. Click **Confirm Import**

**Success!** Your contacts are now imported.

### 3.3 Verify Import

1. Go to **Contacts** → **All Contacts**
2. You should see your imported contacts listed
3. Click on one to view details

---

## Step 4: Create Your First Campaign (8 minutes)

### 4.1 Start Campaign Creation

1. Go to **Campaigns** in the sidebar
2. Click **Create Campaign** button

### 4.2 Configure Basic Settings

**Campaign Name**:
```
My First Test Campaign
```

**Campaign Type**: Select **Voice (Text-to-Speech)**

**Phone Number**: Select your Twilio number from the dropdown

### 4.3 Write Your Message

In the **Message Script** field, enter:

```
Hello {first_name}, this is a test message from Teleman AI. 
This is an automated call to demonstrate the campaign system. 
Thank you for testing with us. Goodbye!
```

**💡 Notice**: We used `{first_name}` - this will be replaced with each contact's actual name.

### 4.4 Configure Voice Settings

- **Voice**: Select **Polly.Joanna** (female) or **Polly.Matthew** (male)
- **Language**: en-US (English - United States)

### 4.5 Set Call Settings

- **Max Concurrent Calls**: 5 (good for testing)
- **Call Timeout**: 60 seconds
- **Answer Delay**: 2 seconds
- **Max Retry Attempts**: 2
- **Retry Delay**: 30 minutes

### 4.6 Configure Variables (Optional)

Since we used `{first_name}`:

**Expected Variables**: Add `first_name`

**Campaign Variables** (defaults for contacts without a name):
```json
{
  "first_name": "there"
}
```

This way, if a contact has no first name, the message will say "Hello there" instead of "Hello ".

### 4.7 Add Contacts to Campaign

Scroll down to **Contacts** section:

**Option A: Select from Contact Lists**
1. Click **Add from Contacts**
2. Select the contacts you imported earlier
3. Click **Add Selected**

**Option B: Import New CSV**
1. Click **Import CSV**
2. Upload your contact file
3. Map columns
4. Import

**Option C: Add Manually** (for quick testing)
1. Click **Add Contact**
2. Enter a phone number (your own for testing!)
3. Enter first name
4. Click **Add**

**💡 Pro Tip**: For your first test, add only YOUR phone number so you can test safely.

### 4.8 Review and Save

1. Review all settings
2. Click **Save Draft** (don't launch yet!)

---

## Step 5: Test Your Campaign (3 minutes)

Before launching to all contacts, test with yourself:

### 5.1 Create a Test Campaign

1. Edit your campaign
2. In the Contacts section, remove all contacts except YOUR phone number
3. Make sure only your number is listed

### 5.2 Launch Test Campaign

1. Click **Launch Campaign**
2. Confirm the launch

### 5.3 Answer Your Phone!

Within seconds to minutes, you should receive a call:
- Answer the call
- Listen to the full message
- Verify it sounds correct

### 5.4 Check Call Status

1. Go to **Calls** → **Call Logs**
2. You should see your test call
3. Status should be "completed"
4. Verify duration is recorded

**If something went wrong**: Check the [Troubleshooting](#troubleshooting-quick-fixes) section below.

---

## Step 6: Launch Full Campaign (2 minutes)

If your test was successful:

### 6.1 Add All Contacts

1. Edit your campaign (it's now "completed" status)
2. Or create a new campaign with the same settings
3. Add all your contacts
4. Review settings

### 6.2 Launch Campaign

1. Click **Launch Campaign**
2. Confirm

The campaign will now call all your contacts!

### 6.3 Monitor Progress

Watch real-time progress:

1. Stay on the campaign page
2. Or go to **Campaigns** and click on your campaign
3. Watch the metrics update:
   - Total Called
   - Total Answered
   - Progress Percentage

**Refresh the page** to see latest updates (or it auto-refreshes every 30 seconds).

---

## Step 7: View Analytics (2 minutes)

After your campaign completes (or while it's running):

### 7.1 Open Campaign Analytics

1. Go to **Campaigns**
2. Click on your campaign
3. Click **Analytics** tab (or **View Analytics** button)

### 7.2 Review Metrics

You'll see:

**Summary Metrics:**
- Total Contacts
- Total Calls Made
- Total Answered
- Success Rate
- Average Duration

**Charts:**
- Calls per hour timeline
- Success rate over time
- Call status distribution (pie chart)

**Contact Details:**
- List of all contacts
- Call status for each
- Call duration
- Timestamps

### 7.3 Export Results

1. Click **Export Data**
2. Choose format: CSV or Excel
3. Download the file

The export includes all call details for your records.

---

## Next Steps

Congratulations! 🎉 You've successfully:
- ✅ Configured Twilio
- ✅ Imported contacts
- ✅ Created a campaign
- ✅ Made calls
- ✅ Viewed analytics

### What to Explore Next

**Beginner:**
- [Create Campaign Templates](features/CAMPAIGN_TEMPLATES.md) - Save time on future campaigns
- [Organize Contacts with Lists](features/CONTACT_LISTS.md) - Group contacts by category
- [Enable Call Recording](features/CALL_RECORDING.md) - Record calls for quality assurance

**Intermediate:**
- [Use DTMF for Interactive Responses](features/DTMF.md) - Let contacts press keys
- [Configure AMD (Answering Machine Detection)](features/AMD.md) - Handle voicemail
- [Use Custom Variables](features/CUSTOM_VARIABLES.md) - Personalize messages

**Advanced:**
- [Manage Multiple Users](admin/USER_MANAGEMENT.md) - Add team members
- [Customize Theme](admin/THEME_CUSTOMIZATION.md) - Brand your platform
- [Configure Credits System](features/CREDITS.md) - Manage billing

---

## Troubleshooting Quick Fixes

### Campaign Won't Launch

**Problem**: "Campaign failed to start" error

**Solutions**:
1. Check credit balance (Settings → Credits)
2. Verify Twilio credentials are saved
3. Ensure at least 1 contact is added
4. Check queue workers are running:
   ```bash
   php artisan queue:work
   ```

---

### Not Receiving Test Call

**Problem**: Launched campaign but no call received

**Solutions**:
1. **Check phone number format**: Must be +1234567890 (with country code)
2. **Check Twilio balance**: Log in to Twilio Console
3. **Check call logs**: Go to Calls → Call Logs, look for errors
4. **Verify queue workers**: Should be running
5. **Wait 2-3 minutes**: Calls may be queued

---

### Calls Failing

**Problem**: Call logs show "failed" status

**Solutions**:
1. **Verify phone numbers** are valid and in correct format
2. **Check Twilio Console** for error messages
3. **Ensure caller ID** (your Twilio number) is active
4. **Test with your own number** first

---

### Poor Call Quality

**Problem**: Call sounds robotic or unclear

**Solutions**:
1. **Try different voice**: Switch from Joanna to Matthew or vice versa
2. **Simplify message**: Shorter sentences, fewer special characters
3. **Add pauses**: Use periods and commas for natural breaks
4. **Check internet connection**: Slow connection affects quality

---

### Variables Not Working

**Problem**: Message says "Hello {first_name}" instead of actual name

**Solutions**:
1. **Check variable spelling**: Must match exactly (case-sensitive)
2. **Verify contact data**: Contact must have that field filled
3. **Use campaign variables**: Set defaults for missing data
4. **Check curly braces**: Must be `{variable}`, not `[variable]` or `<variable>`

---

## Helpful Commands

### Check Queue Workers (Linux/Mac)

```bash
# Check if workers are running
ps aux | grep "queue:work"

# Start worker manually
php artisan queue:work

# View queue status
php artisan queue:monitor
```

### Check Queue Workers (Windows)

```powershell
# Start workers
php artisan queue:work

# Or use provided script
.\scripts\start-queue-workers.ps1
```

### View Logs

```bash
# View Laravel logs
tail -f storage/logs/laravel.log

# On Windows
Get-Content storage\logs\laravel.log -Tail 50 -Wait
```

---

## Tips for Success

### Contact Management
- ✅ Always test with your own number first
- ✅ Clean your contact list (remove duplicates)
- ✅ Use consistent phone number format
- ✅ Keep contact data updated

### Campaign Best Practices
- ✅ Keep messages under 30 seconds
- ✅ Use clear, professional language
- ✅ Call during appropriate hours (9 AM - 9 PM local time)
- ✅ Start with small batches (10-50 contacts) to test
- ✅ Monitor campaigns in real-time

### Cost Management
- ✅ Start with small Twilio credit ($20)
- ✅ Monitor credit usage in dashboard
- ✅ Set up low balance alerts
- ✅ Keep messages short to save on call time

---

## Video Tutorials (Coming Soon)

Check our documentation site for video tutorials:
- Setting up Twilio (5 min)
- Creating your first campaign (10 min)
- Importing contacts (5 min)
- Understanding analytics (8 min)

---

## Getting Help

**Documentation:**
- [Full Installation Guide](INSTALLATION.md)
- [Campaign Management Guide](features/CAMPAIGNS.md)
- [Twilio Integration Guide](admin/TWILIO_INTEGRATION.md)
- [FAQ](FAQ.md)

**Support:**
- Check [Troubleshooting Guide](TROUBLESHOOTING.md)
- Review application logs
- Contact your system administrator

---

**Congratulations on completing the Quick Start Guide!** 🚀

You're now ready to use Teleman AI effectively. Explore more features and optimize your campaigns!

**Need more help?** Check out our comprehensive [Feature Guides](INDEX.md#core-features).
