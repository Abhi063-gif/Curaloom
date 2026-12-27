# CareBridge product architecture and growth roadmap

## Product thesis
CareBridge should become a connected healthcare access and continuity platform, not only a directory and not another isolated hospital information system. It has two distinct products:

- **Discover / Public:** provider discovery, quality and experience signals, slot booking, patient wallet, family profiles, payments and care navigation.
- **Network / Private:** hospital-chain operations, staff and branch management, scheduling, patient administration, clinical workflows, referrals, billing, diagnostics and inventory.

The products can share service interfaces, but must not share unrestricted access to private records. A patient-controlled consent and exchange layer sits between them.

## Product capabilities to build progressively

### Patient / public
1. Patient and family profiles with identity proofing appropriate to the workflow.
2. Doctor, hospital, clinic, diagnostic-centre and pharmacy discovery with verified registry attributes.
3. Search by speciality, language, accessibility needs, location, fee band, availability and care mode.
4. Atomic appointment booking, waitlists, cancellation, rescheduling, check-in, reminders and visit history.
5. Personal health wallet: import, upload, classify, search, view and export documents; family/dependent permissions; retention and deletion controls.
6. Consent dashboard: explicit purpose, record type, recipient, duration, audit trail and revocation.
7. Estimates, bills, insurance information and claims status, with clear distinctions between estimates and final charges.
8. Teleconsultation, diagnostics booking, home sample collection and medicine fulfilment only through appropriately licensed/verified partners.
9. Multilingual and low-bandwidth design, assisted booking and accessibility.

### Hospital / enterprise
1. Multi-tenant organisations: single facility, chain, regional group or city network.
2. Facility, professional and service catalogue with credential/provenance checks.
3. Rosters, schedules, slot inventory, capacity rules, queue management and resource calendars.
4. Patient identity matching and registration, duplicate resolution and family/dependent relationships.
5. Encounter records, e-prescriptions, lab/imaging results, discharge summaries and clinical document lifecycle.
6. Admissions, bed management, theatre/diagnostic resource scheduling and discharge planning.
7. Referrals and transfers across branches with status tracking and authorised clinical summaries.
8. Billing, pre-authorisation, claims, package estimates, refunds and reconciliation.
9. Pharmacy/consumables inventory, lot/expiry traceability, reorder and stock transfer.
10. Role- and purpose-based access, emergency access controls, audit review, break-glass monitoring and configurable retention.

## India interoperability strategy

Treat ABDM as the interoperability and trust foundation to integrate with, not an identity system to recreate. Assess the relevant onboarding and operating roles before building production interfaces:

- ABHA for health identity and record linking through official APIs and user journeys.
- HPR and HFR for professional and facility identity/discovery, with verification status and source provenance.
- HIP/HIU/HRP/PHR roles where CareBridge or its hospital customers create, exchange, store or consume records.
- HIE-CM consent artefacts and lifecycle for record exchange, including denial, expiry and revocation.
- UHI for interoperable provider/service discovery and appointment booking as the network's supported use cases expand.
- FHIR-based ABDM profiles and appropriate clinical terminologies for structured records; validate against current ABDM specifications and sandbox tests.
- NHCX for claims workflows where applicable and after participation requirements are met.

Do not state or imply that the prototype is ABDM-compliant, UHI-enabled or connected to ABHA. It is only designed to make a future integration practical.

## Technical architecture

A production system should use independently deployable services behind an API gateway:

- Identity, authentication, account recovery and organisation directory.
- Provider/facility registry and search index.
- Scheduling and a transactional booking service with slot locks, idempotency keys, time-zone handling, cancellation rules and reconciliation.
- Patient profile and family/dependent relationship service.
- Clinical record service with structured FHIR resources and source document references.
- Encrypted object storage for documents, malware scanning, content validation, versioning, retention and patient export.
- Consent orchestration and policy enforcement service, integrated to HIE-CM as appropriate.
- Referrals and care coordination service.
- Payments, billing and claims adapters with no storage of raw payment credentials.
- Notification service with consent and channel preferences.
- Security audit pipeline, SIEM monitoring, key management, backup/recovery and tenant isolation.

Use separate public read models for provider discovery and ratings. Keep public reviews separate from clinical quality measures. Sponsorship must be visibly disclosed and must not alter clinical data, verification status or organic ranking rules.

## Data safety principles

- The hospital is authoritative for records it creates; the patient wallet helps the patient access and organise them. Do not silently rewrite the originating clinical record.
- A record request is not permission. Enforce patient approval or another valid legal basis where applicable, purpose limitation, minimum necessary data, duration and revocation.
- Do not treat ABHA as a password, login authenticator or proof of clinical consent by itself.
- Keep public profile, ratings, booking metadata and clinical health data in separate data domains with separate permissions.
- Do not sell patient-level health data or use it for targeted advertising. Never allow provider payment to change patient ratings.
- AI can help organise records, prepare visit summaries or navigate services only with clear provenance, uncertainty and human review. Do not present generative output as diagnosis or treatment advice.

## Delivery roadmap

**Phase 0 — Discovery and validation:** interview hospital owners, front-desk teams, clinicians, medical-records staff, patients, caregivers and diagnostic partners; map current workflows and integration constraints.

**Phase 1 — Trusted booking pilot:** provider onboarding, schedule management, atomic slot reservation, confirmations, waitlist, cancellation, rescheduling and branch operations for one hospital chain in one city.

**Phase 2 — Patient health wallet:** document storage, categorisation, family profiles, import/export, search, sharing requests, explicit approval, expiry and revoke; begin ABDM sandbox integration.

**Phase 3 — Hospital workflow and ABDM:** patient registration, encounters, FHIR mapping, HPR/HFR integration, HIE-CM workflows, audit and conformance testing.

**Phase 4 — Network expansion:** diagnostics, teleconsultation, pharmacy, insurance/claims, multilingual workflows, city-level provider network and UHI participation where supported.

**Phase 5 — Intelligence and scale:** de-identified operational capacity insights, no-show prediction and scheduling recommendations; clinical AI only after clinical governance, safety validation and regulatory review.

## Suggested pilot success metrics

- Search-to-slot-view conversion and slot-to-confirmed-booking conversion.
- Booking completion, cancellation and no-show rates.
- Median time to find and book an appointment.
- Duplicate booking and double-booking rate (target zero in production).
- Doctor schedule utilisation and patient wait time.
- Record retrieval success, consent completion and revocation propagation time.
- Document upload success, retrieval latency and patient-controlled export completion.
- Hospital staff time saved per booking/referral and patient time saved per registration.
- Review moderation turnaround and proportion of reviews tied to verified visits.
- Security incidents, inappropriate access and overdue access reviews (target zero unresolved critical events).

## Regulatory and standards planning

The Digital Personal Data Protection Rules, 2025 were notified on 13 November 2025 with staggered commencement. The project should map each relevant provision to its actual commencement date and obtain Indian privacy and healthcare counsel before pilot deployment. Other obligations may arise from clinical establishment rules, professional regulation, medical-device/telemedicine requirements, cybersecurity requirements, state rules, payment regulation and contracts depending on the services actually provided.
