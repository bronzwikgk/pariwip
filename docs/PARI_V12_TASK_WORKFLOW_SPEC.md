# Pari V12 Task Workflow Specification

## Purpose

This specification defines the required six-stage delivery workflow for every
Pari task. It applies to documentation, runtime, plugins, GUI, releases,
research, incidents, and small changes.

The canonical machine-readable flow is
`definitions/flows/pari_project_delivery_flow.json`. It is a documented
definition until the `pari.flow` runtime exists; it does not execute yet.

## Task record

Every task is a `definition_task`. Its minimum record contains an identifier,
title, work type, current stage, status, scope, acceptance checks, evidence,
approvals, and change log. A task selects a workflow profile by work type.

## Universal stages and gates

| Stage | Required output | Exit gate |
|---|---|---|
| Discover | Request, problem, context, affected areas | Request understood |
| Define | Scope, requirements, acceptance checks, risks | Scope approved |
| Design | Approach, affected files, workflow/entity design, validation plan | Design reviewed |
| Develop | Implementation record, validation evidence, limitations | Acceptance checks pass |
| Deploy | Commit, save/push record, deployment evidence | Deployment authorized |
| Deliver | User notification, outcome summary, next action | Delivery recorded |

A stage cannot advance until its required artifacts and gate are recorded.
Protected actions, including publishing, deployment, permission changes, and
deletion, always require explicit human authority.

## Workflow profiles

Profiles make the process proportionate without bypassing accountability.

| Work type | Required stages | Notes |
|---|---|---|
| `small_change` | Discover, Define, Develop, Deliver | Deploy is omitted only when nothing is saved, pushed, released, or published. |
| `documentation` | All six | Includes cross-reference and naming validation. |
| `runtime`, `plugin`, `gui` | All six | Requires design and validation evidence. |
| `release` | All six | Requires migration, recovery, version, and changelog evidence. |
| `incident` | Discover, Develop, Deploy, Deliver | A retrospective Define/Design record is required after urgent stabilization. |
| `research` | Discover, Define, Deliver | No deploy unless research artifacts are saved or published. |

## Initial implementation boundary

V12 currently provides schemas and the JSON flow definition only. The future
`pari.flow` plugin will validate stage gates; the `pari.project` plugin will
store tasks, approvals, evidence, and change records. Until then, Agents and
humans follow this specification manually.
