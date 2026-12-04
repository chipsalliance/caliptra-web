---
title: '"Adams Bridge Is Falling Down": Why the Caliptra Context Changes the Conclusion'
date: "2026-12-04"
description: "How Caliptra's ML-KEM key-use model changes the applicability of the reported Adams Bridge side-channel attack."
---

**Caliptra's current and planned flows on released hardware do not require
long-lived ML-KEM decapsulation keys. The reported attack requires repeated use
of the same key, which correctly enforced single-use decapsulation prevents.**

The paper [*Adams Bridge is Falling Down: A New Chosen Ciphertext Side-Channel
Attack on the PQC Accelerator*][paper] reports key recovery from an Adams Bridge
v2.0.3 FPGA implementation. The reported attack requires repeated,
attacker-controlled decapsulations under the same secret key, together with
physical power measurements.

We provided a private technical response to one of the authors before
publication. They subsequently chose to publish their work. This post provides
public context on the attack's assumptions and the role of key-lifetime
restrictions.

**The reported attack depends on the Adams Bridge usage and deployment model. It
does not carry over to deployments or integrations that permit only one
decapsulation per independently generated key. These usage models are documented
in Adams Bridge usage requirements.** Such a deployment removes a prerequisite of
the demonstrated recovery method. That is a specific security argument, not a
claim that the hardware cannot leak or that every Adams Bridge integration
enforces this policy.

## What the paper demonstrates

By comparing groups of traces and repeating this process, the method
progressively narrows the possible secret coefficients. The paper reports an
average of 18,580 traces for its tested keys. Its attacker model explicitly
states that "the key pair (pk, sk) remains fixed throughout the attack."
[1, Sections 4-8]

Chosen-ciphertext side-channel attacks are a well-studied class of implementation
attacks against ML-KEM. ML-KEM's mathematical chosen-ciphertext security does not,
by itself, protect against physical leakage during computation. The reported
method additionally requires repeated observations under the same key.

This is an implementation side-channel attack, not a mathematical break of
ML-KEM's chosen-ciphertext security. The paper does not demonstrate recovery from
a single decapsulation or across independently changing keys.

## Adams Bridge integration & usage enforce the policy

Adams Bridge's [ML-KEM usage requirements][usage] state:

> **A decapsulation key SHALL be used for at most one decapsulation of a ciphertext
> received from an untrusted party.**

With that restriction enforced, an attacker cannot accumulate the repeated
observations of one secret required by the demonstrated method. Clearing the
accelerator and reloading the same key or seed does **not** satisfy single use:
the underlying secret must be retired across retries, resets, and interfaces.

The Adams Bridge [side-channel threat model][sca] excludes this multi-query attack
class based on integrator-enforced key-use restrictions. Hardware does not
enforce key lifetime. The bounded-reuse exception requires both a decapsulation
limit and rotation when the returned shared key fails its next authenticated use.

## Caliptra Context

Not requiring long-lived keys is different from preventing repeated same-key
decapsulation. Even a short-lived key can receive repeated queries, so firmware,
protocols, and callers must enforce the per-key decapsulation policy.

**This is a deliberate design tradeoff based on Caliptra's use model**: enforce
key-use restrictions in firmware or the protocol rather than impose additional
hardware countermeasures for unrestricted key reuse. **The goal is to avoid
unnecessary silicon-area overhead on every chip integrating Caliptra for a usage
model its flows do not require.**

Caliptra's merged [HPKE failure-rotation change][hpke] illustrates a protocol-level
response: it rotates the selected OCP LOCK HPKE key when access-key
decapsulation/decryption fails. This policy addresses repeated invalid-ciphertext
queries, but failure rotation alone does not bound successful uses or establish
protection in every deployed firmware version.

For externally supplied keys or seeds, **the caller must enforce the key-use
policy, just as it must protect the confidentiality of the supplied seed or
decapsulation key (`dk`) outside the accelerator**. Secure handling and permitted
reuse are both part of the caller's key-management responsibilities. Applicability
therefore depends on the actual firmware, accessible interfaces, and enforcement
boundary, not simply on using Caliptra and Adams Bridge.

## The takeaway

The useful distinction is not "the paper is wrong" versus "every deployment is
compromised." The paper reports a physical key-recovery method with a particular
access model. However, the demonstrated repeated-key attack does not apply to
correctly enforced single-use deployments as documented in Adams Bridge spec and
how Adams Bridge is used in Caliptra; integrations permitting repeated
attacker-controlled decapsulations under one secret must assess their exposure.
Other side-channel and fault attacks require separate analysis.

## Sources

1. [Wang et al., *Adams Bridge is Falling Down*, IACR ePrint 2026/3027][paper]
2. [Adams Bridge ML-KEM specification, usage model][usage]
3. [Adams Bridge side-channel threat model][sca]
4. [chipsalliance/caliptra-sw#4312, rotate HPKE key on failure][hpke]

[paper]: https://eprint.iacr.org/2026/3027
[usage]: https://github.com/chipsalliance/adams-bridge/blob/1e4b5f8a82d6552e742bfd00e03af51ad15fb81a/docs/AdamsBridge_MLKEM.md#usage-model-restriction-decapsulation-key-reuse
[sca]: https://github.com/chipsalliance/adams-bridge/blob/1e4b5f8a82d6552e742bfd00e03af51ad15fb81a/docs/AdamsBridgeSCA.md#ml-kem-decapsulation-usage-model
[hpke]: https://github.com/chipsalliance/caliptra-sw/pull/4312
