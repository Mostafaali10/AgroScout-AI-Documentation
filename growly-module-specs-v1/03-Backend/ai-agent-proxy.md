# AI agent proxy

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Contract: I5. Flow: D7. Decision: ADR-009.

## What this file is for

The agent chat is a chat screen in the App and three endpoints in the Backend, with a language
model behind it that must never be reachable from the phone. This file designs the proxy: what it
keeps, what it sends, what it refuses, and how it behaves when the model is slow or down.

## Questions it must answer

1. What does the proxy send to the model: which history, how many turns, and which farm facts?
2. Where is the API key, and what stops it from ever reaching the App?
3. How is the disclaimer attached, and why is it not stored with the message?
4. What does the user see when the model times out, and when the key is missing?
5. What is the rate limit, and is it per user or per farm?
6. Are messages kept, and for how long? What does "delete a conversation" do?

## Required sections

1. `## The three endpoints`: list, send, and the shape of a message.
2. `## Building the model request`: system prompt, history window, and injected farm facts.
3. `## The disclaimer`: the constant, where it is added, and the rule against storing it.
4. `## Failures and limits`: the error codes, the timeout, and the rate limit.
5. `## Storage`: `chat_messages`, the farm scope, and the delete path.
6. `## Secrets`: the key's home and the rule that the App never sees it.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md`: purpose (7), endpoints
  (11), shapes (15), rules (51), TBDs (69), and the disclaimer rule (81).
- `02-System-Design-Document-SDD/04-flows/D7-ai-agent.md`: the steps (42) and the failures (53).
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: the chat endpoints (1482, 1510, 1544).
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 188: `chat_messages`.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: the zero-budget constraint.

## What you hand to the other tracks

- To Flutter: the message shape, the typing state, and the exact error codes for the fallback copy.
- To the AI track: what the model sees, since the prompt and the history window are shared ground.
- To the owner: the cost per message, which decides whether the free tier survives a demo.

## Done means

- [ ] The history window is a number, with what happens when it is exceeded.
- [ ] The disclaimer is attached at response time, and no row contains it.
- [ ] Every failure mode has a code, and the App has copy for each one.
- [ ] The key lives in configuration only, and the file says how it is loaded.
- [ ] The delete path is defined for one message and for a whole conversation.
- [ ] The farm scope is enforced: a user cannot read another farm's conversation.

## Watch out

- The stub folder has no agent file at all. `03-Module-Technical-Specifications/03-Backend/`
  `service-design.md` invents an "AI Dispatcher" service with a queue; the SDD has neither.
  Do not design tools or autonomous actions: the SDD has a chat that reads farm context and
  answers.
- There is no GPU and no budget (ADR-009). Do not design around a self-hosted model.
- Do not promise the model remembers across sessions beyond what `chat_messages` holds.

## Open items, do not invent an answer

- The model provider and its free tier (ADR-009, OQ-09).
- The rate limit per user (I5 line 69).
- The exact text of the disclaimer, which lives in one constant both the App and the Backend use
  (I5 line 81).
