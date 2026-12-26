---
name: spm-playbook
description: >-
  Build a free Strategic Portfolio Management (SPM) module on Semantius. Use
  for requests to build an SPM, project portfolio management, project intake
  or portfolio planning system, in any wording. Typical entities: Portfolio,
  Project, Department, Milestone, Strategic Goal, Project Request, Project
  Risk, Resource Allocation, Employee, Resource Role, Project Phase, Project
  Issue, Project Template, Template Milestone, Project Score, Scoring
  Criterion. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
---

# SPM Playbook

Build a Strategic Portfolio Management (SPM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Project portfolio. Entities: Portfolio, Project, Department. Enums:
  Project Type.
- Milestones. Entities: Milestone.

**Common:**

- Strategic goals. Entities: Strategic Goal.
- Project requests. Entities: Project Request, Department. Enums: Project
  Type.
- Project risks. Entities: Project Risk. Enums: Risk Category.
- People assignments. Entities: Resource Allocation, Employee, Resource
  Role.
- Project phases. Entities: Project Phase.
- Project issues. Entities: Project Issue.
- Project templates. Entities: Project Template, Template Milestone,
  Milestone. Enums: Project Type.
- Scoring and ranking. Entities: Project Score, Scoring Criterion.

**Also available:**

- Actual costs. Entities: Actual Cost, Fiscal Period, Project Budget Line.
  Enums: Cost Category.
- Project budgets. Entities: Project Budget Line, Fiscal Period. Enums: Cost
  Category.
- Business cases. Entities: Business Case, Project Request.
- Goal measurement. Entities: Key Result, Key Result Update, Strategic Goal.
- Portfolio reviews. Entities: Portfolio Decision, Portfolio Review,
  Portfolio.
- Programs. Entities: Program.
- Project team roles. Entities: Project Team Member, Employee. Enums:
  Project Role.
- Time tracking. Entities: Time Entry, Employee.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Portfolio funding. Entities: Fiscal Period, Portfolio, Portfolio Budget,
  Project Budget Line.
- Project dependencies. Entities: Project Dependency.
- Approvals by several people. Entities: Approval, Project Request.
- Capacity planning by role. Entities: Resource Role, Role Capacity, Role
  Demand.
- Contractors and unfilled positions in planning. Entities: Resource,
  Resource Allocation, Resource Role.
- Idea collection. Entities: Idea, Project Request.
- Plan baselines. Entities: Project Baseline.
- Stage gates. Entities: Gate, Gate Review.
- Strategic themes. Entities: Strategic Goal, Strategic Theme.
- Team capacity planning. Entities: Team, Team Allocation, Team Capacity.
- Team members. Entities: Employee, Team, Team Member.
- Cost forecasts. Entities: Actual Cost, Cost Forecast, Fiscal Period,
  Project Budget Line.
- Project change requests. Entities: Project Change Request.
- Labor rates. Entities: Employee, Labor Rate, Resource Role, Time Entry.
- Project deliverables. Entities: Project Deliverable.
- Planned absences. Entities: Absence, Employee, Resource Allocation.
- Working calendars. Entities: Employee, Resource Allocation, Work
  Calendar.
- Actions against risks. Entities: Project Risk, Risk Response Action.
- Approvals in a fixed order. Entities: Approval, Approval Step, Project
  Request.
- Benefits tracking. Entities: Benefit, Benefit Measurement.
- Business case figures by year. Entities: Business Case, Business Case
  Estimate, Project Request.
- Customer projects. Entities: Customer.
- Goal contributions. Entities: Goal Contribution, Strategic Goal.
- Lessons learned. Entities: Lesson Learned.
- Portfolio decision log. Entities: Portfolio, Portfolio Decision.
- Portfolio scenarios. Entities: Portfolio, Portfolio Scenario, Scenario
  Project.
- Project decisions. Entities: Project Decision.
- Resource requests. Entities: Employee, Resource Request, Resource Role.
- Strategic plans. Entities: Strategic Goal, Strategic Plan.
- Team booking. Entities: Team, Team Allocation.
- Time categories. Entities: Employee, Time Entry.
- Timesheet approval. Entities: Employee, Time Entry, Timesheet.
- Skills matching. Entities: Employee, Employee Skill, Skill.
- Project stakeholders. Entities: Project Stakeholder.
- Cost sharing among cost centers. Entities: Cost Center, Project Cost
  Share.
- Different scoring models. Entities: Project Score, Scoring Criterion,
  Scoring Model.
- Idea voting. Entities: Idea, Idea Vote.
- Equipment planning. Entities: Equipment, Equipment Booking.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Project Task Management (Absence, Employee, Skill, Work Calendar)
- Accounting and Finance (Cost Center, Department, Employee, Fiscal
  Period)
- Human Resources (Absence, Cost Center, Department, Employee, Fiscal
  Period, Skill, Work Calendar)
- Enterprise Architecture (Department)
- Procurement (Cost Center, Department, Employee, Fiscal Period)
- Client Project Billing
- Product Management
- Enterprise Risk Management

Similar products: Meisterplan, OnePlan, Planview AdaptiveWork, Celoxis,
ServiceNow Strategic Portfolio Management, Triskell, Acuity PPM, Asana,
Clarity by Broadcom.

**Notes (modeling facts the build applies):**

- Project records who approved its funding, when and for how much (financial
  control and software cost accounting rules).
- Actual Cost and Time Entry record whether the work is research or software
  development and whether it was done inside or outside the United States
  (research tax rules).
- Actual Cost and Time Entry record the federal contract they belong to, and
  Actual Cost also its supporting document (federal contract cost rules).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `spm` ("Strategic Portfolio Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Portfolio funding, Project dependencies, Approvals by several people,
   Capacity planning by role, Contractors and unfilled positions in planning
   and 33 more. Just ask if you want to see the full list." This is
   information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Strategic goals, Project requests,
   Project risks, People assignments, Project phases, Project issues,
   Project templates, Scoring and ranking), and apply any feature choices
   already named in the request. Also available features (Actual costs,
   Project budgets, Business cases, Goal measurement, Portfolio reviews,
   Programs, Project team roles, Time tracking) are included only when the
   request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Strategic Portfolio Management" with slug `spm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
