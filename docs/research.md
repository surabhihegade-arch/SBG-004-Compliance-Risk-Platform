# Cybersecurity Frameworks & Compliance Platform Research

## 1. Security Frameworks Studied

* **ISO/IEC 27001:** An international standard for setting up, maintaining, and improving an Information Security Management System (ISMS). It defines management requirements (risk assessment, leadership, internal audits) along with 93 security controls grouped into four themes: Organisational, People, Physical, and Technological.
* **NIST Cybersecurity Framework (CSF 2.0):** A practical risk-management framework developed by NIST to help organisations reduce cyber risk. It organises security activities into six core functions: **Govern, Identify, Protect, Detect, Respond, and Recover**.
* **CIS Critical Security Controls (v8):** A prioritised set of 18 practical technical safeguards designed to defend against the most common cyber attacks. It divides controls into three Implementation Groups (IG1, IG2, IG3) so small organisations can start with basic cyber hygiene (IG1) before moving to advanced defences.

---

## 2. Comparison of Existing Compliance Platforms

| Criteria | Eramba | Vanta | Drata |
| :--- | :--- | :--- | :--- |
| **Pricing Model** | Free On-Premise Community edition; Enterprise starts at €5,000/year | Paid commercial SaaS (custom subscription pricing) | Paid commercial SaaS (enterprise subscription pricing) |
| **Deployment** | Self-hosted (On-Premise VM/Docker) or Cloud SaaS | Cloud-hosted SaaS only | Cloud-hosted SaaS only |
| **Frameworks Supported** | ISO 27001, NIST CSF, CIS Controls, PCI-DSS, GDPR | ISO 27001, SOC 2, NIST CSF, HIPAA, GDPR | ISO 27001, SOC 2, NIST CSF, CIS Controls, PCI-DSS |
| **Assessment Method** | Manual control reviews, online assessments, and risk registers | Automated API integrations + manual policy/evidence uploads | Continuous automated monitoring + custom control checks |
| **Reporting & Dashboards** | Custom risk registers, status filters, and compliance reports | Real-time readiness tracker and missing control checklist | Automated audit readiness dashboards and risk reports |
| **Main Limitation** | Heavy interface; self-hosted version requires manual server setup | Expensive for smaller teams; closed-source platform | High enterprise cost and complex onboarding for basic audits |

### Why SBG-004 Is Needed
Commercial platforms like Vanta and Drata are expensive and depend on deep cloud API integrations, while open-source tools like Eramba require heavy server configuration. **SBG-004** solves this by offering a lightweight, browser-based self-assessment tool that lets any organisation quickly check its security posture, calculate risk scores, and spot missing controls without complex setup.

---

## 3. Essential Platform Features

1. **Domain-Categorised Questionnaire:** Group assessment questions clearly across 10 core security domains.
2. **Three-State Answer Options:** Allow users to answer **Yes**, **Partial**, or **No** for each control.
3. **Framework Mapping Tags:** Show which ISO 27001, NIST CSF, or CIS Control each question maps to.
4. **Automated Overall Risk Score:** Calculate total compliance percentage dynamically from user responses.
5. **Domain-Wise Score Breakdown:** Display individual scores for each of the 10 security domains.
6. **Risk Level Classification:** Categorise results clearly into **Low, Medium, High, or Critical** risk.
7. **Compliance Gap Detection:** Automatically list all questions answered as **No** or **Partial** as missing controls.
8. **Actionable Remediation Tips:** Provide practical next steps to fix each identified security gap.
9. **Assessment Progress Tracker:** Show how many questions have been answered out of 50.
10. **Save & Resume Capability:** Store assessment progress locally in the browser so answers are not lost.
11. **Executive Summary Dashboard:** Present total score, risk rating, and top weak areas on one screen.
12. **Visual Score Charts:** Display domain strengths and weaknesses using simple bar or radar charts.
13. **Organisation Profile Input:** Capture basic details like company name, size, and industry before starting.
14. **Printable / Exportable Report:** Allow exporting the final risk score and gap list as a PDF or clean summary.
15. **Reset / New Assessment Option:** Let users clear old answers and run a fresh assessment anytime.
