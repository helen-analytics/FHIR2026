# School Allergy Share

**[Launch School Allergy Share — eight-student demo](https://helen-analytics.github.io/FHIR2026/launch.html?v=eight-students)**  
**[Source repository](https://github.com/helen-analytics/FHIR2026)**  
**[Watch the application demonstration on YouTube](https://youtu.be/R6GEMCQ5Jiw)**

The current app is deployed from `main`. Use the launch link above to start a fresh eight-student session. Older branches and saved SMART sandbox login URLs can retain the earlier three-student configuration.

My app helps parents and guardians share a student's recorded allergies with their school by preparing a selected, readable allergy summary.

Educational prototype using synthetic SMART Health IT R4 sandbox records.

## Launch instructions

1. Open [the eight-student launch page](https://helen-analytics.github.io/FHIR2026/launch.html?v=eight-students).
2. The app starts **patient standalone** SMART launch against the **SMART Health IT R4 sandbox**. In the **Patient** menu, select **Pearly Schuster**, then click **Login**. The sandbox uses a simulated login; no personal account or real password is needed. The demo password field was disabled in the tested workflow.
3. Click **Approve** to allow access to the selected Patient and AllergyIntolerance resources. The sandbox returns you automatically to the app’s `index.html`.
4. A successful launch shows the selected patient's name, birth date and recorded allergy/intolerance entries. Every entry has clinical and verification status, recorded reactions, reaction severity, criticality and recorded date when provided.
5. For a first action, select Pearly’s **Allergy to wheat** checkbox and click **Preview school summary**. Confirm that the preview shows **Pearly Schuster**, birth date **2016-11-17**, and the one selected wheat allergy. These were the sandbox values checked on December 27, 2026.
6. Click **Download summary** to create a self-contained HTML file. Open the downloaded file in a browser as the recipient to verify its contents. Alternatively, **Print / save PDF** opens the browser print dialog for the preview only.
7. Click **Sign out** to clear the app session on this origin and return to the home screen. This does not revoke a token or end the sandbox identity provider's session.

The deployed `launch.html` is the starting URL. No separate EHR launcher is required for this standalone configuration. The live browser launch, sandbox approval, return to the app and patient-specific record retrieval were tested on December 27, 2026.

### Public configuration

| Setting | Value |
| --- | --- |
| SDK | `fhirclient@3.0.1`, loaded from jsDelivr |
| Launch type | Patient standalone |
| Client ID | `my_web_app`, inherited public sandbox client |
| Scope | `launch/patient patient/Patient.read patient/AllergyIntolerance.read` |
| Redirect URI | `https://helen-analytics.github.io/FHIR2026/index.html` |
| FHIR server (`iss`) | Generated SMART Health IT R4 simulation URL in `launch.html`, ending in `/fhir` |

The SMART sandbox accepts the public demo client configuration. In a registered environment, register this exact redirect URI and use the client ID issued by that environment. If hosting under a different domain or repository path, update these instructions and its redirect registration accordingly.

### Hosting

The current application is deployed from `main` through GitHub Pages. The repository includes `.nojekyll`. For a fresh deployment, choose **Settings → Pages → Deploy from a branch → main → / (root)**.

## Requirement 1 — Working app and clear purpose

The intended user is a parent or guardian preparing allergy information for a school nurse. The main feature is selecting specific recorded allergies, reviewing a summary, and downloading or printing it for the recipient. This replaces the starter's recent-results screen with an allergy review and sharing workflow.

## Requirement 2 — FHIR data retrieval and use

The app retrieves the selected `Patient` through `client.patient.read()` and retrieves `AllergyIntolerance` records through `client.patient.request('AllergyIntolerance', {flat:true, pageLimit:0})`. The SDK adds the selected patient search parameter and follows Bundle pagination. An AllergyIntolerance's `patient.reference` relates it to the Patient resource. Patient context comes from the SMART token response, rather than a manually typed patient ID.

`index.html` contains the requests in `start()`. `details()` maps the allergen code/text, clinical status, verification status, reactions, severity, criticality and recorded date to the screen and summary. The app keeps source status information visible, including inactive or refuted records if returned, so a user can review them before choosing what to include.

### Example FHIR requests

These requests are relative to the authorized FHIR server base URL (`iss`). `{patientId}` is supplied by SMART patient context.

| Resource | Example request | Response use |
| --- | --- | --- |
| Patient | `GET Patient/{patientId}` | Display name and birth date. |
| AllergyIntolerance | `GET AllergyIntolerance?patient={patientId}` | Display returned allergy entries and prepare the selected summary. |

For Pearly, `{patientId}` is `a85b31e5-8f0c-480d-9e81-67408608dd7a`. The SDK makes these authorized requests through the methods described above.

## Requirement 3 — SMART workflow and settings

`launch.html` creates the sandbox `iss` using its simulation options. Its fixed issuer configures a patient standalone launch. This implementation does not accept a different issuer from a launcher URL.

`FHIR.oauth2.authorize()` starts authorization. The SDK discovers the sandbox's SMART endpoints through its well-known configuration (or metadata where applicable), stores authorization state, and redirects to the authorization endpoint. It uses the public client ID `my_web_app`, requested scopes and redirect URI. The client ID identifies the application. An access token represents granted access. A browser app has no confidential client secret.

The requested scopes are:

- `launch/patient` asks for the selected patient context.
- `patient/Patient.read` requests read/search access to Patient data within patient context.
- `patient/AllergyIntolerance.read` requests read/search access to allergy records within patient context.

The server can grant fewer scopes than requested. A denied allergy request produces a visible loading error and no sharing controls.

The sandbox returns the browser to `index.html` with an authorization code and state. `FHIR.oauth2.ready()` validates/resumes that stored state and completes the authorization-code exchange for an access token when required. The library’s default PKCE setting uses PKCE when the server supports it. The tested sandbox launch sent an S256 code challenge. The SDK retains a verifier and sends it with the authorization-code exchange so the token endpoint can check that the exchange belongs to the app that initiated authorization. The authorized client uses the resulting token when requesting FHIR data. The screen never renders token values.

The redirect URI identifies where the authorization response returns and must match the registered URI. Relative `index.html` in the code resolves to the full URL beside `launch.html`. These SDK calls perform the protocol steps, which must be explained while showing the actual code in the recording.

## Requirement 4 — Accurate and understandable information

The app displays recorded values without assigning new clinical judgments. Missing fields say **Not recorded**. No returned records produces **No allergy records were returned. Allergy status is unknown from this response.** A failed request produces a loading error. These states remain distinct.

Reaction severity and criticality are presented separately. Missing birth dates remain unavailable. Source terminology display/text is preferred, with a code fallback when a label is absent. Record text is escaped before being used in HTML, including in downloaded files.

Changing a selection invalidates the previous preview so a stale summary cannot be exported. Summaries contain only selected entries, plus the patient's name, birth date, source, preparation time and limitations. The print stylesheet limits printing to the preview.

## Requirement 5 — Responsible development

The app requests read/search access to Patient and AllergyIntolerance resources. Its FHIR workflow retrieves records without creating, updating or deleting them.

Use synthetic sandbox patients only. The app and exported summary visibly identify the synthetic educational demonstration. Do not upload real student records to this repository or sandbox.

The browser SDK uses session storage for its SMART state. This prototype does not log tokens, put them in downloaded summaries, or send records to a sharing service. Keep browser storage, token responses, passwords and network authorization headers out of the recording and repository. Sign out when finished. Downloaded summaries contain readable information, so delivery and file handling remain the user's responsibility.

Implementation limitations include sandbox availability, permissions, available records, unverified source completeness and manual summary delivery. The app does not determine treatment, create medication orders, provide an emergency action plan, verify guardianship, verify school recipients, or implement production identity/consent controls. A recorded allergy summary needs review with the student's healthcare team. The public sandbox may change or remove records. The eight curated students fit the intended age range as of December 2026. Their ages change over time.

## Requirement 6 — Patient-facing sharing feature

The parent/guardian selects records once and exports a readable school summary. The recipient can open the HTML file without an app login or retyping the information. Demonstrate both the preview and the downloaded recipient file in the same recording. This implements local file/print sharing. IPS documents, SMART Health Links, QR sharing, recipient authentication and revocation remain possible future improvements.

## Validation and recording

JavaScript syntax was checked locally. Logic tests using DOM stubs and synthetic fixtures passed for selected summaries, escaped source text, missing fields, preview invalidation and empty responses. Subsequent live browser testing completed the SMART sandbox login and approval flow and returned to the deployed app with Alexis Toy's Patient and eight allergy records. The expanded picker displayed all eight students. A second live launch with Theo Abshire verified the unknown-allergy-status message for an empty response. These observations supplement the local logic tests. The downloaded Pearly summary supplied by the author was inspected and contained her name, birth date and one selected wheat allergy, with the synthetic-data label and missing-field wording. Visual display and print layout remain manual checks. The recording, uploaded video access, duration, readability and absence of exposed secrets must be checked separately.

Record 6–8 minutes with OBS Studio and stay below 10 minutes total. Show purpose, actual launch, FHIR requests, SMART configuration/code, missing-data behavior and recipient summary. Watch the uploaded YouTube video and check reviewer access.

## References and AI assistance

- SMART JavaScript SDK API: https://docs.smarthealthit.org/client-js/api.html
- FHIR R4 AllergyIntolerance: https://hl7.org/fhir/R4/allergyintolerance.html
- SMART launch sandbox: https://launch.smarthealthit.org/

AI assisted with adapting the existing SMART starter, implementing the allergy selection/export interface, and drafting documentation. The author must review the code, test the actual sandbox launch and explain the implementation in their own words.

## School-age demo patients

The standalone simulation now restricts the patient picker to these eight distinct existing Synthea records. IDs are deduplicated in the configuration. The app still completes SMART authorization and uses the returned patient context for FHIR requests. The general sandbox directory is unchanged.

| Student | Birth date | Age on December 27, 2026 | Existing allergy records verified |
| --- | --- | --- | --- |
| Alexis Toy | 2018-06-22 | 8 | 8 |
| Daisey Johns | 2015-04-04 | 11 | 8 |
| Ardith Welch | 2014-11-09 | 12 | 8 |
| Theo Abshire | 2016-10-28 | 10 | 0 returned |
| Pearly Schuster | 2016-11-17 | 10 | 1 |
| Hernán Heredia | 2014-11-23 | 12 | 1 |
| Moises Rohan | 2019-03-16 | 7 | 5 |
| Emanuel Carroll | 2014-09-08 | 12 | 9 |

Patient and linked AllergyIntolerance resources were read from the live R4 sandbox. Their Synthea tags were checked. No names, dates or allergy findings were changed. Record counts may change on the public sandbox. If a previous selection persists, sign out of the app and open `launch.html` again to start the updated simulation.

The expanded cohort intentionally includes varied source record counts. Theo Abshire's search returned zero AllergyIntolerance resources when checked. Demonstrate the app's unknown-status message for this case. Zero returned records does not establish no known allergies. The five additional students' ages, Synthea tags and linked allergy counts were verified directly on December 27, 2026.
