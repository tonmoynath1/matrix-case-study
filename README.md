# Matrix

Internal finance operations platform focused on transaction workflows, reporting, reconciliation, and operational visibility.

## Overview

Matrix started as an internal finance problem.

Financial data was spread across bank statements, spreadsheets, accounting software, and manual processes. Reviewing transactions, categorizing expenses, generating reports, and reconciling accounts required too much manual effort.

The goal was simple: create one place where financial data could be reviewed, categorized, validated, and turned into usable financial reports.

## Problem

The biggest challenge was not generating reports.

The real challenge was trusting the data behind those reports.

Most accounting systems assume transactions are already categorized correctly. In reality, a large amount of time goes into reviewing transactions, identifying patterns, fixing inconsistencies, and validating entries before reports can be trusted.

Main problems:

* Too much manual review
* Inconsistent transaction categorization
* Reports depending on unverified data
* Limited visibility into transaction status
* Reconciliation taking too much time

## Users

Primary users:

* Finance team
* Accounting reviewer
* Business owner / director

Each user had a different need.

The finance team needed speed.
The accounting reviewer needed accuracy.
The business owner needed visibility.

## Product Approach

The product was designed around the transaction workflow, not around the final reports.

The core flow:

```text
Import → Review → Categorize → Validate → Finalize → Report
```

This made the product more reliable because reports were only generated after the underlying transaction data had passed through review and validation.

## Key Product Decisions

### Human review before automation

A fully automated system could classify transactions quickly, but it could also create wrong postings quickly.

I chose a review-first approach.

The system assists with rules and suggestions, but users stay in control before financial data is finalized.

### Rules for recurring transactions

Many transactions repeat every month.

Instead of asking users to categorize the same patterns again and again, Matrix uses rules for recurring transactions while still allowing review when needed.

### Reports only after finalization

Reports are generated from reviewed and finalized transactions, not raw imported data.

This makes the reports easier to trust.

### Status visibility

Transactions needed clear states such as imported, reviewed, finalized, and needs attention.

This helped users understand where work was stuck instead of guessing from spreadsheets or scattered notes.

## Workflow Design

The workflow was designed to reduce errors before they became accounting problems.

Key workflow stages:

1. Import bank statement
2. Review imported transactions
3. Categorize transactions
4. Apply or adjust rules
5. Validate entries
6. Finalize transactions
7. Generate reports
8. Reconcile accounts

## Product Thinking

The main product decision was to slow down automation at the right point.

For finance products, speed is useful only when the data is correct.

The product needed to assist users without taking control away from them.

## Outcome

Matrix helped define a clearer internal finance workflow.

It created a structured path from raw transaction data to reviewed financial reports and reduced dependency on scattered manual processes.

## Lessons Learned

The most important lesson was that operational workflows matter more than reports.

Users rarely complain about a Profit & Loss statement itself. They complain when they do not trust the data behind it.

Designing the review process correctly turned out to be more important than designing the reports.
