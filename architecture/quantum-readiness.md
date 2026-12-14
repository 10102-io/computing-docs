---
description: >-
  What quantum computers mean for Ethereum keys, what 10102's on-chain
  recovery registry does today, and, just as important, what it does not do.
---

# Quantum Readiness

A legacy is measured in decades. On that horizon, one risk stands out
as both real and widely misunderstood: sufficiently large quantum computers
are expected to break the elliptic-curve signatures (secp256k1 ECDSA) that
every Ethereum wallet uses today. This page explains the honest threat
model, what we ship now, and where it goes next.

One vocabulary rule up front: nothing here is "quantum-proof". We say
**quantum-ready**, and we mean exactly what is written below, no more.

## The threat, honestly

* **No quantum computer today can break an Ethereum key.** Current machines
  are several orders of magnitude short of the roughly 1,200 to 1,450
  error-corrected (logical) qubits the attack needs. Credible estimates for
  a cryptographically relevant machine cluster around 2030 to 2035.
* **The margin is shrinking, not growing.** Research published in 2026 cut
  the estimated hardware requirement by roughly 20x versus prior estimates,
  and major hardware roadmaps now target hundreds of logical qubits before
  2030. The comfortable "decades away" framing is gone.
* **Not all addresses are equally exposed.** An Ethereum address is a hash
  of the public key. A wallet that has **never signed a transaction** only
  reveals that hash, which quantum algorithms barely dent; it is in a
  strong position. A wallet that **has signed** reveals its public key
  forever, and an exposed key is exactly what a future quantum computer
  could target.
* **A Safe is a special case.** The Safe's own address derives from no key,
  so there is nothing to expose at the Safe itself. Its owners' keys are
  the attack surface: every co-signed transaction publishes an owner
  signature. An attacker would need to break threshold-many owner keys.
* **AI does not break cryptography.** There is no credible evidence that
  machine learning threatens ECDSA or keccak256 mathematically. AI's real
  contribution to this risk is indirect: it may accelerate quantum hardware
  engineering. We will never market "protection against AI cracking your
  keys"; that claim would be theater.

## The recovery paradox, and why acting early matters

If ECDSA breaks, an attacker holding your cracked key is cryptographically
indistinguishable from you. No future rescue mechanism, whether built by
10102 or by Ethereum itself, can tell owner from thief at that point,
**unless a hash commitment was registered from the account before the
break**. The only link to the account is the registration transaction
itself, sent from it.

That is the entire logic of acting now. A commitment (the hash of a secret
only you hold) stored on-chain today costs one small transaction. Hashes
are safe against quantum attack, so registering reveals nothing. What the
chain provides is the one thing that cannot be forged after the fact: the
**timestamp**. Any recovery mechanism that appears later can honor
commitments recorded before a publicly agreed breach date and reject
everything after it.

## What we ship today

### The readiness readout

The dashboard shows a quantum readiness card for the connected account:

* Whether the account is an EOA or a smart account.
* For EOAs, whether the public key is already exposed (the wallet has
  signed before) or still shielded behind its hash.
* Whether a recovery commitment is registered, and since when.

Agents can query the same facts through the Guardian MCP tool
`get_quantum_readiness`. See [Agents & Builders](../agents-and-builders.md).

### The recovery registry

[`QuantumRecoveryRegistry` on Etherscan](https://etherscan.io/address/0xaB3C8C69fD17ba980b3D11064200c866904e360E#code)
is deliberately minimal:

* **Append-only.** Registering again never erases an earlier entry, because
  the earliest pre-breach timestamp is exactly what a future verifier
  needs.
* **Ownerless and immutable.** No admin, no proxy, no pause switch. A
  "quantum-safe" registry whose admin key could rewrite history would
  undercut its own claim.
* **Address-agnostic.** An EOA (hardware wallets included) registers by
  signing one normal transaction. A Safe registers by routing the same call
  through its usual transaction flow, so the commitment is recorded for the
  Safe address itself. There is no dependency on Safe or on any wallet
  brand.
* **Reviewed internally, not by an audit firm.** The registry had an
  adversarial review and carries full test coverage and static-analysis
  evidence; it has not had an independent audit. See
  [Review status](README.md#review-status).

The app's register flow generates a fresh 32-byte secret on your device,
has you download a printable backup sheet (the only copy), and registers
`keccak256(secret)` on-chain. The secret never leaves your device except on
that sheet. Losing the sheet risks no funds; it only forfeits the head
start, and you can register a fresh secret at any time.

**Two kinds of scheme-5 commitment.** The registry's `scheme` 5 means "a
plain hash preimage", and two different preimages use it:

* **Account recovery** (the dashboard card): the digest is
  `keccak256(secret)` for a 32-byte secret, and the context address is your
  legacy contract or the zero address.
* **A Shield Vault recovery sheet**: the digest is
  `keccak256(abi.encode(tag, chainId, vault, owner, secret, recoveryWallet))`
  with `tag = keccak256("10102.ShieldVault.veto.v2")`, and the context
  address is the vault. Shield Vault v2 and v3 share this format; each
  digest binds its own vault's address, so a sheet made for one never
  verifies on the other. The retired first vault used
  `"10102.ShieldVault.veto.v1"` and no `owner` field.

A sheet's secret becomes public the moment it stops a withdrawal, so it is
never an account's recovery path: the dashboard counts only commitments
whose context is not a Shield Vault (the first vault, v2 or v3). Anyone
reading the registry should
tell the two apart the same way, by the context address, since the scheme
number is the same.

```mermaid
sequenceDiagram
    autonumber
    participant U as You (EOA or Safe)
    participant A as 10102 app
    participant R as QuantumRecoveryRegistry<br/>(immutable, ownerless)
    U->>A: Reserve recovery path
    A->>U: Generate secret on-device,<br/>download backup sheet
    U->>R: register(keccak256(secret))<br/>one ordinary transaction
    R-->>U: Commitment stored with timestamp,<br/>append-only forever
```

## What this does not do, stated plainly

The registry on its own is a **readiness step, not an enforcement
mechanism**. Nothing in it can move funds, veto a transaction, or stop an
attacker. Its value is the dated record of the registration, which
enforcement layers can honor. The first such layer is live: the
[Shield Vault](shield-vault.md) reads a registry commitment as the secret
that stops a withdrawal ([Protect a holding](../user-guide/shield.md) is
the user's side of it). Coins outside it, in a plain wallet or a legacy, are
exactly as protected as before. We
would rather tell you exactly what you bought than sell you a
stronger-sounding claim.

## Enforcement: what is live, what is next

1. **Delay plus veto, in a standalone holding. Live since 2026-09-28.**
   New holdings open in Shield Vault v3
   (`0x1610DC8D25475959D5ba9395c4CE02456B51EB59` on Ethereum since
   2026-11-11). Holdings opened before stay in v2
   (`0xA1EA2F8C0518458975E09ED63bf5D48980f76C38`, since 2026-09-29), where
   every exit keeps working and new deposits are paused; the first vault,
   `0x83074f8519F54AF05f7C48911E432e0C44dBEE69`, is retired. In each:
   withdrawals and setting changes announce themselves and wait a delay
   the owner chose; during the wait, revealing the pre-registered secret
   moves everything to the recovery wallet bound into it. It works even
   against an attacker who fully controls the owner's key, classical or
   quantum. Neither vault is independently audited: v2 was reviewed
   adversarially before deployment, v3 was reviewed internally and went
   live before an external review, which is still to be commissioned. Both
   carry test coverage, fuzz and static-analysis evidence. See
   [Shield Vault](shield-vault.md) for the contract and
   [Protect a holding](../user-guide/shield.md) for the steps.
2. **A Safe module** adding the same delay and veto to an existing Safe
   without moving funds. Not built and not scheduled: the Shield Vault
   already serves holdings, and a guard with a bug can block a Safe. We
   will look at it again when Safe owners ask for it.

Practical hygiene that costs nothing meanwhile: prefer receiving long-term
holdings at fresh addresses that have never signed, and treat a Safe (whose
address exposes no key) as a better long-term container than a well-used
EOA.
