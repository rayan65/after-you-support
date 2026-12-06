# After You support pages (DRAFT, private)

These are the support page (`index.html`) and the privacy policy (`privacy.html`) for **After You**, the iPhone puzzle game. They will be served at https://rayan65.github.io/after-you-support/.

**Build 19 (2026-12-07):** `privacy.html` is Legal's rewrite for the build with analytics (hq `hq/pp-store/LEGAL-LAUNCH-SCREEN-2026-12-07.md` §2; HQ D-74b). It names TelemetryDeck, never says "anonymous", and doesn't call the vendor a "processor". The support page adds "What does Share Usage Data do?". Both pages carry `SUPPORT_EMAIL_PLACEHOLDER` until the owner's support address exists (D-B97).

**Before publishing,** Legal's note 2 applies: TelemetryDeck must confirm in writing that it uses the data only to provide the service. Otherwise "Sharing" takes Legal's fallback sentence.

**Status:** drafts. The repository is private and GitHub Pages is off. They go public only after the owner approves the page text (D-B92). Before that:
- set the effective date in `privacy.html`;
- Legal confirms the policy wording.

**Source:** Copy's text in hq `hq/copy/after-you-store.md` §6 (written for build 16), brought up to build 18 (passing-places 148662e). The changes:
- **Privacy, "What After You Stores":** adds tokens, "a level you left partway so you can carry on" (`openAttempts.v1`) and the play record.
- **Privacy, "Your Level Report" becomes "Your Play Record".** It now names what the record holds (tries, time-outs with pucks home, solve times, the limit, the speed, tokens; no dates or identifiers), the Clear button, and the preview before sharing. Share Report stays in Settings (D-B93).
- **Support:**
  - "Why is the board flipped?" is cut; the flip was removed in build 17.
  - "Why are some levels locked?" now says levels open ten at a time.
  - "I'm stuck" now says Reset keeps the clock going.
  - A new question explains leaving a level partway.
  - The report question is renamed "What is the play record?".
- **Style and layout:** Clearway's page layout, in After You's colours. Media checks it.
