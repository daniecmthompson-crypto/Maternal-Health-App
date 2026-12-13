# My Health Summary — SMART on FHIR Patient App

## 1. App Purpose and Intended User

**My Health Summary** is a patient-facing application that helps an individual view selected health information from their electronic health record in one organized summary and share that summary with another person using a SMART Health Link.

The intended user is a patient accessing their own record through a SMART on FHIR patient-standalone launch. The app retrieves information from the SMART Health IT R4 sandbox, organizes it into sections, creates an International Patient Summary (IPS)-style FHIR document, and can generate a QR code and link for sharing.

The app is based on the supplied SMART patient app starter project. The updated version retrieves several FHIR resource types, displays a broader health summary, and adds encrypted SMART Health Link creation and QR-code sharing.

## 2. Live Application and Repository

- **Application:** https://daniecmthompson-crypto.github.io/Maternal-Health-App/
- **Patient sign-in page:** https://daniecmthompson-crypto.github.io/Maternal-Health-App/launch.html
- **Health check page:** https://daniecmthompson-crypto.github.io/Maternal-Health-App/health.html
- **GitHub repository:** https://github.com/daniecmthompson-crypto/Maternal-Health-App

## 3. Launch Instructions

The app is configured for a **patient-standalone SMART launch** using the SMART Health IT R4 sandbox.

1. Open the patient sign-in page:

   https://daniecmthompson-crypto.github.io/Maternal-Health-App/launch.html

   Reviewers should begin with the patient sign-in page rather than opening `index.html` directly.

2. The launch page starts the SMART Health IT R4 sandbox. The FHIR server base URL is supplied as the `iss` value in the authorization request. In this project, the page constructs that URL using the sandbox's R4 simulator address and launch options.

3. Sign in/select a patient in the sandbox when prompted and approve the requested access.

4. The sandbox redirects the browser to the app's `index.html` page after authorization.

5. The app loads the signed-in patient's information and displays the summary.

6. Select **Create health link** to create an encrypted summary link and QR code. Scan the QR code with another device to open the shared summary.

A successful launch displays the patient's demographic information and the Problems, Allergies, Medications, Immunizations, and Results sections.

### SMART Launch Configuration

The settings are in `launch.html`.

- **Launch type:** Patient standalone. The app starts outside an electronic health record (EHR), and the sandbox supplies the patient context during sign-in.
- **FHIR server (`iss`):** The SMART Health IT R4 simulator. The app constructs the simulator URL in `sandboxIss`; the authorization request passes it as `iss`.
- **SMART configuration discovery:** The SMART on FHIR client library uses the FHIR server's SMART configuration to discover the authorization and token endpoints needed for the launch.
- **Client ID:** `my_web_app`. This identifies the public app to the sandbox. It is not a client secret, password, or access token.
- **Redirect URI:** `index.html`, which resolves to the app's published page:

  https://daniecmthompson-crypto.github.io/Maternal-Health-App/index.html

  The redirect URI registered or accepted by the authorization server must match the app's redirect URI.
- **Authorization function:** `FHIR.oauth2.authorize({...})` starts the SMART authorization process and redirects the browser to the authorization server.
- **Return handling:** `FHIR.oauth2.ready()` runs on the return page. The SMART client library completes the authorization handling, makes the authorized FHIR client available, and supplies the patient context used by the app.

### Requested SMART Scopes

The app requests the following scopes:

| Scope | Purpose |
|---|---|
| `launch/patient` | Requests patient context for the standalone launch so the application can retrieve information associated with the selected patient. |
| `openid` | Supports OpenID Connect authentication and user identity. |
| `fhirUser` | Requests the authenticated user's FHIR identity. |
| `patient/Patient.read` | Allows the application to read patient demographic information, such as name, gender, and date of birth. |
| `patient/AllergyIntolerance.read` | Allows the application to read recorded allergy information. |
| `patient/Condition.read` | Allows the application to read recorded conditions and populate the Problems section. |
| `patient/MedicationRequest.read` | Allows the application to read medication request information and populate the Medications section. |
| `patient/Immunization.read` | Allows the application to read immunization records. |
| `patient/Observation.read` | Allows the application to read observations and populate the Results section. |

These scopes follow the principle of requesting access to the information needed for the application's features. The patient-level read scopes correspond to the FHIR resources displayed in the application.

The authorization server determines which requested scopes are granted. Granted permissions may differ from the scopes requested. The application should only use the permissions granted by the authorization server.

## 4. FHIR Data Retrieval and Use

After authorization, the app uses the SMART client to retrieve the signed-in patient's record from the FHIR server.

| FHIR resource | How the app uses it |
|---|---|
| `Patient` | Displays patient name, gender, date of birth, and calculated age. |
| `Condition` | Populates the Problems section. |
| `AllergyIntolerance` | Populates the Allergies section. |
| `MedicationRequest` | Populates the Medications section. |
| `Immunization` | Populates the Immunizations section. |
| `Observation` | Populates the Results section. |

The app obtains the patient ID from the SMART launch context. It then searches the relevant resource types using that patient ID. This connects the retrieved clinical information to the selected patient.

The resource search function in `index.html` constructs requests using the resource type and patient ID. The request includes a patient search parameter and a record limit of 20:

```javascript
client.request(
  type + "?patient=" + encodeURIComponent(patientId) + "&_count=20"
)
```

The results are collected from the returned FHIR Bundle entries and assembled in the browser into a summary object. The application then displays the information in the matching sections.

The app builds an IPS-style FHIR document as a document Bundle. It includes a Composition resource and references the patient and the retrieved clinical resources in the appropriate sections.

The SMART Health IT sandbox used for this project does not implement the Patient `$summary` operation, so the app assembles the summary from individual FHIR resource searches.

Each resource search requests up to 20 records. The app does not currently provide pagination.

## 5. SMART Authorization Workflow

The launch process follows the SMART on FHIR authorization pattern:

1. The patient opens `launch.html`.
2. The app calls `FHIR.oauth2.authorize()` with the FHIR server (`iss`), client ID, requested scopes, and redirect URI.
3. The browser is redirected to the sandbox's authorization page.
4. The patient signs in/selects a patient and authorizes the requested access.
5. The authorization server redirects the browser to the app's exact redirect URI with an authorization response.
6. The SMART client library handles the authorization response and authorization code exchange, obtaining the access token as needed.
7. `FHIR.oauth2.ready()` completes the authorization handling and makes the authorized client available to the app.
8. The app uses that client to make authorized FHIR requests in the context of the selected patient.

The authorization code is part of the authorization process. It is exchanged through the SMART client library to obtain an access token. The access token allows the application to make authorized requests to the FHIR server according to the permissions granted.

The app uses the `fhirclient` JavaScript library (version 3.0.1) to support the SMART authorization and FHIR client workflow.

The app does not contain a hard-coded client secret, password, or access token in its source code. Authorization and token handling are managed through the SMART client library.

## 6. Information Display, Missing Data, and Limitations

The app displays the information returned by the sandbox in separate sections.

If a resource search succeeds but returns no entries, the app displays:

**"No information recorded in this section."**

If a resource search fails, the app displays:

**"Unable to load this information. Please try again."**

This distinction is important: an empty or unavailable section should not be interpreted as proof that a patient does not have a condition, allergy, medication, immunization, or result.

Known limitations include:

- The app uses a demonstration SMART Health IT R4 sandbox and its available test records; it is not connected to a production medical record.
- The sandbox does not support Patient `$summary`, so the app assembles an IPS-style document from separate resource searches.
- Each resource search requests up to 20 records. The app does not currently provide pagination or a complete longitudinal record.
- The information shown depends on what the sandbox returns and what access the authorization server grants.
- The app is an educational demonstration, not a medical device or a substitute for professional clinical review. Information should be verified with the patient's healthcare provider.

## 7. Requirement 6: Kill the Clipboard — SMART Health Link and QR-Code Sharing

The app includes a patient-facing health information sharing workflow that addresses the Kill the Clipboard requirement.

When the user selects **Create health link**, the app:

1. Assembles the retrieved information into an IPS-style FHIR document Bundle.
2. Encrypts the document in the browser using authenticated encryption (AES-256-GCM).
3. Sends the encrypted document to the public SMART Health Link demonstration API.
4. Creates a SMART Health Link that contains the link information and decryption key.
5. Displays a shareable viewer URL and a QR code.

The recipient can scan the QR code or open the link to view the shared summary. The link is designed to make it easier to share a portable health summary rather than manually re-entering the same information.

The recipient experience was tested by scanning the generated QR code with a phone and confirming that the summary opened.

**Demo limitation:** The app uses a public SHL demonstration server so the workflow can be tested without setting up a separate hosting service. This is for educational demonstration only. The demonstration service is not represented as a production hosting solution. A real deployment would require an appropriately secured, supported hosting environment and a privacy/security review.

**Future improvements:** Potential improvements include using a dedicated, production-ready SMART Health Link hosting service, expanding the types of health information included, and conducting additional security and interoperability testing before real-world use.

## 8. Responsible Development and Privacy

- The project uses test patient data from the SMART Health IT sandbox, not real patient records.
- The client ID in `launch.html` is a public client identifier, not a secret.
- The app does not include a hard-coded client secret, password, or access token in the source code.
- The SMART Health Link workflow encrypts the summary before sending it to the demonstration hosting service.
- A generated health link should be treated as sensitive because it provides access to the shared health summary. Do not post a real patient's link or QR code publicly.
- The public demonstration service and sandbox are used only to demonstrate the workflow; the app is not approved for real-world clinical use.

## 9. Main Project Files

| File | Purpose |
|---|---|
| `index.html` | Displays the patient summary, retrieves FHIR resources, assembles the IPS-style document, and creates the SMART Health Link and QR code. |
| `launch.html` | Starts the patient-standalone SMART authorization flow. |
| `health.html` | Provides a basic GitHub Pages hosting check. |
| `.nojekyll` | Helps GitHub Pages serve the repository files as-is. |
| `README.md` | Documents the app, configuration, launch, data use, sharing workflow, and limitations. |

## 10. Testing Checklist

- [x] Open the published patient sign-in page.
- [x] Complete patient-standalone sign-in through the SMART Health IT R4 sandbox.
- [x] Generate a SMART Health Link.
- [x] Display the QR code and shareable viewer link.
- [x] Return to the app and display the patient summary.
- [x] Display the Problems, Allergies, Medications, Immunizations, and Results sections.
- [x] Scan the QR code with a phone and confirm that the shared summary opens.
- [x] Updated the application to distinguish successfully retrieved empty results from failed resource requests.
