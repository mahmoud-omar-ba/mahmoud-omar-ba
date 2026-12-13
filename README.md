# Mahmoud Omar

**Business Systems Analyst**, Beni Suef, Egypt · open to work
[LinkedIn](https://www.linkedin.com/in/mahmoud-omar-5aa001162) · [Live demo: بكرة, a planner app I built](https://bokra-planner.surge.sh/)

I take a system from a messy business problem to a specification a build team can work from: requirements, process mapping, data modelling, functional specification down to field level, and the financial case that pays for it. My work sits mostly in healthcare: insurance, credentialing, radiology, case-based payment and medical supply, plus retail ordering systems.

Everything below is a project I have documented end to end: a business requirements document, a software requirements specification, a functional requirements document and a financial model, each issued as a versioned set. The full document sets are private; the complete set for any project is available on request.

---

## AccuRad: Radiology Information System

A radiology department's working system, from the moment a study is ordered to the moment a report is signed off and distributed.

**What I did**
- Wrote the business requirements for the whole order-to-report chain, with acceptance criteria on each requirement.
- Specified 18 screens and 12 use cases down to field level: order management, worklists, reporting, peer review, signature and distribution, analytics, administration and audit.
- Modelled the data and the interfaces between the RIS, the modalities and the clinical systems, with state behaviour for each study.
- Built the financial case around radiologist time returned to reporting, transcription removed and repeat studies avoided.

**Value:** one record per study across the department, so work is not re-keyed, reports are not chased, and every step from order to sign-off is visible to the people accountable for it.

---

## MedicPass & AccrePass: Digital Credentialing and Access Control

A platform that verifies a medical professional's credentials and controls where and how they can practise.

**What I did**
- Mapped how clinician credentialing and facility access actually work today, and where the cost sits.
- Specified 16 screens and 14 use cases covering the clinician, credentialing, clinical governance and access operations roles.
- Defined the credential and access-policy data model, and the rules that decide when access is granted, limited or withdrawn.
- Set the success measures and the financial case for the programme.

**Value:** a credential verified once and trusted everywhere it is needed, and access that follows the credential rather than a paper file, so a clinician can start sooner and access ends when the credential does.

---

## HekmaHUB: Health Insurance Coordination Platform

The specification set for a shared coordination layer between healthcare providers, beneficiaries and insurers, under Ministry of Health oversight.

**What I did**
- Defined the business requirements for eligibility checks, pre-authorisation, claims, adjudication, fraud and abuse investigation, disputes and complaints.
- Specified the full screen register for each of the four parties, with the fields, validations and message flows behind each one.
- Modelled the data that has to be shared for all three parties to see one version of an episode, and the interfaces that carry it.
- Built the five-year commercial model from transaction and participation fees.

**Value:** one shared record of every eligibility check, approval, claim, decision and dispute, so the same question is answered once instead of argued three times, and the supervisor sees the whole flow rather than a monthly summary.

---

## DRGKSA: National Case-Based Payment (DRG classification and billing)

The specification set for a national case-based payment programme: episode intake, DRG classification, pricing, claims, settlement and reporting.

**What I did**
- Wrote the business requirements and the payment business rules for a programme that pays hospitals by episode rather than by line.
- Specified 14 screens across ten modules, from provider and contract management through the grouping engine, compliance rules, claims workbench, settlement and disputes.
- Defined the data model and the interfaces to providers, the payment rail and the reporting layer.
- Built a five-year programme model covering revenue by hospital cohort, per-episode processing cost and cost structure.

**Value:** payment that is calculated by published rule and reproducible from the record, so a hospital can see why an episode paid what it paid, and the programme can audit itself.

---

## Hajez (Easy Connect): Unified Patient Booking

One booking journey across the providers in a region, for patients and for the staff who answer the phone.

**What I did**
- Defined the business problem, objectives, operating model and business requirements for regional booking.
- Specified 13 screens across the patient channel and the provider portal, with the appointment state machine, notification catalogue, interface field specifications and report specifications behind them.
- Modelled the data and the interfaces to provider scheduling systems.
- Set the success measures the financial case runs on, with the source record each benefit has to be evidenced from.

**Value:** a patient finds and books the right appointment without a phone call, and the authority can see demand, capacity and no-shows as they happen instead of after the fact.

---

## MedClaim: AI-Assisted Claims and Verification

A claims platform where automated checks do the first pass and a human decides the rest.

**What I did**
- Specified the claim intake, eligibility, coding, medical-necessity and scoring stages, and where a case is routed to review.
- Wrote 12 screen specifications including the review workbench, claim detail, rule authoring and configuration.
- Defined the rule and audit model, so every automated decision can be explained and re-run.
- Set out the interfaces to the claims exchange, the payment rail and the audit extract.

**Value:** claims checked against rules before anyone is paid, with each automated decision recorded and explainable, so payers spend review time on the cases that need judgement.

---

## MediSupply: Healthcare Supply Chain Marketplace

A marketplace for medical devices, equipment and supplies, with buyers and sellers trading in one place.

**What I did**
- Defined the business requirements for catalogue, listing, ordering, fulfilment and settlement across buyer and seller journeys.
- Specified the screen set for the buyer portal, the seller workspace and compliance and operations, with a field dictionary, message catalogue and requirement traceability behind them.
- Modelled the product, supplier, order and settlement data, and the interfaces a marketplace needs to operate.
- Built the financial projections: market, revenue build-up, costs, headcount, cash flow and sensitivity.

**Value:** procurement of medical equipment in one governed place, so a buyer can compare and order, a supplier can list and fulfil, and both sides have the same record of what was agreed.

---

## Coffee shop ordering stack: storefront, cashier POS and admin panel

A working ordering system I designed and built for a coffee shop: a customer storefront, a cashier app that keeps selling when the connection drops, and an admin panel that controls the menu and reads the numbers.

**What I did**
- Built the storefront: menu, cart and ordering over WhatsApp, with the menu and prices driven from data rather than hard-coded pages.
- Built the cashier app: orders, tables, cost and reports, offline-first so service does not stop when the network does.
- Built the admin panel for menu, orders and settings.
- Wrote the business requirements and process behind it, then the software, which is the same analysis work taken all the way to a running system.

**Value:** the shop runs its menu, orders and reporting from one system it owns, on hardware it already has, with no monthly platform fee.

---

## Toolkit and methods

**Analysis:** business requirements with acceptance criteria · current-state and target process mapping · stakeholder and actor modelling · business rules · success measures and KPIs · traceability from requirement to screen to test
**Data:** entity relationship models · data dictionaries · interface and field mapping · state models for anything with a lifecycle
**Specification:** functional specification to field level (screens, validations, messages, roles) · use cases with main, alternate and exception flows
**Commercial:** five-year financial models: market, revenue build-up, cost structure, headcount, cash flow, sensitivity
**Documents:** BRD, SRS, FRD and financial case issued as a versioned set with document control, change log and approval blocks
**Build:** HTML, CSS and JavaScript; offline-first web apps; SQL and Supabase

---

## Contact

LinkedIn: [mahmoud-omar-5aa001162](https://www.linkedin.com/in/mahmoud-omar-5aa001162) · mhmodom81@gmail.com · Beni Suef, Egypt
