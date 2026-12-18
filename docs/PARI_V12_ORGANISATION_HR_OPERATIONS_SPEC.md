# Pari V12 Organisation HR Operations Specification

## Purpose and scope

This defines the local-first Pari reference application for organisation,
employee, attendance, leave, payroll input, expenses, reimbursement, process,
approval, and audit management. It is a product and framework test target.

It is not a claim of statutory payroll, taxation, labour-law, biometric,
banking, or production multi-user compliance. Those are jurisdiction-specific,
effective-dated configurations that require authorised HR, finance, and legal
review before use.

## Intended outcomes

- Manage organisation structure and dated employee assignments.
- Record check-in/out events and derive daily attendance outcomes.
- Submit, approve, correct, and audit leave, attendance, and expense records.
- Prepare traceable payroll inputs and controlled salary-slip outputs.
- Run repeatable SOP/process work with role-scoped approvals and escalation.
- Prove Pari entities, flows, rules, views, adapters, and audit contracts.

## Modules and entities

| Module | Entities | Primary outcome |
|---|---|---|
| Structure | `organisation`, `business_unit`, `department`, `team`, `location` | Organisation context and reporting structure. |
| People | `person`, `employment`, `job_assignment`, `manager_assignment` | Employment lifecycle and dated reporting lines. |
| Attendance | `shift`, `attendance_policy`, `check_in_out`, `attendance_record`, `attendance_adjustment`, `holiday` | Reproducible daily attendance result. |
| Leave | `leave_type`, `leave_balance`, `leave_request` | Controlled absence request and decision. |
| Payroll | `salary_component`, `salary_structure`, `payroll_period`, `payroll_input`, `salary_slip`, `payroll_adjustment` | Traceable payroll preparation and publication. |
| Expenses | `expense_claim`, `expense_item`, `reimbursement` | Claim-to-payment traceability. |
| Operations | `process_definition`, `process_instance`, `work_item`, `sop_definition` | Configured work and escalation. |
| Governance | `approval`, `audit_event`, `attachment_reference`, `notification` | Authority, evidence, and accountability. |

## Common entity requirements

Every entity has immutable `id`, `organisation_id`, `status`, `created_at`,
`created_by`, `updated_at`, `updated_by`, and `version`, unless an explicit
exception is documented. References use immutable IDs. Sensitive or legally
significant records additionally capture effective dates, reason, source,
authority, and evidence references where applicable.

## People and employment

| Entity | Required fields | Key rules |
|---|---|---|
| `person` | `full_name`, `work_email`, `status` | Work email is unique within an organisation when present. |
| `employment` | `person_id`, `employment_type`, `start_date`, `status` | One active primary employment unless policy allows more. |
| `job_assignment` | `employment_id`, `department_id`, `job_title`, `start_date`, `status` | Primary dated assignments cannot overlap. |
| `manager_assignment` | `employment_id`, `manager_employment_id`, `start_date`, `status` | Prevent self-management and circular reporting lines. |

Employment lifecycle: `draft → active → suspended | notice_period → ended → archived`.
An end action closes or explicitly transfers active assignments, future shifts,
approvals, expense ownership, and operational work.

## Attendance and leave

| Entity | Required fields | Key rules |
|---|---|---|
| `shift` | `name`, `start_time`, `end_time`, `timezone`, `status` | Supports overnight shifts and configured grace periods. |
| `attendance_policy` | `name`, `timezone`, `working_day_rule`, `late_rule`, `overtime_rule`, `status` | Versioned and effective-dated. |
| `check_in_out` | `employment_id`, `occurred_at`, `event_type`, `source`, `status` | `event_type` is check-in/check-out; raw events are retained. |
| `attendance_record` | `employment_id`, `attendance_date`, `status`, `policy_id` | One derived record per employee/date/policy. |
| `attendance_adjustment` | `attendance_record_id`, `reason`, `requested_by`, `status` | Approved adjustment produces a new outcome; it does not rewrite raw evidence. |
| `leave_request` | `employment_id`, `leave_type_id`, `start_date`, `end_date`, `reason`, `status` | Cannot overlap approved leave, ended employment, or prohibited dates. |

Initial attendance statuses: `present`, `absent`, `late`, `half_day`, `leave`,
`holiday`, `weekend`, `incomplete`, and `exception`. Each calculation retains
its input events and policy version so the result can be reproduced.

## Payroll and reimbursement

| Entity | Required fields | Key rules |
|---|---|---|
| `salary_component` | `name`, `component_type`, `calculation_mode`, `status` | Types: earning, deduction, employer_cost, reimbursement. No executable formulas until declared rules are safely supported. |
| `salary_structure` | `employment_id`, `effective_from`, `currency`, `status` | Only approved, dated structures feed payroll. |
| `payroll_period` | `name`, `period_start`, `period_end`, `pay_date`, `status` | Lifecycle: draft, calculated, reviewed, approved, published, paid, closed. |
| `payroll_input` | `employment_id`, `payroll_period_id`, `input_type`, `amount_or_units`, `source_reference` | Attendance, leave, adjustments, and manual inputs are traceable. |
| `salary_slip` | `employment_id`, `payroll_period_id`, `gross_amount`, `deduction_amount`, `net_amount`, `status` | Published slips are immutable; corrections use adjustment/reversal records. |
| `expense_claim` | `employment_id`, `claim_date`, `currency`, `total_amount`, `status` | Lifecycle: draft, submitted, manager_review, finance_review, approved, rejected, reimbursed, cancelled. |
| `expense_item` | `expense_claim_id`, `expense_date`, `category`, `amount`, `attachment_reference_id` | Receipt and policy thresholds are configurable. |
| `reimbursement` | `expense_claim_id`, `approved_amount`, `payment_status`, `payment_reference` | Payment confirmation never rewrites the approved claim. |

Payroll uses a locked input snapshot. Tax, social security, banking, and
government reporting remain external configuration/adapters for the first
prototype.

## Required business workflows

### Check-in and attendance

```text
employee event → validate active employment and shift → record raw event
→ derive or refresh attendance record → show confirmation or exception
```

Manual edits create an adjustment request with reason and evidence. No raw
event is silently overwritten.

### Leave and attendance correction

```text
employee or manager request → manager/HR review → approve or reject
→ calculate or recalculate result → audit and notify
```

### Payroll

```text
open period → lock eligible attendance/leave/adjustment inputs → calculate
→ HR review → finance approval → publish slips → record payment → close
```

A closed period is corrected using a linked adjustment or reversal. Publication
and payment confirmation require explicit human authority.

### Expense and reimbursement

```text
employee submits claim/items/evidence → manager decision → finance verification
→ approve or reject → record reimbursement payment → notify and audit
```

## Operations and governance

`process_definition` declares stages, roles, gates, and escalation rules.
`process_instance` records one execution. `work_item` records assigned work.
`approval` is additive: it retains decision history. `sop_definition` documents
the human procedure and has versioned revisions.

Initial processes: onboarding, attendance calculation, attendance correction,
leave request, expense reimbursement, payroll, transfer, suspension, and exit.

Roles: Employee, Manager, HR administrator, Payroll administrator, Finance
approver, Organisation administrator, and Auditor. Permissions must be entity-,
field-, action-, organisation-, and relationship-scoped. Salary, identity,
leave reasons, bank data, and attachments are restricted. Export, deletion,
bulk import, policy changes, payroll publication, and payment confirmation are
always authorised actions with audit evidence.

Audit create, update, decision, calculation, publication, export, failed
validation, restricted-record access, and permission-sensitive actions. Every
audit record contains actor, time, action, target, before/after summary,
authority source, request ID, and evidence reference when available.

## Required views

| Audience | Views |
|---|---|
| Employee | Home, check-in/out, my attendance, leave, expenses, salary slips, profile. |
| Manager | Team attendance, exceptions, leave queue, expense queue, team work. |
| HR | People directory, employment detail, attendance register, correction queue, policies, reports. |
| Finance | Payroll periods, payroll review, expense verification, reimbursement queue, payment status. |
| Organisation administrator | Structure, locations, shifts, roles, audit, configuration. |

Views use semantic HTML and Pari templates. They include empty, loading,
validation-error, permission-denied, and success states. Authorised tables
support filter, sort, search, date range, and export.

## Storage, integration, and privacy

The first prototype uses a declared browser-local adapter, explicit JSON/CSV
export, and confirmed reset. Later adapters may target Google Sheets, Drive,
Docs, Apps Script, Node.js, or another approved host. Adapters store records;
they do not contain hidden HR rules.

Import needs mapping, preview, validation, an error report, authority, and an
audit record. Biometric devices, payroll providers, banking, and government
reporting are separate declared adapters and are out of first-prototype scope.

## Delivery increments and acceptance

| Increment | Scope | Done when |
|---|---|---|
| 1 | Structure, people, employment, roles | CRUD, references, lifecycle, and audit checks pass. |
| 2 | Shifts, raw events, attendance, correction | Local check-in/out, exception list, approved adjustment, and reproducible calculation work. |
| 3 | Leave and expenses | Employee submission and authorised approval paths work. |
| 4 | Payroll inputs and slips | Locked snapshot, review, approval, publication, and correction path work. |
| 5 | Operations and reporting | SOP routing, queues, audits, reports, and exports work. |
| 6 | Host/release proof | Browser evidence, export/recovery test, release checklist, and approved deployment record exist. |

Every increment follows `PARI_V12_TASK_WORKFLOW_SPEC.md`: Discover, Define,
Design, Develop, Deploy, Deliver. A runnable application is complete only when
definitions, flows, tests, manual GUI checks, documentation, and changelog are
consistent.
