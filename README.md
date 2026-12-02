# Awesome-Wage-Garnishment-Processing

# Top Wage Garnishment Processing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Garnishment Calculation, Deduction Administration & Agency Remittance*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Wage Garnishment Processing**. These tools help employers calculate disposable earnings limits, apply jurisdiction-specific withholding rules, track order balances, respond to agency notices, and remit withheld funds—while staying compliant with federal and state garnishment regulations.

**Examples** include ADP SmartCompliance for Wage Garnishments, Greenshades, Symmetry Software, Paychex, Gusto, Paycom, Dayforce, UKG, Workday, Experian Employer Services, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This remains the weakest category in the series for genuine open-source alternatives, and the search results reinforce that assessment. No mature, dedicated open-source garnishment administration platform surfaced. The open-source options that exist are **payroll systems with basic garnishment deduction fields**—they do not provide agency correspondence, jurisdiction rule engines, payment remittance to creditors, or compliance liability. Organizations with meaningful garnishment volume will need a SaaS provider that assumes regulatory responsibility.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[ADP SmartCompliance for Wage Garnishments](https://www.adp.com/what-we-offer/products/adp-smartcompliance/wage-garnishment.aspx)**  
  Enterprise garnishment administration integrated with existing payroll systems; provides jurisdiction-specific response templates, continuous reporting with task tracking and order status review, AI/ML-assisted lien processing, and dedicated service representatives averaging 5+ years of garnishment experience . February 2026 updates added enhanced Order Status visibility, self-service Flash Signature management, and online change requests for lien updates .

- **[Greenshades](https://www.greenshades.com/)**  
  Payroll platform with wizard-driven garnishment management covering disposable earnings calculation, maximum allowable deductions, proration of conflicting orders, and payment batch creation back to Dynamics GP . June 2025 release added a "State Tax Levy" garnishment type supporting percent-of-gross calculations with exemption amounts .

- **[Symmetry Software](https://www.symmetry.com/)**  
  Payroll tax engine serving 64M+ employees across 7,000+ jurisdictions; Fall 2026 release introduced a **garnishment calculations module** directly within the Symmetry Tax Engine, allowing platforms to calculate compliant garnishment withholdings alongside paycheck taxes without building and maintaining rules internally .

- **[Paychex](https://www.paychex.com/)**  
  Garnishment Payment Service (available as an add-on to Flex Pro and other tiers) handles calculation, deduction, and remittance of garnished wages to the appropriate agency .

- **[Gusto](https://gusto.com/)**  
  Embedded payroll API supports employee deduction flows that explicitly include garnishments as a court-ordered deduction type, with options for percentage-of-pay or fixed amount, total amount owed tracking, and annual maximum limits .

- **[Paycom](https://www.paycom.com/)**  
  Garnishment Administration tool automates withholding amounts based on garnishment type and federal/state limits, monitors remaining balances across active orders, and manages garnishments alongside other payroll deductions in a single database .

- **[Dayforce (Ceridian)](https://www.dayforce.com/)**  
  Employs dedicated Wage Attachment Specialists who interpret and process court-ordered involuntary deductions (creditor garnishments, child support, tax levies) and prepare agency responses, indicating a managed-service component alongside platform functionality .

- **[UKG](https://www.ukg.com/)**  
  UKG Pro Managed Services – Garnishments covers interpretation and setup of child support, bankruptcy, federal/state tax levies, student loans, and creditor garnishments; includes CCPA limit adherence, agency correspondence, electronic signature services, employee phone support, and searchable historical data .

- **[Workday](https://www.workday.com/)**  
  Payroll supports withholding order priorities (e.g., alimony pension, administrative seizure, debt) with configurable processing order and rules for distributing disposable earnings across multiple orders of the same priority .

- **[Experian Employer Services](https://www.experian.com/employer-services/)**  
  Employer services division handling wage garnishment setup according to federal and state regulations as part of broader payroll and verification workflows .

## Open-Source GitHub Projects

- **[Erpclaw People](https://cn.clawhub-mirror.com/mailnike/erpclaw-people)**  
  AI-native ERP HR/payroll module with explicit garnishment actions: `add-garnishment`, `update-garnishment`, `list-garnishments`, and `get-garnishment` support garnishment types, amounts/percentages, order numbers, creditor names, and date ranges. Local SQLite storage with immutable audit trail . **Caveat**: Third-party community project (not official ERPClaw core); maturity, maintenance status, and jurisdictional coverage are unverified.

### Additional Strong Open-Source Options

- **None identified.** The search results contain no mature, actively maintained, dedicated open-source wage garnishment platform beyond the experimental Erpclaw module. Payroll systems like Frappe HR or Odoo can be configured with deduction fields, but they lack garnishment-specific workflows, agency correspondence, jurisdiction rule engines, and payment remittance capabilities.

**Frameworks for building custom systems**: If self-hosting is mandatory, **Erpclaw People** is the only project with named garnishment actions, but it should be treated as experimental given its unverified provenance . A more realistic approach would be to use a payroll foundation (Frappe HR, Odoo Payroll) and build custom garnishment logic manually—including CCPA disposable earnings calculations, state-specific withholding tables, agency response templates, and payment disbursement workflows. This is only viable for organizations with low volume, single-jurisdiction operations, and in-house payroll/legal expertise. For any organization with multi-state exposure or meaningful garnishment volume, the compliance risk makes SaaS providers the responsible choice.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No production-grade open-source wage garnishment administration platform exists. The open-source project listed (Erpclaw People) is a third-party community module with unverified maintenance status . It does not provide the agency response workflows, jurisdiction-specific withholding calculations, payment remittance, or compliance liability assumption that SaaS providers offer.
- SaaS garnishment providers assume varying degrees of liability and compliance responsibility; verify contractual terms and jurisdictional coverage before relying on any provider.
- Garnishment rules vary by federal, state, and local jurisdiction and change frequently. The calculations and workflows described are illustrative and not legal advice; consult qualified payroll counsel for your specific obligations.
- Workday's documentation example covers French withholding orders; U.S. garnishment functionality may differ in configuration and priority rules .

---

**Made for payroll administrators, HR operations teams, and finance leaders evaluating garnishment processing options.**  
Let's be honest about the limits of open-source in regulated, high-liability payroll functions.
