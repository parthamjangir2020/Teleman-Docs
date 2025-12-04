# Contact Management Guide

Comprehensive guide to managing contacts, contact lists, and custom variables in Teleman AI.

## 📋 Table of Contents

- [Overview](#overview)
- [Managing Contacts](#managing-contacts)
- [Importing Contacts](#importing-contacts)
- [Contact Lists](#contact-lists)
- [Contact Tags](#contact-tags)
- [Custom Variables](#custom-variables)
- [Exporting Contacts](#exporting-contacts)
- [Best Practices](#best-practices)

---

## Overview

Teleman AI provides powerful contact management features to organize and track your contacts efficiently.

### Key Features

- ✅ **Import/Export**: CSV-based bulk operations
- ✅ **Contact Lists**: Organize contacts into groups
- ✅ **Tags**: Label contacts with multiple attributes
- ✅ **Custom Variables**: Store personalized data
- ✅ **Search & Filter**: Find contacts quickly
- ✅ **Bulk Operations**: Update multiple contacts at once
- ✅ **Duplicate Detection**: Prevent duplicate entries
- ✅ **Status Tracking**: Track contact engagement

---

## Managing Contacts

### Viewing Contacts

1. Go to **Contacts** in the sidebar
2. Click **All Contacts**

You'll see:
- List of all contacts
- Phone numbers
- Names and details
- Associated lists and tags
- Status information

### Adding a Contact Manually

1. Go to **Contacts** → **All Contacts**
2. Click **Add Contact** button
3. Fill in contact details:
   - **Phone** (Required): Use international format (+1234567890)
   - **First Name**: Contact's first name
   - **Last Name**: Contact's last name
   - **Email**: Email address (optional)
   - **Company**: Company name (optional)
   - **Custom Fields**: Any additional variables
4. Select contact lists (optional)
5. Add tags (optional)
6. Click **Save**

### Editing a Contact

1. Go to **Contacts**
2. Click on a contact to view details
3. Click **Edit Contact**
4. Update information
5. Click **Save Changes**

### Deleting Contacts

**Single Contact:**
1. Open contact details
2. Click **Delete Contact**
3. Confirm deletion

**Multiple Contacts:**
1. Select contacts using checkboxes
2. Click **Bulk Actions**
3. Select **Delete Selected**
4. Confirm

**⚠️ Warning**: Deleted contacts cannot be recovered. Export before deleting if needed.

### Searching Contacts

Use the search bar to find contacts:

**Search by:**
- Phone number
- First or last name
- Email address
- Company name
- Custom field values

**Example searches:**
- `john` - finds all Johns
- `+1234567890` - finds specific number
- `@example.com` - finds all emails with example.com

### Filtering Contacts

Filter contacts by:
- **List**: Show only contacts in specific lists
- **Tags**: Show contacts with specific tags
- **Status**: Active, Inactive, DNC (Do Not Call)
- **Date Added**: Recent, date range

---

## Importing Contacts

### Preparing Your CSV File

Create a CSV file with contact data:

**Basic CSV Example:**
```csv
phone,first_name,last_name,email
+1234567890,John,Doe,john@example.com
+1987654321,Jane,Smith,jane@example.com
+1555123456,Bob,Johnson,bob@example.com
```

**CSV with Custom Variables:**
```csv
phone,first_name,last_name,appointment_date,appointment_time,location
+1234567890,John,Doe,2025-11-20,10:00 AM,Downtown Office
+1987654321,Jane,Smith,2025-11-20,11:30 AM,North Branch
+1555123456,Bob,Johnson,2025-11-21,2:00 PM,Main Campus
```

**CSV Requirements:**
- ✅ First row must be column headers
- ✅ `phone` column is required
- ✅ Use commas to separate columns
- ✅ Save as .csv file format
- ✅ Use UTF-8 encoding
- ✅ Phone numbers in international format

**Optional Columns:**
- `first_name`, `last_name`
- `email`
- `company`
- Any custom variable names

### Import Process

**Step 1: Access Import**
1. Go to **Contacts** → **Import Contacts**
2. Or click **Import** button on Contacts page

**Step 2: Upload CSV**
1. Click **Choose File**
2. Select your CSV file
3. Click **Upload**

**Step 3: Map Columns**

Match your CSV columns to contact fields:

| CSV Column | Maps To |
|------------|---------|
| `phone` | Phone Number |
| `first_name` | First Name |
| `last_name` | Last Name |
| `email` | Email |
| `custom_field` | Create New Field |

**Important**: 
- `phone` column must be mapped
- Other columns are optional
- Create new custom fields as needed

**Step 4: Configure Import Options**

**Duplicate Handling:**
- **Skip duplicates**: Don't import existing numbers
- **Update existing**: Overwrite existing contact data
- **Create new**: Import as new contact (creates duplicates)

**List Assignment:**
- Select contact list(s) to add imported contacts
- Or create new list during import

**Tag Assignment:**
- Add tags to all imported contacts
- Useful for tracking import batches

**Step 5: Preview**

1. Click **Preview Import**
2. Review first 10 rows
3. Verify data looks correct
4. Check for errors

**Step 6: Confirm Import**

1. Click **Confirm Import**
2. Wait for processing
3. View import summary:
   - Total rows processed
   - Successfully imported
   - Duplicates skipped
   - Errors encountered

### Import Examples

**Example 1: Basic Contact List**

```csv
phone,first_name,last_name
+1234567890,John,Doe
+1987654321,Jane,Smith
+1555123456,Bob,Johnson
```

**Example 2: Appointment Reminders**

```csv
phone,first_name,appointment_date,appointment_time,doctor_name
+1234567890,John,2025-11-20,10:00 AM,Dr. Smith
+1987654321,Jane,2025-11-20,11:30 AM,Dr. Johnson
+1555123456,Bob,2025-11-21,2:00 PM,Dr. Williams
```

**Example 3: Sales Leads**

```csv
phone,first_name,last_name,company,lead_source,interest_level
+1234567890,John,Doe,ABC Corp,Website,High
+1987654321,Jane,Smith,XYZ Inc,Referral,Medium
+1555123456,Bob,Johnson,123 LLC,Trade Show,Low
```

### Import Troubleshooting

**Common Issues:**

**"Invalid phone number format"**
- Use international format: +CountryCodeNumber
- Remove spaces, dashes, parentheses
- Example: `+1234567890` not `(234) 567-890`

**"Encoding error"**
- Save CSV as UTF-8
- In Excel: Save As → CSV UTF-8

**"Too many columns"**
- Limit to reasonable number (< 50 columns)
- Split very large datasets

**"Import timeout"**
- Import smaller batches (5,000-10,000 at a time)
- Increase server timeout if possible

---

## Contact Lists

### What are Contact Lists?

Contact lists group related contacts together. Think of them as folders or categories.

**Use Cases:**
- **Customers** - Active customers
- **Leads** - Prospective customers
- **VIP** - Important contacts
- **Newsletter** - Newsletter subscribers
- **Support** - Support tickets
- **Q1 2025** - Time-based grouping

### Creating a Contact List

1. Go to **Contacts** → **Contact Lists**
2. Click **Create List**
3. Enter list details:
   - **Name**: "Q4 2025 Customers"
   - **Description**: "Customers acquired in Q4 2025"
   - **Color** (optional): Choose a color for easy identification
4. Click **Save**

### Adding Contacts to a List

**Method 1: During Import**
- Select list when importing CSV
- All imported contacts added to that list

**Method 2: When Creating Contact**
- Create new contact
- Select list(s) in the form
- Save

**Method 3: Bulk Add Existing Contacts**
1. Go to **Contacts**
2. Select multiple contacts (checkboxes)
3. Click **Bulk Actions**
4. Select **Add to List**
5. Choose list
6. Confirm

**Method 4: From Contact Details**
1. Open contact
2. Click **Edit**
3. Select lists
4. Save

### Managing Contact Lists

**View List:**
1. Go to **Contact Lists**
2. Click on a list
3. View all contacts in that list

**Edit List:**
1. Click on list
2. Click **Edit List**
3. Update name, description, color
4. Save

**Delete List:**
1. Click on list
2. Click **Delete List**
3. Confirm

**⚠️ Note**: Deleting a list doesn't delete contacts, just removes them from the list.

### List Operations

**Merge Lists:**
1. Select two or more lists
2. Click **Merge Lists**
3. Choose target list
4. Duplicates are handled automatically

**Copy Contacts Between Lists:**
1. Open source list
2. Select contacts
3. Bulk Actions → Add to Another List

---

## Contact Tags

### What are Tags?

Tags are labels you can assign to contacts. Unlike lists (where a contact can be in one or more lists), tags allow multi-dimensional categorization.

**Examples:**
- `Hot Lead`, `Cold Lead`, `Warm Lead`
- `Interested`, `Not Interested`, `Follow-up`
- `VIP`, `Regular`, `New`
- `Pending`, `Contacted`, `Converted`

**Tags vs Lists:**
- **Lists**: Grouping (folders)
- **Tags**: Labels (attributes)
- Contacts can have multiple tags
- Tags can span across lists

### Creating Tags

1. Go to **Contacts** → **Tags**
2. Click **Create Tag**
3. Enter tag details:
   - **Name**: "Hot Lead"
   - **Color**: Choose color
   - **Description** (optional)
4. Click **Save**

**Quick Tag Creation:**
- When editing a contact, type new tag name
- System creates tag automatically

### Applying Tags

**To Single Contact:**
1. Open contact
2. Click **Edit**
3. Select or create tags
4. Save

**To Multiple Contacts:**
1. Select contacts
2. Bulk Actions → Add Tag
3. Choose tag
4. Apply

### Filtering by Tags

1. Go to **Contacts**
2. Click **Filter**
3. Select tags
4. View contacts with those tags

**Combine filters:**
- Show contacts with Tag A AND Tag B
- Show contacts with Tag A OR Tag B

---

## Custom Variables

### What are Custom Variables?

Custom variables are additional fields you can store with contacts. They allow personalization in campaign messages.

**Example:**
```
Hello {first_name}, your appointment with {doctor_name} is on 
{appointment_date} at {appointment_time}. Please arrive at our 
{location} office 15 minutes early.
```

### Default Contact Variables

Built-in variables:
- `{phone}` - Phone number
- `{first_name}` - First name
- `{last_name}` - Last name
- `{email}` - Email address
- `{company}` - Company name

### Creating Custom Variables

Custom variables are created automatically when:
1. You import a CSV with new columns
2. You add a field manually in contact form

**Example**:

Import CSV with columns:
```csv
phone,first_name,appointment_date,appointment_time,doctor_name
```

Creates custom variables:
- `{appointment_date}`
- `{appointment_time}`
- `{doctor_name}`

### Using Variables in Campaigns

When creating a campaign:

1. Write message with variables:
```
Hello {first_name}, your appointment is on {appointment_date} at {appointment_time}.
```

2. List expected variables:
```
first_name
appointment_date
appointment_time
```

3. Set campaign-level defaults (for contacts missing data):
```json
{
  "first_name": "Customer",
  "appointment_date": "your scheduled date",
  "appointment_time": "your scheduled time"
}
```

### Variable Best Practices

**✅ Do:**
- Use lowercase variable names
- Use underscores (not spaces): `first_name` not `first name`
- Provide campaign-level defaults
- Test variables before launching

**❌ Don't:**
- Use special characters in variable names
- Rely on variables without defaults
- Use overly long variable names
- Forget curly braces: `{variable}` not `variable`

---

## Exporting Contacts

### Export All Contacts

1. Go to **Contacts** → **All Contacts**
2. Click **Export** button
3. Choose format:
   - **CSV**: Universal format
   - **Excel**: .xlsx format
4. Select columns to include:
   - All fields
   - Or select specific fields
5. Click **Download**

### Export Filtered Contacts

1. Apply filters (list, tags, search)
2. Click **Export**
3. Only filtered contacts are exported

### Export from Contact List

1. Go to **Contact Lists**
2. Click on a list
3. Click **Export**
4. Download contacts in that list

### Export Format

**CSV Export includes:**
- Phone number
- First name, last name
- Email, company
- All custom variables
- Lists (comma-separated)
- Tags (comma-separated)
- Date added
- Status

**Example export:**
```csv
phone,first_name,last_name,email,company,lists,tags,created_at
+1234567890,John,Doe,john@example.com,ABC Corp,"Customers,VIP","Hot Lead,Contacted",2025-11-01 10:00:00
```

---

## Best Practices

### Contact Data Quality

**Clean Data:**
- ✅ Remove duplicate phone numbers
- ✅ Validate phone number format before importing
- ✅ Use consistent naming (John vs JOHN vs john)
- ✅ Keep data up to date

**Data Hygiene:**
- Review contacts quarterly
- Remove invalid numbers
- Update contact information
- Archive old contacts

### Phone Number Format

**Always use E.164 international format:**

**Correct:**
- `+1234567890` (USA)
- `+447123456789` (UK)
- `+61412345678` (Australia)

**Incorrect:**
- `234-567-890`
- `(234) 567-890`
- `001234567890`

**Quick Fix**: Most CSV editors can find/replace to add country code.

### List Organization

**Organize by:**
- Customer status (Active, Inactive, Churned)
- Lead source (Website, Referral, Event)
- Time period (Q1 2025, Q2 2025)
- Geography (USA East, USA West, Europe)
- Product interest (Product A, Product B)

**Avoid:**
- Too many lists (becomes confusing)
- Overlapping lists (same contacts in many lists)
- Generic names ("List 1", "Test")

### Tag Strategy

**Effective tagging:**
- Use consistent naming
- Create tag categories (Status, Priority, Source)
- Review and archive unused tags
- Document tag meanings

**Tag Examples:**

**Status Tags:**
- `New`, `Contacted`, `Qualified`, `Converted`

**Priority Tags:**
- `High`, `Medium`, `Low`

**Interest Tags:**
- `Product A`, `Product B`, `Service X`

### Variable Naming

**Best practices:**
- Use descriptive names: `appointment_date` not `date1`
- Lowercase with underscores: `first_name`
- Be consistent across campaigns
- Document custom variables

### Import Best Practices

**Before Importing:**
- ✅ Validate data in Excel/Google Sheets
- ✅ Remove duplicates
- ✅ Test with small sample first (10-50 rows)
- ✅ Backup existing contacts

**During Import:**
- Map columns carefully
- Choose appropriate duplicate handling
- Review preview before confirming
- Assign to appropriate list

**After Import:**
- Verify import summary
- Spot-check random contacts
- Test variables in a campaign
- Tag import batch for tracking

### Compliance

**Legal Requirements:**
- ✅ Obtain consent before calling
- ✅ Honor Do-Not-Call lists
- ✅ Provide opt-out mechanism
- ✅ Keep records of consent

**Privacy:**
- Protect contact data
- Don't share without permission
- Follow GDPR/CCPA if applicable
- Secure exports (encrypt if sensitive)

---

## Related Documentation

- [Campaign Management](CAMPAIGNS.md) - Using contacts in campaigns
- [Custom Variables](CUSTOM_VARIABLES.md) - Advanced variable usage
- [Contact Lists](CONTACT_LISTS.md) - Detailed list management
- [Import Guide](CONTACT_IMPORT.md) - Advanced import scenarios

---

**Next Steps:**
- [Create Your First Campaign](CAMPAIGNS.md)
- [Import Your Contacts](#importing-contacts)
- [Organize with Lists](#contact-lists)
