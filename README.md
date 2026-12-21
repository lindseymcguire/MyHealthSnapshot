# My Health Snapshot

**Kill the clipboard at your next visit.** A patient-facing SMART on FHIR app that replaces the intake clipboard and allows patients to see their records at a glance. The patient signs in, explores and reviews their records, chooses what to share, adds notes for the visit, and gives the clinic one QR code or a printed page. A Trends tab is an interactive way for the patient to visualize their results.

The app is **read-only**: it never changes the patient's record.

Static HTML and JavaScript on GitHub Pages, connected to the SMART Health IT R4 sandbox (synthetic patients only).

## Launch instructions

| | |
| --- | --- |
| **First URL** | https://lindseymcguire.github.io/MyHealthSnapshot/launch.html |
| **Sandbox** | [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/), opened automatically |
| **Launch mode** | Patient standalone |
| **Settings to enter** | None. Server, client ID, scopes and redirect URI are set in `launch.html`. |

1. Open the first URL. The sandbox's **Patient Login** page appears.
2. Choose any patient, leave the password as it is (any value works), and click **Login**.
3. On **Authorize App Launch**, click **Approve**.
4. You return to the app. A successful launch shows:
   - A dashboard titled **Get ready for your next visit**, with patient name and demographics, their last visit date, and tiles counting their Allergies, Current medications, Current conditions, and Vaccines.
   - Two tabs: **Visit Prep** and **Trends**
      - Under **Visit Prep**: 
         - A banner saying the app only reads the record and never changes it.
         - Three navigation bubbles for the three steps
              1. **Review** your record
                 - Cards for each category, where you select what to share in the QR code
              2. **Add notes** for your doctor
                 - Patient can state reason for visit, questions, and notes. All have the option to share with clinic
              3. **Share** one QR code
                 - At the bottom right, with the buttons turned on once everything has loaded. Generates with the selected data above
      - Under the **Trends** tab:
         - Starts with no charts: a search box over their chartable tests, and **Quick picks** (their tests with the most readings).
         - Generates a visualization of the selected test for their information and exploration
         - Can be elected to share with the clinic in this screen
5. To try the workflow:
   1. Untick an item, answer "Still taking this?", and type a reason for the visit.
   2. Reload the page. Your notes and choices come back.
   3. Click **Preview what the clinic sees**, then **Create health link**.
   4. Scan the QR code, or click **Open the link as the clinic would**.
   5. Open **Trends** and click one of the quick picks. Point to the chart (or Tab to it and use the arrow keys) to read each value, and click **Show as table** for the numbers.
   6. Type in the search box and select. Reload: your charts come back.
   7. On a chart, set **Share with my clinic** to **Last 5** for example. A shaded band marks the five shared readings, and the specified row in **Visit prep** now says **Readings to share: Last 5**.
   8. In **Visit prep**, start typing in **Search lab tests** to select the result to visualize, then click **See trend** next to a result.
6. Click **Sign out**. You can also tick the box to clear your notes from the device.


## What the app does and who it's for

**For:** a patient getting ready for an appointment, or who wants to see a snapshot of their records.

**Problem:** clinics ask for the same allergies, medications, conditions and vaccines on a paper form, filled in from memory and retyped by staff, even though the information is already in the patient's record.

**What the patient does:**

1. **Review** their record, grouped like an intake form. Can explore results on the Trends tab
2. **Tick** what to share. Current items, the latest vital signs and the labs from the latest lab date are ticked by default.
3. **Confirm** each active medication: still taking, stopped, or not sure.
4. **Add notes:** the reason for the visit, questions, and anything new or missing from the record, choosing which of them to share.
5. **Share** through a QR code or a printed page, after previewing exactly what the clinic will see.
6. **Look back** at results over time in the Trends tab, charting any lab or vital sign they choose, and decide how many past readings of a test to share.

Notes and choices are saved on the device, separately for each patient.

**Changes from the starting point:** this app began as a fork that signed in, listed the first 20 allergies, conditions, medications, vaccines and results, and shared all of them in an International Patient Summary through a SMART Health Link and QR code. A request that failed showed as an empty list. This version adds:

- the review sections, with status badges and share checkboxes, so the patient chooses what goes in the summary;
- Vital signs and Lab results cards (latest of each test, with search, date filter and "See trend"), and last visit;
- the medication check and patient notes, saved on the device;
- the visit summary, its preview and print version;
- a SMART Health Link summary with patient notes, chosen readings, and a coded section for every category, which the viewer needs to display it;
- loading, empty and error states for every section, so a failed request is never shown as "none";
- a dashboard layout in sage and forest green, with at-a-glance tiles, that stacks into one column on phones;
- a Trends tab of line charts, with a search box and quick picks for adding charts;
- "Readings to share" for each result: latest only, the last 3, 5, 10 or 25, or all readings;
- a "read-only" banner and hints at every interactive spot;
- a "Choose any sandbox patient" link to the fork's `launch/launch.html`, and a sign-out dialog that can clear saved notes.

## FHIR data the app reads

Every request uses the patient id returned at sign-in (`client.patient.id`) and the access token. Nothing is hard-coded, and nothing is written back.

| Resource | Request | Shown as |
| --- | --- | --- |
| Patient | `Patient/<id>` | About you |
| AllergyIntolerance | `AllergyIntolerance?patient=<id>` | Allergies, with status, risk and reaction |
| MedicationRequest | `MedicationRequest?patient=<id>` | Medications. Active ones are current; the rest are past |
| Condition | `Condition?patient=<id>` | Conditions. Active ones are current; resolved ones are past |
| Immunization | `Immunization?patient=<id>` | Vaccines, doses grouped |
| Observation | `Observation?patient=<id>&category=vital-signs,laboratory&_count=200` (every page) | Vital signs, Lab results, and Trends charts and search |
| Encounter | `Encounter?patient=<id>&_sort=-date&_count=1` | Your last visit |

**How Observations become results:** readings are grouped by their LOINC code, so any test works without being listed in the code. A few codes get special handling:

| Test | LOINC codes | Why |
| --- | --- | --- |
| Blood pressure | panels `85354-9` and `55284-4` (systolic `8480-6`, diastolic `8462-4` in `component`), or separate systolic/diastolic Observations | Two values in one reading |
| LDL and HDL | LDL `13457-7` or `18262-6`; HDL `2085-9` | LDL uses two codes; LDL and HDL share one chart |
| Vital signs | the FHIR vital-signs codes (height, weight, BMI, blood pressure, heart rate, breathing rate, temperature, oxygen saturation, head circumference) plus the pain score `72514-3` | Decides the Vital signs card. Everything else is a lab result, whatever category the record uses |

About 20 common tests also get a plain name (for example "Weight" instead of "Body Weight"); others use the name in the record.

**How the resources fit together:**

- Each resource points to the patient, which is why every search filters by `patient=<id>`.
- The shared summary is a FHIR `Bundle` of type `document`. Its `Composition` has one section per category, and each section references the resources the patient ticked.
- Every section and every empty-section reason carries a code (LOINC for sections, `list-empty-reason` for empty ones). Patient notes use LOINC `51855-5` (Patient Note). The SMART Health Links viewer reads these codes and shows a blank page if one is missing.

The code is in `index.html`: `loadSection`, `loadTrends` (with `buildCatalog` and `resultItems`), `loadLastVisit` and `buildVisitBundle`.

## How sign-in works (SMART on FHIR)

The app uses [fhir-client.js 3.0.1](https://docs.smarthealthit.org/client-js/).

| Setting | Value and meaning |
| --- | --- |
| **Launch type** | Patient standalone. The patient opens `launch.html` directly, not from an EHR, and picks who they are at the sandbox login. |
| **FHIR server (iss)** | `https://launch.smarthealthit.org/v/r4/sim/<options>/fhir`. fhir-client reads `<iss>/.well-known/smart-configuration` to find the authorize and token endpoints. |
| **Client ID** | `my_web_app`. A public name for the app, not a secret. There is no client secret, because a browser app can't hide one; PKCE protects the exchange instead. The access token is a separate, short-lived credential issued after the patient approves. |
| **Scopes** | `launch/patient` (pick a patient and return their id), `openid fhirUser` (identify the user), and read-only `patient/*.read` for Patient, AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation and Encounter. The server may grant fewer; a refused read shows that section as unavailable. |
| **Redirect URI** | `index.html`, which becomes `https://lindseymcguire.github.io/MyHealthSnapshot/index.html`. It must match the registered URI so the authorization code can only go back to this app. |

**The flow:**

1. **`FHIR.oauth2.authorize()`** in `launch.html` sends the browser to the sandbox's authorize endpoint. It passes the client ID, scopes, redirect URI, a random `state` and a PKCE challenge.
2. The patient logs in and approves. The sandbox redirects to `index.html?code=…&state=…`.
3. **`FHIR.oauth2.ready()`** in `index.html` checks `state` and exchanges the code (plus the PKCE verifier) at the token endpoint.
4. The token response contains the access token, the granted scopes and the patient id.
5. `ready()` returns a client that adds `Authorization: Bearer <token>` to every FHIR request.

## OAuth 2.0 Authorization Flow

MyHealthSnapshot uses the SMART on FHIR JavaScript SDK to securely access patient health records through OAuth 2.0.

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient
    participant A as MyHealthSnapshot
    participant S as Authorization Server
    participant F as FHIR API

    P->>A: Open launch.html
    A->>S: Redirect with client ID, scopes and redirect URI
    S->>P: Display login page
    P->>S: Enter username and password
    S->>P: Request permission to access records
    P->>S: Approve access
    S-->>A: Redirect to index.html with authorization code
    A->>S: Exchange authorization code for access token
    S-->>A: Return access token and patient ID
    A->>F: Request medical records with access token
    F-->>A: Return medical records as JSON
    A-->>P: Display dashboard
```

### Key Components

- **OAuth 2.0** — Authorizes access to patient records without exposing patient credentials.
- **SMART on FHIR SDK** — Handles authorization, token exchange, and API requests.
- **FHIR API** — Provides standardized access to healthcare data.
- **Redirect URI** — Specifies where the patient returns after authorization.
- **Access Token** — A temporary credential used to retrieve authorized medical records.

The application requests read-only access and never receives the patient's username or password.

## How information is shown

- **Readable formatting:**
  - Statuses appear as words ("Active", "Resolved", "High risk"), never as colour alone.
  - Numbers show their units.
  - Items show their dates.
- **Missing data is never shown as "none":**

  | Situation | What the patient sees | What the shared summary says |
  | --- | --- | --- |
  | Nothing found | "No allergies are listed in your record. That does not mean you have none." | "None listed in the patient's record", coded as information not available (not as "none") |
  | Request failed | "Allergies are unavailable…" | Unavailable |
  | Patient unticked everything | The unticked list | Withheld |
  | Patient ticks "I have no allergies" | The tick | No known allergies, labelled patient-reported |

  Missing values show "Not recorded".
- **The at-a-glance tiles never show "0".** They say "None listed" or "Unavailable" instead.
- **Read-only, said plainly:** a banner at the top of Visit prep says the app only reads the record and never changes it. Hints say the same where the patient interacts: "Still taking this?" answers don't change the prescription list, and "I have no allergies" is shared as something the patient said, not as part of the record.
- **Patient notes and medication answers are labelled patient-reported,** kept separate from the record.
- **Notes are shared only if the patient chooses.** Each note box has its own "Share with my clinic" tick (ticked by default), so a patient can share their questions but keep another note private. The page says plainly that notes are not added to the medical record: the app has read-only scopes and cannot change it.
- **Readings to share:** ticking a result shares its latest reading. A ticked test with more than one reading also offers **Readings to share**: latest only, the last 3, 5, 10 or 25, or all. The same choice appears on its Trends chart as **Share with my clinic**, where a shaded band shows the shared period. The two controls are linked. The summary lists the latest value and then "Earlier readings shared by the patient", so the clinic knows the patient chose how many.
- **Vital signs and Lab results:** one row per test with its latest reading. Labs are newest first, 10 at a time, with a search box and a date filter (all dates, last year, last 5 years). A filter that hides everything says so, with a button to clear it; ticked results stay shared even when hidden. Each row with more than one reading has **See trend**, which opens its chart.
- **Trends charts:**
  - Every numeric lab and vital sign is grouped by LOINC code into a test the patient can chart. Blood pressure (systolic and diastolic) and cholesterol (LDL and HDL) are each one chart.
  - The tab starts with **no charts**, so nothing is chosen for the patient. A search box finds any test, and **Quick picks** offer the three tests with the most readings. Tests whose readings are all the same, like an adult's height, are left out of quick picks.
  - The patient's own list of charts is saved on the device with their notes.
  - Each chart has:
    - one y-axis per chart, so blood pressure and cholesterol each share a single unit;
    - a legend and line-end labels, so the series are not told apart by colour alone (the two colours were also checked for colour-blind readers);
    - a tooltip for pointer or keyboard, and a **Show as table** view;
    - no healthy ranges or judgements. The page tells the patient to ask their doctor.
- **The preview is drawn from the exact summary that is shared.**
- **Limits of what's shown:**
  - Results are shown without interpretation.
  - Sandbox dates vary: some patients' data ends around 2020, so the "Last year" filter can show nothing (the page says so).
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
  - **Results:** sharing a test sends its latest reading unless the patient chooses more under "Readings to share".
  - **Large records:** every lab and vital sign is loaded at once. Fine for the sandbox; a real record with years of results would need a date limit or "load older results".

## Killing the clipboard (SMART Health Link)

This is the app's Kill the Clipboard feature ([CMS initiative](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)).

**What it shares:**

- the patient's name, gender and birth date;
- only the ticked allergies, medications, conditions, vaccines and results (with any earlier readings the patient chose);
- the patient's notes and medication answers, labelled patient-reported.

**How it works:**

1. The app builds an International Patient Summary in the browser.
2. It encrypts the summary with a new random key.
3. It uploads only the encrypted file to the public SMART Health Links demo server (`api.vaxx.link`).
4. It turns the file's address plus the key into a link and a QR code.

**What the clinic sees:** the QR code opens the SMART Health Links viewer, which decrypts and displays the summary. **Preview what the clinic sees** and **Print visit summary** show the same content.

**Why it helps:** intake answers come from the record instead of memory. The patient adds only what the record can't know. Staff receive structured data instead of retyping a form.


## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts sign-in with `FHIR.oauth2.authorize()`. |
| `launch/launch.html` | Optional: pick any sandbox patient first, then sign in. |
| `index.html` | The app: `FHIR.oauth2.ready()`, data loading, review (including Vital signs and Lab results), notes, summary, health link and Trends charts. |
| `health.html` | Hosting check. |
