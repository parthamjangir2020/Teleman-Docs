# Cron Job & Scheduled Tasks Setup

## Overview

**Cron jobs** are automated tasks that run on a schedule in Teleman AI. They handle critical background operations like processing campaigns, cleaning up old data, sending notifications, and maintaining system health.

### What are Cron Jobs?

Cron jobs are scheduled tasks that run automatically at specific times or intervals:
- ✅ No manual intervention needed
- ✅ Run in the background
- ✅ Execute Laravel scheduled tasks
- ✅ Essential for automation
- ✅ Critical for campaign processing

### Why Are They Important?

**Without Cron Jobs:**
- ❌ Scheduled campaigns won't launch
- ❌ Cleanup tasks won't run
- ❌ Notifications won't send
- ❌ Reports won't generate
- ❌ System performance degrades

**With Cron Jobs:**
- ✅ Campaigns launch on schedule
- ✅ System stays optimized
- ✅ Automatic maintenance
- ✅ Timely notifications
- ✅ Smooth operation

---

## What Cron Jobs Do in Teleman AI

### Scheduled Tasks

Teleman AI runs these automated tasks:

**1. Campaign Scheduler (Every Minute)**
- Checks for scheduled campaigns ready to launch
- Launches campaigns at specified time
- Updates campaign status
- **Critical for scheduled campaigns**

**2. Queue Monitor (Every 5 Minutes)**
- Checks queue worker health
- Monitors failed jobs
- Alerts if queues are stuck
- Restarts failed workers

**3. Credit Low Balance Check (Hourly)**
- Checks users with low credits
- Sends low balance alerts
- Triggers admin notifications
- Prevents campaign interruptions

**4. Database Cleanup (Daily at 2:00 AM)**
- Removes old logs
- Cleans expired sessions
- Archives completed campaigns
- Optimizes database tables

**5. Report Generation (Daily at 3:00 AM)**
- Generates daily statistics
- Compiles usage reports
- Creates billing summaries
- Prepares admin dashboards

**6. Call Log Sync (Every 30 Minutes)**
- Syncs call status with Twilio
- Updates call durations
- Fetches recording URLs
- Ensures data accuracy

**7. Failed Job Retry (Every 15 Minutes)**
- Retries failed queue jobs
- Exponential backoff
- Logs permanent failures
- Alerts admins

### Task Schedule

**Frequency Breakdown:**

| Task | Frequency | Time | Critical? |
|------|-----------|------|-----------|
| **Campaign Scheduler** | Every minute | * * * * * | ✅ YES |
| **Queue Monitor** | Every 5 min | */5 * * * * | ✅ YES |
| **Failed Job Retry** | Every 15 min | */15 * * * * | ⚠️ Important |
| **Call Log Sync** | Every 30 min | */30 * * * * | ⚠️ Important |
| **Low Balance Check** | Hourly | 0 * * * * | ⚠️ Important |
| **Database Cleanup** | Daily | 0 2 * * * | ℹ️ Maintenance |
| **Reports** | Daily | 0 3 * * * | ℹ️ Maintenance |
| **Weekly Summary** | Weekly | 0 8 * * 1 | ℹ️ Optional |

---

## Setting Up Cron Jobs

### For Linux/Ubuntu (Production)

#### Method 1: Direct Crontab (Recommended)

**Step 1: Open Crontab**
```bash
# Edit crontab for current user
crontab -e
```

**Step 2: Add Cron Entry**

Add this single line:
```bash
* * * * * cd /var/www/teleman-ai && php artisan schedule:run >> /dev/null 2>&1
```

**Breakdown:**
- `* * * * *` - Run every minute
- `cd /var/www/teleman-ai` - Navigate to project directory
- `php artisan schedule:run` - Run Laravel scheduler
- `>> /dev/null 2>&1` - Suppress output

**Step 3: Save and Exit**
- **Nano:** Press `Ctrl+X`, then `Y`, then `Enter`
- **Vim:** Press `Esc`, type `:wq`, press `Enter`

**Step 4: Verify**
```bash
# List current cron jobs
crontab -l

# Should output:
# * * * * * cd /var/www/teleman-ai && php artisan schedule:run >> /dev/null 2>&1
```

#### Method 2: System-Wide Cron File

**Step 1: Create Cron File**
```bash
sudo nano /etc/cron.d/teleman-ai
```

**Step 2: Add Content**
```bash
# Teleman AI Scheduled Tasks
* * * * * www-data cd /var/www/teleman-ai && php artisan schedule:run >> /dev/null 2>&1
```

**Note:** Replace `www-data` with your web server user if different.

**Step 3: Set Permissions**
```bash
sudo chmod 0644 /etc/cron.d/teleman-ai
sudo chown root:root /etc/cron.d/teleman-ai
```

**Step 4: Reload Cron**
```bash
sudo service cron reload
```

#### Method 3: With Logging (For Debugging)

**Create Log Directory:**
```bash
sudo mkdir -p /var/log/teleman-ai
sudo chown www-data:www-data /var/log/teleman-ai
```

**Crontab with Logging:**
```bash
* * * * * cd /var/www/teleman-ai && php artisan schedule:run >> /var/log/teleman-ai/scheduler.log 2>&1
```

**View Logs:**
```bash
# View recent log entries
tail -f /var/log/teleman-ai/scheduler.log

# View last 50 lines
tail -n 50 /var/log/teleman-ai/scheduler.log
```

---

### For Windows (Development/Testing)

#### Method 1: Task Scheduler (Recommended)

**Step 1: Open Task Scheduler**
1. Press `Win+R`
2. Type `taskschd.msc`
3. Press `Enter`

**Step 2: Create New Task**
1. Click **Create Task** (not Basic Task)
2. Name: `Teleman AI Scheduler`
3. Description: `Runs Laravel scheduled tasks every minute`
4. Select **Run whether user is logged on or not**
5. Check **Run with highest privileges**

**Step 3: Add Trigger**
1. Go to **Triggers** tab
2. Click **New**
3. Begin the task: **On a schedule**
4. Settings: **Daily**
5. Recur every: **1 days**
6. Repeat task every: **1 minute**
7. For a duration of: **Indefinitely**
8. Click **OK**

**Step 4: Add Action**
1. Go to **Actions** tab
2. Click **New**
3. Action: **Start a program**
4. Program/script: `C:\laragon\bin\php\php-8.2.0-Win32-vs16-x64\php.exe`
   (Adjust path to your PHP installation)
5. Add arguments: `artisan schedule:run`
6. Start in: `D:\laragon\www\teleman-ai`
   (Your project path)
7. Click **OK**

**Step 5: Configure Settings**
1. Go to **Settings** tab
2. Check **Allow task to be run on demand**
3. Check **Run task as soon as possible after a scheduled start is missed**
4. Uncheck **Stop the task if it runs longer than**
5. Click **OK**

**Step 6: Save Task**
1. Click **OK** on main dialog
2. Enter your Windows password if prompted

**Step 7: Test**
1. Right-click on the task
2. Click **Run**
3. Check **Last Run Result** shows success

#### Method 2: PowerShell Script (Alternative)

**Create Scheduler Script:**

Create `start-scheduler.ps1`:
```powershell
# Teleman AI Scheduler - Run every minute
# Save as: D:\laragon\www\teleman-ai\scripts\start-scheduler.ps1

$projectPath = "D:\laragon\www\teleman-ai"
$phpPath = "C:\laragon\bin\php\php-8.2.0-Win32-vs16-x64\php.exe"

while ($true) {
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Write-Host "[$timestamp] Running scheduler..."
    
    Set-Location $projectPath
    & $phpPath artisan schedule:run
    
    Write-Host "[$timestamp] Waiting 60 seconds..."
    Start-Sleep -Seconds 60
}
```

**Run Script:**
```powershell
# Navigate to project
cd D:\laragon\www\teleman-ai

# Run scheduler (keeps running)
.\scripts\start-scheduler.ps1
```

**Run as Background Service:**

Create `install-scheduler-service.ps1`:
```powershell
# Install as Windows Service using NSSM
# Download NSSM from: https://nssm.cc/download

$nssm = "C:\nssm\nssm.exe"  # Adjust path
$serviceName = "TelemanScheduler"
$scriptPath = "D:\laragon\www\teleman-ai\scripts\start-scheduler.ps1"

& $nssm install $serviceName powershell.exe "-ExecutionPolicy Bypass -File `"$scriptPath`""
& $nssm set $serviceName AppDirectory "D:\laragon\www\teleman-ai"
& $nssm set $serviceName DisplayName "Teleman AI Scheduler"
& $nssm set $serviceName Description "Runs Laravel scheduled tasks for Teleman AI"
& $nssm set $serviceName Start SERVICE_AUTO_START
& $nssm start $serviceName

Write-Host "Service installed and started successfully!"
```

---

### For macOS

#### Using Crontab

**Same as Linux Method 1:**
```bash
# Edit crontab
crontab -e

# Add line
* * * * * cd /path/to/teleman-ai && php artisan schedule:run >> /dev/null 2>&1
```

#### Using LaunchD (Native macOS)

**Create Plist File:**

Create `/Library/LaunchDaemons/com.teleman.scheduler.plist`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.teleman.scheduler</string>
    
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/php</string>
        <string>/path/to/teleman-ai/artisan</string>
        <string>schedule:run</string>
    </array>
    
    <key>WorkingDirectory</key>
    <string>/path/to/teleman-ai</string>
    
    <key>StartInterval</key>
    <integer>60</integer>
    
    <key>StandardOutPath</key>
    <string>/var/log/teleman-scheduler.log</string>
    
    <key>StandardErrorPath</key>
    <string>/var/log/teleman-scheduler-error.log</string>
    
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

**Load and Start:**
```bash
# Load the service
sudo launchctl load /Library/LaunchDaemons/com.teleman.scheduler.plist

# Start the service
sudo launchctl start com.teleman.scheduler

# Check status
sudo launchctl list | grep teleman
```

---

## Verifying Cron Jobs Are Running

### Check Laravel Logs

**View Scheduler Log:**
```bash
# Linux/Mac
tail -f storage/logs/laravel.log

# Windows (PowerShell)
Get-Content storage\logs\laravel.log -Tail 50 -Wait
```

**Look For:**
```
[2025-11-11 14:30:00] local.INFO: Schedule running...
[2025-11-11 14:30:00] local.INFO: Running scheduled command: App\Console\Commands\ProcessScheduledCampaigns
[2025-11-11 14:30:01] local.INFO: Schedule complete.
```

### Check System Cron Logs

**Linux/Ubuntu:**
```bash
# View cron log
sudo grep CRON /var/log/syslog

# Or
sudo tail -f /var/log/syslog | grep CRON
```

**Output should show:**
```
Nov 11 14:30:01 server CRON[12345]: (www-data) CMD (cd /var/www/teleman-ai && php artisan schedule:run >> /dev/null 2>&1)
```

### Test Manually

**Run Scheduler Manually:**
```bash
# Linux/Mac
cd /var/www/teleman-ai
php artisan schedule:run

# Windows (PowerShell)
cd D:\laragon\www\teleman-ai
php artisan schedule:run
```

**Expected Output:**
```
Running scheduled command: Closure at: /var/www/teleman-ai/routes/console.php:10-12
Running scheduled command: App\Console\Commands\ProcessScheduledCampaigns
Running scheduled command: App\Console\Commands\CleanupOldLogs
```

### Check Last Run Time

**Create Test Command:**

Add to `routes/console.php`:
```php
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    \Storage::disk('local')->put('scheduler-heartbeat.txt', now()->toString());
})->everyMinute();
```

**Check Heartbeat File:**
```bash
# Linux/Mac
cat storage/app/scheduler-heartbeat.txt

# Windows
type storage\app\scheduler-heartbeat.txt

# Should show recent timestamp:
# 2025-11-11 14:35:00
```

---

## Troubleshooting

### Cron Job Not Running

**Problem:** Tasks not executing at all

**Solutions:**

1. **Verify Cron Is Installed:**
   ```bash
   # Linux
   which cron
   systemctl status cron
   
   # If not running:
   sudo systemctl start cron
   sudo systemctl enable cron
   ```

2. **Check Crontab Syntax:**
   ```bash
   # List current crontab
   crontab -l
   
   # Check for errors
   crontab -e
   # Save without changes (will report syntax errors)
   ```

3. **Verify PHP Path:**
   ```bash
   which php
   # Use full path in crontab:
   * * * * * cd /var/www/teleman-ai && /usr/bin/php artisan schedule:run
   ```

4. **Check Permissions:**
   ```bash
   # Ensure project is accessible
   ls -la /var/www/teleman-ai
   
   # Ensure scheduler file is executable
   chmod +x /var/www/teleman-ai/artisan
   ```

5. **Check Logs:**
   ```bash
   # Enable logging temporarily
   * * * * * cd /var/www/teleman-ai && php artisan schedule:run >> /tmp/scheduler.log 2>&1
   
   # View logs
   cat /tmp/scheduler.log
   ```

### Tasks Running But Failing

**Problem:** Cron runs but tasks fail

**Solutions:**

1. **Check Laravel Logs:**
   ```bash
   tail -f storage/logs/laravel.log
   ```
   
   Look for errors in scheduled tasks.

2. **Run Manually:**
   ```bash
   php artisan schedule:run -v
   ```
   
   `-v` flag shows verbose output.

3. **Check Database Connection:**
   ```bash
   php artisan tinker
   >>> DB::connection()->getPdo();
   ```

4. **Check Queue Workers:**
   ```bash
   php artisan queue:work --once
   ```

5. **Check Environment:**
   - Ensure `.env` file exists
   - All required variables set
   - Database credentials correct

### Duplicate Task Execution

**Problem:** Tasks running multiple times per minute

**Solutions:**

1. **Check for Multiple Crontab Entries:**
   ```bash
   crontab -l
   # Should only have ONE scheduler entry
   ```

2. **Check System-Wide Crons:**
   ```bash
   ls -la /etc/cron.d/
   cat /etc/cron.d/teleman-ai
   # Remove duplicates
   ```

3. **Check User Crons:**
   ```bash
   # Check root crontab
   sudo crontab -l
   
   # Check www-data crontab
   sudo crontab -u www-data -l
   ```

4. **Ensure Mutual Exclusion:**
   Laravel's `withoutOverlapping()` prevents duplicates:
   ```php
   Schedule::command('campaigns:process')
       ->everyMinute()
       ->withoutOverlapping();
   ```

### Windows Task Scheduler Not Running

**Problem:** Task shows "Never Run" or fails

**Solutions:**

1. **Check Task Settings:**
   - **Run whether user is logged on or not** checked
   - **Run with highest privileges** checked
   - User has admin rights

2. **Verify Paths:**
   - PHP path is correct (no spaces without quotes)
   - Project path is correct
   - Use full absolute paths

3. **Test Manually:**
   - Right-click task → Run
   - Check **Last Run Result**
   - If failed, check error code

4. **Check Task History:**
   - View → **Show Task History**
   - Look for errors or warnings
   - Fix reported issues

5. **Use Quotes:**
   ```
   Program: "C:\laragon\bin\php\php-8.2.0-Win32-vs16-x64\php.exe"
   Arguments: "artisan" "schedule:run"
   Start in: "D:\laragon\www\teleman-ai"
   ```

---

## Best Practices

### For Production Servers

1. ✅ **Use System User:**
   ```bash
   # Use www-data or nginx user, not root
   sudo crontab -u www-data -e
   ```

2. ✅ **Enable Logging (Temporarily):**
   ```bash
   # For debugging only, remove in production
   * * * * * cd /var/www/teleman-ai && php artisan schedule:run >> /var/log/teleman-scheduler.log 2>&1
   ```

3. ✅ **Monitor Execution:**
   - Set up monitoring alerts
   - Check logs periodically
   - Monitor failed jobs queue

4. ✅ **Use Absolute Paths:**
   ```bash
   * * * * * cd /var/www/teleman-ai && /usr/bin/php artisan schedule:run
   ```

5. ✅ **Set Timezone:**
   ```bash
   # In .env file
   APP_TIMEZONE=America/Denver
   ```

### For Development

1. ✅ **Use Logging:**
   ```bash
   # Always log in development
   * * * * * cd /path/to/project && php artisan schedule:run >> /tmp/scheduler.log 2>&1
   ```

2. ✅ **Test Manually First:**
   ```bash
   php artisan schedule:run
   php artisan schedule:list  # Shows scheduled tasks
   ```

3. ✅ **Use Task Scheduler (Windows):**
   - Easier to debug
   - Visual interface
   - Can see last run time

4. ✅ **Monitor Output:**
   - Keep terminal open
   - Watch for errors
   - Check Laravel logs

---

## Advanced Configuration

### Running Multiple Laravel Projects

**Separate Crontabs:**
```bash
# Project 1
* * * * * cd /var/www/teleman-ai && php artisan schedule:run

# Project 2
* * * * * cd /var/www/other-project && php artisan schedule:run
```

### Using Supervisor for Reliability

**Supervisor Config** (`/etc/supervisor/conf.d/teleman-scheduler.conf`):
```ini
[program:teleman-scheduler]
process_name=%(program_name)s
command=/bin/bash -c "while true; do cd /var/www/teleman-ai && php artisan schedule:run; sleep 60; done"
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/log/teleman-ai/scheduler.log
stopwaitsecs=3600
```

**Start Supervisor:**
```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start teleman-scheduler
```

### Email Notifications on Failures

**In Laravel** (`app/Console/Kernel.php`):
```php
protected function schedule(Schedule $schedule)
{
    $schedule->command('campaigns:process')
        ->everyMinute()
        ->onFailure(function () {
            // Send email to admin
            Mail::to('admin@example.com')->send(new SchedulerFailureNotification());
        });
}
```

---

## Frequently Asked Questions

### Do I need cron jobs AND queue workers?

**Yes, both are required:**
- **Cron jobs:** Run Laravel scheduler (every minute)
- **Queue workers:** Process queued jobs (campaigns, calls)

They work together but serve different purposes.

### Can I disable specific scheduled tasks?

**Yes, comment out in** `app/Console/Kernel.php`:
```php
// $schedule->command('task')->daily();  // Disabled
```

### How do I run tasks at specific times?

**Use Laravel's scheduling methods:**
```php
$schedule->command('reports:generate')
    ->dailyAt('03:00')  // 3:00 AM daily
    ->timezone('America/Denver');
```

### What if my server reboots?

**Cron starts automatically:**
- Linux: `systemd` starts cron on boot
- Windows: Task Scheduler starts on boot
- macOS: LaunchD starts on boot

**Verify:**
```bash
# Linux
sudo systemctl enable cron

# Windows
# Task properties → "Run at startup" checked
```

### Can I run scheduler more/less frequently?

**Only every minute is supported** by Laravel's scheduler. The scheduler itself decides which tasks to run based on their individual schedules.

---

## Related Documentation

- [Installation Guide](../INSTALLATION.md#setting-up-cron-jobs) - Initial setup
- [Queue Workers Setup](QUEUE_WORKERS.md) - Background job processing
- [Campaign Scheduling](CAMPAIGNS.md#scheduling-campaigns) - Using scheduled campaigns
- [System Monitoring](../admin/SYSTEM_MONITORING.md) - Monitoring cron health

---

## Need Help?

### Support

**Cron Not Working:**
- Check logs first (Laravel and system)
- Verify cron daemon is running
- Test manual execution
- Contact support with logs

**Performance Issues:**
- Too many tasks running
- May need optimization
- Contact support for tuning

**Email:** support@example.com  
**Include:** Server OS, crontab contents, error logs

---

**Last Updated:** November 11, 2025  
**Version:** 1.0  
**Applies To:** Teleman AI v1.x
