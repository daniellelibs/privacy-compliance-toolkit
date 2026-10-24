Privacy & Compliance Toolkit

A comprehensive toolkit for data privacy audits and compliance implementation across LGPD (Brazil), GDPR (Europe), and CCPA (California, USA).

🎯 Purpose

This toolkit provides:

✅ Compliance checklists by regulation
✅ Ready-to-use privacy policy templates
✅ Consent frameworks and impact assessment tools
✅ Comparative matrix across regulations

Ideal for Compliance Officers, DPOs, GRC Specialists, and Security Teams implementing data privacy compliance.

📋 Project Structure
LGPD - Lei Geral de Proteção de Dados (Brazil)
checklist-pt.md / checklist-en.md - 50+ LGPD compliance items
privacy-policy-template-pt.md / privacy-policy-template-en.md - LGPD-compliant Privacy Policy Template
assessment-pt.md / assessment-en.md - LGPD Compliance Assessment Framework
GDPR - General Data Protection Regulation (Europe)
checklist.md - 60+ GDPR compliance items
dpia-template.md - Data Protection Impact Assessment (DPIA)
consent-framework.md - GDPR-compliant Consent Framework
CCPA - California Consumer Privacy Act (USA)
checklist.md - 45+ CCPA compliance items
privacy-notice-template.md - CCPA Privacy Notice
assessment.md - CCPA Compliance Assessment
Tools
comparison-matrix.md - LGPD vs GDPR vs CCPA Comparative Analysis
🚀 How to Use
Select your regulation (LGPD, GDPR, or CCPA)
Run the checklist to identify compliance gaps
Apply templates in your organization
Document with assessment or DPIA tools
Compare regulations using the matrix for multi-jurisdictional requirements
📌 Key Differences At a Glance
Aspect	LGPD	GDPR	CCPA
Jurisdiction	Brazil	European Union	California, USA
Scope	Any data processing for BR residents	EU resident data	California resident data
Max Fine	Up to 2% of annual revenue	Up to €20M or 4% of revenue	Up to $7,500 per violation
DPO Required	No	Yes (certain cases)	No
Data Subject Rights	9 main rights	9+ main rights	4 main rights
📖 Documentation

Each file includes:# Privacy & Compliance Toolkit

A practical toolkit for data privacy compliance under Brazil's LGPD, the EU's GDPR and California's CCPA/CPRA. It includes checklists, templates, assessment tools and a comparison matrix, designed to show how a compliance team moves from a regulatory requirement to a documented control and its evidence.

> **Disclaimer:** This toolkit is for education and portfolio purposes. The company in the worked example is fictional. Nothing here is legal advice. Confirm all requirements against the official sources listed below before using them in a real organization.

**Last reviewed:** October 2026. Figures and article references should be re-checked against the official sources at each review.

---

## At a Glance

| What you need | Where to find it |
|---|---|
| Find gaps in your compliance | `LGPD/checklist-en.md`, `GDPR/checklist.md`, `CCPA/checklist.md` |
| Write a privacy notice | `LGPD/privacy-policy-template-en.md`, `CCPA/privacy-notice-template.md` |
| Assess high-risk processing | `GDPR/dpia-template.md`, `LGPD/assessment-en.md` |
| Compare the three laws | `tools/comparison-matrix.md` |

**Workflow:** Checklist → Gap register → Control → Owner → Evidence → Re-test

---

## Who This Is For

Privacy and compliance teams, DPOs (encarregados), GRC analysts and anyone building a privacy program for a company that serves customers in Brazil, the EU or California.

---

## How to Use

1. **Scope the regulation.** Check whether the LGPD, GDPR or CCPA applies to your processing (see the scope section below).
2. **Run the checklist.** Mark each item as met, partially met or not met, and note the evidence.
3. **Register each gap.** Record the risk level (likelihood × impact), the control to implement, the owner and the target date.
4. **Apply the templates.** Adapt the privacy notice, consent framework or DPIA to your business.
5. **Collect evidence.** Keep the document, log or screenshot that proves each control works.
6. **Re-test.** Repeat the checklist after changes, and review the comparison matrix if you serve more than one jurisdiction.

---

## Repository Structure

```
LGPD/   Brazil: checklist (50+ items), privacy policy template, assessment (PT and EN)
GDPR/   EU: checklist (60+ items), DPIA template, consent framework
CCPA/   California: checklist (45+ items), privacy notice template, assessment
tools/  Comparison matrix: LGPD x GDPR x CCPA
```

---

## Key Differences at a Glance

| Aspect | LGPD (Brazil) | GDPR (EU) | CCPA/CPRA (California) |
|---|---|---|---|
| Legal basis | Law 13.709/2018 | Regulation (EU) 2016/679 | Cal. Civ. Code §1798.100 et seq. |
| Who it covers | Processing carried out in Brazil, or aimed at offering goods or services to people in Brazil, or of data collected in Brazil (art. 3º) | Processing of personal data of people in the EU/EEA, regardless of where the company is based (art. 3) | For-profit businesses doing business in California that meet revenue or data-volume thresholds |
| Data protection officer | Required: encarregado (art. 41). ANPD may waive this for some small processing agents. | Required in specific cases, such as public authorities and large-scale monitoring (art. 37) | Not required |
| Maximum fine | Up to 2% of revenue in Brazil, capped at R$ 50 million per violation (art. 52) | Up to €20 million or 4% of worldwide annual turnover, whichever is higher (art. 83) | Civil penalties per violation: up to US$2,500, or US$7,500 for intentional violations or those involving minors under 16 (adjusted for inflation) |
| Main data subject rights | Nine rights, including access, correction, portability, deletion and revocation of consent (art. 18) | Access, rectification, erasure, restriction, portability, objection and rights about automated decisions (arts. 15–22) | Right to know, delete, correct, opt out of sale or sharing, limit use of sensitive personal information, and not be discriminated against for exercising rights |
| Response deadline | Set by ANPD regulation | One month, extendable in specific cases (art. 12(3)) | 45 calendar days, extendable once by 45 days |
| Impact assessment | RIPD, a DPIA equivalent (art. 38) | DPIA (art. 35) | Risk assessments under the CPRA regulations |

---

## Worked Example: Lakeshore Outfitters, Inc. (Fictional)

**Context.** Lakeshore Outfitters, Inc. is a fictional online outdoor-gear retailer based in Ohio. It ships to customers in Brazil and sells to customers in California. It processes names, addresses, purchase history, payment references and marketing preferences.

**Scope.** LGPD applies to Brazilian customers. CCPA applies to California customers because the company meets the revenue threshold. GDPR is not in scope in this example.

**Gap register (excerpt)**

| # | Gap found | Regulation | Risk | Control to implement | Owner | Evidence of fix |
|---|---|---|---|---|---|---|
| 1 | No data protection officer (encarregado) designated | LGPD art. 41 | High | Appoint an encarregado and publish the contact on the website | Legal | Signed appointment; contact visible on the privacy page |
| 2 | No record of processing activities | LGPD art. 37 | High | Create a record for each purpose: data, legal basis, retention, recipients | Privacy lead | Approved record, version 1.0 |
| 3 | Marketing cookies enabled before consent | LGPD art. 7; CCPA opt-in logic | High | Cookie banner with opt-in and a "reject all" option | Web team | Consent log; test screenshots with no consent given |
| 4 | No "Do Not Sell or Share" link on the website | CCPA §1798.135 | High | Add the link and an opt-out process | Web team | Live link; test request logged and processed |
| 5 | No retention periods for customer records | LGPD art. 16; GDPR art. 5(1)(e) | Medium | Define retention per data category and set deletion routines | Data owner | Approved retention table |
| 6 | Access requests handled by email with no deadline | LGPD art. 18 and ANPD rules; CCPA 45 days | Medium | Log each request, set a deadline and assign a responsible person | Support lead | Request log with dates and responses |

**Risk rating.** Likelihood × impact on a 1–5 scale. Items 1 to 4 are rated high because they affect regulatory exposure directly and are visible to regulators and customers.

**Priority.** Items 1 to 4 should be fixed within 30 days. Items 5 and 6 within 90 days.

**Re-test.** After the fixes, the checklist is run again, and each item needs an evidence file before it is marked as met.

---

## Official Sources

- **LGPD (Law 13.709/2018):** planalto.gov.br, Lei nº 13.709/2018
- **ANPD (Brazilian data protection authority):** gov.br/anpd
- **GDPR (Regulation (EU) 2016/679):** eur-lex.europa.eu, Regulation 2016/679
- **CCPA/CPRA (California):** oag.ca.gov/privacy/ccpa, California Attorney General

---

## Limitations

- The checklists are a starting point. They do not replace a legal review of each organization's processing.
- The fictional case uses simplified facts. A real assessment needs interviews, system review and documented evidence.
- Regulations change. Penalty amounts and thresholds (especially the CCPA's inflation-adjusted figures) should be verified before each use.

---

## Author

**Libiane Souza**, compliance and privacy researcher focused on LGPD, GDPR and CCPA.
GitHub: github.com/daniellelibs

## License

MIT License. Feel free to use and adapt this toolkit, with attribution.
Updated: October 2026
