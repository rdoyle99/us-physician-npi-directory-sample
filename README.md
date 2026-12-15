# US Physician & Clinician NPI-to-Email Directory — Masked Schema Samples (2026)

Open 30-column masked schema samples (`samples/*-sample.csv`) and aggregate National Provider Identifier (NPI) counts across **56 US medical specialties** (**1,617,149 distinct Medicare-enrolled clinicians**, 1 row per 10-digit Type-1 NPI from the federal CMS Doctors and Clinicians file dated `2026-10-30`, joined with **140,037 SMTP-verified clinician practice emails** across **41 enriched specialties**).

> **Privacy & Masking Note:** Every sample CSV in `samples/` masks the local part and host of email cells (`f•••••@•••••.com`) while preserving real 10-digit CMS NPIs, practice names, `org_pac_id` group identifiers, `practice_domain`, `email_status=ok`, and verification timestamps so data engineers can test joins on `npi` before purchasing. Zero unmasked clinician email addresses appear anywhere in this repository.

## Direct Access, Hubs & Developer Endpoints

- **NPI-to-Email Join Guide & Full Archive**: [https://doctor-email-list.com/npi-to-email](https://doctor-email-list.com/npi-to-email)
- **Doctors & Clinicians Directory (56 Specialties)**: [https://doctor-email-list.com/doctors-email-list](https://doctor-email-list.com/doctors-email-list)
- **MD & DO Physicians Directory**: [https://doctor-email-list.com/physicians-email-list](https://doctor-email-list.com/physicians-email-list)
- **Surgical Specialties Directory**: [https://doctor-email-list.com/surgeons-email-list](https://doctor-email-list.com/surgeons-email-list)
- **Chiropractors Directory**: [https://doctor-email-list.com/chiropractors-email-list](https://doctor-email-list.com/chiropractors-email-list)
- **30-Column CSV Schema & Non-PHI Procurement Sheet**: [https://doctor-email-list.com/procurement](https://doctor-email-list.com/procurement)
- **353-Code NUCC Healthcare Provider Taxonomy Crosswalk**: [https://doctor-email-list.com/taxonomy](https://doctor-email-list.com/taxonomy)
- **Free Live NPPES NPI & PECOS Lookups**: [NPI Lookup](https://doctor-email-list.com/npi-lookup) · [PECOS Medicare Lookup](https://doctor-email-list.com/pecos-lookup)
- **Zero-Auth Remote MCP Server (Claude, ChatGPT, Cursor, Codex)**: `https://doctor-email-list.com/api/mcp` ([setup docs](https://doctor-email-list.com/mcp))

## Self-Serve Licensing & Monthly New-NPI Feed

- **Single-State Specialty Cut**: **$95** one-time CSV
- **National Specialty CSV**: **$295** one-time CSV, or **$245 today + $49/mo** starting in 30 days (monthly New-NPI & verified-email refresh drops, cancel anytime)
- **All-56 Specialties Database (140,037 verified emails)**: **$1,495** one-time archive, or **$1,295 today + $149/mo** starting in 30 days
- **Deliverability SLA**: If more than 5% of verified emails hard-bounce on first send within 30 days, send the bounce report to `hello@doctor-email-list.com` for a full refund.

## All 41 Enriched Specialties (140,037 SMTP-Verified Practice Emails)

| # | Specialty Dataset | Distinct CMS NPIs | SMTP-Verified Emails | 10-Row Masked Sample CSV |
|---:|---|---:|---:|---|
| 1 | [Nurse Practitioner Email List](https://doctor-email-list.com/nurse-practitioner-email-list) | 286,770 | 29,801 | [`samples/nurse-practitioner-sample.csv`](samples/nurse-practitioner-sample.csv) |
| 2 | [Physician Assistant Email List](https://doctor-email-list.com/physician-assistant-email-list) | 140,206 | 15,154 | [`samples/physician-assistant-sample.csv`](samples/physician-assistant-sample.csv) |
| 3 | [Physical Therapist Email List](https://doctor-email-list.com/physical-therapist-email-list) | 97,420 | 11,286 | [`samples/physical-therapist-sample.csv`](samples/physical-therapist-sample.csv) |
| 4 | [Internal Medicine Physician Email List](https://doctor-email-list.com/internal-medicine-email-list) | 107,230 | 10,505 | [`samples/internal-medicine-sample.csv`](samples/internal-medicine-sample.csv) |
| 5 | [Family Physician Email List](https://doctor-email-list.com/family-physician-email-list) | 98,808 | 9,197 | [`samples/family-physician-sample.csv`](samples/family-physician-sample.csv) |
| 6 | [CRNA Email List](https://doctor-email-list.com/crna-email-list) | 58,803 | 5,542 | [`samples/crna-sample.csv`](samples/crna-sample.csv) |
| 7 | [Anesthesiologist Email List](https://doctor-email-list.com/anesthesiologist-email-list) | 45,850 | 4,508 | [`samples/anesthesiologist-sample.csv`](samples/anesthesiologist-sample.csv) |
| 8 | [OB/GYN Email List](https://doctor-email-list.com/obgyn-email-list) | 34,867 | 4,142 | [`samples/obgyn-sample.csv`](samples/obgyn-sample.csv) |
| 9 | [Radiologist Email List](https://doctor-email-list.com/radiologist-email-list) | 38,313 | 3,969 | [`samples/radiologist-sample.csv`](samples/radiologist-sample.csv) |
| 10 | [Cardiologist Email List](https://doctor-email-list.com/cardiologist-email-list) | 30,199 | 3,773 | [`samples/cardiologist-sample.csv`](samples/cardiologist-sample.csv) |
| 11 | [Emergency Physician Email List](https://doctor-email-list.com/emergency-physician-email-list) | 46,657 | 3,347 | [`samples/emergency-physician-sample.csv`](samples/emergency-physician-sample.csv) |
| 12 | [Orthopedic Surgeon Email List](https://doctor-email-list.com/orthopedic-surgeon-email-list) | 25,354 | 3,261 | [`samples/orthopedic-surgeon-sample.csv`](samples/orthopedic-surgeon-sample.csv) |
| 13 | [Psychiatrist Email List](https://doctor-email-list.com/psychiatrist-email-list) | 28,988 | 3,018 | [`samples/psychiatrist-sample.csv`](samples/psychiatrist-sample.csv) |
| 14 | [Hospitalist Email List](https://doctor-email-list.com/hospitalist-email-list) | 24,559 | 2,592 | [`samples/hospitalist-sample.csv`](samples/hospitalist-sample.csv) |
| 15 | [General Surgeon Email List](https://doctor-email-list.com/general-surgeon-email-list) | 23,823 | 2,287 | [`samples/general-surgeon-sample.csv`](samples/general-surgeon-sample.csv) |
| 16 | [Dermatologist Email List](https://doctor-email-list.com/dermatologist-email-list) | 13,757 | 2,046 | [`samples/dermatologist-sample.csv`](samples/dermatologist-sample.csv) |
| 17 | [Neurologist Email List](https://doctor-email-list.com/neurologist-email-list) | 19,061 | 2,029 | [`samples/neurologist-sample.csv`](samples/neurologist-sample.csv) |
| 18 | [Oncologist Email List](https://doctor-email-list.com/oncologist-email-list) | 17,346 | 1,968 | [`samples/oncologist-sample.csv`](samples/oncologist-sample.csv) |
| 19 | [Ophthalmologist Email List](https://doctor-email-list.com/ophthalmologist-email-list) | 18,442 | 1,903 | [`samples/ophthalmologist-sample.csv`](samples/ophthalmologist-sample.csv) |
| 20 | [Optometrist Email List](https://doctor-email-list.com/optometrist-email-list) | 37,420 | 1,890 | [`samples/optometrist-sample.csv`](samples/optometrist-sample.csv) |
| 21 | [Gastroenterologist Email List](https://doctor-email-list.com/gastroenterologist-email-list) | 16,187 | 1,655 | [`samples/gastroenterologist-sample.csv`](samples/gastroenterologist-sample.csv) |
| 22 | [Clinical Psychologist Email List](https://doctor-email-list.com/clinical-psychologist-email-list) | 28,385 | 1,585 | [`samples/clinical-psychologist-sample.csv`](samples/clinical-psychologist-sample.csv) |
| 23 | [Nephrologist Email List](https://doctor-email-list.com/nephrologist-email-list) | 10,186 | 1,518 | [`samples/nephrologist-sample.csv`](samples/nephrologist-sample.csv) |
| 24 | [Podiatrist Email List](https://doctor-email-list.com/podiatrist-email-list) | 16,197 | 1,301 | [`samples/podiatrist-sample.csv`](samples/podiatrist-sample.csv) |
| 25 | [Pulmonologist Email List](https://doctor-email-list.com/pulmonologist-email-list) | 11,888 | 1,264 | [`samples/pulmonologist-sample.csv`](samples/pulmonologist-sample.csv) |
| 26 | [ENT (Otolaryngologist) Email List](https://doctor-email-list.com/ent-email-list) | 10,086 | 1,225 | [`samples/ent-sample.csv`](samples/ent-sample.csv) |
| 27 | [Urologist Email List](https://doctor-email-list.com/urologist-email-list) | 10,402 | 1,201 | [`samples/urologist-sample.csv`](samples/urologist-sample.csv) |
| 28 | [Pediatrician Email List](https://doctor-email-list.com/pediatrician-email-list) | 12,735 | 984 | [`samples/pediatrician-sample.csv`](samples/pediatrician-sample.csv) |
| 29 | [Physiatrist Email List](https://doctor-email-list.com/physiatrist-email-list) | 9,466 | 839 | [`samples/physiatrist-sample.csv`](samples/physiatrist-sample.csv) |
| 30 | [Endocrinologist Email List](https://doctor-email-list.com/endocrinologist-email-list) | 7,328 | 734 | [`samples/endocrinologist-sample.csv`](samples/endocrinologist-sample.csv) |
| 31 | [Infectious Disease Physician Email List](https://doctor-email-list.com/infectious-disease-physician-email-list) | 7,310 | 706 | [`samples/infectious-disease-physician-sample.csv`](samples/infectious-disease-physician-sample.csv) |
| 32 | [Rheumatologist Email List](https://doctor-email-list.com/rheumatologist-email-list) | 5,577 | 646 | [`samples/rheumatologist-sample.csv`](samples/rheumatologist-sample.csv) |
| 33 | [Neurosurgeon Email List](https://doctor-email-list.com/neurosurgeon-email-list) | 5,837 | 613 | [`samples/neurosurgeon-sample.csv`](samples/neurosurgeon-sample.csv) |
| 34 | [Chiropractor Email List](https://doctor-email-list.com/chiropractor-email-list) | 40,041 | 590 | [`samples/chiropractor-sample.csv`](samples/chiropractor-sample.csv) |
| 35 | [Radiation Oncologist Email List](https://doctor-email-list.com/radiation-oncologist-email-list) | 5,447 | 555 | [`samples/radiation-oncologist-sample.csv`](samples/radiation-oncologist-sample.csv) |
| 36 | [Pain Management Physician Email List](https://doctor-email-list.com/pain-management-physician-email-list) | 4,642 | 497 | [`samples/pain-management-physician-sample.csv`](samples/pain-management-physician-sample.csv) |
| 37 | [Plastic Surgeon Email List](https://doctor-email-list.com/plastic-surgeon-email-list) | 4,770 | 495 | [`samples/plastic-surgeon-sample.csv`](samples/plastic-surgeon-sample.csv) |
| 38 | [Cardiothoracic Surgeon Email List](https://doctor-email-list.com/cardiothoracic-surgeon-email-list) | 4,197 | 431 | [`samples/cardiothoracic-surgeon-sample.csv`](samples/cardiothoracic-surgeon-sample.csv) |
| 39 | [Vascular Surgeon Email List](https://doctor-email-list.com/vascular-surgeon-email-list) | 4,268 | 430 | [`samples/vascular-surgeon-sample.csv`](samples/vascular-surgeon-sample.csv) |
| 40 | [Allergist Email List](https://doctor-email-list.com/allergist-email-list) | 3,619 | 338 | [`samples/allergist-sample.csv`](samples/allergist-sample.csv) |
| 41 | [Dentist Email List](https://doctor-email-list.com/dentist-email-list) | 3,431 | 212 | [`samples/dentist-sample.csv`](samples/dentist-sample.csv) |

## Additional 15 CMS NPI Roster Specialties (24-Hour On-Demand Email Build)

| Specialty Dataset | Distinct CMS NPIs | Email Enrichment |
|---|---:|---|
| [Clinical Social Worker Email List](https://doctor-email-list.com/clinical-social-worker-email-list) | 72,529 | On-demand (24h build) |
| [Mental Health Counselor Email List](https://doctor-email-list.com/mental-health-counselor-email-list) | 53,162 | On-demand (24h build) |
| [Occupational Therapist Email List](https://doctor-email-list.com/occupational-therapist-email-list) | 17,916 | On-demand (24h build) |
| [Pathologist Email List](https://doctor-email-list.com/pathologist-email-list) | 13,213 | On-demand (24h build) |
| [Audiologist Email List](https://doctor-email-list.com/audiologist-email-list) | 9,308 | On-demand (24h build) |
| [Speech-Language Pathologist Email List](https://doctor-email-list.com/speech-pathologist-email-list) | 8,631 | On-demand (24h build) |
| [Registered Dietitian Email List](https://doctor-email-list.com/dietitian-email-list) | 6,971 | On-demand (24h build) |
| [Critical Care Physician Email List](https://doctor-email-list.com/critical-care-physician-email-list) | 6,313 | On-demand (24h build) |
| [Certified Nurse Midwife Email List](https://doctor-email-list.com/nurse-midwife-email-list) | 5,672 | On-demand (24h build) |
| [General Practitioner Email List](https://doctor-email-list.com/general-practitioner-email-list) | 5,360 | On-demand (24h build) |
| [Sports Medicine Physician Email List](https://doctor-email-list.com/sports-medicine-physician-email-list) | 2,413 | On-demand (24h build) |
| [Hospice and Palliative Care Physician Email List](https://doctor-email-list.com/palliative-care-physician-email-list) | 2,313 | On-demand (24h build) |
| [Geriatrician Email List](https://doctor-email-list.com/geriatrician-email-list) | 2,050 | On-demand (24h build) |
| [Colorectal Surgeon Email List](https://doctor-email-list.com/colorectal-surgeon-email-list) | 1,873 | On-demand (24h build) |
| [Sleep Medicine Physician Email List](https://doctor-email-list.com/sleep-medicine-physician-email-list) | 1,142 | On-demand (24h build) |

## 30-Column CSV Schema (Keyed by 10-Digit `npi`)

```text
npi,first_name,middle_name,last_name,suffix,credential,gender,primary_specialty,
secondary_specialties,facility_name,org_pac_id,org_size,address_1,address_2,city,
state,zip,phone,med_school,grad_year,telehealth,accepts_medicare_assignment,
location_count,states_practicing,org_count,email,email_source,email_status,
email_verified_at,practice_domain
```

Quick join example in DuckDB / SQL:

```sql
SELECT
  s.npi,
  s.first_name,
  s.last_name,
  s.credential,
  s.primary_specialty,
  s.facility_name,
  s.state,
  s.practice_domain,
  s.email_status
FROM read_csv_auto('samples/nurse-practitioner-sample.csv') AS s
WHERE s.email_status = 'ok';
```

## Related Open Aggregate Workforce Repo

For state-by-state MD/DO per-capita supply, APP ratios, and 353-code NUCC taxonomy crosswalk tables, see [github.com/rdoyle99/us-physicians-by-specialty](https://github.com/rdoyle99/us-physicians-by-specialty).

## License & Citation

Published under **CC BY 4.0** by [Doctor Email List](https://doctor-email-list.com). Cite `https://doctor-email-list.com/npi-to-email` (see `CITATION.cff`).
