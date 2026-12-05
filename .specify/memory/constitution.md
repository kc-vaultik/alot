# Project constitution

## Verifiable outcomes

Each change states the expected behavior and how to verify it. A substantial feature ties its implementation tasks to acceptance criteria. Existing project contracts, documented invariants and governance apply.

## Evidence and compatibility

Prefer existing interfaces and tests. Verify the normal entry point and the failure modes that matter. Keep retries safe, honor access boundaries, and use synthetic or approved fixtures. Record observed evidence and identify any checks that were not run.

## Repository invariants

Preserve existing data contracts and access boundaries. Verify reversibility of migrations and exercise UI changes through their ordinary entry point.

## Releases and authority

Follow the repository's existing branching, release and approval rules. A feature spec, task list or analysis is an implementation aid. It conveys no authority to deploy, contact users, spend money or change a standing policy.

**Version**: 1.0.0 | **Proposed**: 2026-12-05
