# Campaign Management Guide

This comprehensive guide covers everything you need to know about creating, managing, and optimizing calling campaigns in Teleman AI.

## 📋 Table of Contents

- [Overview](#overview)
- [Campaign Types](#campaign-types)
- [Creating a Campaign](#creating-a-campaign)
- [Campaign Configuration](#campaign-configuration)
- [Launching Campaigns](#launching-campaigns)
- [Monitoring Campaigns](#monitoring-campaigns)
- [Campaign Analytics](#campaign-analytics)
- [Campaign Templates](#campaign-templates)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

Campaigns are automated calling sequences that allow you to reach multiple contacts with AI-powered messages, text-to-speech, or pre-recorded audio.

### What You Can Do

- ✅ Create automated calling campaigns
- ✅ Use AI to generate personalized messages
- ✅ Schedule campaigns for specific times
- ✅ Track real-time progress
- ✅ Pause and resume campaigns
- ✅ Configure call behavior (DTMF, AMD, recording)
- ✅ Analyze campaign performance
- ✅ Save campaigns as reusable templates

### Campaign Lifecycle

```
Draft → Scheduled → Running → Paused (optional) → Completed
```

1. **Draft**: Campaign is being created/edited
2. **Scheduled**: Campaign is scheduled for future launch
3. **Running**: Campaign is actively making calls
4. **Paused**: Campaign temporarily stopped (can be resumed)
5. **Completed**: All contacts have been called

---

## Campaign Types

Teleman AI supports two primary campaign types:

### 1. Voice Campaigns (TTS)

**Text-to-Speech campaigns** convert your message script into voice using AI voices.

**Best for:**
- Dynamic, personalized messages with variables
- Quick campaign setup
- Multi-language support
- Cost-effective at scale

**Features:**
- Choose from multiple voices (male/female)
- Select language and accent
- Use custom variables (e.g., {first_name})
- AI message generation assistance

### 2. Audio File Campaigns

**Pre-recorded audio campaigns** play uploaded audio files during calls.

**Best for:**
- Professional voice recordings
- Consistent message delivery
- Marketing campaigns
- Compliance requirements (pre-approved scripts)

**Features:**
- Upload MP3/WAV files
- Reuse audio across campaigns
- Professional voice talent
- Exact message control

---

## Creating a Campaign

### Step 1: Access Campaign Creation

1. Log in to Teleman AI
2. Go to **Campaigns** in the sidebar
3. Click **Create Campaign** button

### Step 2: Basic Information

**Campaign Name** (Required)  
Enter a descriptive name for your campaign.
- Example: "Black Friday Promotion 2025"

**Campaign Type** (Required)  
Choose campaign type:
- **Voice (TTS)**: Text-to-speech
- **Audio File**: Pre-recorded audio

**Phone Number** (Required)  
Select which phone number to use as caller ID:
- Choose from your assigned phone numbers
- Request a new number if needed

### Step 3: Message Configuration

#### For Voice (TTS) Campaigns:

**Message Script**  
Enter your campaign message:

```
Hello {first_name}, this is a friendly reminder about your appointment 
on {appointment_date} at {appointment_time}. Please reply 1 to confirm 
or 2 to reschedule. Thank you!
```

**💡 Pro Tip**: Use the **AI Message Generator** to create professional scripts:
1. Click "Generate with AI"
2. Describe your campaign goal
3. Review and customize the generated message
4. Insert into your campaign

**Voice Settings:**
- **Voice**: Choose from available voices
  - Female: Joanna, Kendra, Kimberly, Salli, Ivy
  - Male: Matthew, Joey
- **Language**: Select language (default: en-US)
- **Gender**: Male/Female preference

#### For Audio File Campaigns:

1. Click **Upload Audio File**
2. Select an MP3 or WAV file (max 10MB)
3. Preview the audio
4. Or choose from previously uploaded files

**Audio File Requirements:**
- Format: MP3 or WAV
- Max size: 10 MB
- Recommended: 16-bit, 8kHz mono WAV for best quality
- Max duration: 5 minutes

### Step 4: Custom Variables

If using variables in your message (e.g., `{first_name}`), configure them:

**Expected Variables:**
List all variables used in your script:
- `first_name`
- `appointment_date`
- `appointment_time`

**Campaign-Level Variables:**
Set default values for missing contact data:
- `company_name`: "Your Company"
- `support_phone`: "1-800-555-0100"

**✅ Benefit**: Contacts without specific data will still receive valid messages.

### Step 5: Call Settings

**Call Timeout**  
Maximum call duration (seconds)
- Default: 60 seconds
- Range: 30-300 seconds

**Answer Delay**  
Delay before speaking (seconds)
- Default: 2 seconds
- Helps ensure recipient is ready
- Range: 0-10 seconds

**Max Concurrent Calls**  
Number of simultaneous calls
- Default: 5
- Range: 1-50 (based on your system capacity)
- Higher = faster campaign completion
- Lower = more server resources available

**Retry Settings:**
- **Max Retry Attempts**: How many times to retry failed calls (0-5)
- **Retry Delay**: Minutes between retry attempts (5-120)

### Step 6: Advanced Features

#### Enable Call Recording

Record calls for quality assurance and compliance:

- **Enable Recording**: Yes/No toggle
- **Recording Mode**: 
  - `record-from-answer`: Start recording when call is answered
  - `record-from-ringing`: Start recording from ring
- **Max Recording Length**: 30-300 seconds

**💡 Recordings are stored securely and can be played back later.**

#### Enable DTMF (Interactive Responses)

Allow contacts to press keys during the call:

**Enable DTMF**: Yes/No toggle

**DTMF Configuration:**
- **Prompt Message**: "Press 1 to confirm, 2 to reschedule, or 3 to cancel"
- **Number of Digits**: How many digits to collect (1-5)
- **Timeout**: Seconds to wait for input (3-10)

**DTMF Actions (JSON):**

```json
{
  "1": "confirmed",
  "2": "reschedule",
  "3": "cancelled",
  "default": "no_response"
}
```

**Use Cases:**
- Appointment confirmations
- Survey responses
- Opt-out requests
- Call routing

#### Enable AMD (Answering Machine Detection)

Detect if a voicemail answers the call:

**Enable AMD**: Yes/No toggle

**AMD Action:**
- **Continue**: Leave message on voicemail
- **Hangup**: End call if voicemail detected
- **Human Only**: Only speak to live humans

**⚠️ Note**: AMD may add 4-5 seconds delay to call connection.

### Step 7: Add Contacts

You have three options to add contacts:

**Option 1: Select from Contact Lists**
1. Click **Add from Lists**
2. Select existing contact lists
3. Choose specific contacts or entire lists

**Option 2: Import from CSV**
1. Click **Import CSV**
2. Upload CSV file with columns:
   - `phone` (required)
   - `first_name`, `last_name`
   - Any custom variables
3. Map CSV columns to campaign variables
4. Preview and confirm import

**Option 3: Manual Entry**
1. Click **Add Contact Manually**
2. Enter phone number and details
3. Fill in variable values
4. Click **Add**

**CSV Import Example:**

```csv
phone,first_name,last_name,appointment_date,appointment_time
+1234567890,John,Doe,2025-11-15,10:00 AM
+1987654321,Jane,Smith,2025-11-15,11:30 AM
```

### Step 8: Schedule or Save

**Option 1: Save as Draft**
- Click **Save Draft**
- Campaign saved for later editing
- No calls will be made

**Option 2: Schedule for Later**
- Click **Schedule**
- Select date and time
- Campaign will automatically start at scheduled time
- **Note**: Ensure queue workers are running!

**Option 3: Launch Immediately**
- Click **Launch Campaign**
- Calls begin immediately
- Monitor progress in real-time

---

## Campaign Configuration

### Campaign Capacity Limits

**System-wide Limits:**
- Max campaigns running simultaneously: 20
- Max contacts per campaign: 100,000
- System-wide max concurrent calls: 1,000

**Campaign-Level Limits:**
- Max concurrent calls per campaign: 50
- Call timeout: 30-300 seconds
- Retry attempts: 0-5
- Retry delay: 5-120 minutes

### Performance Settings

**Contact Batch Size**: 200  
Number of contacts processed per iteration.

**Rate Limit**: 60 calls/minute  
Maximum calls initiated per minute (prevents Twilio throttling).

**Job Retry Delay**: 10 seconds  
Delay before retrying if no call slots available.

**Memory Limit**: 256 MB per job  
Allocated memory for campaign processing.

### Call Quality Settings

**Default Voice**: Polly.Joanna  
Default text-to-speech voice.

**Default Language**: en-US  
Default language for TTS.

**Answer Delay**: 2 seconds  
Default delay before message starts.

---

## Launching Campaigns

### Pre-Launch Checklist

Before launching a campaign, verify:

- [ ] Campaign name is descriptive
- [ ] Message script is correct (no typos)
- [ ] Variables are properly configured
- [ ] Phone number is assigned and active
- [ ] Contacts are imported (min. 1 contact)
- [ ] Call settings are appropriate
- [ ] Twilio credentials are configured
- [ ] Credit balance is sufficient
- [ ] Queue workers are running

### Launching Methods

#### Immediate Launch

1. Go to **Campaigns**
2. Click on your campaign
3. Click **Launch Campaign**
4. Confirm launch
5. Campaign status changes to **Running**

#### Scheduled Launch

1. Edit campaign
2. Set **Scheduled At** date/time
3. Save campaign
4. Campaign will auto-start at scheduled time

**⚠️ Important**: Ensure your server's cron jobs are configured correctly for scheduled campaigns.

### Campaign States

| State | Description | Actions Available |
|-------|-------------|-------------------|
| **Draft** | Not yet launched | Edit, Launch, Schedule, Delete |
| **Scheduled** | Waiting for start time | Edit, Launch Now, Cancel Schedule, Delete |
| **Running** | Actively calling | Pause, View Progress, Analytics |
| **Paused** | Temporarily stopped | Resume, Edit (limited), Delete |
| **Completed** | All calls finished | View Analytics, Export, Clone, Delete |

---

## Monitoring Campaigns

### Real-Time Dashboard

View campaign progress in real-time:

**Overview Metrics:**
- **Total Contacts**: Number of contacts in campaign
- **Total Called**: Contacts that have been called
- **Total Answered**: Calls answered by recipient
- **Total Failed**: Calls that failed
- **Progress**: Percentage completed
- **Answer Rate**: Percentage of answered calls

**Status Indicators:**
- 🟢 **Running**: Campaign is active
- 🟡 **Paused**: Campaign is paused
- 🔵 **Scheduled**: Waiting to start
- ⚪ **Draft**: Not launched
- ⚫ **Completed**: Finished

### Contact Status Tracking

Each contact has a status:

| Status | Description |
|--------|-------------|
| **Pending** | Not yet called |
| **Calling** | Call in progress |
| **Completed** | Call completed successfully |
| **Failed** | Call failed |
| **Busy** | Line was busy |
| **No Answer** | No one answered |
| **Voicemail** | Voicemail detected (if AMD enabled) |

### Filtering and Searching

Filter contacts by:
- Status (Pending, Completed, Failed, etc.)
- Search by name or phone number
- Date added
- DTMF responses

### Campaign Actions

**While Running:**
- **Pause**: Temporarily stop campaign
- **View Analytics**: Real-time statistics
- **Export Data**: Download results as CSV

**When Paused:**
- **Resume**: Continue campaign
- **Edit Contacts**: Add/remove contacts (limited)
- **Delete**: Cancel and delete campaign

**When Completed:**
- **View Results**: Full analytics
- **Export**: Download complete report
- **Clone**: Create new campaign with same settings
- **Save as Template**: Reuse configuration

---

## Campaign Analytics

### Campaign Performance Metrics

Access detailed analytics:

1. Go to **Campaigns**
2. Click on a campaign
3. Click **Analytics** tab

**Key Metrics:**

**Call Volume:**
- Total calls initiated
- Calls answered
- Calls failed
- Average call duration

**Performance:**
- Answer rate (%)
- Success rate (%)
- Failure rate (%)
- Retry success rate

**Timeline:**
- Calls per hour chart
- Success rate over time
- Peak calling times

**Cost Analysis:**
- Total credits used
- Average cost per call
- Total campaign cost
- ROI estimates (if revenue tracked)

**DTMF Responses** (if enabled):
- Response distribution (1, 2, 3, etc.)
- Response rate (%)
- Most common response

**Contact Engagement:**
- First-call success rate
- Retry effectiveness
- Time to completion

### Exporting Analytics

Export campaign data as CSV:

1. Open campaign analytics
2. Click **Export Data**
3. Select data range
4. Choose export format (CSV/Excel)
5. Download file

**Export Includes:**
- Contact details
- Call status
- Call duration
- DTMF responses
- Timestamps
- Cost per call

---

## Campaign Templates

Save campaigns as reusable templates for faster setup.

### Creating a Template

**From Existing Campaign:**
1. Open a completed or draft campaign
2. Click **Save as Template**
3. Enter template name
4. Add description
5. Select category (optional)
6. Save template

**From Scratch:**
1. Go to **Campaign Templates**
2. Click **Create Template**
3. Configure all campaign settings
4. Save template

### Using a Template

1. Go to **Campaign Templates**
2. Browse available templates
3. Click **Use Template**
4. Template settings are copied to new campaign
5. Customize as needed
6. Add contacts
7. Launch campaign

### Template Categories

Organize templates by category:

- **Sales**: Sales outreach, lead generation
- **Support**: Customer support, notifications
- **Marketing**: Promotions, announcements
- **Reminders**: Appointment reminders, follow-ups
- **Surveys**: Feedback collection, polls
- **Emergency**: Urgent notifications, alerts

### Managing Templates

**Edit Template:**
- Click on template
- Update settings
- Save changes
- **Note**: Changes don't affect campaigns already using the template

**Delete Template:**
- Click on template
- Click **Delete**
- Confirm deletion

**Share Template** (Coming Soon):
- Share templates with team members
- Import community templates

---

## Best Practices

### Message Scripting

✅ **Do:**
- Keep messages under 30 seconds
- Use clear, professional language
- Personalize with variables
- Include call-to-action
- Test with yourself first

❌ **Don't:**
- Use all caps (sounds aggressive)
- Include complex instructions
- Use jargon or acronyms
- Make messages too long
- Forget to identify your company

**Good Example:**
```
Hello {first_name}, this is Sarah from ABC Medical. We're confirming 
your appointment on {date} at {time}. Press 1 to confirm or 2 to 
reschedule. Thank you!
```

**Bad Example:**
```
HEY {first_name}!!! THIS IS AN AUTOMATED MESSAGE FROM OUR SYSTEM 
REGARDING YOUR SCHEDULED MEETING WHICH IS PLANNED FOR {date} AT 
THE TIME OF {time} AND WE NEED YOU TO CONFIRM BY PRESSING 1 OR 
IF YOU WANT TO CHANGE IT PRESS 2 OR...
```

### Timing Optimization

**Best Times to Call:**
- **Business calls**: 10 AM - 12 PM, 2 PM - 4 PM
- **Consumer calls**: 6 PM - 8 PM
- **Avoid**: Before 9 AM, after 9 PM, Sundays

**Timezone Considerations:**
- Set contact timezones in contact data
- Schedule campaigns for appropriate local times
- Avoid early morning/late night calls

### Contact List Quality

**Before Importing:**
- Clean duplicate phone numbers
- Validate phone number format
- Remove invalid numbers (test lines, etc.)
- Scrub Do-Not-Call (DNC) lists
- Verify consent for automated calls

**Data Hygiene:**
- Update contact data regularly
- Remove bounced/failed numbers
- Track opt-outs
- Maintain accurate variables

### Compliance

**Legal Requirements:**
- **TCPA Compliance** (USA): Obtain prior express consent
- **GDPR** (EU): Ensure data protection compliance
- **DNC Lists**: Honor Do-Not-Call registries
- **Opt-Out**: Provide easy opt-out mechanism

**Best Practices:**
- Always identify your company
- Provide callback number
- Honor opt-out requests immediately
- Keep records of consent
- Include disclaimer if required

### Performance Optimization

**Concurrent Calls:**
- Start with 5 concurrent calls
- Monitor system performance
- Increase gradually to 10-20
- Don't exceed server capacity

**Retry Strategy:**
- Set max retries to 2-3
- Use 30-60 minute retry delay
- Don't retry "no answer" more than twice
- Retry failed calls during different times

**Cost Management:**
- Monitor credit usage during campaigns
- Set low balance alerts
- Estimate costs before launching
- Use TTS for cost savings vs. audio files

---

## Troubleshooting

### Common Issues

**Campaign Not Starting**

Possible causes:
- Queue workers not running
- Insufficient credits
- No contacts added
- Twilio credentials invalid

**Solutions:**
1. Check queue workers: `php artisan queue:work`
2. Verify credit balance
3. Ensure at least 1 contact is added
4. Test Twilio configuration

---

**Calls Failing**

Possible causes:
- Invalid phone numbers
- Twilio number not configured
- Insufficient Twilio balance
- Network issues

**Solutions:**
1. Validate phone number format (+1XXXXXXXXXX)
2. Check Twilio dashboard for number status
3. Verify Twilio account balance
4. Review call logs for error messages

---

**Low Answer Rate**

Possible causes:
- Calling at wrong times
- Invalid phone numbers
- Caller ID not recognized
- Message too long

**Solutions:**
1. Adjust calling schedule
2. Clean contact list
3. Use local caller ID
4. Shorten message script

---

**DTMF Not Recording**

Possible causes:
- DTMF not enabled
- Timeout too short
- Prompt not clear
- Webhook configuration issue

**Solutions:**
1. Enable DTMF in campaign settings
2. Increase timeout to 8-10 seconds
3. Clarify DTMF prompt message
4. Check webhook URL in Twilio

---

**Campaign Stuck in "Running"**

Possible causes:
- Queue workers stopped
- Database deadlock
- Server crashed

**Solutions:**
1. Restart queue workers
2. Check `jobs` table for failed jobs
3. Review `storage/logs/laravel.log`
4. Manually set campaign to "Paused"

---

### Getting Help

**Check Logs:**
```bash
# Laravel logs
tail -f storage/logs/laravel.log

# Queue worker logs
tail -f storage/logs/worker.log

# Web server logs
tail -f /var/log/nginx/error.log  # Nginx
tail -f /var/log/apache2/error.log  # Apache
```

**Debug Mode** (Development Only):
```env
APP_DEBUG=true  # In .env file
```

**Contact Support:**
- Check [Troubleshooting Guide](../TROUBLESHOOTING.md)
- Review [FAQ](../FAQ.md)
- Contact your administrator

---

## Related Documentation

- [Contact Management](CONTACTS.md) - Managing campaign contacts
- [Campaign Templates](CAMPAIGN_TEMPLATES.md) - Template creation and usage
- [Analytics & Reporting](ANALYTICS.md) - Advanced analytics
- [DTMF Configuration](DTMF.md) - Interactive voice response
- [Softphone Guide](SOFTPHONE.md) - Manual calling
- [Credits System](CREDITS.md) - Credit management

---

**Next Steps:**
- [Import Contacts](CONTACTS.md#importing-contacts)
- [Configure DTMF](DTMF.md)
- [View Analytics](ANALYTICS.md)

