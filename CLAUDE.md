# TakeChat public pages — agent instructions

This repository holds the public web pages at legal.takechat.app (README.md). The rulebook and
decisions live in TakeChat-Contracts (`docs/handover/v1.5/`, `docs/adr/`).

- The pages are public: never commit secrets, personal data, child data or internal hostnames.
- Three languages (ADR-008): every text change updates English, German and French in the same pull
  request; German "du" and no ß, French "vous".
- The privacy text follows TakeChat-Contracts `docs/privacy/PRIVACY_NOTICES.md`; a change here that
  is not in that document first is rejected. Legal wording needs owner approval.
- Impersonal writing: pull requests, commits and pages never name the owner personally.
- Run `python3 scripts/check` before every pull request and record the result in it.
- Neutral product references (owner, 2026-12-07; Contracts `docs/WORKING_WITH_CLAUDE.md`, "Neutral
  product references"): PR titles and descriptions, commit messages, code comments, docs and
  interface texts never name other companies' products as a comparison or model; write "as in the
  leading chat apps" or "a leading private messenger". Brand names in conversation are fine as
  examples. Necessary names (the interoperability feature, platform SDKs and protocols, licence
  notices) stay. Reviewers reject changes that break this.
- User manual (owner, 2026-12-07): the help pages are written in TakeChat-Contracts
  `docs/help/` and published here in one step (T299); a help page is changed there first, as the
  privacy text is.
- Rules catalogue (owner, 2026-12-09; TakeChat-Contracts `docs/rules/README.md`, GOV.6): these pages
  hold no coded rules today. A script or page that starts applying one (a limit, redirect rule or
  check) registers it in TakeChat-Contracts `contracts/rules/` and marks it with a `Rule: <id>` comment.
- One topic per commit, Conventional Commit subject, body says why and how it was verified.
