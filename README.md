# Visit Prep

A patient-facing SMART on FHIR app that replaces the intake clipboard. The patient signs in, reviews what their health record already says, chooses what to share, adds notes for the visit, and gives the clinic one QR code or a printed page.

Static HTML and JavaScript on GitHub Pages, connected to the SMART Health IT R4 sandbox (synthetic patients only).

## Launch instructions

| | |
| --- | --- |
| **First URL** | https://lindseymcguire.github.io/SMART_App/launch.html |
| **Sandbox** | [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/), opened automatically |
| **Launch mode** | Patient standalone |
| **Settings to enter** | None. Server, client ID, scopes and redirect URI are set in `launch.html`. |

1. Open the first URL. The sandbox's **Patient Login** page appears.
2. Choose **Mr. Adolfo Marquardt**, leave the password as it is (any value works), and click **Login**.
3. On **Authorize App Launch**, click **Approve**.
4. You return to the app. A successful launch shows:
   - A dashboard headed **Get ready for your next visit**, with **Adolfo Marquardt** (Male, born Aug 2, 1949), **Your last visit** (Dec 20, 2020), and tiles for Allergies 1, Current medications 1, Current conditions 3 and Vaccines 4.
   - **Review your record**: a shellfish allergy, an inhaler with "Still taking this?", three active conditions, four vaccines, and **Recent results** (height 167.8 cm, blood pressure 122.9/84.2 mmHg, HDL 70.4 mg/dL, LDL 88.7 mg/dL).
   - **Add your notes** and **Share with your clinic** in the right-hand column, with the buttons turned on once everything has loaded.
   - A **Trends** tab with two suggested charts, blood pressure (10 readings, 2011–2020) and LDL/HDL cholesterol (3 readings), plus an **Add a chart** list of his other tests.
5. To try the workflow:
   1. Untick an item, answer "Still taking this?", and type a reason for the visit.
   2. Reload the page. Your notes and choices come back.
   3. Click **Preview what the clinic sees**, then **Create health link**.
   4. Scan the QR code, or click **Open the link as the clinic would**.
   5. Open **Trends**. Point to a chart (or Tab to it and use the arrow keys) to read each value, and click **Show as table** for the numbers.
   6. Choose **Body mass index (BMI)** in **Add a chart** and click **Add chart**. Remove a chart, then reload: your list of charts comes back.
6. Click **Sign out**. You can also tick the box to clear your notes from the device.

Also try **Mr. Bret Abdul Hayes** from the same list. He has no allergies on record and 13 active medications.

## What the app does and who it's for

**For:** a patient getting ready for an appointment.

**Problem:** clinics ask for the same allergies, medications, conditions and vaccines on a paper form, filled in from memory and retyped by staff, even though the information is already in the patient's record.

**What the patient does:**

1. **Review** their record, grouped like an intake form.
2. **Tick** what to share. Current items are ticked by default.
3. **Confirm** each active medication: still taking, stopped, or not sure.
4. **Add notes:** the reason for the visit, questions, and anything new or missing from the record, choosing which of them to share.
5. **Share** through a QR code or a printed page, after previewing exactly what the clinic will see.
6. **Look back** at results over time in the Trends tab: a few suggested charts, plus any other lab or vital sign they choose.

Notes and choices are saved on the device, separately for each patient.

**Changes from the starter app:** the starter signed in and showed the patient's name. This version adds:

- the review sections, with status badges and share checkboxes;
- the Recent results table and last visit;
- the medication check and patient notes, saved on the device;
- the visit summary, its preview and print version;
- the SMART Health Link with a QR code;
- loading, empty and error states for every section;
- a dashboard layout in sage and forest green, with at-a-glance tiles, that stacks into one column on phones;
- a Trends tab of line charts, with suggested charts and an "Add a chart" picker.

## FHIR data the app reads

Every request uses the patient id returned at sign-in (`client.patient.id`) and the access token. Nothing is hard-coded, and nothing is written back.

| Resource | Request | Shown as |
| --- | --- | --- |
| Patient | `Patient/<id>` | About you |
| AllergyIntolerance | `AllergyIntolerance?patient=<id>` | Allergies, with status, risk and reaction |
| MedicationRequest | `MedicationRequest?patient=<id>` | Medications. Active ones are current; the rest are past |
| Condition | `Condition?patient=<id>` | Conditions. Active ones are current; resolved ones are past |
| Immunization | `Immunization?patient=<id>` | Vaccines, doses grouped |
| Observation | `Observation?patient=<id>&code=<LOINC codes>` | Recent results (newest value) |
| Observation | `Observation?patient=<id>&category=vital-signs,laboratory&_count=200` | Trends charts, the "Add a chart" list, and "More results" (the latest reading of every other test, optional to share) |
| Encounter | `Encounter?patient=<id>&_sort=-date&_count=1` | Your last visit |

**Recent results codes:**

| Result | LOINC codes | Notes |
| --- | --- | --- |
| Height | `8302-2` | |
| Blood pressure | `85354-9`, falling back to `55284-4` | Systolic `8480-6` and diastolic `8462-4` are read from the panel's `component` |
| HDL | `2085-9` | |
| LDL | `13457-7`, falling back to `18262-6` | |

The newest value by date is shown. The fallback codes are what most sandbox patients use.

**How the resources fit together:**

- Each resource points to the patient, which is why every search filters by `patient=<id>`.
- The shared summary is a FHIR `Bundle` of type `document`. Its `Composition` has one section per category, and each section references the resources the patient ticked.

The code is in `index.html`: `loadSection`, `loadResults`, `loadOtherResults`, `loadLastVisit` and `buildVisitBundle`.

## How sign-in works (SMART on FHIR)

The app uses [fhir-client.js 3.0.1](https://docs.smarthealthit.org/client-js/).

| Setting | Value and meaning |
| --- | --- |
| **Launch type** | Patient standalone. The patient opens `launch.html` directly, not from an EHR, and picks who they are at the sandbox login. |
| **FHIR server (iss)** | `https://launch.smarthealthit.org/v/r4/sim/<options>/fhir`. fhir-client reads `<iss>/.well-known/smart-configuration` to find the authorize and token endpoints. |
| **Client ID** | `my_web_app`. A public name for the app, not a secret. There is no client secret, because a browser app can't hide one; PKCE protects the exchange instead. The access token is a separate, short-lived credential issued after the patient approves. |
| **Scopes** | `launch/patient` (pick a patient and return their id), `openid fhirUser` (identify the user), and read-only `patient/*.read` for Patient, AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation and Encounter. The server may grant fewer; a refused read shows that section as unavailable. |
| **Redirect URI** | `index.html`, which becomes `https://lindseymcguire.github.io/SMART_App/index.html`. It must match the registered URI so the authorization code can only go back to this app. |

**The flow:**

1. **`FHIR.oauth2.authorize()`** in `launch.html` sends the browser to the sandbox's authorize endpoint. It passes the client ID, scopes, redirect URI, a random `state` and a PKCE challenge.
2. The patient logs in and approves. The sandbox redirects to `index.html?code=…&state=…`.
3. **`FHIR.oauth2.ready()`** in `index.html` checks `state` and exchanges the code (plus the PKCE verifier) at the token endpoint.
4. The token response contains the access token, the granted scopes and the patient id.
5. `ready()` returns a client that adds `Authorization: Bearer <token>` to every FHIR request.

## How information is shown

- **Readable formatting:**
  - Statuses appear as words ("Active", "Resolved", "High risk"), never as colour alone.
  - Numbers show their units.
  - Items show their dates.
- **Missing data is never shown as "none":**

  | Situation | What the patient sees | What the shared summary says |
  | --- | --- | --- |
  | Nothing found | "No allergies are listed in your record. That does not mean you have none." | Empty |
  | Request failed | "Allergies are unavailable…" | Unavailable |
  | Patient unticked everything | The unticked list | Withheld |
  | Patient ticks "I have no allergies" | The tick | No known allergies, labelled patient-reported |

  Missing values show "Not recorded".
- **The at-a-glance tiles never show "0".** They say "None listed" or "Unavailable" instead.
- **Patient notes and medication answers are labelled patient-reported,** kept separate from the record.
- **Notes are shared only if the patient chooses.** Each note box has its own "Share with my clinic" tick (ticked by default), so a patient can share their questions but keep another note private. The page says plainly that notes are not added to the medical record: the app has read-only scopes and cannot change it.
- **Trends charts:**
  - Every numeric lab and vital sign is grouped by LOINC code into a test the patient can chart. Blood pressure (systolic and diastolic) and cholesterol (LDL and HDL) are each one chart.
  - Suggested charts: blood pressure, weight, LDL/HDL cholesterol and A1c. A suggestion is shown only if it has at least two readings that differ, so a flat line like an adult's height isn't shown by default.
  - The patient's own list of charts is saved on the device with their notes.
  - one y-axis per chart, so blood pressure and cholesterol each share a single unit;
  - a legend and line-end labels, so the series are not told apart by colour alone (the two colours were also checked for colour-blind readers);
  - a tooltip for pointer or keyboard, and a **Show as table** view;
  - no healthy ranges or judgements. The page tells the patient to ask their doctor.
- **The preview is drawn from the exact summary that is shared.**
- **Limits of what's shown:**
  - Results are shown without interpretation.
  - Sandbox data mostly ends around 2019–2021.
  - Some sandbox "conditions" are social findings.
  - Last visit is shown but not shared.

## Data, secrets and limitations

- **Synthetic data:** only the SMART Health IT sandbox's synthetic patients are used.
- **No secrets in the code:**
  - The client ID is public, and there is no client secret or API key.
  - fhir-client keeps the access token in the browser tab's `sessionStorage`, which sign out clears. It is never stored in the repository.
  - Each health link's encryption key is created in the browser. It travels only in the part of the link after `#`, which browsers don't send to servers.
- **Limitations:**
  - **Sandbox:** tested only against the sandbox, which doesn't enforce scopes or redirect URIs like a real EHR.
  - **Session length:** tokens last one hour.
  - **Saved notes:** stored unencrypted in this browser's `localStorage`, readable by any site under `lindseymcguire.github.io`. Never written to the medical record: the app only has read scopes, and the page tells the patient so.
  - **Health links:** they use a public demo server with no passcode or expiry, and they can't be revoked.
  - **Search limits:** up to 500 items per resource type are loaded (labs and vital signs: every page).
  - **More results:** sharing one of these sends that test's latest reading, not its full history.

## Killing the clipboard (SMART Health Link)

This is the app's Kill the Clipboard feature ([CMS initiative](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)).

**What it shares:**

- the patient's name, gender and birth date;
- only the ticked allergies, medications, conditions, vaccines and results;
- the patient's notes and medication answers, labelled patient-reported.

**How it works:**

1. The app builds an International Patient Summary in the browser.
2. It encrypts the summary with a new random key.
3. It uploads only the encrypted file to the public SMART Health Links demo server (`api.vaxx.link`).
4. It turns the file's address plus the key into a link and a QR code.

**What the clinic sees:** the QR code opens the SMART Health Links viewer, which decrypts and displays the summary. **Preview what the clinic sees** and **Print visit summary** show the same content.

**Why it helps:** intake answers come from the record instead of memory. The patient adds only what the record can't know. Staff receive structured data instead of retyping a form.

**What's planned:**

- link passcodes, expiry and revoking;
- saving notes back to the record;
- validating the summary against the IPS profiles.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts sign-in with `FHIR.oauth2.authorize()`. |
| `launch/launch.html` | Optional: pick any sandbox patient first, then sign in. |
| `index.html` | The app: `FHIR.oauth2.ready()`, data loading, review, notes, summary, health link and Trends charts (`renderTrends`). |
| `health.html` | Hosting check. |
