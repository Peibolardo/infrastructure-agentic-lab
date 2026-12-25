# Exercise 01 — Concurrent Invoicing

**Status:** Design discussion (no implementation yet)

## Problem

A service processes invoices against existing orders. An order can be invoiced in parts across multiple distinct invoices. Concurrent requests for the same order must never cause the total accepted invoice value to exceed the order's billable amount.

### Example

An order has 100 EUR remaining to invoice. Two distinct invoices for 70 EUR and 60 EUR arrive concurrently. Each is valid against the initial balance when considered alone, but accepting both would violate the business invariant.

## Learning objectives

- Reproduce a race condition in a read-check-write operation.
- Understand the scope and lifetime of local per-order locks.
- Compare application-level coordination with database-enforced consistency.
- Verify what changes when requests reach separate application instances.
- Practice a bounded, single-agent Codex development workflow.

## Proposed experiment stages

1. Reproduce the problem with a deliberately unsynchronized baseline.
2. Explore local synchronization keyed by order ID.
3. Compare database-level approaches and transaction boundaries.
4. Repeat the experiment with multiple application instances.
5. Document observed guarantees, limitations and reusable patterns.

Each stage must have its own reproducible test and interpretation. The experiments should run locally first; AWS is a possible later extension, not a prerequisite.

## Proposed stack

Java, Spring Boot, PostgreSQL, Docker Compose and JUnit. The exact dependencies and the initial baseline design will be agreed before implementation.

## Design questions to settle first

- What fields belong to an order and an invoice?
- What operation is atomic, and what should happen when the requested amount exceeds the remaining balance?
- How should monetary amounts be represented?
- What constitutes a duplicate request versus a distinct invoice?
- How should we reproduce concurrent access deterministically?
- Which guarantees must survive a process restart or multiple service instances?

## Acceptance criteria (draft)

- Sequential valid invoices update the remaining amount correctly.
- An invoice exceeding the balance is rejected without changing persistent state.
- Accepted invoices never collectively exceed the billable amount in the corrected implementation.
- A failed or rejected request leaves invoice and order state consistent.
- Tests demonstrate the original race and the behavior of each subsequent approach.

The precise API, persistence model, test cases and failure-recovery requirements are still to be designed. No implementation has started.
