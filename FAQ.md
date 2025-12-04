# Frequently Asked Questions (FAQ)

Common questions and answers about Teleman AI.

## 📋 Table of Contents

- [General Questions](#general-questions)
- [Installation & Setup](#installation--setup)
- [Twilio Integration](#twilio-integration)
- [Campaigns](#campaigns)
- [Contacts](#contacts)
- [Calling & Softphone](#calling--softphone)
- [Credits & Billing](#credits--billing)
- [Users & Permissions](#users--permissions)
- [Technical Questions](#technical-questions)
- [Troubleshooting](#troubleshooting)

---

## General Questions

### What is Teleman AI?

Teleman AI is a comprehensive telecommunications platform that enables businesses to create and manage automated calling campaigns using AI-powered messages, text-to-speech, or pre-recorded audio. It integrates with Twilio to deliver calls at scale.

### Who is Teleman AI for?

Teleman AI is designed for:
- Businesses needing appointment reminders
- Sales teams conducting outreach campaigns
- Customer support teams
- Marketing departments
- Healthcare providers
- Event organizers
- Anyone needing to call multiple contacts efficiently

### What can I do with Teleman AI?

- Create automated calling campaigns
- Import and manage contacts
- Make manual calls via softphone
- Track campaign analytics
- Record calls
- Use interactive voice response (DTMF)
- Customize messages with variables
- Schedule campaigns
- Manage multiple users and teams

### Do I need technical knowledge to use Teleman AI?

No! Teleman AI is designed to be user-friendly. If you can use a web browser and follow simple instructions, you can use Teleman AI. However, initial installation does require some technical knowledge or assistance from IT staff.

---

## Installation & Setup

### What are the system requirements?

**Minimum:**
- PHP 8.2+, MySQL 8.0+, 2GB RAM, 2 CPU cores, 20GB disk

**Recommended:**
- PHP 8.2+, MySQL 8.0+, 4GB RAM, 4 CPU cores, 50GB SSD

See full requirements in the [Installation Guide](INSTALLATION.md#system-requirements).

### Can I install Teleman AI on shared hosting?

It's not recommended. Teleman AI requires:
- Command-line access
- Ability to run queue workers
- Cron job configuration
- Root/sudo access (for some tasks)

VPS or dedicated hosting is recommended.

### How long does installation take?

For experienced users: 30-60 minutes  
For beginners: 1-2 hours

Using the web installer simplifies the process significantly.

### Do I need a domain name?

A domain name is recommended but not required. You can use an IP address, but a domain with SSL certificate is better for security and professionalism.

### Can I run Teleman AI locally for testing?

Yes! You can use:
- Laragon (Windows)
- XAMPP (Windows/Mac/Linux)
- MAMP (Mac)
- Laravel Valet (Mac)
- Docker

For production, use a proper server environment.

---

## Twilio Integration

### Do I need a Twilio account?

**Yes**, Twilio is required for calling features. Teleman AI uses Twilio's infrastructure to make calls.

### How much does Twilio cost?

**Approximate costs (USA):**
- Phone number: $1-2/month
- Outbound calls: $0.013/minute
- Recording: $0.0025/minute
- No monthly subscription fee

**Example**: 1,000 one-minute calls = ~$13 + phone number rental.

See [Twilio Pricing](https://www.twilio.com/pricing).

### Can I use multiple Twilio accounts?

Yes! 
- Admins can set one global Twilio account
- Customers can use their own Twilio accounts
- Each user can have separate billing

### What if I already have a Twilio account?

Perfect! Just enter your existing Account SID and Auth Token in the Twilio configuration settings.

### Can I use phone numbers I already own?

Yes, if they're registered with Twilio. You can port existing numbers to Twilio or use Twilio numbers.

### Does Teleman AI support international calling?

Yes! Twilio supports calling to 200+ countries. However:
- Enable geographic permissions in Twilio
- Costs vary by country
- Some countries have restrictions
- Use proper international format (+CountryCodeNumber)

### What's the difference between local and toll-free numbers?

**Local numbers:**
- Specific to an area code
- Better for local businesses
- ~$1/month
- Higher answer rates from local recipients

**Toll-free numbers:**
- Nationwide (800, 888, 877, etc.)
- Professional appearance
- ~$2/month
- Good for national campaigns

---

## Campaigns

### What's the difference between Voice (TTS) and Audio File campaigns?

**Voice (TTS):**
- Text-to-speech converts your message to voice
- Easier to create and edit
- Supports custom variables
- Multiple voice options
- Cost-effective

**Audio File:**
- Uses pre-recorded audio
- Professional voice talent
- Exact message control
- Better for compliance requirements
- Upload MP3/WAV files

### How many contacts can I add to a campaign?

Up to **100,000 contacts** per campaign (configurable).

### How many campaigns can I run simultaneously?

Up to **20 campaigns** can run at the same time (system limit).

### How fast will my campaign complete?

Depends on:
- Number of contacts
- Concurrent calls setting (default: 5)
- Call duration
- Retry attempts

**Example**: 100 contacts, 5 concurrent calls, 1-minute average duration = ~20 minutes.

### Can I schedule campaigns for later?

Yes! When creating a campaign, set the "Scheduled At" date and time. The campaign will automatically start at that time.

**Note**: Ensure cron jobs and queue workers are running.

### Can I pause a running campaign?

Yes! Click "Pause Campaign" to temporarily stop. Click "Resume" to continue where you left off.

### Can I edit a campaign after it's launched?

Limited editing is available:
- **Running campaigns**: Can only pause/stop
- **Paused campaigns**: Can edit contacts (add/remove)
- **Draft campaigns**: Full editing available

### How do I test a campaign before launching?

1. Create the campaign
2. Add only YOUR phone number as a contact
3. Launch campaign
4. Answer your phone and verify
5. If good, create full campaign with all contacts

### What happens if a call fails?

The system will automatically retry based on your settings:
- **Max Retry Attempts**: 0-5 (default: 2)
- **Retry Delay**: 5-120 minutes (default: 30)

Failed calls are marked in call logs with error details.

---

## Contacts

### How do I import contacts?

1. Prepare a CSV file with phone numbers
2. Go to **Contacts → Import**
3. Upload CSV
4. Map columns to fields
5. Preview and confirm import

See [Contact Management Guide](features/CONTACTS.md) for details.

### What format should phone numbers be in?

Use **E.164 international format**: `+CountryCodeAreaCodeNumber`

**Examples:**
- USA: `+1234567890` (not `234-567-890` or `(234) 567-890`)
- UK: `+447123456789`
- Australia: `+61412345678`

### Can I import contacts from Excel?

Yes, but save it as CSV first:
1. Open Excel file
2. File → Save As
3. Choose "CSV (Comma delimited)"
4. Import the CSV file

### What if some contacts don't have all the data?

That's okay! You can set **campaign-level variables** as defaults:

```json
{
  "first_name": "Customer",
  "company_name": "Your Company"
}
```

Contacts without data will use these defaults.

### How do I organize contacts?

Use **Contact Lists** and **Tags**:
- **Lists**: Group contacts by purpose (Customers, Leads, VIPs)
- **Tags**: Label contacts with attributes (Interested, Follow-up, VIP)

One contact can be in multiple lists and have multiple tags.

### Can I remove duplicate contacts?

Yes! When importing:
- The system detects duplicate phone numbers
- You can choose to skip or update duplicates
- Or manually review duplicates before importing

### How many contacts can I have?

No hard limit, but:
- Database performance may vary
- Recommended: Under 1 million contacts
- Use contact lists to organize large databases

---

## Calling & Softphone

### What is the softphone feature?

The built-in softphone lets you make manual calls directly from your browser using your Twilio numbers. No physical phone needed!

### Do I need any special equipment to make calls?

No special equipment needed! Just:
- Computer with internet connection
- Web browser (Chrome recommended)
- Microphone (built-in or headset)
- Speakers or headphones

### Can I record calls?

Yes! Enable recording in campaign settings:
- **Recording Mode**: From answer or from ringing
- **Max Length**: 30-300 seconds
- Recordings are stored securely
- Play back anytime from call logs

### How does DTMF (keypad input) work?

DTMF allows recipients to press keys during the call:

**Example**:
```
Message: "Press 1 to confirm, 2 to reschedule, or 3 to cancel."

DTMF Actions:
{
  "1": "confirmed",
  "2": "reschedule",
  "3": "cancelled"
}
```

The system captures and records the key pressed.

### What is AMD (Answering Machine Detection)?

AMD detects if a voicemail answers the call. You can:
- **Continue**: Leave message on voicemail
- **Hangup**: End call if voicemail detected
- **Human Only**: Only speak to live humans

**Note**: AMD may add 4-5 seconds to call connection time.

### Can I make international calls?

Yes, if:
- Twilio geographic permissions are enabled
- Correct international number format used (+CountryCode)
- Sufficient Twilio balance

Costs vary by country.

### What's the maximum call duration?

Default: **300 seconds (5 minutes)**  
Configurable: **30-300 seconds**

Longer calls = higher costs. Keep messages concise.

---

## Credits & Billing

### How does the credit system work?

Teleman AI tracks usage with credits:
- Admins can add credits to user accounts
- Campaigns deduct credits based on usage
- Users can view credit balance in dashboard
- Low balance alerts available

**Note**: Credits in Teleman AI are separate from your Twilio balance.

### How are credits calculated?

Based on:
- Call duration (per minute)
- Recording usage
- TTS character count (if applicable)
- Admin-configured pricing rules

**Example**: 1-minute call with recording = ~$0.015 (varies by configuration).

### What happens if I run out of credits?

Campaigns will pause automatically when credits run out. To continue:
1. Admin adds credits to your account
2. Resume campaign
3. Or wait for auto-recharge (if configured)

### Can I purchase credits myself?

Depends on configuration:
- Some installations allow self-service credit purchase
- Others require admin to add credits
- Check with your administrator

### Is there a minimum credit balance?

You can set **low balance alerts**:
- Go to Settings → Profile
- Enable "Low Balance Alert"
- Set threshold (e.g., $10)
- Receive notifications when balance is low

---

## Users & Permissions

### What's the difference between Admin, Customer, and Agent?

**Admin**: Full system access, manages all users and settings
**Customer**: Business user, runs campaigns, manages own agents
**Agent**: Limited user, performs specific tasks assigned by Customer/Admin

See [User Roles Guide](user-guide/ROLES_AND_PERMISSIONS.md) for details.

### Can I create multiple admin accounts?

Yes, Admins can create additional admin accounts.

**⚠️ Warning**: Give admin access only to trusted individuals.

### How do I add team members?

**As Admin:**
1. Go to Admin → Users
2. Click Create User
3. Choose role and permissions
4. Save

**As Customer (creating Agents):**
1. Go to Agents
2. Click Create Agent
3. Assign permissions
4. Save

### Can I limit what my team members can do?

Yes! Use the permission system:
- Customize permissions per user
- Grant only what's needed
- Review permissions regularly

### How do I enable Two-Factor Authentication (2FA)?

1. Go to Settings → Profile
2. Click "Enable Two-Factor Authentication"
3. Scan QR code with authenticator app (Google Authenticator, Authy)
4. Enter verification code
5. Save recovery codes

**Recommended for all admin accounts!**

---

## Technical Questions

### What are queue workers and why do I need them?

Queue workers process background jobs like:
- Making campaign calls
- Sending notifications
- Processing imports

**Without queue workers, campaigns won't execute!**

Start workers:
```bash
php artisan queue:work
```

### How do I check if queue workers are running?

**Linux:**
```bash
ps aux | grep "queue:work"
sudo systemctl status teleman-worker
```

**Windows:**
```powershell
Get-Process | Where-Object {$_.ProcessName -like "*php*"}
```

### Where are logs stored?

**Laravel logs**: `storage/logs/laravel.log`  
**Web server logs**: `/var/log/nginx/` or `/var/log/apache2/`

View logs:
```bash
tail -f storage/logs/laravel.log
```

### How do I clear cache?

```bash
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear
```

### Can I use Redis?

Yes! Redis is recommended for:
- Caching (better performance)
- Queue processing (faster)
- Session storage

Configure in `.env`:
```env
CACHE_DRIVER=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
```

### How do I update Teleman AI?

1. Backup database and files
2. Download new version
3. Replace files (keep `.env` and `storage`)
4. Run migrations:
   ```bash
   php artisan migrate --force
   ```
5. Clear cache
6. Rebuild assets:
   ```bash
   npm install
   npm run build
   ```

**Always backup before updating!**

---

## Troubleshooting

### Campaigns not starting

**Checklist:**
- [ ] Queue workers running?
- [ ] Sufficient credits?
- [ ] Twilio credentials valid?
- [ ] At least 1 contact added?
- [ ] Campaign status is "Draft" or "Scheduled"?

### Calls failing

**Common causes:**
- Invalid phone number format
- Insufficient Twilio balance
- Caller ID not configured
- Number blocked/invalid

**Solution**: Check call logs for specific error messages.

### "CSRF token mismatch" error

**Solutions:**
1. Clear browser cookies
2. Verify `APP_URL` in `.env` matches your domain
3. Clear application cache:
   ```bash
   php artisan config:cache
   ```

### "500 Internal Server Error"

**Solutions:**
1. Check file permissions:
   ```bash
   chmod -R 775 storage bootstrap/cache
   ```
2. Check logs: `storage/logs/laravel.log`
3. Enable debug mode (development only):
   ```env
   APP_DEBUG=true
   ```

### Queue workers keep stopping

**Solutions:**
1. Use systemd or Supervisor for auto-restart
2. Check for memory leaks
3. Review worker logs
4. Increase timeout:
   ```bash
   php artisan queue:work --timeout=3600
   ```

### Low answer rate

**Tips to improve:**
- Call during appropriate hours (10 AM - 4 PM)
- Use local caller ID
- Keep messages under 30 seconds
- Avoid calling on holidays
- Clean your contact list (remove invalid numbers)
- Test message with yourself first

### DTMF not recording

**Checklist:**
- [ ] DTMF enabled in campaign?
- [ ] Timeout sufficient (8-10 seconds)?
- [ ] Webhook configured in Twilio?
- [ ] Prompt message clear?

---

## Still Have Questions?

**Documentation:**
- [Installation Guide](INSTALLATION.md)
- [Quick Start Guide](QUICK_START.md)
- [Troubleshooting Guide](TROUBLESHOOTING.md)
- [User Guides](user-guide/)
- [Feature Guides](features/)

**Support:**
- Check application logs
- Contact your system administrator
- Review Twilio Console for API errors

---

**Can't find your answer?** Contact your system administrator for assistance.

**Last Updated**: November 11, 2025
