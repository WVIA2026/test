# Thank You Email Semi-Automation Guide

## Overview

This system reduces your 10-15 monthly thank you notes from a time-consuming task to a quick review-and-send workflow. You maintain personal oversight while eliminating the manual drafting work.

**Current state:** Donation comes in → you manually draft thank you email → personalize → send

**Future state:** Donation comes in → system drafts thank you email → **you review/edit → click send**

---

## Solution Options

### Option 1: Airtable Automation → Gmail Drafts (Recommended)

**How it works:**
1. Donation syncs to Airtable (from Stripe automation)
2. Airtable automation detects new contribution
3. Creates draft email in your Gmail drafts folder
4. You review, edit if needed, and send

**Pros:**
- Simple setup (no extra tools beyond what you have)
- Emails land in familiar place (Gmail)
- Full control - review before sending
- Free (using Airtable + Gmail)

**Cons:**
- Requires manual check of drafts folder
- Gmail API has some setup steps
- Limited to basic templates

**Best for:** Your use case - want review step, low volume (10-15/month)

---

### Option 2: Airtable Automation → Review Queue View

**How it works:**
1. Donation syncs to Airtable
2. Airtable automation adds record to "Thank You Queue" view
3. Queue shows: donor name, email, amount, pre-filled message
4. You click "Send" button → automation sends email

**Pros:**
- Everything in Airtable (one place to work)
- Easy to see status (pending, sent, skipped)
- Can batch process (send 5 at once)
- Track sent/not sent

**Cons:**
- Editing message requires Airtable interface
- Less familiar than Gmail
- Requires Airtable Pro+ for certain features

**Best for:** If you want to batch-send multiple thank yous at once

---

### Option 3: Zapier/Make → Gmail Drafts

**How it works:**
1. Donation syncs to Airtable
2. Zapier/Make detects update
3. Creates Gmail draft with personalized message
4. You review and send

**Pros:**
- More powerful templating
- Can pull from multiple data sources
- Reliable automation platform

**Cons:**
- Additional subscription cost ($20-30/month)
- More complex setup
- Overkill for 10-15 emails/month

**Best for:** If you're already using Zapier for Stripe automation and want to add this

---

## Recommended Setup: Airtable → Gmail Drafts

This is the sweet spot for your needs - keeps human review, uses tools you already have, simple to set up.

---

## Step-by-Step Setup

### Prerequisites
- [ ] Airtable base with donor/contribution data
- [ ] Gmail account (Google Workspace)
- [ ] Airtable Pro or higher (for Gmail automation)

### Step 1: Prepare Your Airtable Base

**Add these fields to your main Contacts/Donors table:**

1. **Last Contribution Amount** (Currency)
   - Updates when donation syncs from Stripe

2. **Last Contribution Date** (Date)
   - Updates when donation syncs from Stripe

3. **Thank You Status** (Single Select)
   - Options: "Needed", "Draft Created", "Sent", "Not Needed"
   - Default: blank

4. **Thank You Sent Date** (Date)
   - Records when you sent it

5. **Thank You Notes** (Long text)
   - Any special things to mention in this thank you

### Step 2: Create Thank You Email Template

**In Airtable, create a formula field: "Thank You Email Body"**

```
CONCATENATE(
  "Dear ", {First Name}, ",\n\n",
  "Thank you so much for your generous contribution of ",
  {Last Contribution Amount},
  " to [Your Organization Name]. ",
  "Your support makes it possible for us to continue our critical work on abundance policy and advocacy.\n\n",

  IF({Thank You Notes},
    {Thank You Notes} & "\n\n",
    ""
  ),

  "We're grateful to have you as part of our community. ",
  "If you have any questions or would like to discuss our work further, please don't hesitate to reach out.\n\n",
  "With gratitude,\n\n",
  "[Your Name]\n",
  "Chief of Staff\n",
  "[Organization Name]"
)
```

**Customize this template** with:
- Your actual sign-off name
- Organization name
- Your preferred tone/language
- Any standard paragraphs you include

### Step 3: Create "Needs Thank You" View

**In your Contacts/Donors table:**

1. Create new view: "Needs Thank You"
2. Filter:
   - Thank You Status = "Needed"
   - OR (Last Contribution Amount is not empty AND Thank You Status is empty)
3. Sort: Last Contribution Date (most recent first)
4. Show fields:
   - Name
   - Email
   - Last Contribution Amount
   - Last Contribution Date
   - Thank You Email Body
   - Thank You Notes

This view shows everyone who needs a thank you email.

### Step 4: Set Up Airtable Automation - Mark for Thank You

**Create Automation #1: "Flag New Contributions"**

**Trigger:**
- When record updated
- In table: Contacts/Donors
- Field: Last Contribution Amount
- Condition: When field is not empty

**Actions:**
1. Update record
   - Set Thank You Status = "Needed"
2. (Optional) Send Slack notification
   - "New contribution from {Name}: {Last Contribution Amount} - needs thank you"

**This automation runs after Stripe sync** to flag that a thank you is needed.

### Step 5: Set Up Gmail Draft Creation

**Two options:**

#### Option A: Manual (Simpler)

You don't automate draft creation. Instead:
1. Open "Needs Thank You" view weekly
2. Copy the "Thank You Email Body" text
3. Manually create Gmail draft
4. Paste, review, edit, send
5. Mark "Thank You Status" = "Sent"

**Takes ~2 min per thank you** instead of 5-10 min drafting from scratch.

#### Option B: Automated Gmail Drafts (Requires Setup)

**Create Automation #2: "Create Gmail Draft"**

**Trigger:**
- When record enters view: "Needs Thank You"

**Action: Run Script** (Airtable scripting)

```javascript
// This script creates a Gmail draft via API
// Requires Gmail API setup (see Step 6 below)

let table = base.getTable("Contacts"); // adjust table name
let record = input.config().record;

let email = record.getCellValue("Email");
let subject = "Thank you for your support";
let body = record.getCellValue("Thank You Email Body");
let recordId = record.id;

// Gmail API call to create draft
// (Detailed API setup in Step 6)

// Update record
await table.updateRecordAsync(recordId, {
  "Thank You Status": "Draft Created"
});
```

**This is more technical** - see Step 6 for Gmail API setup details.

---

### Step 6: Gmail API Setup (For Option B)

**This is the most technical part. Skip if using Option A.**

1. **Enable Gmail API in Google Cloud Console**
   - Go to console.cloud.google.com
   - Create new project or use existing
   - Enable Gmail API
   - Create OAuth 2.0 credentials
   - Download credentials JSON

2. **Use Airtable Script with Gmail API**
   - Airtable scripts can make external API calls
   - Use Gmail API to create drafts
   - See Airtable documentation for external API calls

3. **Alternative: Use Zapier/Make**
   - Easier than direct API integration
   - Trigger: New record in "Needs Thank You" view
   - Action: Create Gmail draft
   - No coding required

**Honestly, for 10-15 emails/month, Option A (manual copy-paste) is probably easier** unless you're comfortable with APIs.

---

## Simplified Workflow (Recommended)

**Best approach for your volume:**

### One-Time Setup:
1. Add "Thank You Email Body" formula field to Airtable
2. Create "Needs Thank You" view
3. Set up automation to flag new contributions

### Weekly Workflow (10-15 min total):
1. Open "Needs Thank You" view
2. For each person:
   - Review the auto-generated email body
   - Copy text
   - Open Gmail, create new draft to their email address
   - Paste and make any personal edits
   - Send
   - In Airtable: change "Thank You Status" to "Sent"
3. Done!

**Time savings:**
- Before: 5-10 min per email × 10-15 emails = 50-150 min/month
- After: 2 min per email × 10-15 emails = 20-30 min/month
- **Saves 30-120 minutes per month** (1-2 hours)

Not as dramatic as full automation, but:
- ✅ Keeps your review/personalization step
- ✅ No complex technical setup
- ✅ Uses tools you already have
- ✅ Low risk of errors

---

## Email Template Best Practices

### Personalization Fields to Include:
- First name (warm, personal)
- Contribution amount (shows attention to detail)
- Date (if recent, e.g., "thank you for your contribution last week")
- Any relationship history (use Thank You Notes field for this)

### Standard Paragraphs:
- Opening: thank you + amount
- Impact: what their gift enables
- Personal note (if applicable)
- Closing: invitation to connect
- Signature

### Tone Tips:
- Warm but professional
- Specific > generic
- Acknowledge relationship (first-time donor vs long-time supporter)
- Keep it concise (3-4 short paragraphs)

### Example Template Variations:

**For major donors ($1000+):**
```
Dear [Name],

I wanted to personally thank you for your extraordinary contribution of [Amount] to [Organization]. Your leadership support is instrumental in advancing our mission.

[Specific recent accomplishment or upcoming initiative their gift will support]

I'd love to find time to connect personally to share more about our work and hear your thoughts on where we're headed. Would you be open to a call in the next few weeks?

With deep gratitude,
[Your name]
```

**For recurring donors:**
```
Dear [Name],

Thank you for your continued support of [Organization]. Your most recent contribution of [Amount] brings your total support this year to [Total].

Your sustained commitment allows us to plan long-term initiatives and take on bigger challenges. Supporters like you are the backbone of everything we do.

Please let me know if you'd ever like to dive deeper into our work or have any questions.

With gratitude,
[Your name]
```

**For first-time donors:**
```
Dear [Name],

Thank you so much for your contribution of [Amount] to [Organization]! We're thrilled to welcome you to our community.

[Brief sentence about what your organization does]

We'll keep you updated on our progress. In the meantime, if you have any questions or want to learn more about our work, please reach out anytime.

Welcome aboard, and thank you again,
[Your name]
```

You can create multiple "Thank You Email Body" fields for different donor types and use IF statements to choose the right one.

---

## Advanced: Segmented Templates

**Create different formulas based on donor type:**

### Field: "Donor Tier" (Formula)
```
IF({Last Contribution Amount} >= 1000, "Major",
  IF({Last Contribution Amount} >= 500, "Mid-Level",
    IF({Last Contribution Amount} >= 100, "Standard",
      "Small"
    )
  )
)
```

### Field: "Thank You Email Body" (Updated Formula)
```
CONCATENATE(
  "Dear ", {First Name}, ",\n\n",

  IF({Donor Tier} = "Major",
    "I wanted to personally thank you for your extraordinary contribution of " & {Last Contribution Amount} & " to [Organization]. Your leadership support is instrumental in advancing our mission.\n\n[Specific impact]\n\nI'd love to find time to connect personally...",

    IF({Donor Tier} = "Mid-Level",
      "Thank you so much for your generous contribution of " & {Last Contribution Amount} & " to [Organization]. Your support makes a significant impact...",

      "Thank you for your contribution of " & {Last Contribution Amount} & " to [Organization]. Every gift matters..."
    )
  ),

  "\n\nWith gratitude,\n[Your name]"
)
```

This way, you get appropriate tone/content for different contribution levels automatically.

---

## Tracking & Metrics

### Fields to Add for Reporting:
- **Total Contributions (Rollup)** - sum of all donations
- **Number of Contributions (Count)** - how many times they've given
- **First Contribution Date** - track donor tenure
- **Last Thank You Sent Date** - make sure nobody gets missed
- **Days Since Thank You** - formula to flag if thank you is overdue

### Create Dashboard View:
- Number of thank yous sent this month
- Average time to send thank you (Last Contribution Date → Thank You Sent Date)
- Any thank yous older than 7 days (flag for urgency)

---

## Integration with Stripe Automation

**Complete workflow once both automations are running:**

1. **Donor makes contribution via Stripe**
2. **Stripe → Airtable automation runs**
   - Updates Last Contribution Amount
   - Updates Last Contribution Date
3. **Thank You automation triggers**
   - Sets Thank You Status = "Needed"
   - Generates Thank You Email Body
   - (Optional) Creates Gmail draft
4. **You review and send**
   - Weekly (or daily if you prefer)
   - Personalize as needed
   - Send via Gmail
5. **Mark as sent in Airtable**
   - Thank You Status = "Sent"
   - Thank You Sent Date = today

**Total time per thank you: 2 minutes**
**Total time per month (15 donors): 30 minutes**
**Time saved per month: 1-2 hours**

---

## Troubleshooting

### "Email body looks wrong/formatting is off"
- Check formula - Gmail interprets `\n\n` as line breaks
- Test with one record first before rolling out
- May need to adjust spacing

### "Not all donations trigger thank you flag"
- Check automation conditions
- Verify "Last Contribution Amount" is updating from Stripe sync
- Check if automation is active

### "Forgot to send a thank you"
- Create "Overdue Thank Yous" view
  - Filter: Thank You Status = "Needed" AND Last Contribution Date is more than 7 days ago
  - Check this weekly

### "Want to customize message but formula is too rigid"
- Use formula as starting point
- Always copy to Gmail and edit there
- Or add "Thank You Notes" field for custom additions per person

---

## Next Steps

### Phase 1: Basic Setup (1 hour)
1. Add formula field "Thank You Email Body" to Airtable
2. Create "Needs Thank You" view
3. Test with 1-2 recent donors

### Phase 2: Automation (30 min)
1. Set up automation to flag new contributions
2. Test with test Stripe donation
3. Verify it appears in "Needs Thank You" view

### Phase 3: Use It (ongoing)
1. Weekly: open "Needs Thank You" view
2. Copy template text, create Gmail drafts
3. Personalize and send
4. Mark as sent in Airtable

### Phase 4: Optimize (after 1 month)
1. Refine template based on what you're editing most
2. Add segmentation if needed (major donor vs. regular)
3. Consider full automation if comfortable

---

## Full Automation Option (No Review)

**Only do this if you're very confident in your templates and data quality.**

### Setup:
1. Create polished, tested templates
2. Set up Airtable automation:
   - Trigger: When Thank You Status = "Needed"
   - Action: Send email via Gmail
   - Update: Thank You Status = "Sent"

### Safeguards:
- Test extensively first (send to yourself)
- Start with only small contributions (under $500)
- Keep manual process for major donors ($1000+)
- Set up daily digest: "These thank yous were sent today: [list]"
- Monitor for 1 month before fully trusting

### Risks:
- Typos/errors go out automatically
- Wrong person could get wrong message
- Data quality issues cause problems
- Feels less personal

**Recommendation: Keep human review** for at least the first 3-6 months. Once you have high confidence, you can automate the standard ones and keep review for major donors.

---

## Summary: Time Investment vs. Savings

| Approach | Setup Time | Monthly Time | Savings vs. Manual |
|----------|------------|--------------|-------------------|
| **Current (manual)** | 0 | 90-150 min | Baseline |
| **Template + Copy/Paste** | 1 hour | 20-30 min | 60-120 min/month |
| **Auto-draft + Review** | 3-4 hours | 10-15 min | 75-135 min/month |
| **Full automation** | 4-5 hours | 5 min | 85-145 min/month |

**Recommendation:** Start with Template + Copy/Paste (option 1)
- Lowest setup time
- Immediate time savings
- No technical complexity
- Keeps full control

After 2-3 months, if you want more automation, upgrade to auto-draft.

---

Would you like help setting up any of these options?
