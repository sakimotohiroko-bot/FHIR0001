# VisitReady | SMART on FHIR Patient App

**Application:** https://sakimotohiroko-bot.github.io/FHIR0001/index.html  
**Repository:** https://github.com/sakimotohiroko-bot/FHIR0001  
**Launch mode:** Patient standalone SMART launch  
**Environment:** SMART Health IT R4 synthetic-data sandbox  
**Status:** Educational demonstration only, not a clinical product.

## Quick start and launch configuration

| Item | Value |
|---|---|
| App entry point | [VisitReady](https://sakimotohiroko-bot.github.io/FHIR0001/index.html) |
| Authorization entry point | [launch.html](https://sakimotohiroko-bot.github.io/FHIR0001/launch.html), opened by the app's Sign in button |
| Sandbox | SMART Health IT R4 synthetic patient sandbox |
| Launch mode | **Patient standalone**, sandbox launch option `3` |
| Reviewer setup | No client secret or separate launcher configuration needed for the embedded demo settings |
| Suggested demonstration patient | **Abdul Koepp** (synthetic) |
| Success check | My Profile, My Health Summary, and My Visits appear after sign-in |

## How to launch (reviewer instructions)

1. Open **https://sakimotohiroko-bot.github.io/FHIR0001/index.html** in a normal browser tab. Do **not** open a downloaded `index.html` using a `file://` URL.
2. Click **Sign in with SMART sandbox**. This opens the deployed `launch.html` at `https://sakimotohiroko-bot.github.io/FHIR0001/launch.html`.
3. The app starts a **patient standalone** SMART authorization flow against the **SMART Health IT R4 sandbox**. The sandbox presents a patient sign-in/selection screen.
4. Select **Abdul Koepp** (or another synthetic patient) and follow the sandbox authorization prompts. No real patient credentials or real health information are needed.
5. After authorization, the browser returns to the deployed `index.html`. The page should show **A. My Profile**, **B. My Health Summary**, and **C. My Visits**. Select Body Weight, BMI, or Blood Pressure in Health Trends to view available measurements.
6. Optionally click **Create health link and QR code**. For Requirement 6, verify that the recipient viewer can actually open the link and display the shared synthetic information. The external demo hosting/viewer services must be available.

**Public configuration in `launch.html`:** `clientId: "my_web_app"`; `redirectUri: "index.html"`; `iss` constructed from `https://launch.smarthealthit.org/v/r4/sim/` with patient-standalone launch options. No client secret is embedded. The requested scopes are listed in `launch.html`. The deployment origin must be used for the redirect URI; the sandbox's authorization settings and granted scopes control actual access.

**Troubleshooting:** If the authorization redirect shows `file:///.../index.html`, restart from the **GitHub Pages HTTPS URL** above, not from a downloaded file. If a resource is unavailable, the corresponding section may show an unavailable/no-records message. Sandbox patients differ in which records they contain.

## Requirement 1: Working app and clear purpose

**Goal:** VisitReady helps patients in Ontario understand their health information and prepare for medical appointments by presenting a personalized profile, health summary, trends, and visits in one view.

The app is a prototype using a **synthetic US-hosted SMART sandbox**, not a connection to Ontario Health or OHIP systems. Its intended future users are patients, but it is not currently authorized for use with Ontario patient records.

Compared with the starter summary view, VisitReady adds a compact dashboard layout, insurance display when available, active-condition filtering, active medication record comparison, allergy reactions, selectable trend charts, past visit history, upcoming-appointment filtering, and patient-friendly visit/facility labels. It retains an optional SMART Health Link/QR sharing workflow.

## Requirement 2: FHIR data retrieval and use

**Code-to-request map:** `FHIR.oauth2.ready()` supplies the authorized client; `loadSummary(client)` reads the selected patient's context and coordinates resource retrieval; `query(client, type, id)` sends patient-scoped GET searches such as `Condition?patient={id}&_count=100`. Requests may follow up to five pages where supported. `resolveOrganizations()` attempts to read referenced facilities. `showSummary()` renders the returned values.



After SMART sign-in, `index.html` calls `FHIR.oauth2.ready()` and uses the returned authorized client and `client.patient.id` to request the **current patient's** records. `client.patient.read()` retrieves the `Patient`; searches use `patient=<id>` and paginated requests where supported. The UI reads these FHIR R4 resources:

| Resource | Purpose |
|---|---|
| `Patient` | Name, birth date, recorded gender |
| `Coverage` | Available insurance information, without assuming OHIP |
| `Condition` | Active conditions |
| `MedicationRequest` | Prescribed medications and dosage instructions |
| `MedicationStatement` | Patient-reported medications |
| `AllergyIntolerance` | Allergens and recorded reactions |
| `Observation` | Weight, BMI, blood pressure measurements |
| `Encounter` | Past visits and visit types |
| `Appointment` | Upcoming non-cancelled appointments |
| `Immunization` | Included in the optional shared summary, not the main dashboard |
| `Organization` | Names of referenced facilities when the sandbox permits the lookup |

Resources are linked by the selected patient's context. `Encounter.serviceProvider.reference` may point to an `Organization` that the app attempts to resolve. Observations are selected using LOINC codes: weight `29463-7`, BMI `39156-5`, blood pressure panel `85354-9`, systolic `8480-6`, and diastolic `8462-4`. The chart shows **at most 10 plotted values**, not synthetic or interpolated points. For blood pressure, it retains up to five paired measurement dates (up to ten plotted values). It shows the displayed count and total values available from the retrieved responses. Dates are labeled `DD-MMM-YYYY` on the chart.

Data shown depend on the selected synthetic patient and what the sandbox actually returns. A response may be paginated or a resource may not be accessible.

## Requirement 3: SMART workflow and settings

| SMART component | Implementation and purpose |
|---|---|
| Launch type | Patient standalone (`launchOptions` begins with `3`); the patient is selected during sandbox sign-in, not passed by an EHR. |
| FHIR server base URL (`iss`) | `sandboxIss` is constructed from `https://launch.smarthealthit.org/v/r4/sim/` + encoded `launchOptions` + `/fhir`. |
| Client ID | `my_web_app`, a public application identifier, not a secret. |
| Scopes | `launch/patient openid fhirUser` plus read-only `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/MedicationStatement.read`, `patient/Immunization.read`, `patient/Observation.read`, `patient/Coverage.read`, `patient/Encounter.read`, and `patient/Appointment.read`. |
| Redirect URI | `index.html`, resolved to the deployed GitHub Pages app. |
| Start authorization | `FHIR.oauth2.authorize()` in `launch.html` requests authorization; the SDK handles discovery, state and PKCE. |
| Complete authorization | `FHIR.oauth2.ready()` in `index.html` handles the redirect and code-to-token exchange and returns an authorized client. |

**Flow:** Patient opens VisitReady → `launch.html` → sandbox patient login and authorization → `index.html?code=…&state=…` → token exchange → patient-specific FHIR reads.



- **Launch type:** Patient standalone launch. The user opens the deployed `index.html`, then `launch.html`. The sandbox selects/authenticates the patient. This is not an EHR-in-context launch.
- **FHIR server base URL (`iss`):** `launch.html` constructs the SMART Health IT R4 simulation FHIR URL from sandbox launch options. The SMART client uses the issuer's published authorization metadata/discovery to start the flow.
- **Client ID:** `my_web_app` identifies this public application to the sandbox. It is not a password, client secret, or access token.
- **Scopes:** `launch/patient` requests patient context; `openid` and `fhirUser` request identity context. `patient/<Resource>.read` scopes request read access for the named resource types (Patient, AllergyIntolerance, Condition, MedicationRequest, MedicationStatement, Immunization, Observation, Coverage, Encounter, Appointment). Actual granted scopes and server permissions may be narrower than requested. An Organization lookup may fail if not authorized.
- **Redirect URI:** `index.html`, resolved relative to the deployed app's HTTPS origin. It must be accepted by the sandbox/registered client configuration. It is where the authorization response returns.
- **Starting authorization:** `FHIR.oauth2.authorize({...})` in `launch.html` initiates the OAuth 2.0 authorization-code flow and redirects the browser to the sandbox authorization server.
- **Completing authorization:** `FHIR.oauth2.ready()` in `index.html` processes the redirect, supports the code-for-token exchange through the `fhirclient` SDK, and provides an authorized FHIR client. The app then calls `client.patient.read()` and `client.request(...)` with the selected patient ID. The SDK handles protocol details; application code does not manually place access tokens in URLs or source files.

**Sequence:** Open app → standalone launch → authorization request → patient selection/consent → redirect with authorization code → SDK exchanges code for access token → patient-context FHIR requests → dashboard.

After the patient authorizes VisitReady, the authorization server redirects the browser to `index.html` with an authorization code and state parameter. The SMART Client Library (`fhirclient.js`) handles the authorization response through `FHIR.oauth2.ready()`, including state validation and exchanging the authorization code for an access token. The library also manages PKCE (Proof Key for Code Exchange) to protect this exchange. The `openid` and `fhirUser` scopes support OpenID Connect (OIDC) authentication and user identification. Once authorization is complete, the app uses the authorized FHIR client to retrieve patient-specific resources without manually managing the access token.

## Requirement 4: Accurate and understandable information

- The UI distinguishes **missing/unavailable data** from a confirmed negative finding. For example, no returned AllergyIntolerance records does **not** mean “no known allergies.”
- **Current Medications** includes only `active` MedicationRequest and `active` MedicationStatement records. The table shows Medication, Dosage, Prescribed, and Patient Reported. Prescribed-only records show **No matching report found**; reported-only records show **No matching prescription found**. A matching pair shows **Prescribed** and **Patient reported** in one row. These messages indicate missing matches in retrieved data, not proof that a prescription or medication use does not exist.
- Conservative comparison uses coded medication identity, dose, route and timing when all are available. Missing or ambiguous details are kept as separate rows rather than merged. This is record comparison, **not clinically verified medication reconciliation**. A prescription does not prove the patient is taking the medicine.
- Insurance is displayed only if a `Coverage` record is available; OHIP is never inferred.
- Active conditions are selected using `Condition.clinicalStatus`; resolved conditions are not presented as active.
- The trend chart uses recorded Observation values and dates, with a maximum of ten plotted values. The displayed count is stated, and no extra data points are invented. Only supported units/structures can be plotted.
- Visit types are translated into simpler labels where there is a clear mapping. Organization references are resolved to a name when possible; technical IDs are not shown as facility names.
- Past Encounters and future Appointments are separate. Past/cancelled appointments are not included in Upcoming Appointments.

FHIR data may be incomplete or outdated. For example, an active `MedicationRequest` indicates an active prescription but does not confirm that the patient is actually taking the medication. To address this limitation, VisitReady compares active `MedicationRequest` and `MedicationStatement` records using available medication codes, dosage, route, and timing information. Records are combined only when a reliable match can be established. Otherwise, they remain separate, with labels such as "No matching report found" or "No matching prescription found." These labels indicate that no matching record was found in the retrieved data, not that the medication was never prescribed or taken. VisitReady preserves the original FHIR data and does not independently verify current medication use or perform clinically validated medication reconciliation.

## Requirement 5: Responsible development

- **Synthetic data:** This demo uses synthetic patients in the SMART Health IT R4 sandbox. No real patient data should be entered or shared.
- **Secrets:** No passwords, client secrets, or access tokens are committed to GitHub or included in the README/recording. The client ID is public, not secret. Authorization tokens are managed by the browser/SMART SDK at runtime. Avoid displaying browser developer tools, token-bearing URLs, or session storage during recording.
- **Limitations:** This is not connected to Ontario production health systems. Records can be incomplete, resources may be inaccessible, the chart only supports selected LOINC-coded observations, and the interface is not medical advice. Organization resolution, appointment availability, and external sharing depend on sandbox data and service permissions. Do not interpret an absent record as an absent condition.

## Requirement 6: Kill the Clipboard (optional feature implemented)

**Sharing sequence (corresponding to the 12-step diagram):**

| Diagram | Action | VisitReady implementation |
|---|---|---|
| 1 | Patient opens the app / initiates sharing | Sign in and later Create health link button (two separate moments) |
| 2-3 | FHIR requests and responses | `loadSummary()` and `query()` |
| 4 | Assemble IPS-style document Bundle | `ipsBundle()` |
| 5-6 | Encrypt FHIR JSON into JWE | `createHealthLink()` uses `jose` in the browser and a generated key |
| 7-8 | Create SHL record and receive management credentials | HTTPS request to `api.vaxx.link` |
| 9-10 | Upload encrypted JWE and receive success response | SHL demo service |
| 11 | Build SHL payload | URL, key and label |
| 12 | Generate QR code | `drawQr()` and QRCode.js |



VisitReady offers **Share My Health Summary**, which builds an **IPS-style FHIR document Bundle** from synthetic Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation data. It encrypts the JSON payload, uploads the encrypted payload to a **third-party public demo SMART Health Link service**, and produces a link/QR code to a viewer. This is a prototype sharing workflow, **not a claim of formal IPS profile conformance**.

This can reduce repeated manual entry by giving a recipient access to structured information the patient already has. The shared data are **not identical to the dashboard**: for example, Coverage, Encounter, Appointment, and MedicationStatement are not included in the current sharing Bundle, while Immunization is included. The chart's ten-point display limit does not limit the retrieved Observations placed in the shared Bundle.

**Demonstration:** Click the sharing button, scan/open the generated link in the recipient viewer, and show the received information. If the external service fails, describe the limitation accurately rather than claiming a successful exchange. Anyone who obtains a working sharing link may be able to open the shared information. **Use synthetic data only.**

## Repository files

| File | Purpose |
|---|---|
| `launch.html` | Patient standalone authorization entry point and SMART configuration |
| `index.html` | Redirect target, dashboard, FHIR reads, IPS-style Bundle and SHL/QR workflow |
| `README.md` | Reviewer instructions, requirements, technical decisions and limitations |

## Technical flow diagram

```mermaid
sequenceDiagram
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
  SHL-->>App: Sharing record / success
  App-->>Patient: SMART Health Link and QR code
```

## References

- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
