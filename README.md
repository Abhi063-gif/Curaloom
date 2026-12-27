# CareBridge v3 — Connected Healthcare Ecosystem Demo

This package extends the separate CareBridge products with a patient-facing appointment marketplace and personal health wallet, plus hospital-side slot publishing and patient-approved record-access requests.

## Product blueprint

See `PRODUCT_ARCHITECTURE.md` for the product thesis, India interoperability strategy, recommended production architecture, privacy principles, rollout phases and pilot metrics.

## Applications

### CareBridge Network — Hospital chain (`Hospital_Chain/index.html`)
- Existing hospital-chain operating modules: patient directory, appointments, admissions and beds, clinicians, referrals, branches, finance, pharmacy/inventory, insights and governance.
- New doctor availability and appointment inventory desk: publish dated slots by doctor, branch, service mode, duration and consultation fee.
- Shared booking queue: public bookings appear in the hospital's slot desk, where staff can check in, complete or cancel a booking. Cancellation releases the slot in the demo inventory.
- Patient record exchange: create a scoped request for a patient, care purpose, document category and access duration. The public patient wallet must approve before shared-document metadata appears.

### CareBridge Discover — Public app (`Public_Preview/index.html`)
- Existing doctor and hospital discovery, reviews, saved providers, comparison and indicative cost guide.
- Appointment marketplace: choose a provider, date and available slot; enter patient details; confirm, cancel or reschedule.
- My Visits: patient-specific appointment history and lifecycle.
- Health Wallet: upload PDF/JPG/PNG documents, classify them, store file bytes in browser IndexedDB, download or delete them.
- Consent inbox: patients can approve or deny a hospital's request for a defined record category, purpose and period; active shares can be revoked.
- ABHA/ABDM integration information panel; no real ABHA account or identifier is collected.

## Best way to run both together (important)

For the demo booking and consent workflows to be shared between the separate pages, open the package through a single local web origin rather than opening each file using `file://`.

**Windows:** double-click `run_localhost.bat`, then open `http://localhost:8000` in your browser.

**macOS / Linux:** from this folder run `./run_localhost.sh` (or `python3 -m http.server 8000`) and open `http://localhost:8000`.

The root `index.html` is the chooser. Both applications then share browser localStorage and the public wallet's IndexedDB under the same origin. Do not expose the local server to the internet.

## India-specific product direction

The architecture is designed to pursue, not claim, interoperability with India's digital health ecosystem:
- ABHA should be used through official ABDM onboarding and APIs; it is not a substitute for user authentication.
- HPR/HFR can support professional/facility discovery and verification, subject to the applicable integration processes.
- UHI is a strategic path for interoperable healthcare-service discovery and bookings; this prototype uses a local slot inventory, not a UHI connection.
- For longitudinal health records, assess the ABDM HIP/HIU/HRP/PHR roles, HIE-CM consent artefacts, revocation and ABDM Health Data Management requirements. The prototype's approval buttons are only a user-flow illustration.
- Use FHIR-based ABDM profiles and terminology standards where applicable, after conformance testing and clinical mapping.
- DPDP Rules 2025 were notified on 13 November 2025 with phased commencement. Product teams should map each provision and commencement date with Indian privacy counsel rather than assume all obligations began simultaneously.

## Demo data and limitations

All providers, patients, appointments, slot schedules, reviews, documents and operational data are fictional. Do not upload real patient records or personal/health information. Browser-side files are not encrypted by this demo, and this is not a secure personal health record locker. Slot data is illustrative, not live availability. No real appointment is sent to a hospital.

There is no production backend, authentication, identity proofing, role/tenant enforcement, server-side double-book prevention, secure document encryption, key management, cloud backup, audit retention, ABDM/UHI APIs, real consent artefact, HFR/HPR verification, EHR integration, e-prescription signing, payment, insurer or NHCX integration.

## Production architecture recommendation

Build independent services behind a secure API gateway: identity and organisation directory; provider/facility registry; schedule and atomic booking engine; appointment notifications; patient profile; document metadata and encrypted object storage; consent orchestration and revocation; FHIR interoperability gateway; clinical record service; billing/claims adapter; audit/security monitoring. Keep each hospital tenant isolated, use least-privilege branch and role access, and use a separate patient-controlled sharing service. Use ABDM/UHI integrations only after formal onboarding and conformance.

Before a live pilot: conduct hospital workflow discovery, threat modelling, privacy impact assessment, clinical safety review, penetration testing, backup/restore drills, disaster recovery planning, legal review and staff training.
