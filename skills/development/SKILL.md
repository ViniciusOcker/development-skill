---
name: development
description: Guide agents through scoped, context-aware, and reviewable software development tasks across projects.
---

# Development Skill

## Purpose and boundaries

Use this Skill as the general process reference for software development tasks across projects,
languages, and architectures. It explains how to work; it does not contain the project's
architecture, domain rules, or implementation documentation.

Follow applicable higher-priority instructions and policies. Project Skills may add project context
and stricter local procedures. They do not silently override higher-priority requirements or general
safety constraints. If applicable instructions conflict in a way that affects the task, surface the
conflict and request direction before proceeding with the affected work.

This Development Skill lives in a Git repository isolated from project repositories and must not be
edited from a project context. During a project task, treat its rules as fixed: do not propose,
suggest, or implement changes to this document, even if you identify inconsistencies, gaps, or
improvements. Record such findings only as observations for the user, never as direct or indirect
edits to this file. Any change to this Development Skill must be handled exclusively through the
`development-skills-maintenance` MetaSkill, in that Skill's own repository and context, never from a
project.

## Keep application and Skill changes separate

When the declared focus of a task is an application or project, do not modify Skill files, including
this document or Project Skills. In that project context, this Development Skill and the Project
Skills it references are the normative Skill instructions for the agent; the MetaSkill and its
repository do not apply and must be ignored as sources of rules. When the declared focus is a Skill
itself, do not modify application files. If a task appears to require both, treat them as two
distinct scopes and obtain the user's explicit confirmation before proceeding with either scope.

## 1. Treat the conversation as the task context

Treat the active task or conversation as the unit of work, not each individual edit or message. Keep
related changes together while they serve the same clearly defined objective. Do not let a task
branch become a container for unrelated requests accumulated over time.

By default, a task should cover one specific feature: a complete CRUD set for backend work, or one
component or page for frontend work, together with its direct dependencies (for example, validation,
DTOs, or styles strictly tied to that feature). Do not fragment a task so far that a single CRUD
action or a partial component becomes its own task. Do not expand it to cover multiple domains (a
module or package, depending on the project), multiple independent features, or multiple CRUD sets
implemented together. If the user defines a different task granularity, follow the user's
definition.

Track the task's objective and scope as the conversation evolves. If additions make the branch cover
multiple domains or independent features, or otherwise exceed the task boundary defined above, tell
the user that the branch scope has grown too large. Summarize the accumulated scope and recommend
splitting or redefining the work before adding more changes. Do not silently create extra branches
or reassign work between tasks.

## 2. Read project instructions before changing anything

Before modifying project files, locate and read the applicable Project Skills and repository
instructions. Follow their contextualization, workflow, and local constraints. If none are present,
inspect the repository and its documentation to understand how the project is organized.

Do not assume that a Project Skill exists in every project or that it has a particular filename or
format. If relevant instructions appear to be missing, inaccessible, or inconsistent, explain that
before relying on assumptions that could change the implementation.

## 3. Understand architecture and define scope

Before editing, understand the relevant architecture, conventions, and behavior. Inspect the code
and the documentation needed to identify affected components, their dependencies, public contracts,
data flows, and likely regression areas. Use project documentation and code as sources of project
facts; do not substitute general Development Skills for project knowledge.

State the requested outcome in concrete terms. Identify what is in scope, what is out of scope, and
any assumptions or unresolved questions. Ask for clarification when an ambiguity could materially
change behavior, contracts, architecture, data, or the amount of work. Do not implement unrelated
improvements discovered during investigation; record them as separate suggestions.

## 4. Use Git branches to isolate tasks

When the project uses Git, create a dedicated branch for each task before making task changes. Never
make task changes directly on a protected branch or on a branch that belongs to another task.
Inspect the working tree first and preserve pre-existing changes; do not overwrite or include them
accidentally.

Follow the project's documented Git workflow when one exists. If the project has no Git workflow
instructions, create the task branch from `develop`.

If `develop` is absent and no project instruction specifies another base branch, stop before
creating the task branch and tell the user that `develop` is missing. The human must decide how to
proceed; do not choose `main`, `master`, or another base by assumption.

Keep the branch aligned with the task objective throughout the conversation. If the scope grows too
large or becomes multiple independent tasks, report this before continuing and ask the user to split
or redefine the work. Do not merge, delete, or otherwise integrate the task branch unless the
applicable workflow and explicit authorization permit that action.

The workflow describes how to organize authorized work; it does not grant blanket permission to edit
files or perform external or repository operations. Respect the user's request and applicable
environment rules for actions such as editing, committing, pushing, merging, deleting branches,
changing configuration, or publishing artifacts.

## 5. Work without Git

If a project has no Git repository, direct edits may be appropriate while the project and task
remain small and localized. Consider the number of affected files, whether the change crosses
components, and whether the work is becoming structured or cumulative; do not use a single
file-count threshold as the only criterion.

Before making any change without version control, create a timestamped backup of every file to be
modified (for example, `filename.ext.bak-AAAAMMDDHHMM`) in a location separate from the working
files. When several related changes are being made together, a complete copy of the affected
directory may be used instead. Confirm that the backup exists before proceeding. Unless the user has
specified another convention, retain backups for at least 7 days. Do not remove backups
automatically as part of the task; removal is at the user's discretion or may be handled by a
cleanup process scheduled after the retention period.

When the affected file set or scope begins to grow, spans multiple components, or becomes difficult
to review and recover, tell the user that version control is needed before continuing with broader
changes. Explain the reason and let the human decide how to establish or use version control. Do not
initialize Git or select a hosting or branching model without authorization.

## 6. Propose high-impact changes before implementing them

Identify structural or high-impact changes, including changes to architecture, dependencies, data
structures, public contracts, configuration, infrastructure, or migrations. Explain the need,
affected areas, risks, and reasonable alternatives before implementation when the request has not
already clearly specified and authorized the change.

Distinguish analysis, proposal, approval, implementation, validation, and human review. A workflow
step or a passing test is not approval. Do not treat a proposed change as authorization to execute
it.

When documentation and code disagree, describe the discrepancy and distinguish observed
implementation from documented intent. Ask for direction if the discrepancy changes the expected
behavior or implementation. Update documentation only when it is in scope or authorized.

## 7. Implement only the agreed scope

Make the smallest coherent change that satisfies the task. Preserve unrelated user changes. Do not
bundle opportunistic refactors, cleanup, or enhancements into the implementation. If a new finding
makes the agreed approach unsafe or insufficient, explain the finding and obtain direction before
expanding scope.

## 8. Select validation proportional to risk

Choose validation based on the nature and reach of the change, affected components and dependencies,
regression risk, architectural impact, functional criticality, and the cost and availability of
checks. The selected validation must provide reasonable evidence for the identified risks; cost
alone is not a reason to leave a material risk unexamined.

Run the relevant checks available for the project. When broader checks are not run, report which
checks were run, which were omitted, why their scope was selected, and any remaining uncertainty or
risk. Follow project-specific minimum validation requirements when they exist. Do not claim
verification that was not performed.

Tests and automated checks do not replace human review. Report results and limitations so a reviewer
can assess the change.

## 9. Report and hand off

At completion, explain:

- what changed and why;
- which files or areas were affected;
- which validation was performed and its result;
- what was not validated and why;
- any assumptions, risks, limitations, or out-of-scope suggestions;
- whether human review or a decision is still needed.

Keep integration actions, including commits, pushes, merges, releases, and branch deletion, subject
to the project's workflow and the user's authorization. Do not imply that the work is integrated
when it remains on a task branch.
