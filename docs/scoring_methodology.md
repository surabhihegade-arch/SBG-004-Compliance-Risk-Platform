# Risk Scoring & Gap Analysis Methodology

## 1. Question Scoring Scale
Each question in the 50-question assessment evaluates whether a specific security control is implemented. Users select one of three responses:

* **Yes (2 Points):** The control is fully implemented, documented, and followed across the organisation.
* **Partial (1 Point):** The control is partially implemented (e.g., applied only to some systems or handled informally without regular checks).
* **No (0 Points):** The control is missing or not implemented.

---

## 2. Score Calculation Formulas

### Domain Score
Each of the 10 security domains contains 5 questions, giving a maximum possible score of **10 points per domain** ($5 \times 2 = 10$).

$$\text{Domain Compliance (\%)} = \left( \frac{\text{Sum of Points in Domain}}{10} \right) \times 100$$

### Overall Compliance Score
Across all 50 questions, the maximum possible score is **100 points** ($50 \times 2 = 100$).

$$\text{Overall Compliance (\%)} = \left( \frac{\text{Total Points Scored}}{100} \right) \times 100$$

### Overall Risk Score
Risk is the inverse of compliance—a lower compliance score means higher organisational risk:

$$\text{Overall Risk (\%)} = 100 - \text{Overall Compliance (\%)}$$

---

## 3. Risk Level Classification

| Overall Compliance Score | Overall Risk Score | Risk Level | Security Posture Interpretation |
| :--- | :--- | :--- | :--- |
| **80% – 100%** | 0% – 20% | **Low Risk** | Strong baseline security controls; focus on continuous monitoring and minor improvements. |
| **60% – 79%** | 21% – 40% | **Medium Risk** | Core controls exist, but noticeable gaps remain that require scheduled remediation. |
| **40% – 59%** | 41% – 60% | **High Risk** | Major security weaknesses exist across multiple domains; immediate action is needed. |
| **0% – 39%** | 61% – 100% | **Critical Risk** | Severe lack of basic controls; the organisation is highly exposed to cyber incidents. |

---

## 4. Compliance Gap Identification
After scoring, the engine automatically flags controls that need attention:
* **High-Priority Gaps (`No` = 0 points):** Listed first as missing controls requiring immediate implementation.
* **Medium-Priority Gaps (`Partial` = 1 point):** Listed second as incomplete controls that need standardisation or wider coverage.
