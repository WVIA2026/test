# Stripe → Airtable Donation Tracking Automation

## Overview

This automation eliminates your bi-weekly manual data entry by automatically syncing contribution amounts from Stripe to your Airtable CRM after each donation.

**Current state:** Donor fills out info in Airtable → redirects to Stripe → donates → you manually copy amount back to Airtable

**Future state:** Donor fills out info in Airtable → redirects to Stripe → donates → **amount automatically updates in Airtable**

---

## Solution Options

### Option A: Zapier (Recommended - Easier Setup)

**Pros:**
- User-friendly interface
- Reliable
- Good support/documentation
- Easy to modify later

**Cons:**
- Cost: $20/month (Starter plan) or $30/month (Professional)
- Need Zapier account

**Best for:** Non-technical users, want it set up quickly

### Option B: Make (formerly Integromat)

**Pros:**
- Lower cost: $9/month (Core plan)
- More flexible/powerful
- Visual workflow builder

**Cons:**
- Slightly steeper learning curve
- More complex interface

**Best for:** Want to save money, might build more automations later

### Option C: Airtable Automations + Webhooks

**Pros:**
- No additional subscription (if you have Airtable Pro+)
- Everything in Airtable

**Cons:**
- More technical setup
- Requires custom scripting
- Harder to troubleshoot

**Best for:** Already have Airtable Pro/Enterprise, comfortable with code

**Recommendation: Start with Zapier (Option A)** - easiest setup, most reliable, worth the $20/month to save your time.

---

## Setup Guide: Zapier Method

### Prerequisites
- [ ] Admin access to Stripe account
- [ ] Editor/Creator access to Airtable base
- [ ] Zapier account (sign up at zapier.com)

### Step 1: Understand Your Current Workflow

**Map out exactly what happens:**
1. Donor fills out Airtable form (which base/table?) → creates record
2. Record includes: Name, Email, Address, Phone (?)
3. Donor clicks link → goes to Stripe checkout
4. Stripe checkout - is it a custom page or Stripe-hosted?
5. After payment, what happens? (Confirmation email? Redirect?)
6. You manually copy: Contribution amount, date, Stripe transaction ID (?)

**Questions to confirm:**
- What field in Airtable connects to the Stripe donation? (Email address?)
- Does your Stripe checkout include custom metadata (like Airtable Record ID)?
- Do you want to track: just amount, or also date, transaction ID, payment method?

### Step 2: Set Up Stripe Webhook

**In Stripe Dashboard:**

1. Go to Developers → Webhooks
2. Click "+ Add endpoint"
3. Endpoint URL: (we'll get this from Zapier in a moment)
4. Select events to listen for:
   - ✅ `checkout.session.completed` (for one-time donations)
   - ✅ `charge.succeeded` (backup/alternative)
   - ✅ `payment_intent.succeeded` (if using Payment Intents)
5. Click "Add endpoint"

**Don't fill in URL yet - we'll come back to this**

### Step 3: Create the Zap

**In Zapier:**

1. Click "Create Zap"
2. **Trigger:**
   - App: Stripe
   - Event: "New Payment" or "Completed Checkout Session"
   - Connect your Stripe account
   - Test trigger (make a test donation if needed)

3. **Action: Find Record in Airtable**
   - App: Airtable
   - Action: "Find Record"
   - Connect your Airtable account
   - Select: Base (your main CRM base), Table (Contacts/Donors?)
   - Search Field: Email
   - Search Value: (map to Email from Stripe trigger)
   - Test action (should find an existing donor record)

4. **Action: Update Record in Airtable**
   - App: Airtable
   - Action: "Update Record"
   - Base & Table: (same as above)
   - Record ID: (use Record ID from previous "Find Record" step)
   - Fields to update:
     - Contribution Amount: (map to Amount from Stripe)
     - Contribution Date: (map to Date from Stripe)
     - Stripe Transaction ID: (map to Charge ID from Stripe)
     - Thank You Sent: (set to "No" or empty - triggers thank you workflow)
   - Test action

5. **Turn on Zap**

### Step 4: Add Human Review (Optional Safety Layer)

If you want to review before auto-updating your main base:

**Modified workflow:**

1. **Trigger:** Stripe payment (same as above)

2. **Action:** Create record in "Pending Contributions" table (separate table)
   - Auto-populate all fields from Stripe
   - Include: Donor email, amount, date, transaction ID

3. **You review daily/weekly:**
   - Open "Pending Contributions" table
   - Check for accuracy
   - Click approval button/checkbox

4. **Second Zap triggered by approval:**
   - When "Approved" checkbox = true
   - Find donor record in main table
   - Update with contribution info
   - Delete from Pending table

**This adds one manual step but gives you peace of mind**

---

## Setup Guide: Make Method

### Step 1: Create Make Account
- Sign up at make.com
- Choose Core plan ($9/month)

### Step 2: Create New Scenario

1. Click "Create a new scenario"
2. Add modules:

**Module 1: Stripe Webhook**
- App: Stripe
- Trigger: "Watch Events"
- Event type: checkout.session.completed
- Connect Stripe account
- Copy webhook URL, add to Stripe dashboard (Developers → Webhooks)

**Module 2: Airtable Search**
- App: Airtable
- Action: "Search Records"
- Connection: Connect Airtable
- Base: (your main CRM)
- Table: (Contacts/Donors)
- Formula: `{Email} = '[email from Stripe]'`
- Limit: 1

**Module 3: Airtable Update**
- App: Airtable
- Action: "Update a Record"
- Record ID: (from Module 2 output)
- Fields: Map Stripe data to Airtable fields

3. Test each module
4. Activate scenario

---

## Setup Guide: Airtable Automations Method

**This is more advanced - only if you're comfortable with JavaScript**

### Step 1: Set Up Stripe Webhook to Hit Airtable

Option 1: Use Airtable Web API
- Create Airtable automation triggered by webhook
- Stripe webhook → Airtable webhook URL
- Requires script to parse Stripe data

Option 2: Use Stripe + Airtable native integration
- Check if Airtable has added native Stripe integration
- As of 2025, may be available in marketplace

**Not recommended unless you have technical resources**

---

## What Gets Synced

### Recommended Fields to Sync:

**From Stripe → To Airtable:**
- Amount → Contribution Amount
- Currency → Currency (if you accept multiple)
- Payment Date → Contribution Date
- Stripe Charge ID → Stripe Transaction ID
- Payment Method (last 4 of card) → Payment Method
- Customer Email → (used to find record, not updated)

### Optional Fields:
- Stripe Customer ID
- Payment Status (succeeded, refunded, etc.)
- Receipt URL
- Metadata (any custom fields you add to Stripe checkout)

---

## Testing Your Automation

### Before Going Live:

1. **Make a test donation**
   - Use Stripe test mode
   - Small amount ($1)
   - Use an existing Airtable contact

2. **Check Airtable**
   - Did the record update?
   - Is the amount correct?
   - Is the date right?

3. **Test edge cases:**
   - Donation from email NOT in Airtable (what should happen?)
   - Duplicate donations (same person, multiple gifts)
   - Refunded donation (should it update?)

4. **Set up error notifications**
   - Zapier/Make can email you if automation fails
   - Critical: know if someone donates but it doesn't sync

---

## Handling Edge Cases

### What if donor email isn't in Airtable?

**Option 1: Create new record**
- Automation creates new contact record
- Flags it as "Needs Review"
- You fill in missing info later

**Option 2: Send notification**
- Automation emails you
- You manually add them to Airtable
- Re-run automation

**Option 3: Fail silently**
- Log to separate "Unmatched Donations" table
- Review weekly

### What if someone donates twice quickly?

**Zapier handles this well** - each webhook fires separately
- First donation updates record
- Second donation updates record again
- Both are captured

**You might want:**
- Cumulative contribution amount field (rollup of all donations)
- Separate "Donations" table linked to Contacts

### What if a donation is refunded?

**Set up second automation:**
- Trigger: Stripe refund event
- Action: Update Airtable to reflect refund
- Or: subtract from total contributions

---

## Advanced: Linking to Separate Donations Table

**Instead of updating Contribution Amount on contact record:**

Create a "Donations" table:
- Donor (link to Contacts)
- Amount
- Date
- Stripe Transaction ID
- Campaign (if applicable)

**Automation flow:**
1. Stripe payment received
2. Find donor in Contacts table
3. **Create new record in Donations table** (instead of updating)
   - Link to donor
   - Fill in amount, date, etc.
4. Contact record shows rollup: Total Donations, Last Donation Date

**Benefits:**
- Complete donation history
- Track multiple donations per person
- Better for analytics/reporting

**Tradeoff:**
- More complex Airtable structure
- Requires restructuring your current setup

---

## Connecting to Your Thank You Email System

**Once donation syncs to Airtable, trigger thank you workflow:**

### Option 1: Airtable Automation
- Trigger: When "Contribution Amount" is updated AND "Thank You Sent" is empty
- Action: Send to "Thank You Queue" view
- You review and send (keeping human review)

### Option 2: Add to Zapier Workflow
- After updating Airtable record
- Create draft Gmail message
- Populate with donor name, amount
- Lands in your drafts for review/send

### Option 3: Fully Automated (if you're comfortable)
- After updating Airtable
- Send templated email via Gmail/Mailchimp
- Log "Thank You Sent" = Yes
- **Only do this if you've thoroughly tested templates**

---

## Cost Analysis

### Current State (Manual):
- 10-15 thank you notes/month
- Bi-weekly batch data entry: ~1 hour
- Estimated monthly time cost: 2-3 hours

### With Automation:
- Zapier: $20-30/month
- Time saved: 2-3 hours/month
- **ROI: Positive if your time is worth >$10/hour** ✅

### Additional Time Saved:
- No more data entry errors
- Real-time visibility into donations
- Can focus on donor relationships, not admin

---

## Implementation Timeline

**Week 1:**
- Choose platform (Zapier recommended)
- Set up account and connect Stripe + Airtable
- Build automation workflow
- Test in Stripe test mode

**Week 2:**
- Test with real small donation
- Monitor for 1 week
- Verify accuracy

**Week 3:**
- Turn on fully
- Remove manual backup process
- Set up error notifications

**Ongoing:**
- Check weekly that it's working
- Review any failed syncs
- Adjust as needed

---

## Troubleshooting

### "Donation came in but didn't sync"
1. Check Zapier task history - did it run?
2. Check if email matched exactly (case sensitive?)
3. Check if Stripe webhook is active
4. Check Airtable permissions (can Zapier edit?)

### "Amount is wrong"
1. Check currency - is Stripe sending cents ($1500 = $15.00)?
2. May need to divide by 100 in automation
3. Check field type in Airtable (Currency vs Number)

### "Multiple records updated"
1. Check search criteria - email should be unique
2. If duplicate emails exist, add additional identifier
3. Use Airtable Record ID in Stripe metadata (advanced)

---

## Next Steps

1. **Decide on platform** (recommend Zapier)
2. **Map your current workflow** exactly
3. **Set up test automation** in test mode
4. **Test thoroughly** before going live
5. **Monitor closely** for first month
6. **Iterate** based on what works

**Want help with implementation?** I can:
- Walk through Zapier setup step-by-step
- Help configure Stripe webhooks
- Create the Airtable views you need
- Write documentation for your team

---

## Bonus: Future Automation Ideas

Once this works, you could automate:
- Monthly donation reports to board
- Donor segmentation (major donor vs regular)
- Recurring donation tracking
- Campaign-specific contribution tracking
- Integration with your PAC contributions database
- End-of-year tax receipts

One automation at a time → build confidence → scale up!
