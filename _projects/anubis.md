---
layout: project
title: Anubis
category: private-rd
status: Live in production — v1.0
summary: A security AI — a model, not an agent. A deterministic, auditable rule layer makes every binding call, with a trained classifier advising alongside it. Phase one of a longer trajectory toward autonomous protection.
description: A security AI — a model, not an agent. A deterministic, auditable rule layer makes every binding call, with a trained classifier advising alongside it. Phase one of a longer trajectory toward autonomous protection.
---

Anubis is a security AI, and specifically a model, not an agent — it has no initiative of its own, nothing that acts, reasons in a loop, or decides anything beyond the one verdict it's asked for. That's the selling point, not a limitation: a security layer that could act autonomously would be one more autonomous thing to secure, not a fix.

Given a proposed action, Anubis judges whether that action is allowed to execute — before it happens, not after — and the same input always produces the same verdict. A trained classifier watches every call in parallel, but it never decides: the fixed, auditable rule layer alone produces ALLOW, DENY, or ESCALATE, and every outcome, including the classifier's own prediction, is written to a tamper-evident, hash-chained ledger that can be independently re-derived, not just trusted as a log line.

It deliberately never tracks session history. A violation is caught by the resulting state an action would produce, not by remembering a sequence of prior steps — stress-tested directly against a concrete multi-step exfiltration scenario, specifically because sequence-based monitors break the moment an attacker inserts a pause between steps.

- **Deterministic rule layer** — 8 invariants covering persona-identity checks, training-corpus publication gating, confidence-score validity, internal-database scope-change gating, sensitivity reclassification, repeated login-failure escalation, distributed credential-stuffing detection across resources, and honest confidence-gap admission.
- **Advisory classifier** — trained on real logged decisions, flags disagreement or low confidence for human review, closing a feedback loop toward future invariants. It observes; it does not decide.
- **Live, enforced** — deployed in production, [listed in RapidAPI's Cybersecurity category](https://rapidapi.com/Akeimjoseph24/api/anubis), sold through Allotrope LLC, running with binding (not shadow-mode) decisions.
- **Separate by design** — its own repository, its own training pipeline, a portable trust layer meant to wrap any agentic system, not just this house's own.

Today's Anubis renders a verdict and logs it — it doesn't yet block anything itself, by design of a plain decision API. Closing that gap is the next phase: automatic enforcement inside a caller's own pipeline, then an inline-proxy mode where Anubis can itself stop a request, then scoped, audited direct remediation. This is phase one toward a system that genuinely acts as an autonomous security guard, not the finished form of one.

Anubis is real and live today — the actual way to use it right now is [its RapidAPI listing](https://rapidapi.com/Akeimjoseph24/api/anubis). Direct sign-up and payment through this site is a coming-soon feature, not something you can do here yet.
