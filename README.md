# AWS Police Evidence Filing & Chain-of-Custody Retrieval System

Reference cloud architecture for a digital witness-statement filing and courtroom retrieval system designed to prevent lost dockets, silent deletions, or tampering over multi-year legal timelines (such as a September 2024 witness statement required for a trial two years later).

## Problem Statement
Physical police dockets and unverified file stores risk missing pages, accidental deletion, or disputed integrity when cases stretch across multi-year court schedules. This architecture enforces Write-Once-Read-Many (WORM) retention at ingestion, cryptographic integrity checks at courtroom export, append-only chain-of-custody logging, and low-cost multi-year storage with millisecond retrieval.

## High-Level Architecture
- **Ingestion & Validation (Amazon API Gateway + AWS Lambda):** Validates case and officer metadata, computes a SHA-256 digest of the statement payload, and writes the original object plus an `INTAKE_VERIFIED` custody event.
- **Immutable Storage & Tiering (Amazon S3 + AWS KMS):** Uses S3 Versioning, S3 Object Lock (Governance in sandbox / Compliance in production), KMS customer-managed encryption, and an S3 Lifecycle rule transitioning cold records to **S3 Glacier Instant Retrieval** after 90 days.
- **Chain-of-Custody Ledger & Search (Amazon DynamoDB):** Single-table design (`PK: CASE#<CAS_ID>`, `SK: EVENT#<ISO_TIMESTAMP>#<EVENT_TYPE>`) with GSIs by incident month (`YYYY-MM`), officer badge ID, and hashed witness identifier, paired with IAM policies denying updates or deletes on custody records.
- **Courtroom Retrieval (AWS Lambda):** Re-fetches the locked S3 version, recomputes SHA-256 against the original ingestion digest, appends a `COURT_EXPORT` (or mismatch alert) event, and issues a 15-minute pre-signed URL when verified.

## Security & Governance Highlights
- **Least Privilege & Separation of Duties:** Scoped IAM policies per function with explicit `Deny` statements on `UpdateItem`, `DeleteItem`, `DeleteObject`, and `DeleteObjectVersion`.
- **Ephemeral Sandbox Support:** Supports an `ephemeral=true` deployment mode (`RemovalPolicy.DESTROY` and short-lived sandbox retention) for cost-conscious testing and clean teardown.

## Estimated Sandbox & Cold-Storage Cost Profile
- **Ephemeral Sandbox Testing:** Near `$0.00` ongoing cost when torn down after testing (`PAY_PER_REQUEST` DynamoDB, serverless Lambda/API Gateway, and stack teardown).
- **Multi-Year Archival (`90+` Days):** Transitioning cold case statements from S3 Standard to **S3 Glacier Instant Retrieval** reduces long-term storage cost while preserving millisecond courtroom retrieval.

## Repository Scope
This public showcase contains architectural documentation and governance notices. Full Infrastructure-as-Code templates, Lambda handlers, and automated assertion tests are maintained in a private repository.

## Copyright & Usage
Copyright © 2026 Anneke Cilliers. All rights reserved. See [COPYRIGHT.md](./COPYRIGHT.md) for terms of use and restrictions.
