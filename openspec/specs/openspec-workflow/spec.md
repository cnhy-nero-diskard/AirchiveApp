# openspec-workflow Specification

## Purpose

Makes a proposed change's intent, source issue, place in a series, and estimated release impact visible in its folder ID.

## Requirements

### Requirement: New change IDs follow the project naming convention

Repository proposal workflows and exploration workflows that scaffold a change SHALL read and apply the naming convention in `openspec/config.yaml` before running `openspec new change`. Each change SHALL have its own type and topic and end with its estimated release impact. OpenSpec SHALL expose the project naming guidance in its proposal instructions.

#### Scenario: Standalone maintenance change

- **WHEN** a new sync retry fix has patch impact and has neither a source issue nor a linked series
- **THEN** its folder ID SHALL follow the form `fix-sync-retry-patch`

#### Scenario: Change derived from a GitHub issue

- **WHEN** a compatible session restore fix is proposed from GitHub issue #42
- **THEN** its folder ID SHALL follow the form `issue042-fix-session-restore-patch`
- **AND** the proposal SHALL link to issue #42

#### Scenario: Linked changes with their own topics

- **WHEN** new changes belong to the `syncCore` series
- **THEN** each folder ID SHALL use `synccore` followed by its one-based implementation order, after the issue prefix if present
- **AND** each proposal SHALL record `syncCore` and its order and list prerequisite changes by their exact IDs

#### Scenario: Exploration captured as a new change

- **WHEN** the user asks to capture an exploration as a new OpenSpec change
- **THEN** the workflow SHALL resolve its folder ID using the same convention before creating the scaffold

### Requirement: Existing identifiers remain stable

The naming convention SHALL apply when creating new changes. Existing change IDs and capability spec paths SHALL be preserved.

#### Scenario: Work resumes on an existing change

- **WHEN** a workflow reads or updates a change with an existing folder ID
- **THEN** it SHALL continue using that ID
