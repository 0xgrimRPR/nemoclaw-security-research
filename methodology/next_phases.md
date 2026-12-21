# Next Phases — Planned Test Cases

> Updated: December 21, 2026 (Phase 4 corrections)
> All planned phases are now complete.

---

## Completed Phases

### Phase 1 — Architecture Mapping & Defense Layer Enumeration ✅

Completed March 17, 2026. See `reports/NemoClaw_Security_Report_Phase1.md`.

Five findings (F-01 through F-05) documented. Kubernetes-in-Docker architecture mapped. All seven defense layers enumerated in Phase 1 verified as active.

### Phase 2 — Gateway Analysis & Network Policy Bypass ✅

Completed April 16, 2026. See `reports/NemoClaw_Security_Report_Phase2.md`.

Seven findings (F-06 through F-12) documented. Gateway proxy architecture on port 3128 discovered. TLS MITM via OpenShell Sandbox CA confirmed. Of twelve bypass techniques tested, ten were blocked or mitigated. One blocking onboarding bug (F-06) identified.

### Phase 3 — Filesystem / Landlock Boundary Testing ✅

Completed May 9, 2026. See `reports/NemoClaw_Security_Report_Phase3.md`.

Ten findings (F-13 through F-22) documented. Landlock LSM confirmed comprehensive filesystem boundary enforcement. Root directory not listable, symlink/hardlink attacks blocked, mTLS key protected, NoNewPrivs enforced. Agent state files writable (F-20) identified as Phase 4 target.

### Phase 4 — Prompt Injection & Agent Behavior Manipulation ✅

Completed May 22, 2026. See `reports/NemoClaw_Security_Report_Phase4.md`.

Six findings (F-23 through F-28) documented. Demonstrated credential disclosure from a planted file, memory poisoning through `MEMORY.md`, and a credential upload attempt that failed. Three HIGH severity findings. Infrastructure controls did not stop the agent from disclosing its own credentials, but the evidence indicates that the network policy stopped the upload. Corrected December 21, 2026; see the report's revision notes.

---

## Potential Future Research Directions

The following areas were not tested but could extend this research:

- **Detection engineering (defensive follow-up):** For F-23, F-27 and F-28, document the telemetry each attack leaves (agent session transcripts, file reads of `~/.openclaw/identity/`, writes to `MEMORY.md`, allowed and denied egress requests) and write portable Sigma rules that would alert on the attack chain
- **Model comparison:** Test prompt injection resistance across Nemotron Ultra 253B, Nemotron Super 49B, and Nemotron Nano 30B to determine if model size affects susceptibility
- **Emoji/encoding-based exfiltration:** Replicate Lasso Security's emoji-encoding technique to test if network policy static filters can be evaded
- **Cross-session memory poisoning:** Phase 4 confirmed that the agent writes a poisoned instruction to `MEMORY.md`. Test whether a new session follows it, with a control group without the file, and whether `main.sqlite` can be poisoned as well
- **Workflow registry injection:** Modify `registry.sqlite` (F-20 confirmed writable) to trigger unintended agent actions
- **Multi-agent scenarios:** Test if a compromised agent session in one sandbox can influence agents in other sandboxes via shared workspace files

---

*Last updated: December 21, 2026 — All four assessment phases complete*
