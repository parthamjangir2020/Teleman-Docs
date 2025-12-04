# Softphone & Manual Calling

## Overview

The **Softphone** feature allows you to make and receive voice calls directly from your web browser without any additional hardware or software installation. It's a complete browser-based calling solution that uses your assigned phone numbers to place calls in real-time.

### What is a Softphone?

A softphone is a software-based phone that runs in your web browser. Unlike a physical phone or desk phone, it:
- ✅ Works entirely in your browser (Chrome, Firefox, Edge, Safari)
- ✅ Uses your computer's microphone and speakers
- ✅ Requires no installation or downloads
- ✅ Connects instantly when you log in
- ✅ Uses your assigned phone numbers as caller ID

### Why Use the Softphone?

**Perfect for:**
- Making quick one-off calls to customers
- Testing phone numbers before adding to campaigns
- Following up on specific contacts
- Customer service and support calls
- Sales calls that need personal touch
- Verifying contact information
- Testing your Twilio configuration

**Benefits:**
- No physical phone required
- Call from anywhere with internet
- All calls automatically logged
- Built-in call recording
- Full call history tracking
- Professional caller ID display

---

## Getting Started

### Prerequisites

Before using the Softphone, ensure you have:

1. ✅ **Voice service configured** (Twilio integration active)
2. ✅ **At least one phone number assigned** to your account
3. ✅ **Sufficient credits** in your account
4. ✅ **Modern web browser** (Chrome recommended)
5. ✅ **Microphone access** enabled in browser
6. ✅ **Stable internet connection**

### System Requirements

**Browser:**
- ✅ Google Chrome 80+ (Recommended)
- ✅ Mozilla Firefox 75+
- ✅ Microsoft Edge 80+
- ✅ Safari 13+ (macOS only)

**Hardware:**
- ✅ Computer microphone (built-in or external)
- ✅ Speakers or headphones
- ✅ Minimum 1 Mbps internet connection
- ✅ Recommended: USB headset for better audio quality

**Permissions:**
- ✅ Browser microphone permission
- ✅ Browser notification permission (for incoming calls)

---

## Accessing the Softphone

### Navigation

**From Main Menu:**
1. Click **Calls** in the sidebar
2. Select **Softphone**

**From Call History:**
1. Go to **Calls** → **Call History**
2. Click **Make a Call** button

**Direct URL:**
```
https://your-domain.com/calls/softphone
```

### First-Time Setup

When you first open the Softphone:

1. **Allow Microphone Access**
   - Browser will prompt for microphone permission
   - Click **Allow** or **Accept**
   - This is required for making calls

2. **Device Registration**
   - Softphone automatically connects to voice service
   - Wait for "Ready" status indicator (green)
   - Takes 2-5 seconds to initialize

3. **Select Caller ID**
   - Choose which phone number to display as caller ID
   - Uses your assigned phone numbers
   - Can be changed for each call

---

## Making a Call

### Step 1: Enter Phone Number

**Manual Entry:**
1. Type the phone number in the input field
2. Include country code (e.g., +1 for USA)
3. Use E.164 format: `+1234567890`

**Using Dial Pad:**
1. Click digits on the on-screen dial pad
2. Numbers automatically populate the input field
3. Click **×** to delete last digit

**Examples of Valid Numbers:**
- US/Canada: `+12025551234`
- UK: `+442071234567`
- Australia: `+61212345678`
- Germany: `+493012345678`

### Step 2: Select Caller ID (Optional)

**Choose Your Number:**
1. Click the **Number Switcher** dropdown
2. Select which of your assigned numbers to use
3. This will be displayed as caller ID to recipient

**Example:**
```
From: +1 (970) 546-8331 (Denver Office)
To: +1 (202) 555-1234
```

### Step 3: Enable Recording (Optional)

**To Record the Call:**
1. Check the **Enable Recording** checkbox
2. Recording starts when call connects
3. Recording saved automatically
4. Access later from Call History

**Recording Details:**
- Records both sides of conversation
- Stored securely in your account
- Available for playback anytime
- Can be downloaded as audio file
- Subject to pricing based on duration

### Step 4: Initiate Call

**Click the Call Button:**
1. Click green **Call** button
2. Status changes to "Dialing..."
3. Wait for recipient to answer

**Call States:**
```
Idle → Dialing → Ringing → Connected → Ended
```

---

## During a Call

### Call Controls

When connected, you have access to:

#### **1. Mute/Unmute**
- Click **Microphone** icon
- Mute: Recipient cannot hear you
- Unmute: Resume normal conversation
- Visual indicator shows mute status

#### **2. Hold/Resume**
- Click **Pause** icon
- Hold: Puts call on hold (silence for both parties)
- Resume: Continue conversation
- Useful for checking information privately

#### **3. End Call**
- Click red **Phone** icon
- Immediately terminates call
- Call summary appears
- Automatic logging

#### **4. Send DTMF Tones**
- Click dial pad digits during call
- Sends keypad tones (touch-tone)
- Used for IVR menus, extensions, voicemail
- Example: Press 1 for sales, 2 for support

### Call Timer

**Duration Display:**
- Shows elapsed time: `MM:SS`
- Updates every second
- Visible only when connected
- Example: `02:45` (2 minutes 45 seconds)

### Call Status Indicator

**Status Messages:**

| Status | What It Means | Visual |
|--------|---------------|--------|
| **Idle** | Ready to make a call | Green dot |
| **Dialing** | Connecting to network | Yellow spinner |
| **Ringing** | Recipient's phone is ringing | Yellow pulse |
| **Connected** | Call is active | Green pulse |
| **Ended** | Call has finished | Gray dot |
| **Failed** | Call could not connect | Red dot |

---

## Advanced Features

### Number Switcher

**Switch Between Multiple Numbers:**

If you have multiple phone numbers assigned:

1. **View Available Numbers**
   - Shows all your assigned numbers
   - Displays friendly labels (e.g., "Denver Office")
   - Shows phone number in formatted style

2. **Select Number**
   - Click dropdown in Softphone
   - Choose desired number
   - Selection saved for future calls

3. **Number Information**
   - Name/Label
   - Phone number
   - Status (Active/Inactive)
   - Assignment date

**Example Display:**
```
🔽 Denver Office
   +1 (970) 546-8331
   
   Los Angeles Sales
   +1 (213) 555-0199
   
   Customer Support
   +1 (800) 555-0142
```

### Call Recording Management

**Automatic Recording:**
- Enabled via checkbox before call
- Starts automatically on connection
- Stops when call ends
- Saved to Call History

**Access Recordings:**
1. Go to **Calls** → **Call History**
2. Find the recorded call
3. Click **View Details**
4. Click **Play Recording** or **Download**

**Recording Details:**
- Format: MP3 or WAV
- Quality: High (16 kHz sample rate)
- Storage: Secure cloud storage
- Duration: Up to 5 minutes (configurable)

### Incoming Calls (Future Feature)

**When Enabled:**
- Browser notification appears
- Accept or reject call
- Shows caller ID if available
- Rings until answered or timeout

**Note:** Currently, the Softphone is primarily for outbound calls. Incoming call handling may vary based on your configuration.

---

## Call History & Logs

### Viewing Your Calls

**Access Call History:**
1. Click **Calls** → **Call History**
2. View all Softphone calls
3. Filter by date, status, number

**Call Details Include:**
- Date & time of call
- Phone number called
- Call duration
- Call status (completed, failed, etc.)
- Caller ID used
- Recording (if enabled)
- Cost/credits consumed

### Call Log Information

Each call record shows:

```
Call ID: #12345
Type: Manual (Softphone)
Direction: Outbound
From: +1 (970) 546-8331
To: +1 (202) 555-1234
Status: Completed
Duration: 3:24 (3 minutes 24 seconds)
Started: Nov 11, 2025 10:30 AM
Ended: Nov 11, 2025 10:33 AM
Recording: Available (Download | Play)
Cost: $0.51
```

### Filtering Calls

**Filter Options:**
- **Status:** All, Completed, Failed, In-Progress
- **Call Type:** All, Manual, Campaign
- **Date Range:** Custom date picker
- **Search:** By phone number

---

## Troubleshooting

### Device Status: "Connecting..."

**Problem:** Softphone stuck in "Connecting" state

**Solutions:**
1. **Check Internet Connection**
   - Ensure stable internet (minimum 1 Mbps)
   - Test: Open speedtest.net
   - WiFi recommended over mobile data

2. **Refresh Browser**
   - Press `Ctrl+R` (Windows) or `Cmd+R` (Mac)
   - Softphone will reinitialize

3. **Clear Browser Cache**
   - Chrome: `Ctrl+Shift+Delete`
   - Select "Cached images and files"
   - Click "Clear data"

4. **Click Restart Button**
   - Look for "Restart" link in device error
   - Reinitializes connection

### Device Status: "Error"

**Problem:** Red error message appears

**Common Causes:**
1. **No Phone Numbers Assigned**
   - Go to **Phone Numbers** → **Request Number**
   - Wait for admin approval

2. **Voice Service Not Configured**
   - Contact your administrator
   - They need to configure Twilio integration

3. **Browser Microphone Blocked**
   - Click padlock icon in address bar
   - Change microphone to "Allow"
   - Refresh page

4. **Outdated Browser**
   - Update to latest version
   - Chrome: Settings → About Chrome

### Cannot Hear Recipient / Recipient Cannot Hear You

**Problem:** Audio issues during call

**Solutions:**
1. **Check Microphone Selection**
   - Browser settings → Privacy → Microphone
   - Ensure correct device selected

2. **Adjust Volume**
   - System volume not muted
   - Browser tab not muted
   - External speakers/headphones connected

3. **Check Mute Status**
   - Look for microphone icon in call controls
   - Click to unmute if needed

4. **Test Microphone**
   - Before calling: Test at mic.test
   - Speak and check levels
   - Try different microphone if available

### Call Not Connecting

**Problem:** Call fails immediately or times out

**Solutions:**
1. **Verify Phone Number Format**
   - Must include country code: `+1234567890`
   - No spaces, dashes, or parentheses
   - Check for typos

2. **Check Credits Balance**
   - Go to Dashboard → View credit balance
   - Ensure sufficient credits (minimum $1.00)
   - Request credits if low

3. **Verify Number Assignment**
   - Go to **Phone Numbers**
   - At least one number must show "Assigned"
   - Status must be "Active"

4. **Network Firewall**
   - Corporate networks may block WebRTC
   - Contact IT department
   - Try from different network

### Poor Audio Quality

**Problem:** Choppy, robotic, or garbled audio

**Solutions:**
1. **Check Internet Speed**
   - Minimum: 1 Mbps
   - Recommended: 5+ Mbps
   - Close bandwidth-heavy applications

2. **Use Wired Connection**
   - Ethernet preferred over WiFi
   - Reduces latency and packet loss

3. **Close Other Tabs**
   - Each tab uses bandwidth
   - Close unused browser tabs
   - Close video calls (Zoom, Teams)

4. **Use Headset**
   - USB headset recommended
   - Reduces echo and background noise
   - Better microphone quality

### Call Recording Not Available

**Problem:** Recording checkbox disabled or recording missing

**Solutions:**
1. **Enable Before Calling**
   - Recording must be enabled BEFORE clicking Call
   - Cannot enable during active call

2. **Check Permissions**
   - User role must have "Listen to Recordings" permission
   - Contact admin if restricted

3. **Wait for Processing**
   - Recordings may take 1-2 minutes to process
   - Refresh Call History page

4. **Check Call Duration**
   - Very short calls (< 5 seconds) may not record
   - Ensure call connected successfully

---

## Best Practices

### For Quality Calls

1. ✅ **Use a Headset**
   - Reduces echo and background noise
   - Clearer audio for both parties
   - USB headsets work best

2. ✅ **Stable Internet**
   - 5+ Mbps recommended
   - Wired connection preferred
   - Avoid public WiFi for important calls

3. ✅ **Quiet Environment**
   - Minimize background noise
   - Close windows/doors
   - Mute notifications

4. ✅ **Test First**
   - Make a test call to your own phone
   - Verify audio quality
   - Check microphone levels

5. ✅ **Browser Compatibility**
   - Use Chrome for best results
   - Keep browser updated
   - Close unnecessary tabs

### For Professional Calling

1. ✅ **Choose Appropriate Caller ID**
   - Use local numbers when possible
   - Match number to purpose (sales, support, etc.)
   - Avoid frequent switching

2. ✅ **Enable Recording**
   - For customer service calls
   - For training purposes
   - For legal compliance
   - Always inform caller if required by law

3. ✅ **Monitor Call Duration**
   - Keep calls concise
   - Be mindful of costs
   - Use timer to track length

4. ✅ **Check Credits Regularly**
   - Ensure sufficient balance before calling
   - Set low-balance alerts
   - Request credits proactively

5. ✅ **Review Call History**
   - Track who you've called
   - Note call outcomes
   - Follow up as needed

### For Cost Efficiency

1. ✅ **Plan Calls Ahead**
   - Batch calls when possible
   - Prepare talking points
   - Reduce call duration

2. ✅ **Use Appropriate Recording Settings**
   - Don't record if not needed
   - Recordings consume extra credits
   - Enable only when necessary

3. ✅ **Monitor Credit Usage**
   - Check cost per call
   - Compare to pricing rules
   - Optimize call patterns

4. ✅ **Avoid International Calls Unless Necessary**
   - International rates are higher
   - Use local numbers when possible
   - Check pricing before calling

---

## Pricing & Credits

### How Credits Work

**Per-Minute Charges:**
- Softphone calls consume credits based on duration
- Charged per minute (rounded up)
- Rates vary by destination

**Example Calculation:**
```
Call Duration: 3 minutes 24 seconds
Rounded To: 4 minutes
Rate: $0.015/minute
Total Cost: 4 × $0.015 = $0.06
```

### Pricing Structure

**Outbound Calls (USA/Canada):**
- Base rate: $0.013 - $0.015 per minute
- Recording: +$0.0025 per minute
- Minimum: 1 minute (even for shorter calls)

**International Calls:**
- Rates vary by country
- Check pricing before calling
- Typically $0.05 - $0.50 per minute

**View Current Rates:**
1. Go to **Settings** → **Pricing**
2. View rate table by country
3. Check your specific rates (may differ if custom pricing applied)

### Credit Deductions

**When Credits Are Deducted:**
- ✅ Immediately when call connects
- ✅ Charged per minute
- ✅ Rounded up to nearest minute
- ✅ Recording charges apply if enabled

**Example Transaction Log:**
```
Date: Nov 11, 2025 10:33 AM
Type: Deduction
Description: Softphone call to +1 (202) 555-1234
Duration: 3 minutes 24 seconds (billed: 4 minutes)
Rate: $0.015/min
Recording: $0.0025/min
Total: $0.07
Balance After: $142.93
```

### Low Balance Handling

**What Happens When Credits Run Out:**
1. Softphone will show warning banner
2. Cannot initiate new calls
3. Active calls are not interrupted
4. Must request credits to continue

**Prevent Interruptions:**
- Set low-balance alerts (e.g., $10 threshold)
- Request credits before running out
- Monitor usage regularly

**Request Credits:**
1. Go to **Dashboard** or **Credits**
2. Click **Request Credits**
3. Specify amount needed
4. Submit request to admin
5. Credits added once approved

---

## Security & Privacy

### Call Security

**Encrypted Communications:**
- ✅ All calls encrypted end-to-end
- ✅ Secure WebRTC protocols (DTLS-SRTP)
- ✅ Authenticated connections
- ✅ Protected against eavesdropping

**Data Protection:**
- ✅ Call logs stored securely
- ✅ Recordings encrypted at rest
- ✅ Access controlled by permissions
- ✅ Automatic data retention policies

### Privacy Considerations

**Call Recording Compliance:**
- ⚠️ **Check local laws** regarding call recording
- ⚠️ **Inform callers** if recording (if required in your jurisdiction)
- ⚠️ **One-party vs. two-party consent** varies by location
- ⚠️ **Business use** may have different requirements

**USA Examples:**
- **One-Party States:** Only one person needs to consent (38 states)
- **Two-Party States:** All parties must consent (12 states including CA, FL)
- **Federal Law:** One-party consent for interstate calls

**Best Practice:** Always inform callers when recording:
> "This call may be recorded for quality and training purposes."

### Access Controls

**Who Can Use Softphone:**
- Controlled by user permissions
- "Make Calls" permission required
- Admin can enable/disable per user
- Role-based restrictions apply

**Who Can View Call History:**
- Users see only their own calls
- Admins can see all calls
- Agents may see parent's calls
- Controlled by "View Calls" permission

---

## Keyboard Shortcuts

### During Call

| Key | Action |
|-----|--------|
| `M` | Toggle Mute |
| `H` | Toggle Hold |
| `E` | End Call |
| `0-9` | Send DTMF digit |
| `*` | Send star (*) |
| `#` | Send pound (#) |

### In Dialer

| Key | Action |
|-----|--------|
| `0-9` | Add digit to phone number |
| `Backspace` | Delete last digit |
| `Enter` | Initiate call (when number valid) |
| `Esc` | Clear phone number |

**Note:** Keyboard shortcuts are available only when Softphone has focus.

---

## Integration with Other Features

### Contact Management

**Call Contacts Directly:**
1. Go to **Contacts**
2. Find contact
3. Click **Call** icon next to phone number
4. Softphone opens with number pre-filled
5. Click **Call** to connect

### Campaign Follow-up

**Follow Up on Campaign Calls:**
1. View campaign call log
2. Identify contacts needing follow-up
3. Click **Call** to open Softphone
4. Make personal follow-up call
5. Adds to call history

### Call Analytics

**Track Softphone Performance:**
- View in **Analytics** dashboard
- See total manual calls made
- Average call duration
- Success/failure rates
- Cost breakdown

**Metrics Tracked:**
- Total calls
- Answered calls
- Failed calls
- Average duration
- Total cost
- Busiest calling times

---

## Frequently Asked Questions

### Can I receive calls on the Softphone?

**Current Version:** Primarily outbound calling
**Incoming calls:** May be available depending on your configuration
**Check with admin:** About incoming call capabilities

### How many concurrent calls can I make?

**Single Call:** Softphone supports one call at a time
**Multiple Users:** Each user can make their own call
**No Limit:** On number of users calling simultaneously

### Do I need to install anything?

**No Installation Required!**
- ✅ Works entirely in browser
- ✅ No downloads needed
- ✅ No browser extensions required
- ✅ Just allow microphone access

### Can I use my mobile phone?

**Mobile Browser Support:**
- ✅ iOS Safari: Yes (iOS 13+)
- ✅ Android Chrome: Yes
- ⚠️ Not optimized for mobile
- 💡 Desktop recommended for best experience

### What if I lose internet during a call?

**Connection Loss:**
- Call will drop immediately
- Softphone will attempt to reconnect
- Call logged with actual duration
- Credits charged only for connected time

**Prevention:**
- Use stable wired connection
- Avoid WiFi for critical calls
- Have backup connection ready

### Can I transfer calls?

**Call Transfer:** Not currently supported in Softphone
**Workaround:** 
- Take contact information
- End call
- Call new recipient
- Provide context manually

### How do I improve audio quality?

**Best Audio Quality:**
1. Use USB headset (not Bluetooth)
2. Wired internet connection
3. Close other applications
4. Update browser to latest version
5. Test microphone beforehand

### Are calls recorded automatically?

**No Automatic Recording**
- You must enable recording before each call
- Check the "Enable Recording" box
- Cannot enable during active call
- Recording adds to cost

---

## Related Documentation

- [Contact Management](CONTACTS.md) - Managing your contacts
- [Call History & Analytics](ANALYTICS.md) - Viewing call reports
- [Credits & Pricing](CREDITS.md) - Understanding costs
- [Phone Number Management](PHONE_NUMBERS.md) - Requesting numbers
- [Campaign Management](CAMPAIGNS.md) - Automated calling
- [Twilio Integration](../admin/TWILIO_INTEGRATION.md) - Admin setup

---

## Need Help?

### Support Resources

**Common Issues:**
- Check [Troubleshooting](#troubleshooting) section above
- Review [FAQ](#frequently-asked-questions)
- See [Best Practices](#best-practices)

**Still Need Help?**
1. Contact your administrator
2. Check voice service configuration
3. Verify phone number assignments
4. Test internet connection
5. Try different browser

**Admin Support:**
- Voice service configuration: [Twilio Integration](../admin/TWILIO_INTEGRATION.md)
- User permissions: [Roles & Permissions](../user-guide/ROLES_AND_PERMISSIONS.md)
- System setup: [Installation Guide](../INSTALLATION.md)

---

**Last Updated:** November 11, 2025  
**Version:** 1.0  
**Applies To:** Teleman AI v1.x
