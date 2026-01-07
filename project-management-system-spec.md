# Strategic Project Management System - Airtable Specification

## Overview
This system tracks both strategic initiatives (10-20 major projects with detailed milestone planning) and operational projects (shorter-term work items) in a single Airtable base with two linked tables.

---

## Table 1: PROJECTS

### Fields

| Field Name | Field Type | Configuration | Purpose |
|------------|------------|---------------|---------|
| **Project Name** | Single line text | Required | Name of the project/initiative |
| **Type** | Single select | Options: `Strategic Initiative`, `Operational Project`, `Quick Win` | Categorizes project importance/scope |
| **Owner** | Single collaborator | Required | Person accountable for driving project forward |
| **Overall Status** | Single select | Options: `🟢 On Track`, `🟡 Needs Attention`, `🔴 Blocked`, `⚪ Not Started`, `✅ Complete` | Current health of project |
| **Start Date** | Date | | When project began or will begin |
| **Target Completion** | Date | | When project should be complete |
| **Actual Completion** | Date | | When project was actually completed |
| **Strategic Pillar** | Single select | Options: (will add based on your strategic plan) | Links to strategic framework |
| **Description** | Long text | | Brief overview of project goals |
| **Notes** | Long text | | Ongoing notes, context, updates |
| **Milestones** | Link to another record | Links to Milestones table | All milestones for this project |
| **% Complete** | Formula | See formula below | Auto-calculated progress |
| **Milestones Complete** | Rollup | From Milestones, count where Status = Complete | Number of completed milestones |
| **Total Milestones** | Count | Count of linked Milestones records | Total number of milestones |
| **Blocked Milestones** | Rollup | From Milestones, count where Status = Blocked | Number of blocked milestones |
| **Status Auto** | Formula | See formula below | Auto-calculated status based on milestones |
| **Last Updated** | Last modified time | | Track when record was last changed |
| **Days Since Update** | Formula | `DATETIME_DIFF(NOW(), {Last Updated}, 'days')` | Flag stale records |

### Formula: % Complete
```
IF(
  {Total Milestones} > 0,
  ROUND({Milestones Complete} / {Total Milestones} * 100, 0) & "%",
  "0%"
)
```

### Formula: Status Auto (for Strategic Initiatives)
```
IF(
  {Type} = "Strategic Initiative",
  IF(
    {Blocked Milestones} > 0,
    "🔴 Blocked",
    IF(
      {Total Milestones} = {Milestones Complete},
      "✅ Complete",
      "🟢 On Track"
    )
  ),
  {Overall Status}
)
```

Note: For Strategic Initiatives, you can use Status Auto to automatically set status. For Operational Projects, use manual Overall Status.

---

## Table 2: MILESTONES

### Fields

| Field Name | Field Type | Configuration | Purpose |
|------------|------------|---------------|---------|
| **Milestone Name** | Single line text | Required | What needs to be accomplished |
| **Project** | Link to another record | Links to Projects table, Required | Which project this belongs to |
| **Owner** | Single collaborator | Required | Person responsible for this milestone |
| **Status** | Single select | Options: `Not Started`, `In Progress`, `Complete`, `Blocked` | Current state |
| **Planned Start Date** | Date | | When you planned to start |
| **Planned Completion Date** | Date | | When you planned to finish |
| **Actual Start Date** | Date | | When work actually began |
| **Actual Completion Date** | Date | | When milestone was actually completed |
| **Variance (Days)** | Formula | See formula below | Days ahead/behind schedule |
| **Blockers** | Long text | | What's preventing progress |
| **Notes** | Long text | | Context, updates, details |
| **Project Type** | Lookup | From Projects: Type | For filtering views |
| **Project Owner** | Lookup | From Projects: Owner | For visibility |
| **Days Overdue** | Formula | See formula below | Flag overdue milestones |
| **Due This Week** | Formula | See formula below | Flag upcoming deadlines |

### Formula: Variance (Days)
```
IF(
  AND({Actual Completion Date}, {Planned Completion Date}),
  DATETIME_DIFF({Planned Completion Date}, {Actual Completion Date}, 'days'),
  IF(
    AND({Planned Completion Date}, {Status} != "Complete"),
    DATETIME_DIFF({Planned Completion Date}, TODAY(), 'days'),
    ""
  )
)
```
*Positive number = ahead of schedule, negative = behind*

### Formula: Days Overdue
```
IF(
  AND(
    {Planned Completion Date},
    {Status} != "Complete",
    IS_BEFORE({Planned Completion Date}, TODAY())
  ),
  DATETIME_DIFF(TODAY(), {Planned Completion Date}, 'days'),
  0
)
```

### Formula: Due This Week
```
IF(
  AND(
    {Planned Completion Date},
    {Status} != "Complete",
    IS_SAME(TODAY(), {Planned Completion Date}, 'week')
  ),
  "⚠️ Due This Week",
  ""
)
```

---

## VIEWS CONFIGURATION

### Projects Table Views

#### 1. Strategic Dashboard (Default)
- **Filter:** Type = "Strategic Initiative" AND Overall Status ≠ "Complete"
- **Sort:**
  1. Overall Status (🔴, 🟡, 🟢, ⚪)
  2. Target Completion Date (earliest first)
- **Fields shown:** Project Name, Owner, Overall Status, % Complete, Target Completion, Days Since Update
- **Grouping:** None (or optionally by Strategic Pillar)
- **Color coding:** By Overall Status

#### 2. All Active Projects
- **Filter:** Overall Status ≠ "Complete"
- **Sort:**
  1. Type (Strategic Initiative, then Operational, then Quick Win)
  2. Target Completion Date
- **Fields shown:** Project Name, Type, Owner, Overall Status, Target Completion, Notes
- **Grouping:** By Type
- **Color coding:** By Overall Status

#### 3. By Owner
- **Filter:** Overall Status ≠ "Complete"
- **Sort:** Target Completion Date
- **Grouping:** By Owner
- **Fields shown:** Project Name, Type, Overall Status, % Complete, Target Completion

#### 4. Timeline (Gantt Chart)
- **View type:** Timeline
- **Filter:** Overall Status ≠ "Complete"
- **Date field:** Start Date to Target Completion
- **Color coding:** By Type or Owner
- **Settings:** Show weekends, group by Type

#### 5. Completed Projects (Archive)
- **Filter:** Overall Status = "Complete"
- **Sort:** Actual Completion Date (most recent first)
- **Fields shown:** Project Name, Type, Owner, Actual Completion, % Complete

#### 6. Needs Attention
- **Filter:**
  - Overall Status = "🔴 Blocked" OR "🟡 Needs Attention"
  - OR Days Since Update > 14
- **Sort:** Days Since Update (descending)
- **Fields shown:** Project Name, Owner, Overall Status, Days Since Update, Notes

### Milestones Table Views

#### 1. Active Milestones (Default)
- **Filter:** Status ≠ "Complete"
- **Sort:**
  1. Status (Blocked, In Progress, Not Started)
  2. Planned Completion Date
- **Fields shown:** Milestone Name, Project, Owner, Status, Planned Completion Date, Days Overdue, Blockers
- **Grouping:** By Project
- **Color coding:** By Status

#### 2. My Milestones
- **Filter:**
  - Status ≠ "Complete"
  - Owner = {current user}
- **Sort:** Planned Completion Date
- **Fields shown:** Milestone Name, Project, Status, Planned Completion Date, Due This Week, Blockers, Notes
- **Color coding:** By Status

#### 3. Timeline (Gantt)
- **View type:** Timeline
- **Filter:** Status ≠ "Complete"
- **Date field:** Planned Start Date to Planned Completion Date
- **Color coding:** By Project or Owner
- **Settings:** Show actual dates if available

#### 4. Due This Week
- **Filter:** Due This Week ≠ blank AND Status ≠ "Complete"
- **Sort:** Planned Completion Date
- **Fields shown:** Milestone Name, Project, Owner, Status, Planned Completion Date, Notes
- **Grouping:** By Owner

#### 5. Overdue
- **Filter:** Days Overdue > 0
- **Sort:** Days Overdue (descending)
- **Fields shown:** Milestone Name, Project, Owner, Days Overdue, Status, Blockers
- **Color coding:** Red highlighting

#### 6. Blocked
- **Filter:** Status = "Blocked"
- **Sort:** Project Name
- **Fields shown:** Milestone Name, Project, Owner, Blockers, Notes
- **Grouping:** By Project

#### 7. Completed Milestones (Archive)
- **Filter:** Status = "Complete"
- **Sort:** Actual Completion Date (most recent first)
- **Fields shown:** Milestone Name, Project, Owner, Actual Completion Date, Variance (Days)
- **Grouping:** By Project

---

## FORMS

### Form 1: New Strategic Initiative

**Purpose:** Streamline creation of strategic projects with milestone planning

**Form Configuration:**
- **Title:** "Create New Strategic Initiative"
- **Description:** "Plan a major strategic project with milestones and timeline"

**Fields (in order):**
1. Project Name *required*
2. Owner *required*
3. Strategic Pillar (if applicable)
4. Description
5. Start Date
6. Target Completion Date
7. Initial Notes

**Post-submission:**
- Show message: "Strategic Initiative created! Now add milestones to track progress."
- Provide link to Milestones form (pre-filled with this project)

### Form 2: New Milestone

**Purpose:** Quick addition of milestones to existing projects

**Form Configuration:**
- **Title:** "Add Project Milestone"
- **Description:** "Add a milestone to track progress on a strategic initiative"

**Fields (in order):**
1. Milestone Name *required*
2. Project (link) *required*
3. Owner *required*
4. Planned Start Date
5. Planned Completion Date
6. Notes

**Post-submission:**
- Show message: "Milestone added! Add another milestone or return to dashboard."
- Option to submit another

### Form 3: New Operational Project

**Purpose:** Quick creation of simpler operational projects

**Form Configuration:**
- **Title:** "Create Operational Project"
- **Description:** "Track a shorter-term project or deliverable"

**Fields (in order):**
1. Project Name *required*
2. Owner *required*
3. Target Completion Date
4. Description
5. Notes

**Pre-filled fields:**
- Type = "Operational Project"
- Overall Status = "🟡 Not Started"

**Post-submission:**
- Show message: "Operational project created!"

---

## AUTOMATIONS

### Automation 1: Daily Digest - Blocked Items

**Trigger:** Every day at 8:00 AM

**Conditions:**
- Milestone Status = "Blocked"

**Action:** Send Slack message to #projects channel
```
🔴 BLOCKED MILESTONES - Need Attention

[For each blocked milestone]
• {Milestone Name} ({Project Name})
  Owner: {Owner}
  Blocker: {Blockers}

Take action today to unblock these items!
```

### Automation 2: Daily Digest - Due This Week

**Trigger:** Every Monday at 8:00 AM

**Conditions:**
- Milestone Due This Week ≠ blank
- Status ≠ Complete

**Action:** Send Slack message to #projects channel
```
📅 MILESTONES DUE THIS WEEK

[For each milestone due this week, grouped by owner]
@{Owner}:
• {Milestone Name} ({Project Name}) - Due {Planned Completion Date}

[Repeat for each owner]
```

### Automation 3: Stale Project Alert

**Trigger:** Every Monday at 9:00 AM

**Conditions:**
- Days Since Update > 14
- Overall Status ≠ Complete

**Action:** Send Slack DM to project owner
```
⚠️ Project Update Needed

Your project "{Project Name}" hasn't been updated in {Days Since Update} days.

Please review and update the status or milestone progress.

[Link to record]
```

### Automation 4: Milestone Completed Notification

**Trigger:** When Milestone Status changes to "Complete"

**Action:** Send Slack message to #wins channel
```
🎉 Milestone Complete!

{Owner} just completed: {Milestone Name}
Project: {Project Name}

[If ahead of schedule] ✨ Finished {Variance (Days)} days ahead of schedule!

Keep up the great work!
```

### Automation 5: Weekly Update Reminder

**Trigger:** Every Friday at 4:00 PM

**Action:** Send Slack message to #projects channel
```
📝 Weekly Update Reminder

Before Monday's meeting, please update:
1. Your milestone statuses (Complete, In Progress, Blocked)
2. Any new blockers or notes
3. Adjust planned dates if needed

Takes 5-10 minutes. Dashboard link: [link]
```

---

## INTERFACE BUILDER (Optional Enhanced Experience)

If you want to create a more polished interface using Airtable's Interface Designer:

### Dashboard Interface

**Layout: 3 columns**

**Column 1 (left, 1/4 width): Navigation**
- List of views (buttons)
  - Strategic Dashboard
  - All Projects
  - My Milestones
  - Overdue Items
  - Timeline View

**Column 2 (center, 2/4 width): Main Content**
- Record list showing current view
- Customizable based on selected navigation

**Column 3 (right, 1/4 width): Quick Stats**
- Number cards:
  - Total Strategic Initiatives
  - Projects On Track (green)
  - Projects Blocked (red)
  - Milestones Due This Week
  - Overdue Milestones
- Chart: Projects by Status (pie chart)
- Chart: Milestone completion trend (line chart)

### Project Detail Page

When clicking into a project:
- Project details (top)
- Progress bar (% complete)
- List of milestones (grouped by status)
- Timeline view of milestones
- Activity log

---

## IMPLEMENTATION GUIDE

### Step 1: Create the Base
1. Create new Airtable base named "Strategic Projects"
2. Rename default table to "Projects"
3. Add second table "Milestones"

### Step 2: Build Projects Table
1. Add all fields from the Projects table specification above
2. Pay special attention to field types (single select, date, formula, etc.)
3. Configure formula fields exactly as specified
4. Set up single select options with the emoji prefixes

### Step 3: Build Milestones Table
1. Add all fields from the Milestones table specification
2. Create link to Projects table
3. Configure formula fields
4. Set up single select options

### Step 4: Create Views
1. Start with Projects table - create all 6 views
2. Configure filters, sorting, and grouping as specified
3. Move to Milestones table - create all 7 views
4. Test each view to ensure filters work correctly

### Step 5: Create Forms
1. In Projects table, create "New Strategic Initiative" form
2. Create "New Operational Project" form
3. In Milestones table, create "Add Milestone" form
4. Test each form submission

### Step 6: Set Up Automations
1. Set up Slack integration in Airtable
2. Create each automation as specified
3. Test with sample data before going live
4. Adjust timing/frequency based on team preferences

### Step 7: Populate Sample Data
1. Create 2-3 sample strategic initiatives
2. Add milestones to each
3. Create 2-3 sample operational projects
4. Test all views and automations

### Step 8: Team Training
1. Walk through the system with CEO first
2. Show each team member their "My Milestones" view
3. Practice: each person creates one project and updates one milestone
4. Schedule first weekly review meeting

---

## WEEKLY WORKFLOW GUIDE

### For Team Members (10 min/week)

**What to do every Friday (or before weekly meeting):**

1. Open "My Milestones" view
2. For each of your milestones:
   - Update Status if it changed
   - If completed: enter Actual Completion Date
   - If blocked: add note in Blockers field
   - If dates slipped: adjust Planned Completion Date
3. Open "By Owner" view (Projects)
4. For each of your projects:
   - Review auto-calculated status - does it look right?
   - Add any important notes
5. Done!

### For Chief of Staff (30 min/week)

**Before weekly meeting:**
1. Review "Needs Attention" view
2. Check "Overdue" milestones view
3. Look at Timeline (Gantt) to spot conflicts/crunch times
4. Prepare discussion items for meeting

**During weekly meeting:**
1. Pull up "Strategic Dashboard" view
2. Review red/yellow items first (10 min)
3. Quick scan of green items (5 min)
4. Switch to "All Active Projects" (5 min)
5. Open Timeline view - discuss upcoming workload (5 min)
6. Decisions: reprioritize, push dates, add resources (5 min)

**After meeting:**
1. Update any priorities/dates based on discussion
2. Add any new projects that came up
3. Send summary in Slack

### For CEO (5 min/week)

**Ad-hoc access:**
- Open "Strategic Dashboard" anytime to see big picture
- Check "All Active Projects" grouped by Type
- Review Timeline view for workload management

**In weekly meeting:**
- Discuss blocked/delayed items
- Make prioritization decisions
- Approve any timeline adjustments

---

## SUCCESS METRICS

After 1 month, you should see:
- ✅ 90%+ of strategic initiatives have milestones defined
- ✅ Team members updating weekly without reminders
- ✅ Clear visibility into what's blocked vs. progressing
- ✅ Better meeting efficiency (no more "what's the status of X?")
- ✅ Fewer items falling through the cracks

After 3 months:
- ✅ Can see patterns (which project types take longer than planned?)
- ✅ Better timeline estimation (based on variance data)
- ✅ CEO has confidence in project status without asking
- ✅ Team feels aligned on priorities

---

## TROUBLESHOOTING

**Problem:** People aren't updating their milestones

**Solutions:**
- Make Friday update time a recurring calendar event
- Add it to weekly meeting agenda: "Has everyone updated?"
- Use the Friday reminder automation
- Gamify: celebrate completion announcements in Slack

**Problem:** Too many projects, dashboard is overwhelming

**Solutions:**
- Archive completed projects more aggressively
- Create "Active This Quarter" view with date filter
- Be stricter about what qualifies as "Strategic Initiative"
- Move less critical items to "Operational Project"

**Problem:** Milestones are too granular/not granular enough

**Solutions:**
- Set a guideline: each milestone should take 1-4 weeks
- If shorter: it's a task (don't track)
- If longer: break it into smaller milestones
- Review milestone structure in monthly retrospective

**Problem:** Status auto-calculation isn't working right

**Solutions:**
- Use manual status for projects where auto doesn't fit
- Adjust the Status Auto formula to match your needs
- Consider: blocked milestone doesn't always mean blocked project

---

## CUSTOMIZATION OPTIONS

### For Different Team Sizes
- **Smaller team (<5 people):** Remove Owner groupings, simpler views
- **Larger team (>10 people):** Add Team/Department field, group by team

### For Different Project Types
- **Heavy on events:** Add Event Date field, special Event view
- **Fundraising focused:** Add $ Amount Goal field, track against milestones
- **Policy work:** Add Bill Number/Status field, track legislative progress

### For More Advanced Tracking
- **Risk tracking:** Add Risk Level field (High/Medium/Low)
- **Budget tracking:** Link to Budget table, track spend per project
- **Dependencies:** Add Depends On field (link to other projects)
- **Tags/Categories:** Add Tags field for cross-cutting themes

---

## NEXT STEPS

1. **Build the base** using this spec (estimated: 2-3 hours)
2. **Add sample data** and test (30 min)
3. **Get CEO feedback** on Strategic Dashboard view
4. **Train team** on how to use it (1 hour meeting)
5. **Run first weekly review** with the system
6. **Iterate** based on what works/doesn't work
7. **Add automations** once manual workflow is solid

Would you like me to help with any specific part of the implementation?
