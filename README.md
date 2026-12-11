# LeanBMS Interactive — Guarded Building Automation System

Single-file interactive demo of guarded building automation, by William K. Chase.

Seven modules: value stream map toggle (batch vs pull + guardrails), live Cpk simulator, PID control-loop hunting detection lab, 24-hour simulated case replay, deterministic safety gate sandbox (envelope / safety floor / anti-hunting ramp interlock / HITL e-signature), HITL pending queue, and a tamper-evident hash-chained audit log (21 CFR Part 11-style).

Design rules: the safety gate is fail-closed — any failed check blocks the command and dispatches a work order; an e-signature can never override a failed interlock; audit entries are hash-chained and cannot be deleted.

All data is simulated. The case replays are synthetic scenarios, not field results. The audit log is a demo-grade Part 11-style implementation; production use would require authenticated user IDs, e-signature manifestation, and validated storage.

Run it: open index.html in any modern browser. No build step, no backend.
