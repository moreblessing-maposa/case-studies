# Premium & Cash Reconciliation Pipelines

> Python pipelines that turn raw transaction exports into policy-level premium views and reconcile unallocated items against applied records.

**Status:** Live &nbsp;·&nbsp; **Role:** Data engineering → reporting
**Domain:** Insurance · Finance Operations &nbsp;·&nbsp; **Source code:** private (workplace system)

No screenshots: this runs on workplace data, so it is described here rather than shown.

## The problem

Raw transaction exports did not give a policy-level view of premiums, and unallocated items had to be matched by hand.

## The solution

Month-on-month premium pivots (deduplicated, calendar-complete) and a reconciliation matcher that joins two datasets on a chosen key column.

## My contribution

Built the pipelines and the matcher.

## Result

- Policy-level premium history at a glance
- Matched, remaining and summary outputs from one run
- Repeatable every month

## Built with

`Python` · `pandas` · `Data Cleaning` · `Reconciliation` · `Excel`
