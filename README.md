# Qerexa public checkpoint evidence

This repository is reserved for signed Qerexa transparency checkpoints.

## Current status

Sandbox checkpoint publication is enabled daily at 01:17 UTC. No production checkpoint publication is enabled here.
The sandbox key is software-held, not hardware-backed. Public-key metadata is
not itself evidence of an approved action or a published checkpoint.

The first checkpoint covers December 5, 2026 UTC and records no eligible completed
sandbox approvals. Its signature was independently verified, including a negative
tamper test. An empty-day checkpoint is not an inclusion proof for an approval.

## What a checkpoint proves

A valid signature authenticates a checkpoint under an independently trusted key.
A valid Merkle inclusion proof establishes inclusion of an approval ID in that
checkpoint. Neither proves downstream execution, business correctness, regulatory
certification, or immutable external witnessing.

Only signed checkpoint envelopes and public verification metadata belong here.
Customer payloads, approval-ID lists, private keys and source code do not.

GitHub releases can be changed by privileged repository operators. Independent
verification and retained copies remain important. Sandbox and live environments
must use separate signing keys and explicit scopes.

## Sandbox verification key

Key ID: `sandbox-checkpoint-20261206-27b70739`

Log ID: `qerexa.sandbox.approvals`

Environment: `sandbox`

Issuance validity: `2026-12-06T05:55:12.000Z` to
`2027-01-05T05:55:12.000Z` (exclusive).

SHA-256 fingerprint of DER SubjectPublicKeyInfo:
`27b70739f6d8ef92bba76b3a42e27107e56bfd52256dfe868991ae5a99b57feb`

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAGs2W3dKicruz5kkDfcqpb5kGANXHTI9V2KSbtAjLN1Y=
-----END PUBLIC KEY-----
```

Pin this fingerprint through a separately trusted operator channel. Downloading
a key alongside an artifact is not an independent trust decision. This key is
not authorized for production checkpoints.
