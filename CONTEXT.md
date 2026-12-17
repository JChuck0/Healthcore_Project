# HealthCore — Company Context

Single source of truth for the business domain. Every service, UI, agent and prompt in this repository uses the facts, names and constraints defined here. When this file and a component disagree, this file wins, and the disagreement is a bug to fix.

---

## Company at a glance

| Fact | Value |
|---|---|
| Founded | 2011, Austin, Texas |
| Clinics | 12: 9 in the US (Texas, Florida, Georgia) and 3 in the UK (London, Manchester) |
| Services | Primary care, specialist consultations, chronic disease management, preventive health |
| Employees | ~200 (~120 clinical staff) |
| Annual revenue | ~$28M |
| Brand promise | Same-day bookings, extended hours, bilingual staff in US markets |

## Countries, currencies and regulation

| Country | Code in data | Currency | Patient data regulation | Vendor agreement required |
|---|---|---|---|---|
| United States | `USA` | `USD` | HIPAA | BAA (Business Associate Agreement) |
| United Kingdom | `UK` | `GBP` | UK GDPR | DPA (Data Processing Agreement) |

A record's currency must always match its country.

## Organisation

| Area | Lead | Main pain points |
|---|---|---|
| Executive leadership | Dr. Sandra Okonkwo, CEO | No unified, real-time view of the business |
| Clinical operations | Dr. Marcus Reid | Two EHR platforms that do not interoperate; 35 min/day of documentation per clinician |
| Patient experience and access | Priya Nair (London) | 22% no-show rate; phone and front-desk booking only |
| Revenue cycle and billing | Tom Callahan | 14% claims denial rate in the US; no unified US/UK view |
| Compliance and data governance | Claire Whitfield, CCO | Two legal frameworks; incomplete audit trails; manual data requests |
| People and workforce | Diane Foster, VP of People | 47 days to fill a clinical role; CME hours tracked in a spreadsheet |
| Technology | James Osei, CTO (6 people, Austin) | Legacy patchwork, no shared data layer, no telemetry |

## Current systems

- Two EHR platforms: one for the US clinics, one for the UK clinics. They do not share data.
- A US billing platform and a UK billing spreadsheet.
- Phone-based scheduling in the US and manual diaries in the UK.
- No central logging, monitoring or shared data layer.

## Non-negotiable constraints

1. **Patient identifiers (e.g. `patient_id`) are PHI.** They never appear in logs, error messages, exports or any output that does not strictly require them.
2. **No PHI is sent to external AI services.** Development and testing use synthetic data.
3. **Auditability first.** Records that may be needed in an audit are deactivated (for example, suppliers are *suspended*), never deleted.
4. **Stock can never go negative.** A consumption that would leave negative stock is rejected.
5. **Timestamps are stored in UTC with timezone information.** Clinics operate across US and UK timezones.
6. **Every system that handles patient data is evaluated against both HIPAA and UK GDPR** before it goes live.

## Domain vocabulary

Field names are in English across all systems.

| Term | Meaning |
|---|---|
| `clinic_id` | Clinic code with the form `US-TX-01`: country, region, number |
| Incident | A complaint or issue reported by a patient (category, status, satisfaction score) |
| Medical supply | A consumable used in clinics (gloves, masks, dressings, rapid tests…), with quantity and unit |
| Supplier | An external vendor, with country, categories, monthly rate, currency, status and compliance agreement |
| BAA / DPA | The data protection agreements a vendor must sign in the US / UK |
| CME | Continuing Medical Education hours that clinicians must log to keep their licences |
| No-show | A booked appointment the patient did not attend |
| Denial | An insurance claim rejected by the payer |

## Domain reference data

Detailed reference data for each domain (validation rules, valid categories, seed records) lives with the component that owns it, in its README or in `docs/`.
