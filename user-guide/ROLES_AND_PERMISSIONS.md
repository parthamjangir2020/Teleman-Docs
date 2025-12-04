# User Roles and Permissions

Teleman AI uses a role-based access control (RBAC) system with three primary user roles. This guide explains what each role can do and how permissions work.

## 📋 Table of Contents

- [Role Overview](#role-overview)
- [Admin Role](#admin-role)
- [Customer Role](#customer-role)
- [Agent Role](#agent-role)
- [Permission System](#permission-system)
- [Role Comparison](#role-comparison)
- [Best Practices](#best-practices)

---

## Role Overview

Teleman AI has three built-in user roles with hierarchical access levels:

| Role | Level | Description | Use Case |
|------|-------|-------------|----------|
| **Admin** | 1 | Full system access | System administrators, platform owners |
| **Customer** | 2 | Business user access | Companies running campaigns |
| **Agent** | 3 | Limited operational access | Team members with specific tasks |

### Role Hierarchy

```
Admin (Level 1)
  └── Customer (Level 2)
       └── Agent (Level 3)
```

- Admins can manage Customers and Agents
- Customers can create and manage their own Agents
- Agents have limited, task-specific permissions

---

## Admin Role

### Overview

Administrators have **full access** to the entire system, including all users, campaigns, settings, and configuration.

### Key Capabilities

✅ **User Management**
- Create, edit, and delete any user
- Assign roles (Admin, Customer, Agent)
- Manage user permissions
- View all user activities
- Reset user passwords

✅ **Campaign Management**
- View all campaigns (from all users)
- Create, edit, delete any campaign
- Launch, pause, resume campaigns
- Access all campaign analytics

✅ **Contact Management**
- View all contacts across the system
- Import/export contacts
- Manage contact lists and tags
- Bulk operations

✅ **System Configuration**
- Configure global Twilio settings
- Manage system-wide settings
- Configure default campaign settings
- Set pricing rules
- Manage credit packages

✅ **Theme & Branding**
- Customize landing page content
- Manage hero sections
- Edit features, benefits, use cases
- Configure pricing display
- Manage FAQs and footer

✅ **Phone Number Management**
- Approve/reject phone number requests
- Sync Twilio phone numbers
- Release phone numbers
- View number costs
- Assign numbers to users

✅ **Credit Management**
- View all user credit balances
- Add/deduct credits manually
- Configure pricing rules
- View transaction history
- Set credit limits

✅ **Call & Analytics**
- View all call logs (system-wide)
- Access all analytics
- Listen to all call recordings
- Download recordings
- Export reports

✅ **Advanced Settings**
- Access to all system settings
- Database configuration
- Email/SMTP configuration
- Queue configuration
- Security settings

### Admin Dashboard Features

- **User Statistics**: Total users, new registrations
- **Campaign Overview**: Active campaigns, total calls
- **System Health**: Queue status, failed jobs
- **Revenue Tracking**: Credit usage, earnings
- **Activity Logs**: Recent system activities

### Default Admin Account

The first admin account is created during installation. Additional admin accounts can be created through the Users menu.

---

## Customer Role

### Overview

Customers are business users who run calling campaigns. They have full control over their own campaigns and contacts but cannot access other customers' data or system settings.

### Key Capabilities

✅ **Campaign Management**
- Create unlimited campaigns
- Edit own campaigns
- Launch, pause, resume campaigns
- Delete own campaigns
- View own campaign analytics

✅ **Contact Management**
- Create and manage contact lists
- Import contacts from CSV
- Export contacts
- Add/edit/delete contacts
- Manage contact tags
- Create custom variables

✅ **Campaign Templates**
- Create campaign templates
- Use existing templates
- Save campaigns as templates
- Share templates (within own account)

✅ **Phone Calls**
- Make manual calls via softphone
- View own call history
- Listen to own call recordings
- Download recordings
- View call analytics

✅ **Phone Numbers**
- Request phone numbers from Admin
- View assigned phone numbers
- Use numbers for campaigns

✅ **Agent Management**
- Create Agent users
- Assign permissions to Agents
- Manage own Agents
- View Agent activities

✅ **Credits**
- View credit balance
- View transaction history
- Purchase credit packages (if enabled)
- Track credit usage

✅ **Settings**
- Configure Twilio credentials
- Update profile
- Enable 2FA
- Set timezone
- Configure low balance alerts

✅ **Analytics**
- Campaign performance metrics
- Call statistics
- Contact engagement
- Export analytics reports

### Customer Dashboard Features

- **Credit Balance**: Current balance and usage
- **Active Campaigns**: Running campaigns status
- **Recent Calls**: Latest call activities
- **Contact Stats**: Total contacts, lists
- **Performance Charts**: Campaign success rates

### What Customers CANNOT Do

❌ Cannot access other customers' data  
❌ Cannot view system-wide statistics  
❌ Cannot manage other customers or admins  
❌ Cannot configure system settings  
❌ Cannot customize theme/branding  
❌ Cannot approve phone number requests  
❌ Cannot modify pricing rules  

---

## Agent Role

### Overview

Agents are limited users created by Admins or Customers. They have restricted access to perform specific operational tasks.

### Key Capabilities

The Agent role has **selective permissions** that can be customized. Default capabilities include:

✅ **Campaign Execution**
- View assigned campaigns
- Execute campaigns (if permitted)
- Monitor campaign progress
- Pause/resume (if permitted)

✅ **Contact Management** (if permitted)
- View contacts
- Add/edit contacts
- Import contacts

✅ **Making Calls**
- Make calls via softphone (if permitted)
- View own call history
- Listen to own call recordings

✅ **Analytics** (limited)
- View own performance metrics
- View assigned campaign analytics

✅ **Settings**
- Update own profile
- Change password
- Enable 2FA

### Customizable Agent Permissions

Admins and Customers can grant or revoke specific permissions:

**Campaign Permissions:**
- View campaigns
- Create campaigns
- Edit campaigns
- Delete campaigns
- Execute campaigns
- View analytics

**Contact Permissions:**
- View contacts
- Create contacts
- Edit contacts
- Delete contacts
- Import contacts
- Export contacts

**Call Permissions:**
- Make calls
- View call history
- Listen to recordings
- Download recordings

**Other Permissions:**
- View analytics
- Manage audio files
- Use AI assistant

### Agent Dashboard Features

- **Assigned Campaigns**: Campaigns they can access
- **Recent Activities**: Their call and campaign history
- **Performance Metrics**: Individual statistics

### What Agents CANNOT Do

❌ Cannot create other users  
❌ Cannot access campaigns not assigned to them  
❌ Cannot view other agents' data  
❌ Cannot modify system settings  
❌ Cannot manage phone numbers  
❌ Cannot view credit information  
❌ Cannot configure Twilio  
❌ Cannot delete their own account  

---

## Permission System

### Permission Modules

Permissions are organized into modules:

| Module | Permissions | Description |
|--------|-------------|-------------|
| **campaigns** | view, create, edit, delete, execute, analytics | Campaign management |
| **contacts** | view, create, edit, delete, import, export, lists, tags | Contact operations |
| **calls** | view, make, view_all, view_own, recordings, download | Call functions |
| **analytics** | view, view_all, view_own, export | Analytics access |
| **agents** | view, create, edit, delete, permissions | Agent management |
| **users** | view, create, edit, delete, roles | User management (Admin) |
| **settings** | view, edit, twilio, system | Settings access |
| **numbers** | view, request, approve, release, sync, costs | Phone number mgmt |
| **billing** | view, manage | Credit and billing |

### How Permissions Work

1. **Roles have default permissions** assigned during seeding
2. **Permissions can be customized** per user (especially for Agents)
3. **Hierarchical enforcement**: Lower-level roles cannot grant permissions they don't have
4. **Middleware protection**: Routes check permissions before allowing access

### Assigning Permissions

**For Admins:**
- Go to **Admin → Users**
- Click on a user → **Edit**
- Go to **Permissions** tab
- Check/uncheck permissions
- Save changes

**For Customers (managing Agents):**
- Go to **Agents**
- Click on agent → **Edit Permissions**
- Select permissions to grant
- Save changes

---

## Role Comparison

### Feature Access Matrix

| Feature | Admin | Customer | Agent* |
|---------|-------|----------|--------|
| **Dashboard Access** | ✅ Full | ✅ Own data | ✅ Limited |
| **Create Campaigns** | ✅ | ✅ | ⚡ If permitted |
| **View All Campaigns** | ✅ | ❌ Own only | ❌ Assigned only |
| **Launch Campaigns** | ✅ | ✅ | ⚡ If permitted |
| **Import Contacts** | ✅ | ✅ | ⚡ If permitted |
| **Make Calls** | ✅ | ✅ | ⚡ If permitted |
| **View All Calls** | ✅ | ❌ Own only | ❌ Own only |
| **Manage Users** | ✅ | ⚡ Agents only | ❌ |
| **Create Admins** | ✅ | ❌ | ❌ |
| **Twilio Configuration** | ✅ Global | ✅ Own | ❌ |
| **Approve Phone Numbers** | ✅ | ❌ | ❌ |
| **Manage Credits** | ✅ All users | ✅ View own | ❌ |
| **Theme Customization** | ✅ | ❌ | ❌ |
| **System Settings** | ✅ | ❌ | ❌ |
| **View Activity Logs** | ✅ All | ✅ Own | ✅ Own |
| **Export Analytics** | ✅ | ✅ | ⚡ If permitted |

**Legend:**
- ✅ Full access
- ⚡ Conditional (based on assigned permissions)
- ❌ No access

---

## Best Practices

### For Administrators

1. **Create separate accounts** - Don't share admin credentials
2. **Use Customer accounts** for daily operations
3. **Regular audits** - Review user permissions quarterly
4. **Enable 2FA** for all admin accounts
5. **Document permissions** when creating custom Agent roles
6. **Monitor activity logs** for suspicious behavior

### For Customers

1. **Use Agent accounts** for team members
2. **Grant minimum permissions** needed for tasks
3. **Review Agent permissions** regularly
4. **Don't share account credentials**
5. **Enable 2FA** on your account
6. **Monitor credit usage** to avoid interruptions

### For Agents

1. **Use only assigned features**
2. **Don't share login credentials**
3. **Report issues** to your Admin/Customer
4. **Enable 2FA** if handling sensitive data
5. **Keep contact data** up to date

### Security Recommendations

- ✅ Always use strong passwords (min. 12 characters)
- ✅ Enable Two-Factor Authentication (2FA)
- ✅ Change passwords every 90 days
- ✅ Use unique passwords (not reused elsewhere)
- ✅ Log out after each session
- ✅ Report unauthorized access immediately
- ❌ Never share passwords via email or chat
- ❌ Don't use public computers for access
- ❌ Don't grant unnecessary permissions

---

## Managing User Roles

### Creating a New User

**As Admin:**
1. Go to **Admin → Users**
2. Click **Create User**
3. Fill in user details
4. Select role (Admin/Customer/Agent)
5. Assign permissions (for Agents)
6. Set credit balance (for Customers)
7. Click **Save**

**As Customer (creating Agents):**
1. Go to **Agents**
2. Click **Create Agent**
3. Fill in agent details
4. Assign permissions
5. Click **Save**

### Changing User Roles

**⚠️ Important**: Changing a user's role will replace their permissions with the new role's default permissions.

1. Go to **Users** (Admin) or **Agents** (Customer)
2. Click on the user
3. Click **Edit**
4. Change **Role** dropdown
5. Confirm the change
6. Save

### Revoking Access

**To suspend a user:**
1. Edit the user
2. Set **Status** to "Inactive"
3. Save (user cannot log in)

**To delete a user:**
1. Edit the user
2. Click **Delete User**
3. Confirm deletion
4. **⚠️ Warning**: This permanently deletes all user data!

---

## FAQs

**Q: Can I have multiple Admin accounts?**  
A: Yes, Admins can create additional Admin accounts.

**Q: Can Customers create other Customers?**  
A: No, only Admins can create Customer accounts.

**Q: Can Agents view other Agents' data?**  
A: No, Agents can only see their own activities and assigned tasks.

**Q: What happens to campaigns when a Customer is deleted?**  
A: All campaigns, contacts, and data owned by that Customer are permanently deleted.

**Q: Can I customize Agent permissions?**  
A: Yes, Admins and Customers can grant/revoke individual permissions for Agents.

**Q: Can an Agent be promoted to Customer?**  
A: Yes, an Admin can change their role, but all previous data associations may be affected.

**Q: Do role changes take effect immediately?**  
A: Yes, but the user must log out and log back in to see the changes.

---

## Related Documentation

- [User Management Guide](../admin/USER_MANAGEMENT.md) - Creating and managing users
- [Dashboard Overview](DASHBOARD.md) - Role-specific dashboards
- [Security Best Practices](../BEST_PRACTICES.md) - Security recommendations

---

**Need Help?** Contact your system administrator or check the [FAQ](../FAQ.md).
