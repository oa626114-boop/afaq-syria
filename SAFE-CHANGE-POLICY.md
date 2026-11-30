# AFAQ SYRIA — Safe Change and Data Protection Policy

## Mandatory rule

No project file, source asset, database record, member account, balance, transaction, payment record, wallet record, backup, branch, or release may be deleted, reset, overwritten, or destructively migrated without the owner's explicit approval for that specific action.

## Required workflow for every change

1. Work on a dedicated feature or fix branch. Do not edit `main` directly.
2. Inspect the current file and its latest revision before editing.
3. Preserve the existing implementation and make the smallest necessary change.
4. Before any potentially destructive operation, create and verify a recoverable backup.
5. Explain exactly what would be deleted, reset, overwritten, or migrated and why.
6. Obtain explicit owner approval before performing that destructive operation.
7. Open a pull request and report changed files, tests, and any remaining risks.
8. Merge and deploy only after separate explicit approval.

## Database and financial data safeguards

- Never run database reset, drop-table, truncate, destructive migration, or balance-reset commands as routine maintenance.
- Prefer additive, backward-compatible schema changes.
- Preserve audit trails for payments, transfers, balances, and wallet activity.
- Never claim that a payment, bank transfer, SWIFT message, or settlement is real unless it has been verified with the relevant provider or licensed institution.

## Scope and limitations

This document records the project's required working policy. It does not itself enforce GitHub permissions, prevent a developer with write access from deleting files, or protect a live database from external changes. Technical branch protections, deployment permissions, database backups, and restore tests must be configured and verified separately.

## Approval standard

A general request to "fix", "start", or "improve" the project is not approval to delete data. Approval must identify the specific destructive action and its target.
