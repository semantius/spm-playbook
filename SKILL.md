---
name: spm-playbook
description: >-
  Build a free Strategic Portfolio Management (SPM) module on Semantius. Use
  for requests to build an SPM, project portfolio management, project intake
  or portfolio planning system, in any wording. Typical entities: Portfolios,
  Projects, Departments, Status Updates, Strategic Goals, Goal Contributions,
  Milestones, Project Requests, Project Scores, Scoring Criteria, Risks,
  Budget Lines, Actual Costs, Business Cases, Issues, Portfolio Budgets, Staff
  Assignments, Employees, Resource Roles. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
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

- Project portfolio. Entities: Portfolios, Projects, Departments. Enums:
  Investment Category, Project Type.
- Status updates. Entities: Status Updates.
- Strategic goals. Entities: Strategic Goals, Goal Contributions.
- Milestones. Entities: Milestones.
- Project requests. Entities: Project Requests, Departments. Enums: Request
  Type.

**Common:**

- Project scoring. Entities: Project Scores, Scoring Criteria, Project
  Requests.
- Risks. Entities: Risks. Enums: Risk Category.
- Project budgets. Entities: Budget Lines. Enums: Cost Category.
- Actual costs. Entities: Actual Costs, Budget Lines. Enums: Cost Category.
- Business cases. Entities: Business Cases, Project Requests.
- Issues. Entities: Issues.
- Portfolio budgets. Entities: Portfolio Budgets, Budget Lines, Portfolios.
- Staff assignments. Entities: Staff Assignments, Employees, Resource Roles.

**Also available:**

- Portfolio reviews. Entities: Portfolio Decisions, Portfolio Reviews,
  Portfolios.
- Key results. Entities: Key Result Check-ins, Key Results, Strategic Goals.
- Team capacity planning. Entities: Team Allocations, Team Capacities,
  Teams.
- Benefits tracking. Entities: Benefit Measurements, Benefits. Enums:
  Benefit Type.
- Project dependencies. Entities: Project Dependencies.
- Programs. Entities: Programs.
- Stage gate reviews. Entities: Gate Reviews, Stage Gates.
- Change requests. Entities: Change Requests.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Cost forecasts. Entities: Budget Lines, Cost Forecasts.
- Planning cycles. Entities: Planning Cycles.
- Portfolio scenarios. Entities: Portfolios, Scenario Projects, Scenarios.
- Project templates. Entities: Milestones, Project Templates, Template
  Milestones.
- Time tracking. Entities: Employees, Time Entries.
- Project phases. Entities: Project Phases.
- Labor rates. Entities: Employees, Labor Rates, Resource Roles, Staff
  Assignments.
- Request approvals. Entities: Project Requests, Request Approvals.
- Strategic themes. Entities: Strategic Goals, Strategic Themes.
- Absences. Entities: Absences, Employees, Staff Assignments.
- Role capacity planning. Entities: Resource Roles, Role Capacities, Role
  Demands.
- Goal contributions. Entities: Goal Contributions, Strategic Goals.
- Ideas. Entities: Idea Votes, Ideas.
- Lessons learned. Entities: Lessons Learned.
- Strategic plans. Entities: Strategic Goals, Strategic Plans.
- Project baselines. Entities: Project Baselines.
- Project decisions. Entities: Project Decisions.
- Resource requests. Entities: Resource Requests, Resource Roles.
- Budget approvals. Entities: Budget Lines, Project Budget Approvals.
- Deliverables. Entities: Deliverables.
- Roadmaps. Entities: Roadmap Items, Roadmaps.
- Stakeholders. Entities: Stakeholders.
- Gate checklists. Entities: Gate Criteria, Gate Criteria Results, Gate
  Reviews, Stage Gates.
- Skills. Entities: Employee Skills, Employees, Skills.
- Timesheet approval. Entities: Employees, Time Entries, Timesheets.
- Initiative funding. Entities: Initiative Funding.
- Investment mix targets. Entities: Budget Lines, Investment Mix Targets.
- Products. Entities: Products.
- Scoring models. Entities: Project Scores, Scoring Criteria, Scoring
  Models.
- Closeout reviews. Entities: Closeout Reviews.
- Customers. Entities: Customers.
- Funding sources. Entities: Funding Allocations, Funding Sources.
- Exchange rates. Entities: Budget Lines, Exchange Rates.
- Baseline milestones. Entities: Baseline Milestones, Milestones, Project
  Baselines.
- Fiscal periods. Entities: Budget Lines, Fiscal Periods.
- Resource pool. Entities: Employees, Resources, Staff Assignments.
- Team contributions. Entities: Employees, Team Contributions, Teams.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Project execution (Absences, Employees)
- Finance and accounting (Absences, Customers, Departments, Employees,
  Exchange Rates, Fiscal Periods, Products)
- Human resources (Absences, Departments, Employees, Fiscal Periods)
- Enterprise architecture
- Procurement (Departments, Exchange Rates, Fiscal Periods)
- Customer relationship management (Products)
- Product management (Customers, Products)

Similar products: Meisterplan, OnePlan, Planview AdaptiveWork, ServiceNow
Strategic Portfolio Management, Triskell, Acuity PPM, Celoxis, Jira Align.

**Notes (modeling facts the build applies):**

- Project records the approved amount, who approved it and when (internal
  control law).
- Project records the date from which its software costs are capitalized
  (accounting rules).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Progress from the delivery tool (Milestones, Projects): Bring progress
  and dates of approved projects in from the task tool the delivery team
  uses.
- Actual costs from accounting (Actual Costs): Bring the booked costs of
  each project from the accounting system in on a schedule.
- People and departments from HR (Departments, Employees): Bring
  employees, teams and departments in from the HR system or company
  directory.
- Approved projects to task tools (Projects): Create an approved project
  in the task tool of the delivery team.
- Hours from time tracking (Actual Costs, Staff Assignments): Bring in
  recorded hours or labor cost per initiative from the time tracking system.
- Sales opportunities from the CRM system (Project Requests): Bring deals
  that need a project in from the CRM system as project requests.
- Best portfolio within limits (Scenario Projects, Scenarios): Calculate
  which set of projects brings the most value within the limits of money and
  people.
- Automatic scheduling of projects (Projects, Scenarios): Calculate start
  dates for future projects so that the available people can finish them as
  early as possible.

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
   Cost forecasts, Planning cycles, Portfolio scenarios, Project templates,
   Time tracking and 32 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Project scoring, Risks, Project
   budgets, Actual costs, Business cases, Issues, Portfolio budgets, Staff
   assignments), and apply any feature choices already named in the request.
   Also available features (Portfolio reviews, Key results, Team capacity
   planning, Benefits tracking, Project dependencies, Programs, Stage gate
   reviews, Change requests) are included only when the request or
   questionnaire chooses them.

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

   Before that response, write `spm-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
