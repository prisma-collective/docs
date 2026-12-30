# Layer 2: Vault Review, Redaction and Repository Publishing

Within **48 hours** of an interview in the **Lagos Hub**, **Nairobi Hub** or **Buenos Aires Hub**, the Local Project Team interviewer and the hub's designated Vault Reviewer turn the raw recording or notes into a structured, privacy-checked research record using PRISMA's [Process Infrastructuring](/en/processes/process-infrastructuring) and [AT Protocol Publishing](/en/processes/process-infrastructuring/publishing/atproto) tools.

---

### 1. How the Hub Vault Web Form and 48-hour review work

1. **Wallet sign-in and upload to the encrypted Hub Vault (`Private` by default).**
   - The Local Project Team signs in to the **Hub Vault Web Form** with its dedicated project wallet and uploads the interview recording and structured notes (`events-cli` integration is documented separately as confirmed by the CLI engineering lead).
   - Every new file starts as **Private** ("zero raw data leaves the hub vault"). Original audio, video and unedited transcripts never leave the vault under any [Consent Choice](/en/events/cpc/organising/enrolment/form-guidance/local-stakeholders).
   - **Pre-fieldwork dry run:** Before Interview #1, each Local Project Team runs one end-to-end fictional test upload inside the Hub Vault using the [Fictional Practice & Testing Samples](/en/events/cpc/organising/synthetic-interview-test-samples), followed by one real pilot interview per hub reviewed jointly with the Project Lead before scaling to Interviews #2–15.
2. **On-server transcription and identifier flagging.**
   - Once the filter step is active on the hub server, Whisper runs locally to transcribe the audio in memory without writing plain audio to disk.
   - Fixed regex rules and a local language model on the hub server highlight personal names, job titles, contact details (including spaced phone digits, URLs, or spelled-out email addresses) and any third parties mentioned during the conversation.
3. **Joint human review and redaction on `/review`.**
   - The interviewer and the Hub Vault Reviewer inspect the draft together on the vault review screen (`/review`) and fill in the structured findings.
   - **Hard redaction check:** if the participant chose an anonymous option (`Research` [maps to M1 Confidential Synthesis] or `Anonymous public` [maps to M1 Role-Only Anonymised]), the vault review screen blocks approval while any flagged name, third-party reference or contact detail remains unredacted. Reviewers can keep the participant's pre-recorded visibility choice or make it more private, never more public.
4. **Where the finished record lives (and post-ingest `CIP-0020` batch anchoring).**
   - **`Private` and `Research` records:** stay permanently inside the **Encrypted Hub Vault** (`apps/vault`) and are never written to an AT Protocol repository. `Research` transcripts are available only to the Cardano Product Committee and authorised project researchers through the vault's authenticated login.
   - **`Anonymous public` and `Public named` records:** once consent, redaction, and (for `Public named`) written quote check-back are confirmed, the Hub Vault Reviewer signs in with their dedicated project wallet (`authorDid`) and publishes the approved record into the hub/team repository (`consentScope` set to `"anonymous"` or `"public"`).
   - **Post-ingest `CIP-0020` batch anchoring:** Cardano `CIP-0020` on-chain transaction metadata batching is not a prerequisite blocker for starting fieldwork; it follows asynchronously after verified ingest and publication.

---

### 2. Lexicon structure (`events.prisma.evidence.interview`), `eventId` namespace finalisation, and analytical fields

In `at-pds` and `at-tap` today, the working interview record structure is `events.prisma.evidence.interview` (`text`, `consentScope` [currently `"anonymous"` or `"public"`, expanding to the full four-choice consent model once locked], `topic: "interview"`, `media: { sha256, mimeType, kind }`, `recordedAt`, `authorDid`, `createdAt`), alongside `events.prisma.hub.profile` and `events.prisma.hub.team` ([PRISMA Lexicons](https://github.com/prisma-collective/at-tap/tree/main/lexicons/events/prisma/evidence)).

**Pending `eventId` namespace finalisation and Lexicon PR:** The final Lexicon namespace for interview records is currently being finalised by the Infrastructure Lead (Tobias Fechner) to incorporate `eventId` directly into the namespace. Extended research analysis fields (such as Decision Gate tags, regulatory certainty pairings, and provisional CASS ratings) will be introduced via a dedicated Lexicon pull request once the core `eventId` namespace is locked. Until that Lexicon pull request lands, the five analytical sections below are captured inside the encrypted vault draft and structured into the approved `text` markdown body:

* **1. Provenance and consent header:** the participant's code and Vault withdrawal code, hub and team repository identifiers, reviewer wallet identifier (`authorDid`, [Cardano DIDs](/en/processes/enrolment/dids/overview)), region and city, Question Pack used, safe role label, Cardano affiliation, chosen privacy tier (`Private`, `Research`, `Anonymous public`, or `Public named`), and the Vault cryptographic fingerprint (`media.sha256` and 12-month deletion ceiling).
* **2. Hypothesis signal summary:** which regional hypothesis (`H1–H7`) was tested, the per-interview directional signal (`Supports`, `Revises`, `Contradicts`, or `Inconclusive`), the local incumbent system compared, and key concrete takeaways captured in the same-day [Post-Interview Summary](/en/events/cpc/organising/post-interview-summary).
* **3. Evidence across the eight decision gates:** structured findings linked to the relevant decision gates and Regional Adoption Readiness dimensions, with redacted quotes and a confidence rating (`High`, `Medium` or `Low`).
* **4. Adoption signal rating:** a description of any concrete adoption signal observed, the type of evidence behind it, the proposed Cardano Adoption Signal Standard tier (`Tier 1` to `Tier 4`), and whether independent corroboration is still needed.
* **5. Legal, infrastructure and cross-RFP notes:** any statute or central bank circular cited, whether a local lawyer needs to confirm the point, ratings across the eight infrastructure categories (`Met`, `Partially Met`, `Unmet`, `Unknown` or `Dependent on Another Workstream`), warm introductions offered, and handoffs to other Cardano Product Committee research tracks.

For the three ready-to-use fictional testing packages used before Interview #1, see [Fictional Practice & Testing Samples](/en/events/cpc/organising/synthetic-interview-test-samples). For the day-to-day hub workflow, see [Fieldwork Process & Slots](/en/events/cpc/organising/conduct-ingest-sprint).
