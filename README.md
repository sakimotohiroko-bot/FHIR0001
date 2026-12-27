# VisitReady | SMART on FHIR Patient App

**Application:** https://sakimotohiroko-bot.github.io/FHIR0001/index.html  
**Repository:** https://github.com/sakimotohiroko-bot/FHIR0001  
**Launch mode:** Patient standalone SMART launch  
**Environment:** SMART Health IT R4 synthetic-data sandbox  
**Status:** Educational demonstration only; not a clinical product.

## Quick start and launch configuration

| Item | Value |
|---|---|
| App entry point | [VisitReady](https://sakimotohiroko-bot.github.io/FHIR0001/index.html) |
| Authorization entry point | [launch.html](https://sakimotohiroko-bot.github.io/FHIR0001/launch.html), opened from Sign in |
| Sandbox | SMART Health IT R4 synthetic patient sandbox |
| Launch mode | Patient standalone; sandbox launch option `3` |
| Reviewer setup | No separate launcher configuration or client secret required for the embedded demo settings |
| Demonstration patient | **Abdul Koepp** (synthetic) |
| Success check | My Profile, My Health Summary and My Visits are visible |

## How to launch (reviewer instructions)

1. Open the [VisitReady application](https://sakimotohiroko-bot.github.io/FHIR0001/index.html) over HTTPS. Do not open a downloaded `index.html` through `file://`.
2. Click **Sign in with SMART sandbox** to open `launch.html`.
3. The SMART Health IT R4 sandbox displays the patient login/selection screen.
4. Select **Abdul Koepp**, or another synthetic patient, and complete the sandbox authorization prompts.
5. The browser returns to `index.html`. Review **A. My Profile**, **B. My Health Summary** and **C. My Visits**. Select Body Weight, BMI or Blood Pressure under Health Trends.
6. Optionally click **Create health link and QR code**, open the recipient viewer and verify that the synthetic information is accessible. This depends on the availability of the external demo services.

**Troubleshooting:** If a redirect points to `file://`, restart from the deployed HTTPS application URL. A missing or inaccessible resource may produce an unavailable/no-records message. Synthetic patients have different records.

## Requirement 1: Working app and clear purpose

**Goal:** VisitReady helps patients understand available health information and prepare for medical appointments by presenting a personalized profile, health summary, trends and visits in one place. The intended use case is patient-facing, with particular interest in Ontario; the prototype is connected only to a synthetic US-hosted sandbox, not Ontario Health or OHIP production systems.

The app extends a basic patient summary with insurance information when available, active conditions, medication record comparison, allergy reactions, selectable health trends, past visits, upcoming appointments, patient-friendly visit labels and an optional SMART Health Link sharing workflow. It is not authorized for clinical use.

## Requirement 2: FHIR data retrieval and use

After SMART sign-in, `FHIR.oauth2.ready()` provides an authorized client. `loadSummary(client)` identifies the patient through `client.patient.id` and coordinates requests; `client.patient.read()` reads the Patient resource. `query(client, type, id)` sends patient-scoped GET searches such as `Condition?patient={id}&_count=100`, following up to five pages where supported. `resolveOrganizations()` attempts to resolve facility references, and `showSummary()` renders the results.

| FHIR R4 Resource | Purpose |
|---|---|
| `Patient` | Name, date of birth, recorded gender |
| `Coverage` | Available insurance information; OHIP is not inferred |
| `Condition` | Active conditions |
| `MedicationRequest` | Active prescription records and dosage |
| `MedicationStatement` | Active reported medication-use records |
| `AllergyIntolerance` | Allergens and recorded reactions |
| `Observation` | Weight, BMI and blood pressure trends |
| `Encounter` | Past visits, visit types and recorded reasons |
| `Appointment` | Upcoming non-cancelled appointments |
| `Immunization` | Used in the optional shared summary, not the dashboard |
| `Organization` | Facility names referenced by Encounters, if accessible |

Resources are associated with the selected patient. `Encounter.serviceProvider.reference` may identify an Organization. Health Trends uses LOINC codes: weight `29463-7`, BMI `39156-5`, blood pressure panel `85354-9`, systolic `8480-6` and diastolic `8462-4`. The chart displays **up to 10 actual plotted values**, or up to five paired dates for blood pressure, with dates formatted `DD-MMM-YYYY`. No measurements are invented or interpolated. Available records and permissions vary by synthetic patient.

## Requirement 3: SMART workflow and settings

| SMART component | VisitReady implementation |
|---|---|
| Launch type | Patient standalone; `launchOptions` starts with `3`, rather than an EHR-in-context launch |
| FHIR server base URL (`iss`) | `sandboxIss` is constructed from `https://launch.smarthealthit.org/v/r4/sim/`, encoded `launchOptions` and `/fhir` |
| Client ID | `my_web_app`, a public identifier rather than a client secret |
| Scopes | `launch/patient openid fhirUser` and read-only patient scopes for Patient, AllergyIntolerance, Condition, MedicationRequest, MedicationStatement, Immunization, Observation, Coverage, Encounter and Appointment |
| Redirect URI | `index.html`, resolved to the GitHub Pages HTTPS application |
| Start authorization | `FHIR.oauth2.authorize()` in `launch.html` |
| Complete authorization | `FHIR.oauth2.ready()` in `index.html` |

After the patient authorizes VisitReady, the authorization server redirects the browser to `index.html` with an authorization code and state parameter. The SMART Client Library (`fhirclient.js`) handles the authorization response through `FHIR.oauth2.ready()`, including state validation and exchanging the authorization code for an access token. The library also manages PKCE (Proof Key for Code Exchange) to protect this exchange. The `openid` and `fhirUser` scopes support OpenID Connect (OIDC) authentication and user identification. Once authorization is complete, the app uses the authorized FHIR client to retrieve patient-specific resources without manually managing the access token. Granted scopes may be narrower than requested, so some resource requests can fail.

**Authorization sequence:** Open VisitReady → `launch.html` → authorization request → patient selection and authorization → redirect with code and state → SDK token exchange → patient-specific FHIR reads.

## Requirement 4: Accurate and understandable information

- The app distinguishes **missing or unavailable records** from confirmed negative findings. No returned AllergyIntolerance record does not mean the patient has no allergies.
- **Current Medications** includes active MedicationRequest and active MedicationStatement records, with columns for Medication, Dosage, Prescribed and Patient Reported.
- A matching pair is displayed in one row as **Prescribed** and **Patient reported**. A prescription-only row shows **No matching report found**; a reported-only row shows **No matching prescription found**.
- The comparison is conservative: coded medication identity, dose, route and timing must provide sufficient matching evidence. Missing or ambiguous details are kept separate.
- Coverage is displayed only if returned; active conditions are selected using clinical status. Visit History and Upcoming Appointments are separate, and past or cancelled appointments are not presented as upcoming.
- Trends use recorded Observation values and dates only. Visit types may have patient-friendly labels, but source FHIR values are preserved, including facility names.

FHIR data may be incomplete or outdated. For example, an active `MedicationRequest` indicates an active prescription but does not confirm that the patient is actually taking the medication. To address this limitation, VisitReady compares active `MedicationRequest` and `MedicationStatement` records using available medication codes, dosage, route, and timing information. Records are combined only when a reliable match can be established. Otherwise, they remain separate, with labels such as "No matching report found" or "No matching prescription found." These labels indicate that no matching record was found in the retrieved data, not that the medication was never prescribed or taken. VisitReady preserves the original FHIR data and does not independently verify current medication use or perform clinically validated medication reconciliation.

## Requirement 5: Responsible development

- **Synthetic data only:** The SMART Health IT R4 sandbox does not represent real patients. Do not enter or share real patient information.
- **Secret protection:** No passwords, client secrets or access tokens are committed to the repository. The public client uses the SDK to manage tokens at runtime. Avoid exposing tokens, browser storage or token-bearing URLs in recordings.
- **Limitations:** This is not connected to Ontario production systems. Some records may be missing, stale, inaccessible or incomplete. The chart supports selected LOINC-coded observations, and the interface does not provide medical advice.
- **Sharing risk:** The prototype uses public third-party demonstration infrastructure for encrypted SMART Health Link files. Anyone with a functioning link and decryption information may be able to access the shared synthetic data.

## Requirement 6: Kill the Clipboard (optional feature implemented)

The **Share My Health Summary** feature assembles an **IPS-style FHIR document Bundle** using Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization and Observation data. This is not a claim of validated IPS profile conformance. Coverage, Encounter, Appointment and MedicationStatement are not included in the current sharing Bundle. The dashboard's ten-point trend limit does not restrict the retrieved Observation resources included in the Bundle.

The app encrypts the Bundle in the browser using `jose`, uploads the encrypted JWE to the `api.vaxx.link` demo service, builds a SMART Health Link and displays a viewer link and QR code through QRCode.js. The recipient must successfully open and decrypt the shared information for the demonstration to be complete.

### SMART Health Link diagram step mapping

The following numbers refer to the **separate 12-step sharing diagram**, not the combined authentication diagram below.

| Diagram step | Action | VisitReady implementation |
|---|---|---|
| 1 | Open app / initiate sharing | Initial sign-in and later Create health link button are separate actions |
| 2–3 | FHIR requests and responses | `loadSummary()` and `query()` |
| 4 | Assemble IPS-style Bundle | `ipsBundle()` |
| 5–6 | Encrypt the Bundle into JWE | `createHealthLink()` and browser-side `jose` |
| 7–8 | Create SHL record and receive management credentials | HTTPS request to `api.vaxx.link` |
| 9–10 | Upload encrypted JWE and receive success response | SHL demo service |
| 11 | Build SHL payload | URL, key and label |
| 12 | Generate QR code | `drawQr()` and QRCode.js |

## Repository files

| File | Purpose |
|---|---|
| `launch.html` | Starts patient standalone SMART authorization |
| `index.html` | Handles authorization return, FHIR retrieval, dashboard and sharing |
| `README.md` | Reviewer instructions, technical workflow, requirements and limitations |

## Technical flow diagram

This combined diagram covers both authorization and sharing. **Its automatically numbered messages are not the same as steps 1–12 in the sharing-only diagram above.**

```mermaid
sequenceDiagram
  autonumber
  actor Patient
  participant Launch as launch.html
  participant Auth as SMART authorization server
  participant App as index.html
  participant FHIR as SMART Health IT R4 FHIR server
  participant SHL as api.vaxx.link
  Patient->>Launch: Start patient standalone sign-in
  Launch->>Auth: authorize() with scopes and PKCE
  Auth-->>Patient: Select synthetic patient and authorize
  Auth-->>App: Redirect with authorization code
  App->>Auth: ready() exchanges code for token
  Auth-->>App: Access token
  App->>FHIR: Patient read and patient-scoped searches
  FHIR-->>App: FHIR resources
  Patient->>App: Create health link
  App->>App: ipsBundle() and browser-side JWE encryption
  App->>SHL: Create record and upload encrypted JWE
  SHL-->>App: Sharing record and success
  App-->>Patient: SMART Health Link and QR code
```

## References

- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
