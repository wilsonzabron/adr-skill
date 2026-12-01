# ADR 0001: Use PostgreSQL for billing

## Status

accepted

Date: 2026-01-10. Deciders: the backend team.

## Context

Billing needs transactions across invoices, payments and ledger entries, and the team already runs PostgreSQL.

## Decision

Billing stores its data in PostgreSQL, with numeric(19,4) for money and timestamptz for times.

## Consequences

- Good: one database to run and back up; transactions across billing tables.
- Bad or costly: a second store for analytics later needs its own pipeline.

## Confirmation

The migration check in CI refuses a billing table with a float money column.
