# 7-Day Development Roadmap (SBG-004)

* **Day 1 – Research, Questionnaire & Basic Prototype:** Study ISO 27001, NIST CSF 2.0, and CIS Controls v8; compare existing compliance platforms (Eramba, Vanta, Drata); define the 50-question assessment bank across 10 domains; document the scoring methodology and system architecture; build an initial interactive HTML/JS prototype.
* **Day 2 – Full 50-Question UI & Domain Filtering:** Build the complete multi-domain assessment interface allowing users to filter by security domain, track completion progress, and navigate across all 50 questions.
* **Day 3 – Dynamic Scoring & Framework Mapping Engine:** Implement JavaScript scoring logic to compute domain-wise scores, overall compliance percentage, risk ratings (Low/Medium/High/Critical), and mappings to ISO 27001, NIST CSF, and CIS Controls.
* **Day 4 – Compliance Gap & Remediation Engine:** Build automated detection for `No` and `Partial` answers, prioritising high-risk gaps and attaching practical remediation actions for each missing control.
* **Day 5 – Visual Dashboard & Domain Charts:** Add domain-wise bar charts, risk-level badges, and an executive summary view so results are easy to interpret.
* **Day 6 – Local Persistence & Exportable Report:** Implement `localStorage` auto-save/resume functionality along with a clean printable/PDF summary report export.
* **Day 7 – End-to-End Testing & Final Polish:** Test edge cases (all-Yes, all-No, partial answers), refine UI responsiveness, update repository documentation, and prepare the final demo.
