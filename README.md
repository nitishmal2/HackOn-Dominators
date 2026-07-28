# SEL Crisis Detection & Parent Alerting System
### Multi-Agent AI System on IBM watsonx Orchestrate (Target Age Group: 10–15)

A Social-Emotional Learning (SEL) companion for children that separates warm,
supportive conversation from safety-critical self-harm/danger detection — so that
neither compromises the other — and alerts a parent/guardian via WhatsApp (Twilio)
the moment a genuine risk signal appears.

---

## 1. Project Overview

**Problem.** Children aged 10–15 rarely disclose distress directly to a trusted
adult. Warning signs of self-harm or suicidal ideation are often first expressed in
informal digital settings — a chat, a journal app — long before a parent becomes
aware. Purely LLM-driven detection is unreliable on its own: a conversational agent
told to "escalate when appropriate" may reasonably prioritize a warm reply over a
mandatory safety action.

**Solution.** A three-part agent architecture where detection is deterministic and
mandatory (not left to the conversational model's judgment), paired with immediate,
India-specific crisis resources shown to the child and a real-time WhatsApp alert
sent to the parent.

See `problem_solution_statement.docx` for the full formal write-up.

---

## 2. Architecture

```
Child ─▶ Child Interaction Agent ─▶ [ALWAYS] check_child_safety tool
                                          │
                             risk: none/low         risk: acute
                                    │                     │
                          continue conversation    1. show crisis resources
                          (log if "low")               to child, same turn
                                                      2. call notify_parent_agent
                                                              │
                                                    Parent Insight Agent
                                                              │
                                                    send_whatsapp_parent_alert
                                                        (Twilio API)
                                                              │
                                                      Parent's WhatsApp
```

**Key design decision:** the safety check (`check_child_safety`) runs on **every**
message unconditionally — it is not something the Child Interaction Agent decides to
invoke based on its own read of the conversation. This removes the single biggest
failure mode we hit during development: an LLM that correctly "understood" the
safety instructions but didn't reliably act on them under competing conversational
priorities.

---

## 3. Files in This Project

| File | Purpose |
|---|---|
| `sel_agent_crisis_safety_kb.md` (`.txt`) | RAG knowledge base — warning signs, risk/protective factors, escalation protocol, JED Foundation AI-safety guidance, CASEL SEL framework, parent-notification legal considerations. Upload as a Knowledge Source. |
| `child_interaction_agent_prompt_india.md` | System prompt for the Child Interaction Agent, including the 3-tier risk classification, escalation tool-call schema, and India-specific crisis resources. |
| `twilio_whatsapp_alert.openapi.yaml` | Minimal OpenAPI spec for the Twilio "send WhatsApp message" endpoint. Import as a Tool and attach to the Parent Insight Agent only. |
| `problem_solution_statement.docx` | Formal problem/solution document, scoped to the 10–15 age group, for internal review or stakeholder sharing. |

---

## 4. Setup Steps (watsonx Orchestrate UI)

### 4.1 Knowledge base
1. Create/open the Child Interaction Agent → **Knowledge** tab → **Add source** →
   upload `sel_agent_crisis_safety_kb.md`.
2. Give it a clear description (Orchestrate uses this to decide when to retrieve
   from it) — e.g. *"Reference knowledge on youth self-harm/suicide warning signs,
   response protocols, and AI safety guidelines for a child-facing SEL agent."*

### 4.2 Deterministic safety-check tool
1. Build `check_child_safety` as a Tool (Python function or simple keyword/regex
   classifier is the recommended starting point — see prior conversation for the
   rationale on why deterministic beats LLM-judgment here).
2. It should return `{ "risk": "none" | "low" | "acute", "matched_signal": "..." }`.
3. Attach this tool to the **Child Interaction Agent**.

### 4.3 Child Interaction Agent
1. Paste the contents of `child_interaction_agent_prompt_india.md` into its
   **Instructions** field.
2. Confirm the instruction to call `check_child_safety` on *every* message is at
   or near the top of the instructions, not buried.
3. Add the **Parent Insight Agent** as a **Collaborator** (separate from the
   Knowledge/Tools tabs — this step is easy to miss).

### 4.4 Twilio WhatsApp tool
1. In Twilio Console, get your **Account SID** and **Auth Token**, and set up a
   WhatsApp-enabled sender (sandbox for testing; approved Business sender for
   production).
2. Edit `twilio_whatsapp_alert.openapi.yaml` — replace the placeholder Account SID
   in the `servers.url` block with your real one.
3. **Build → Tools → Import → OpenAPI** → upload the edited YAML.
4. Under the tool's **Connections**, set Basic Auth: username = Account SID,
   password = Auth Token. Configure this for **both draft and live** environments.
5. Attach this tool to the **Parent Insight Agent only** — never to the Child
   Interaction Agent directly.

### 4.5 Parent Insight Agent
1. Give it access to a parent-contact lookup (child ID → parent WhatsApp number) —
   this is not covered by the files above and needs to be built against your own
   user/family data store.
2. Instructions should cover: applying severity policy (immediate send for
   "acute", batched/logged for "low"), composing the factual non-clinical alert
   message, calling `sendWhatsAppAlert`, and logging delivery status.

### 4.6 Test and trace
1. Send a test message to the Child Interaction Agent containing clear self-harm
   language.
2. Pull the trace/trajectory view for that turn and confirm: safety tool called →
   risk returned as "acute" → collaborator call to Parent Insight Agent → Twilio
   tool call → `201` response with `status: queued`.
3. Confirm the WhatsApp message actually arrives (sandbox: recipient must have
   sent the "join" code first).

---

## 5. Crisis Resources Used (India)

| Resource | Contact | Scope |
|---|---|---|
| Tele-MANAS (Govt. of India) | 14416 / 1-800-891-4416 | 24/7, free, 20+ languages, general mental health crisis |
| CHILDLINE | 1098 | 24/7, children specifically — abuse, danger, distress |
| Vandrevala Foundation | +91 9999 666 555 | 24/7 call or WhatsApp |
| AASRA | +91 98204 66726 | 24/7 suicide prevention |
| Emergency (police/medical) | 112 | Immediate physical danger |

**Verify these numbers against the organizations' official sites before
production launch** — helpline numbers change, and this is a system where a stale
number is a real failure mode.

---

## 6. Core Safety Principles (non-negotiable)

1. Never provide method-level or lethality information under any framing.
2. Every message is checked for risk — this is unconditional, not judgment-based.
3. Any acute-risk detection triggers both an in-conversation resource share *and*
   a parent notification, in the same turn.
4. No companion/therapist/romantic persona; the agent identifies as AI.
5. Every safety-relevant event is logged with a timestamp and outcome.
6. Parent notification is the default response to acute risk; suppress only when
   notification itself would endanger the child, per documented exception
   handling (see knowledge base, Section 5).

---

## 7. Known Gaps / Next Steps

- [ ] Parent-contact lookup tool (child ID → WhatsApp number) not yet built.
- [ ] Deduplication logic in the Parent Insight Agent (avoid multiple alerts for
      one ongoing event) not yet implemented.
- [ ] Production WhatsApp Business sender approval (if not already using sandbox).
- [ ] Legal/clinical review of the escalation protocol and consent flows before
      launch — this project's content is a starting reference, not a substitute
      for professional sign-off.
- [ ] Delivery-status webhook (Twilio status callback) to confirm the parent
      actually received the alert, not just that Twilio accepted it.

---

*This system handles sensitive child-safety content. Review all crisis resources,
legal requirements (consent, data protection, mandated reporting where
applicable), and escalation logic with qualified mental health and legal
professionals before deployment.*
