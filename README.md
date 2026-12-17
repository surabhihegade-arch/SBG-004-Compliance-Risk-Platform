# SBG-004: Cybersecurity Compliance & Risk Self-Assessment Platform

An interactive web-based cybersecurity compliance and risk self-assessment platform evaluating organisations across **50 controls** spanning **10 security domains**, mapped to **ISO/IEC 27001**, **NIST CSF 2.0**, and **CIS Controls v8**.

## Live Prototype
[Launch SBG-004 Self-Assessment Platform](https://surabhihegade-arch.github.io/SBG-004-Compliance-Risk-Platform/prototype/)

## Key Features
- **50-Control Questionnaire:** Covers 10 core security domains with *Yes (2 pts)*, *Partial (1 pt)*, and *No (0 pts)* scoring (100-point scale).
- **Live Progress & Domain Filtering:** Sticky completion progress bar and dropdown filter to jump between specific domains.
- **Automated Risk Scoring:** Calculates overall compliance percentage, risk score, risk classification (*Low*, *Medium*, *High*, *Critical*), and framework-level alignment.
- **Domain Breakdown Table:** Visual progress bars, scores, risk pills, and gap counts for each of the 10 domains.
- **Actionable Remediation & Priority Filters:** Maps tailored recommended fixes to all 50 controls with interactive gap filters (*All Gaps*, *High Priority*, and *Medium Priority*) and dynamic counts.

## Progress Roadmap
- [x] **Day 1:** Framework research (ISO 27001, NIST CSF 2.0, CIS Controls v8), competitor comparison, 50-question bank, scoring methodology, architecture diagram, and 10-domain baseline prototype.
- [x] **Day 2:** Expanded UI to all 50 questions across 10 domains, added domain filtering, live completion progress bar, full 100-point scoring, and live GitHub Pages deployment.
- [x] **Day 3:** Added domain-level score breakdown table and framework alignment summary to the results dashboard.
- [x] **Day 4:** Actionable remediation recommendations mapped to all 50 controls and priority gap filters (*All Gaps*, *High Priority*, *Medium Priority*) with dynamic counts.
- [ ] **Day 5:** Visual dashboard with domain-wise charts and risk indicators.
- [ ] **Day 6:** Browser `localStorage` auto-save/resume and printable PDF audit report export.
- [ ] **Day 7:** End-to-end edge-case testing and final documentation polish.
