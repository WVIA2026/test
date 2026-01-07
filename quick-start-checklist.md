# Project Management System - Quick Start Checklist

## Phase 1: Build the Foundation (2-3 hours)

### ☐ Step 1: Create Base Structure (15 min)
- [ ] Create new Airtable base named "Strategic Projects"
- [ ] Rename first table to "Projects"
- [ ] Create second table named "Milestones"
- [ ] Link tables: In Milestones, create "Link to Projects" field → link to Projects table

### ☐ Step 2: Build Projects Table (45 min)

**Basic Fields:**
- [ ] Project Name (Single line text, required)
- [ ] Type (Single select: Strategic Initiative, Operational Project, Quick Win)
- [ ] Owner (Collaborator)
- [ ] Overall Status (Single select: 🟢 On Track, 🟡 Needs Attention, 🔴 Blocked, ⚪ Not Started, ✅ Complete)
- [ ] Start Date (Date)
- [ ] Target Completion (Date)
- [ ] Actual Completion (Date)
- [ ] Description (Long text)
- [ ] Notes (Long text)

**Link Field:**
- [ ] Milestones (Link to Milestones table)

**Calculated Fields:**
- [ ] Total Milestones (Count of Milestones)
- [ ] Milestones Complete (Rollup from Milestones, COUNTA(values) where Status = "Complete")
- [ ] Blocked Milestones (Rollup from Milestones, COUNTA(values) where Status = "Blocked")
- [ ] % Complete (Formula - see spec doc)
- [ ] Last Updated (Last modified time)
- [ ] Days Since Update (Formula: `DATETIME_DIFF(NOW(), {Last Updated}, 'days')`)

### ☐ Step 3: Build Milestones Table (45 min)

**Basic Fields:**
- [ ] Milestone Name (Single line text, required)
- [ ] Project (Link to Projects table, required)
- [ ] Owner (Collaborator)
- [ ] Status (Single select: Not Started, In Progress, Complete, Blocked)
- [ ] Planned Start Date (Date)
- [ ] Planned Completion Date (Date)
- [ ] Actual Start Date (Date)
- [ ] Actual Completion Date (Date)
- [ ] Blockers (Long text)
- [ ] Notes (Long text)

**Lookup Fields:**
- [ ] Project Type (Lookup from Project: Type)
- [ ] Project Owner (Lookup from Project: Owner)

**Calculated Fields:**
- [ ] Days Overdue (Formula - see spec doc)
- [ ] Due This Week (Formula - see spec doc)
- [ ] Variance (Days) (Formula - see spec doc)

### ☐ Step 4: Create Essential Views (45 min)

**Projects Table:**
- [ ] Strategic Dashboard (Filter: Type = Strategic Initiative, Status ≠ Complete)
- [ ] All Active Projects (Filter: Status ≠ Complete, Group by Type)
- [ ] By Owner (Filter: Status ≠ Complete, Group by Owner)
- [ ] Timeline/Gantt (Timeline view using Start Date → Target Completion)

**Milestones Table:**
- [ ] Active Milestones (Filter: Status ≠ Complete, Group by Project)
- [ ] My Milestones (Filter: Status ≠ Complete, Owner = current user)
- [ ] Due This Week (Filter: Due This Week ≠ blank, Status ≠ Complete)
- [ ] Overdue (Filter: Days Overdue > 0)
- [ ] Blocked (Filter: Status = Blocked)

### ☐ Step 5: Create Forms (30 min)
- [ ] Form 1: "New Strategic Initiative" (from Projects table)
- [ ] Form 2: "New Operational Project" (from Projects table, pre-fill Type)
- [ ] Form 3: "Add Milestone" (from Milestones table)
- [ ] Share form links with team

---

## Phase 2: Test with Sample Data (30 min)

### ☐ Step 6: Add Test Projects
- [ ] Create 1 sample Strategic Initiative (e.g., "Pass Abundance Housing Bill")
- [ ] Add 4-5 milestones to it with planned dates
- [ ] Create 1 sample Operational Project (e.g., "Draft donor memo")
- [ ] Test all views to make sure data appears correctly

### ☐ Step 7: Test Workflows
- [ ] Update a milestone status → check if project % Complete updates
- [ ] Mark a milestone as Blocked → check if it appears in Blocked view
- [ ] Set a milestone date to this week → check if it shows in Due This Week
- [ ] Test forms → create a project and milestone via form

---

## Phase 3: Get CEO Buy-In (30 min meeting)

### ☐ Step 8: Demo to CEO
**Show in this order:**
1. [ ] Strategic Dashboard view → "Here are all our strategic initiatives at a glance"
2. [ ] Click into sample project → "Here's the detailed milestone breakdown"
3. [ ] Timeline/Gantt view → "Here's how projects map over time"
4. [ ] All Active Projects → "Here's how we can see operational work too"

**Ask for feedback:**
- [ ] Does this level of detail feel right?
- [ ] Would you check this weekly? What would make it more useful?
- [ ] Any fields/views we should add?

---

## Phase 4: Team Launch (1 week)

### ☐ Step 9: Team Training (1 hour meeting)
**Agenda:**
- [ ] 10 min: Show Strategic Dashboard, explain the "why"
- [ ] 10 min: Walk through how to use forms to create projects
- [ ] 15 min: Each person finds their "My Milestones" view and practices updating
- [ ] 10 min: Explain weekly workflow (Friday updates, Monday review)
- [ ] 15 min: Live exercise: each person adds one real project

**Materials to share:**
- [ ] Link to Airtable base
- [ ] Links to forms (bookmark these!)
- [ ] 1-page "How to Update Your Milestones" guide

### ☐ Step 10: Populate Real Projects (async, 1-2 hours total)
**Each team member:**
- [ ] Adds their 2-3 biggest strategic initiatives (with milestones)
- [ ] Adds their current operational projects
- [ ] Updates planned dates

**You (Chief of Staff):**
- [ ] Review all entries for consistency
- [ ] Help anyone who's stuck
- [ ] Make sure Strategic Pillars are set (if applicable)

### ☐ Step 11: First Weekly Review (Monday meeting)
**Preparation:**
- [ ] Send Friday reminder to update milestones
- [ ] Check on Sunday: has everyone updated?
- [ ] Send personal nudges if needed

**In meeting:**
- [ ] Pull up Strategic Dashboard
- [ ] Review red/yellow items (blockers, delays)
- [ ] Quick scan of green items
- [ ] Check Timeline view for workload
- [ ] Gather feedback: "How was the update process? Too much? Too little?"

---

## Phase 5: Add Automations (Week 2, 1-2 hours)

### ☐ Step 12: Set Up Slack Integration
- [ ] Connect Airtable to Slack (requires workspace admin)
- [ ] Choose #projects channel for notifications
- [ ] Test with one simple automation first

### ☐ Step 13: Create Automations
**Start with these 3:**
- [ ] Daily digest: Blocked milestones (8 AM daily)
- [ ] Weekly digest: Due this week (Monday 8 AM)
- [ ] Weekly update reminder (Friday 4 PM)

**Add later if useful:**
- [ ] Stale project alerts
- [ ] Completion celebrations
- [ ] Custom notifications

---

## Phase 6: Iterate & Improve (Ongoing)

### ☐ Step 14: First Month Review
**After 4 weekly meetings, assess:**
- [ ] Are people updating regularly? If not, why?
- [ ] Is the information useful in meetings? What would make it better?
- [ ] Are views showing the right things? Any we never use?
- [ ] Should we adjust milestone granularity?
- [ ] Any fields we should add/remove?

### ☐ Step 15: Adjust Based on Feedback
- [ ] Simplify if it feels like too much overhead
- [ ] Add detail if you're not getting enough visibility
- [ ] Adjust automation frequency/content
- [ ] Update views to show what matters most

---

## Maintenance Mode (Steady State)

### Daily (You, 5 min)
- [ ] Check Slack notifications
- [ ] Spot-check any red/overdue items
- [ ] Quick glance at Strategic Dashboard

### Weekly (Team, 10 min each)
- [ ] Friday: Update milestone statuses
- [ ] Monday: Review in team meeting

### Monthly (You, 30 min)
- [ ] Archive completed projects
- [ ] Review metrics: are we hitting planned dates?
- [ ] Clean up stale data
- [ ] Adjust views/processes as needed

---

## Quick Reference: Where to Find Things

**Need to see:** → **Go to:**
- Big picture of strategic work → Projects: Strategic Dashboard
- What's blocked → Milestones: Blocked view
- What I personally need to do → Milestones: My Milestones
- What's due soon → Milestones: Due This Week
- Timeline/capacity planning → Projects or Milestones: Timeline view
- Everything at once → Projects: All Active Projects

**Need to create:** → **Use this form:**
- New strategic initiative → Form: New Strategic Initiative
- New operational project → Form: New Operational Project
- Milestone for existing project → Form: Add Milestone

**Need to update:**
- Milestone status → Open Milestones: My Milestones, edit inline
- Project notes → Open Projects table, find project, edit Notes field

---

## Troubleshooting

**"People aren't updating"**
→ Make it a standing calendar event Friday 4-4:30 PM
→ Add to weekly meeting: "Everyone updated their milestones?"
→ Reduce frequency (bi-weekly instead of weekly)

**"Too many projects, can't see what matters"**
→ Be stricter about "Strategic Initiative" designation
→ Archive completed projects more often
→ Filter Strategic Dashboard to current quarter only

**"Milestones feel like busywork"**
→ Make them fewer and bigger (1-4 weeks each)
→ Focus on outcomes, not tasks
→ Only track strategic initiative milestones

**"Status is always yellow/red"**
→ That's okay! The point is visibility, not green dots
→ Use it to have conversations about priorities
→ Adjust timelines to be realistic, not aspirational

---

## Success Criteria

✅ **Week 1:** System is built, team is trained, real projects entered
✅ **Week 2:** Everyone updates milestones without reminders
✅ **Week 4:** Weekly meetings are more focused and efficient
✅ **Week 8:** You can see patterns (what takes longer than planned?)
✅ **Week 12:** Team members proactively check the system, not just you

---

## Support & Resources

- **Full spec document:** See `project-management-system-spec.md` for detailed field configurations, formulas, and advanced features
- **Airtable support:** https://support.airtable.com
- **Formula help:** https://support.airtable.com/docs/formula-field-reference
- **Automation guide:** https://support.airtable.com/docs/getting-started-with-airtable-automations

---

Ready to build? Start with Step 1 and work through Phase 1 today!
