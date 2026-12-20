# Visit Prep: a SMART on FHIR patient app

Visit Prep helps a patient get ready for a doctor's visit without a clipboard. The patient signs in to their health record, reviews what it already says, chooses what to share, adds the reason for the visit and their questions, and gives the clinic one QR code (or a printed page) instead of filling in an intake form.

It is a static web app (HTML, CSS and JavaScript, no build step, no backend) hosted on GitHub Pages. It connects to the SMART Health IT R4 sandbox, which holds synthetic patients only.

- **App:** https://lindseymcguire.github.io/SMART_App/
- **Start here:** https://lindseymcguire.github.io/SMART_App/launch.html

---

## Launch instructions

**First URL to open:** https://lindseymcguire.github.io/SMART_App/launch.html

| Setting | Value |
| --- | --- |
| Sandbox | [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) (opens automatically) |
| Launch mode | Patient standalone launch (the app starts on its own, not from inside an EHR) |
| Settings to enter | None. The FHIR server, client ID, scopes and redirect URI are already in `launch.html`. |
| Patient to choose | **Mr. Adolfo Marquardt** (has an allergy, a medication, conditions, vaccines, visits and results) |
| Password | Anything. The sandbox accepts any password and fills one in for you. |

**Steps**

1. Open https://lindseymcguire.github.io/SMART_App/launch.html. You are sent to the sandbox's **Patient Login** page.
2. In **Patient**, choose **Mr. Adolfo Marquardt**. Leave the password as it is. Click **Login**.
3. On **Authorize App Launch**, check the list of permissions (read-only: demographics, allergies, conditions, medications, vaccines, results, visits) and click **Approve**.
4. You return to the app. A successful launch shows:
   - the heading **Visit prep for Adolfo Marquardt**;
   - **About you** (Male, born Aug 2, 1949) and **Your last visit** (Dec 20, 2020, check-up);
   - **1. Review your record**: Shellfish allergy, one active inhaler with a "Still taking this?" question, three active conditions, four vaccines, and a **Recent results** table (height 167.8 cm, blood pressure 122.9/84.2 mmHg, HDL 70.4 mg/dL, LDL 88.7 mg/dL);
   - **2. Add your notes** and **3. Share with your clinic**, with the buttons turned on once everything has loaded.
5. Try the workflow:
   1. Untick an item, answer "Still taking this?", and type a reason for the visit and a question.
   2. Reload the page. Your notes and choices come back ("Restored your notes and choices…").
   3. Click **Preview what the clinic sees**.
   4. Click **Create health link**. A QR code and a link appear.
   5. Scan the QR code with a phone camera, or click **Open the link as the clinic would**. The SMART Health Links viewer opens and shows the summary.
   6. Click **Print visit summary** to see the one-page printout.
6. Click **Sign out**. Tick "Also clear my visit notes…" to remove the saved notes from this device.

**Other patients worth trying from the same list**

- **Mr. Bret Abdul Hayes**: 13 active medications and no allergies on record. It shows the "No allergies are listed in your record" message and the patient's own "I have no allergies" tick.
- Any other patient on the list works. Some have fewer sections filled in.

**Optional second sign-in page:** `launch/launch.html` opens the SMART patient browser so you can pick any sandbox patient (allow pop-ups), then signs in as that patient.

---

## Requirement 1: Working app and clear purpose

**Who it is for.** A patient preparing for an upcoming appointment, especially at a clinic they have not visited before.

**What problem it addresses.** Clinics ask every patient to fill in the same intake form (allergies, medications, conditions, vaccines) on a clipboard, from memory. The answers are often incomplete, they are re-typed by staff, and the same questions are asked again at the next clinic. The information is usually already in the patient's health record.

**What the user can do.**

1. **Review** what their record already says, grouped like an intake form, with each item's status (Active, Resolved, Stopped, High risk).
2. **Choose** what to share. Each item has a checkbox. Current items are ticked by default, past items are not.
3. **Confirm medications** with "Still taking / Stopped / Not sure".
4. **Add notes**: the reason for the visit, questions for the doctor, and anything new or missing from the record. These are shared as *patient-reported*.
5. **Share** with one QR code (a SMART Health Link) or a printed page. **Preview what the clinic sees** first.
6. Come back later: notes and choices are **saved on this device**, separately for each patient, and can be cleared at any time.

**What was added beyond the starter app.** The starter app signed in and showed the Patient's name. This app adds:

| Added | Where |
| --- | --- |
| Intake-style review of allergies, medications, conditions and vaccines, with status badges, current vs past items, and grouped vaccine doses | `index.html`: `allergyItems`, `medicationItems`, `conditionItems`, `immunizationItems`, `renderSection` |
| Recent results table (height, blood pressure, HDL, LDL) | `loadResults`, `buildRows`, `bloodPressureRow` |
| Last visit (Encounter) | `loadLastVisit` |
| Share checkboxes, "Still taking this?", "I have no allergies", visit notes | `itemList`, `stillTakingQuestion`, the `change` and `input` listeners |
| Saving notes and choices per patient on the device | `makeStorageKey`, `loadPrefs`, `savePrefs`, `removePrefs` |
| Visit summary as an International Patient Summary, including only what was ticked | `buildVisitBundle` |
| Clinician preview and print | `renderPreview`, print styles |
| SMART Health Link with QR code | `createHealthLink` |
| Plain-language loading, empty and error states for every section | `renderSection`, `writeError` |
| Phone-friendly layout, visible labels, statuses written in words (not shown by colour alone) | `<style>` in `index.html` |

---

## Requirement 2: FHIR data retrieval and use

**Sandbox.** SMART Health IT R4 sandbox. FHIR base URL (`iss`): `https://launch.smarthealthit.org/v/r4/sim/<launch settings>/fhir`. It serves the synthetic patients of `https://r4.smarthealthit.org`.

**How the app gets the right patient.** The patient is chosen during sign-in. The token response includes `"patient": "<id>"`, and fhir-client exposes it as `client.patient.id`. Every search below uses that id; none is hard-coded.

| Resource | Request (all `GET`, with `Authorization: Bearer <access token>`) | Fields the app reads | Used for |
| --- | --- | --- | --- |
| Patient | `Patient/<id>` (`client.patient.read()`) | `name`, `gender`, `birthDate` | About you, page title, summary subject |
| AllergyIntolerance | `AllergyIntolerance?patient=<id>&_count=100` | `code`, `clinicalStatus`, `verificationStatus`, `criticality`, `category`, `reaction.manifestation` | Allergies |
| MedicationRequest | `MedicationRequest?patient=<id>&_count=100` | `medicationCodeableConcept` or `medicationReference.display`, `status`, `authoredOn`, `dosageInstruction.text` | Medications (active and on-hold are current, others are past) |
| Condition | `Condition?patient=<id>&_count=100` | `code`, `clinicalStatus`, `verificationStatus`, `onsetDateTime`, `abatementDateTime` | Conditions (active is current, resolved is past) |
| Immunization | `Immunization?patient=<id>&_count=100` | `vaccineCode`, `status`, `occurrenceDateTime` | Vaccines, grouped by vaccine |
| Observation | `Observation?patient=<id>&code=<LOINC list>&_count=100` | `code`, `valueQuantity`, `component`, `effectiveDateTime`, `issued` | Recent results table |
| Observation | `Observation?patient=<id>&_sort=-date&_count=20` | `code`, `value[x]`, `component`, date | "More results from your record" |
| Encounter | `Encounter?patient=<id>&_sort=-date&_count=1` | `period.start`, `type`, `reasonCode`, `serviceProvider`, `participant` | Your last visit |

List searches follow up to 5 pages (`client.request(url, { pageLimit: 5, flat: true })`), so up to 500 resources per type.

**Recent results codes.** Height `8302-2`. Blood pressure: the panel `85354-9` first, reading systolic `8480-6` and diastolic `8462-4` from `component`; then separate systolic and diastolic observations; then the panel `55284-4`, which most sandbox patients use. HDL `2085-9`. LDL `13457-7`, then `18262-6`, which most sandbox patients use. For each test the newest result by `effectiveDateTime` (or `issued`) is shown.

**How the resources relate.** Every clinical resource points to the patient (`subject` or `patient` = `Patient/<id>`), which is why each search filters by `patient=<id>`. In the shared summary, a `Composition` lists sections (allergies, medications, problems, immunizations, results, patient-reported notes). Each section's `entry` references the ticked resources, and the `Bundle` (type `document`) carries the Composition, the Patient and those resources together.

**Where the code is.** All in `index.html`:

- `FHIR.oauth2.ready()` near the top of the script: sign-in completion and loading.
- `loadSection`: the four list sections.
- `loadResults`: the recent results table.
- `loadOtherResults` and `loadLastVisit`.
- `buildVisitBundle`: turns the responses into the shared summary.

---

## Requirement 3: SMART workflow and settings

**Library.** [fhir-client.js 3.0.1](https://docs.smarthealthit.org/client-js/) (`FHIR.oauth2.authorize()` and `FHIR.oauth2.ready()`), loaded from jsDelivr.

| Component | This app |
| --- | --- |
| **Launch type** | **Patient standalone launch.** The patient opens `launch.html` directly; no EHR starts the app. The server address is written in `launch.html`. The launch context (which patient) comes from the sandbox's patient login during authorization and is returned in the token response as `patient`. `launch/patient` in the scope asks for that. |
| **FHIR server base URL (iss)** | `https://launch.smarthealthit.org/v/r4/sim/<settings>/fhir`. The `<settings>` part is the sandbox's encoding of its launch options, built in `launch.html` (the first option, `3`, means patient standalone). fhir-client discovers the server's SMART configuration by fetching `<iss>/.well-known/smart-configuration`, which lists the `authorization_endpoint` and `token_endpoint`. It falls back to the CapabilityStatement at `<iss>/metadata` if that file is missing. |
| **Client ID** | `my_web_app`. It is a public name for this app, sent so the authorization server knows which app is asking. It is not secret. A **client secret** is a password that only confidential (server-side) apps have; this browser app has none, because anything in a public web page can be read. It proves itself with PKCE instead. An **access token** is different again: a short-lived credential (`expires_in` 3600 seconds) the server issues *after* the patient approves, which the app sends with each FHIR request. |
| **Scopes** | `launch/patient`: choose a patient during sign-in and return their id. `openid fhirUser`: identify the signed-in user (an ID token naming them). `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, `patient/Observation.read`, `patient/Encounter.read`: read-only access to those resource types, for the signed-in patient only. Each one feeds a section in the table above. **Granted scopes may differ:** the patient or server can grant fewer. The token response's `scope` field lists what was granted. If a read is refused (401 or 403), that section shows "unavailable" with a hint to sign in again, and the rest of the page still works. |
| **Redirect URI** | `index.html`, which fhir-client turns into `https://lindseymcguire.github.io/SMART_App/index.html` (`../index.html` from `launch/launch.html`). After the patient approves, the authorization server sends the browser here with `?code=…&state=…`. It must match the app's registered redirect URI exactly; otherwise an attacker could ask for the code to be sent to their own site. The sandbox accepts any redirect URI, but a production EHR checks it. |

**Starting authorization: `FHIR.oauth2.authorize()`** (`launch.html`)

```js
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read patient/Encounter.read",
  redirectUri: "index.html",
  iss: sandboxIss
});
```

It fetches the SMART configuration, then sends the browser to the `authorization_endpoint` with `response_type=code`, `client_id`, `scope`, `redirect_uri`, `aud` (the FHIR server), a random `state`, and a PKCE `code_challenge` (S256). It saves `state` and the PKCE `code_verifier` in `sessionStorage` for the return trip.

**Completing authorization: `FHIR.oauth2.ready()`** (`index.html`)

```js
FHIR.oauth2.ready().then(function (client) {
  return client.patient.read().then(/* show identity, then load every section */);
});
```

On the return to `index.html?code=…&state=…`, `ready()` does four things:

1. It checks that `state` matches the saved one.
2. It `POST`s to the `token_endpoint` with `grant_type=authorization_code`, `code`, `redirect_uri`, `client_id` and the PKCE `code_verifier`.
3. It receives `access_token`, `expires_in`, `scope`, `id_token` and `patient`, and saves them in `sessionStorage`.
4. It returns a `client`. `client.request(...)` and `client.patient.read()` add `Authorization: Bearer <access token>` to every FHIR request, and `client.patient.id` is the patient from the token response.

A page reload calls `ready()` again, which reuses the saved token instead of signing in again.

```mermaid
sequenceDiagram
  participant P as Patient's browser
  participant A as App (GitHub Pages)
  participant S as Sandbox auth server
  participant F as Sandbox FHIR server
  P->>A: open launch.html
  A->>F: GET .well-known/smart-configuration
  A->>P: redirect to authorize (client_id, scope, redirect_uri, state, PKCE)
  P->>S: patient login, Approve
  S->>P: redirect to index.html?code=…&state=…
  P->>A: index.html runs FHIR.oauth2.ready()
  A->>S: POST token (code, code_verifier)
  S->>A: access_token, patient id, granted scope
  A->>F: GET Patient, AllergyIntolerance, … (Bearer token, patient=<id>)
  F->>A: FHIR resources
```

---

## Requirement 4: Accurate and understandable information

**How information is shown.**

- **Sections in intake-form order:** allergies, medications, conditions, vaccines, results.
- **Plain names and statuses written in words:** "Active", "Resolved", "Stopped", "High risk". Colour is never the only signal.
- **Dates on everything that has one.**
- **Numbers with their units,** for example "122.9/84.2 mmHg" and "70.4 mg/dL".
- **Current and past items kept apart.** Past items sit in a collapsed list and are not shared unless the patient ticks them.

**Missing or unavailable information is never shown as "none."** Each section has distinct states:

| Situation | What the patient sees | What the shared summary says |
| --- | --- | --- |
| Loaded, items found | The list | The ticked items |
| Loaded, nothing found | "No allergies are listed in your record. That does not mean you have none." | Empty reason "None listed in the patient's record. This does not confirm that there are none." |
| Could not load (error or refused) | "Error: Allergies are unavailable… This does not mean you have none." | Empty reason `unavailable` |
| Items found, patient ticked none | The list, unticked | Empty reason `withheld`: "The patient chose not to share this section." |
| No allergies listed **and** the patient ticks "I have no allergies that I know of" | The tick | Empty reason `nilknown`, explicitly labelled patient-reported |

- A missing result value shows **"Not recorded"**.
- A missing name, gender or birth date shows **"Not recorded"**.
- Patient notes and "Still taking this?" answers are always labelled **patient-reported** and kept in their own section.
- The clinician preview is drawn from the exact document that is shared, so it cannot differ from what the clinic receives.

**Limits of what is displayed.**

- The app shows what the sandbox record contains. It does not interpret results: no "normal" or "high" labels, and no reference ranges.
- Sandbox data mostly ends around 2019–2021, so dates and "last visit" are old.
- The sandbox's synthetic conditions include social findings (for example employment status) as conditions.
- Items with the same display name are grouped, such as vaccine doses or repeated past conditions.
- Only the 20 newest observations appear under "More results".
- "Last visit" is shown for context only and is not shared.

---

## Requirement 5: Responsible development

**Synthetic data.** The app connects only to the SMART Health IT sandbox, whose patients are synthetic (generated by Synthea or written as test cases). No real patient data is used, and the page says so.

**Secret protection.**

- **No secrets in the repository.** This is a public client: the client ID `my_web_app` is public, and there is no client secret, API key or password anywhere in the code. PKCE protects the code exchange instead of a secret.
- **The access token never leaves the browser tab** except to the sandbox. fhir-client keeps it in `sessionStorage`, which is cleared when the tab closes or the patient signs out. It is never written to a file, committed, or printed on the page.
- **The sandbox login password** is a placeholder the sandbox accepts for any value. It is not stored by this app.
- **The health link's encryption key** is generated in the browser for each link. It travels only inside the link, after the `#`, which browsers do not send to servers. The demo link server stores only the encrypted file.
- **Patient notes** stay in the browser's `localStorage` until the patient creates a health link.
- **Recordings and screenshots** should not show the full health link or QR code of a link you want to keep private.

**Limitations.**

- **Sandbox only.** It has not been tested with a production EHR, and the sandbox does not enforce scopes or registered redirect URIs the way a real server would.
- **Session length.** Tokens last one hour and no refresh token is requested, so the patient signs in again after that.
- **Read-only.** Notes and medication answers are not written back to the health record.
- **Device storage limits.** Notes are saved in `localStorage` on this browser only, unencrypted. They are shared by every site under `lindseymcguire.github.io`, and they are lost if browser data is cleared. Sign out offers to clear them.
- **Health link limits.** Links use a public demo server (`api.vaxx.link`) with no passcode and no expiry, and they cannot be turned off from the app. Anyone with the link can open it. The demo server may delete files or be unavailable.
- **Search limits.** Up to 500 resources per type are loaded.
- **External dependencies.** fhir-client, the QR library and the encryption library load from a CDN, so the app needs internet access to jsDelivr.

---

## Requirement 6: "Kill the Clipboard" feature

This applies: the app is for patients, and its main feature is sharing an International Patient Summary through a SMART Health Link and QR code, in line with the CMS [Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard) initiative.

**What it uses and shares.**

- **From the record:** the Patient (name, gender, birth date) and only the ticked allergies, medications, conditions, vaccines and results.
- **From the patient:** their notes (reason for visit, questions, what's new or missing), "Still taking this?" answers, and the "I have no allergies" tick, all labelled patient-reported.
- Last visit and unticked items are not shared.

**How it works.**

1. `buildVisitBundle()` builds a FHIR `Bundle` of type `document` with a `Composition` titled "Visit summary (International Patient Summary)". It has the IPS sections (allergies `48765-2`, medications `10160-0`, problems `11450-4`, immunizations `11369-6`, results `30954-2`) plus a patient-reported section. Each section has a plain-text narrative, and empty sections carry an empty reason.
2. `createHealthLink()` generates a random 256-bit key in the browser and encrypts the bundle (JWE, `dir` + `A256GCM`).
3. It uploads only the encrypted file to the public SMART Health Links demo server (`api.vaxx.link`).
4. It builds a `shlink:/` payload containing the file's URL, the key and a label. It wraps that in a viewer link (`https://viewer.tcpdev.org/shlink.html#shlink:/…`) and draws it as a QR code.

**What the recipient opens.** The clinic scans the QR code (or opens the link). The SMART Health Links viewer reads the key from the link, downloads the encrypted file, decrypts it in the clinic's browser, and shows the summary: the patient's details, each section's items, and the patient-reported notes. **Preview what the clinic sees** shows the same content inside the app before sharing. **Print visit summary** produces a one-page version with the QR code.

**How it reduces repeated collection.**

- The intake questions (allergies, medications, conditions, vaccines, recent results) are answered from the record the patient already has, not from memory.
- The patient adds only what the record cannot know: why they are coming in, their questions, and what changed.
- The medication check is a patient-side version of the medication review clinics do at every visit.
- The clinic receives structured FHIR data plus readable text, instead of re-typing a paper form.
- The same saved notes can be reused or updated for the next visit.

**What works now.**

- Review, choose, medication check, notes saved per patient, preview, print, and link and QR creation.
- The link opens in the public viewer. This was tested by scanning with a phone.

**Planned improvements.**

- A passcode and an expiry date on links, and a way to turn a link off after the visit.
- Writing patient notes back to the record (for example as a `QuestionnaireResponse`) where a server allows it.
- Checking the summary against the official IPS profiles.
- Including the last visit in the summary.
- Clinic-side import into an EHR.

---

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Patient standalone launch: `FHIR.oauth2.authorize()` with the sandbox, client ID, scopes and redirect URI. |
| `launch/launch.html` | Optional launch that first lets you pick any sandbox patient in the SMART patient browser. |
| `index.html` | Redirect target and the whole app: `FHIR.oauth2.ready()`, FHIR reads, review, notes, summary, preview, print and health link. |
| `health.html` | Static hosting check. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Publishing

1. Push the files, including `.nojekyll`, to `main`.
2. In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then **main** and **/(root)**, and save.
3. After it deploys, follow the launch instructions above.

A fork publishes at `https://<owner>.github.io/<repo>/`.
