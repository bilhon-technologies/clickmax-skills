---
name: clickmax-ai-agents
description: Use when the user wants to create, configure, publish, turn on/off or place an AI agent (AI SDR) on WhatsApp/Instagram/Telegram/Webchat connections in Clickmax, edit its persona, hand-off rules, knowledge or deployment settings.
---

## When this applies

Building or changing an AI agent of Meus agentes and where it works. Agent = who it is (persona, model, hand-off rules, knowledge). Deployment ("posto") = where and how it works (connections, pipeline, hours, follow-up, audience).

Not this skill:

- why the SDR did/did not answer, performance → `clickmax-ai-sdr-observability`
- the conversations themselves → messaging/inbox skills

## Key assumptions

- Agent runs on the customer's own provider key (OpenAI/Anthropic/Google Gemini). No key in `ai_agents_credentials_list` → still build it: create without `credentialId`/`modelId` (draft), then tell the user what is missing (connect an OpenAI, Anthropic or Google Gemini key in Central de contas > Chaves de IA, pick it on the agent in Modelo e parâmetros). Never ask for the key in chat.
- Without a key: persona, rules, model choice later, deployment and follow-up all save; publish, activate, test and knowledge (`ai_agents_knowledge_*`) answer 409 `AI_AGENT_NO_CREDENTIAL` → keep the FAQ/URLs in the summary to add after the key.
- Agent lifecycle: `draft` (created) → `ai_agents_publish` → `active` ⇄ `paused`. Edits (`ai_agents_update`) apply at once, also on an active agent.
- Deployment lifecycle: `draft` → `ai_agents_deployments_activate` → `active` ⇄ `paused`. Needs an active agent. `channelInstanceIds: []` → gets no new conversations, only ones another agent transfers by escalation rule (`transfer` target `agent`); meant to answer contacts directly → say the channel is missing.
- It answers contacts only when agent `active` AND deployment `active`.
- There is no suggest/draft mode: an active agent on an active deployment sends to contacts by itself, nobody reviews the messages. `autonomy` in the output only mirrors the deployment status.
- Role available today: `sdr_inbound` only. Channels: WhatsApp, Instagram, Telegram, Webchat (`channel_instances_list`).
- `allow*` abilities (schedule meetings, create tasks, custom fields, tags) and audience ("Com quem o agente conversa": after meeting, upcoming meeting, won opportunity, owned opportunity, human elsewhere) default ON. Turning an audience switch off makes the agent stay silent for those contacts.
- Knowledge: URL, FAQ and documents via tools. Max 50 sources per agent. A document the user attached in the chat (or one in the Drive) goes in as the original file by its Drive id — never retype its text as FAQ or ask the user to upload it in the app when the id exists.

## Thought process

1. New agent or existing one? Existing → `ai_agents_list` (`search`) → `ai_agents_get` before editing.
2. Missing essentials for create: name, persona (what it sells, tone, what to qualify, when to hand off), key + model only when the account has a key. Ask for business facts; never invent prices, policies or guarantees. Persona ≤100,000 chars, but keep it under ~30,000: it goes in full into every reply (cost, worse rule-following). Long reference material (catalog, FAQ, policy, PDF) → knowledge, not persona.
3. Placement: which connections, which pipeline/stage receives the opportunities, hand-off team, business hours. Ask only what the user cares about; defaults are safe.
4. Going live is the user's decision: publish and activate each need explicit consent, and the user must know the agent will then answer contacts by itself.

## Execute guide

- Create end to end: `mcp__plugin_clickmax_clickmax__ai_agents_credentials_list` → `mcp__plugin_clickmax_clickmax__ai_agents_models_list({ credentialId })` (prefer `curated` + `available`; no key → skip both) → `mcp__plugin_clickmax_clickmax__ai_agents_create` → optional `mcp__plugin_clickmax_clickmax__ai_agents_knowledge_add_faq` / `mcp__plugin_clickmax_clickmax__ai_agents_knowledge_add_url` / `mcp__plugin_clickmax_clickmax__ai_agents_knowledge_add_file` → `mcp__plugin_clickmax_clickmax__ai_agents_deployments_create({ agentId, role: 'sdr_inbound', channelInstanceIds, ... })`. Stop there and summarize; publish/activate only after the user says go.
- Go live: `mcp__plugin_clickmax_clickmax__ai_agents_publish` → `mcp__plugin_clickmax_clickmax__ai_agents_deployments_activate`. Before asking, say plainly that from then on the agent answers contacts by itself on those connections.
- Attached document as knowledge ("usa esse PDF como playbook/base de conhecimento"): take `drive_file_id` from that document's `<document>` tag → `mcp__plugin_clickmax_clickmax__ai_agents_knowledge_add_file({ agentId, fileId })` (after create, for a new agent). No `drive_file_id` (Drive off or upload failed) → ask the user to add it in Meus agentes > Conhecimento. Document in the Drive, not attached → `mcp__plugin_clickmax_clickmax__drive_search` for the id. You may still use the text read in the chat to write the persona; the file itself is the knowledge.
- Edit persona: `mcp__plugin_clickmax_clickmax__ai_agents_get` → change the text the user asked → `mcp__plugin_clickmax_clickmax__ai_agents_update({ persona })`. Escalation is replaced whole: send every rule to keep (reuse existing `id`s).
- Audience/abilities/follow-up/hours: `mcp__plugin_clickmax_clickmax__ai_agents_deployments_update`; `null` clears pipeline, stage, calendar, team or follow-up.
- Stop now: `mcp__plugin_clickmax_clickmax__ai_agents_pause` (everywhere) or `mcp__plugin_clickmax_clickmax__ai_agents_deployments_pause` (one deployment). No confirmation needed.
- Delete = `mcp__plugin_clickmax_clickmax__ai_agents_delete` | irreversible: stops every deployment + removes its knowledge from the provider | name the agent and get approval first; just stopping it → pause instead.
- Routine task ("todo dia às 9h, veja quem sumiu e retome"): `mcp__plugin_clickmax_clickmax__ai_agents_deployments_list` → `mcp__plugin_clickmax_clickmax__ai_agents_routine_tasks_create({ deploymentId, title, instruction, scope, action, weekdays, minute, maxContacts })`. Pick `act` only when the user asks the agent to message contacts; listing/summarizing = `notify`; unsure = `suggest`. Check with `mcp__plugin_clickmax_clickmax__ai_agents_routine_tasks_list`; `mcp__plugin_clickmax_clickmax__ai_agents_routine_tasks_run` runs it now (once a day).

## Report

- Say the state that matters to contacts: "rascunho — ainda não responde ninguém", "ativo, respondendo sozinho no WhatsApp X", "pausado".
- After create, list what is still missing to go live: key, connection, publish, activate.

## Warnings

- Editing an active agent or deployment changes live conversations immediately — say it before applying (both updates ask for approval).
- FAQ answers are repeated to contacts as fact: only use answers the user gave or confirmed.
- `AI_KNOWLEDGE_NO_TEXT` = scanned PDF: ask for a version with selectable text. `AI_KNOWLEDGE_UNSUPPORTED_FILE` = the agent provider does not read that type (DOCX on Anthropic/Google): ask for PDF or TXT. Over 20 MB → ask the user to split the file.
- A 409 on publish/activate = agent without key (`AI_AGENT_NO_CREDENTIAL`) or agent not published/active; say which one the user must fix, do not retry blindly.
- Key errors are the user's to fix, never "service down", never retried: `AI_INVALID_API_KEY` = provider refused the key (check it is correct and active in the provider account); `AI_KEY_UNREADABLE` = Clickmax cannot read the saved key (add the same key again in Chaves de IA, it replaces the saved one, then test; or pick another key for the agent). Both block models, create/publish, knowledge and tests until fixed.

## Anti-patterns

- Activating "só para testar" or "para sugerir respostas": activating means it answers real contacts by itself — say so; test on a connection with no real traffic instead.
- A routine task with `action: 'act'` when the user only asked for a report: it writes to real contacts every run.
- Writing a long generic persona instead of the user's business facts.
- Creating a second agent when the user wanted to place the existing one on another connection (that is a deployment).

---

Clickmax skill revision: `22ab2f307171`
