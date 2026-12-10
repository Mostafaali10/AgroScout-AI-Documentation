# UI states and bilingual copy

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Noureen.
> Source of truth: `06-cross-cutting/ui-behaviour.md`. Requirements: NFR-USE-01, NFR-USE-02,
> FR-SETT-05 for the notification surface.

## What this file is for

Every screen behaves the same way when it is loading, empty, broken or offline, and every string
exists in Arabic and English. This file turns the SDD's behaviour rules into one app-wide pattern,
so nine screen designs do not each invent their own spinner, message and retry.

## Questions it must answer

1. How is the four-state pattern implemented once and reused: a widget, a mixin, a base BLoC state?
2. Where does the shell S32 live, and what does it show on every screen?
3. How is the error-code map from the SDD turned into keys, and where do the strings live?
4. What is the language switch, when does it take effect, and what does it do to a cached response?
5. How is right-to-left handled, and what breaks first if it is ignored?
6. What copy does the app own versus what the Backend sends (the disclaimer)?

## Required sections

1. `## The four states`: the widget or pattern, with one worked example screen.
2. `## The shell`: connection state, pending counter, and where it is mounted.
3. `## Message catalog`: the key naming rule, the two files, and the review rule for Arabic text.
4. `## Error keys`: the table from `ui-behaviour.md` line 26, with the key each code maps to.
5. `## Language and direction`: switching, persistence, and RTL layout rules.
6. `## Backend-owned text`: the disclaimer and anything else the app must not translate.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md`: the four states (line 13), the
  error-code map (line 26), the screen decisions (line 49), and what is still open (line 89).
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31: the codes the keys map from.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-05-settings-and-profile.md`:
  FR-SETT-01 to FR-SETT-05, including the language preference and notifications.
- `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements`: NFR-USE-01 and
  NFR-USE-02, the bilingual rule and the no-hard-coded-copy rule.
- `02-System-Design-Document-SDD/01-integration/contracts/I2-results-delivery.md` line 32: the
  disclaimer, which arrives already in the request language.

## What you hand to the other tracks

- To Backend: the list of message keys the app needs, so any new error code arrives with a key
  proposal from the Backend side.
- To the AI track: nothing direct; the agent's reply text is displayed as sent, not translated.

## Done means

- [ ] The four-state pattern is one implementation, and the file shows where it is used.
- [ ] Every code in `ui-behaviour.md` line 26 has a key, and both language files have it.
- [ ] The shell is mounted once and shows connection and pending counts on every screen.
- [ ] The Arabic copy has a named reviewer, because a machine translation of a field message is
      worse than no message.
- [ ] RTL is handled with a rule, not a per-screen fix.
- [ ] The app never translates or stores the Backend's disclaimer.

## Watch out

- `03-Module-Technical-Specifications/03-Flutter/screen-specifications.md` is a stub. The real
  screen decisions are the 35 in `ui-behaviour.md` line 49, and they are not optional.
- No screen may hard-code a user-visible string (NFR-USE-02). That includes the four states.
- The notice in the chat is not the Agent's text and not the app's text: it comes from the Backend
  in the request language (I2 line 32, I5 line 51).

## Open items, do not invent an answer

- The notification surface, until OQ-09 decides the transport: I11 rule 4 allows an in-app surface
  fed by the same payload, and that is the only form designed now.
- The screen-level questions left open at `ui-behaviour.md` line 89.
