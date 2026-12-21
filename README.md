<p align="center">
  <img src="logo.png" alt="Minimo" width="96" height="96">
</p>

<h1 align="center">Minimo MCP server</h1>

<p align="center">
  Run email, WhatsApp, SMS and automations from Claude, ChatGPT, Cursor or any MCP client.<br>
  <a href="https://www.minimo.it/mcp">minimo.it/mcp</a> ·
  <a href="https://docs.minimo.it/guides/connect-your-agent">Docs</a> ·
  <a href="https://www.minimo.it">minimo.it</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/io.github.thebareminimo/minimo"><img src="https://glama.ai/mcp/connectors/io.github.thebareminimo/minimo/badges/score.svg" alt="Minimo MCP connector on Glama"></a>
</p>

---

[Minimo](https://www.minimo.it) is a customer messaging platform for SaaS and small businesses: email and
WhatsApp campaigns, transactional email, SMS, automations, a shared inbox and AI support assistants, on top of
your own contact data. The Minimo MCP server lets your AI assistant do all of it for you, in plain words:
"send a welcome email to everyone who signed up this week", "build an automation that reminds trial users on
WhatsApp the day before it ends", "how did last week's campaign do?", "answer the open WhatsApp conversations".

This repository documents the server and holds its registry metadata. **The server itself is hosted by Minimo
and is closed source**: there is nothing to install or run, you connect to the URL below.

| | |
|---|---|
| **Endpoint** | `https://api.minimo.it/mcp` |
| **Transport** | Streamable HTTP (stateless) |
| **Auth** | OAuth 2.1 "Sign in with Minimo" (dynamic client registration, PKCE), or a Bearer API key with the `mcp:invoke` permission |
| **Tools** | 170 (77 read-only), all prefixed `minimo_` |
| **Cost** | Free to connect. Sending uses your Minimo plan; a free account is created when you sign in for the first time, no card needed |
| **Maker** | The Bare OÜ (Estonia), the company behind Minimo |

## Connect

### Claude (claude.ai, Claude Desktop)

Settings → Connectors → **Add custom connector**. Name `Minimo`, URL `https://api.minimo.it/mcp`.
Press **Connect**, then **Authorize** in the Minimo window. No API key needed.

### Claude Code

```bash
claude mcp add --transport http minimo https://api.minimo.it/mcp
```

On first use a browser window opens: click **Authorize**. For headless or CI use, pass a key instead:

```bash
claude mcp add --transport http minimo https://api.minimo.it/mcp \
  --header "Authorization: Bearer mn-YOUR-API-KEY"
```

### ChatGPT

Settings → Apps & Connectors → enable **Developer mode** → **Add connector** with URL
`https://api.minimo.it/mcp`, authentication **OAuth**, then **Authorize**.

### Cursor

`.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "minimo": {
      "url": "https://api.minimo.it/mcp"
    }
  }
}
```

### VS Code

```json
{
  "servers": {
    "minimo": {
      "type": "http",
      "url": "https://api.minimo.it/mcp"
    }
  }
}
```

### Plugins and extensions

This repository is also a ready-made plugin that only adds the Minimo MCP server (no code runs locally):

- **Claude Code plugin**: `/plugin marketplace add thebareminimo/minimo-mcp`, then `/plugin install minimo@minimo`.
- **Gemini CLI**: `gemini extensions install https://github.com/thebareminimo/minimo-mcp`
- **Grok Build**: `.grok-plugin/plugin.json` + `.mcp.json`.

### Any other client (API key)

Clients that cannot run an OAuth sign-in can send an API key as a header:

```json
{
  "mcpServers": {
    "minimo": {
      "url": "https://api.minimo.it/mcp",
      "headers": { "Authorization": "Bearer mn-YOUR-API-KEY" }
    }
  }
}
```

Create the key in [app.minimo.it](https://app.minimo.it) → **Developer → API keys** with the
**MCP (AI agent)** permission (`mcp:invoke`), or copy it from **Settings → Mo & MCP**. A key belongs to one
workspace. Treat it like a password.

## Try it

This prompt only reads, and proves the connection end to end:

```text
Using Minimo: how many contacts do I have, what segments exist, and which email templates are ready to send?
```

More things to ask:

- "Write a branded welcome email for new users and save it as a template."
- "Create an automation: when a trial ends, wait one day, send a WhatsApp reminder, and an email if they did not upgrade."
- "Show me last month's campaigns with open and click rates."
- "List the unread WhatsApp conversations in my inbox and draft a reply to each."
- "Connect my sending domain example.com and tell me which DNS records to add."

## Safety by design

- **Drafts first.** Automations and campaigns are created as disabled drafts, and the agent is instructed to send
  only after you say so. That instruction is not a technical lock.
- **Preview first, then `confirm: true`.** `minimo_campaign_send`, `minimo_whatsapp_campaign_send-from-template` and
  `minimo_contact_send-email` work in two steps. The first call, without `confirm`, sends and creates nothing and
  returns a normal (non-error) result with `confirmRequired: true` and a preview of what would go out: the content,
  the sender, who would receive it (masked, with an audience size for campaigns) and warnings. To send, the agent
  repeats the same call with `confirm: true`. `minimo_sms_send` and `minimo_inbox_reply` also return a preview and
  send nothing without `confirm: true`. `minimo_campaign_schedule` has no preview: it refuses to run without
  `confirm: true`. In `minimo_whatsapp_campaign_send-from-template`, a `segmentId` that is not a segment id is refused
  (400) when confirmed, instead of sending to all contacts; with no `segmentId` it still sends to all contacts with
  WhatsApp consent, and the preview warns about it. The agent sets `confirm` itself, so your MCP client's own
  approval prompt is the human check.
- **Tools that act immediately.** `minimo_automation_set-active` takes effect at once. It is limited only by the other
  layers: your account's API key, consent rules, wallet, Meta template approval and tier limits, and delivery guards.
  If you let agents run unattended, limit who holds the key and what the agent is allowed to call.
- **Test sends.** `minimo_email_send-test` sends a "[TEST]" copy of a template to up to 5 addresses you give it. It does
  not check that they are your own.
- **Consent is enforced on marketing sends.** Marketing campaigns and automation emails only reach contacts with
  marketing consent; opt-outs are honoured. One-to-one emails (`minimo_contact_send-email`) and test sends are not
  marketing and do not go through the consent check.
- **Scoped access.** Every connection is scoped to one workspace. Tools carry MCP annotations
  (read-only / destructive / idempotent) so clients can auto-approve reads and ask before writes. The send tools
  are annotated as non-destructive, so a client set to auto-approve non-destructive tools would approve them too.
- **Answers in your language.** The server's instructions tell the agent to reply in the language you write in.

## Tools

170 tools, grouped by area. The tool list is loaded when a chat starts: if a new tool is missing, open a new chat.

### Contacts, lists and segments (24)

| Tool | What it does |
|---|---|
| `minimo_contact_upsert` | Create or update a contact in the authenticated company. |
| `minimo_contact_delete` | Soft-delete a contact by numeric id in the authenticated company. |
| `minimo_contact_opt-out` | Opt a contact out of MARKETING messages in the authenticated company. |
| `minimo_contact_get` | Look up a contact by email or numeric id, scoped to the authenticated company. |
| `minimo_contact_search` | Substring search over the authenticated company's contacts (email, phone, status, source, custom fields). |
| `minimo_contact_count` | Count contacts in the authenticated company. |
| `minimo_contact_breakdown` | Count contacts grouped by a single field value. |
| `minimo_segment_create` | Create a named segment (filtered contact list) in the authenticated company. |
| `minimo_segment_list` | List every segment (filtered contact list) in the authenticated company. |
| `minimo_segment_search` | Search segments in the authenticated company by partial name (case-insensitive substring match). |
| `minimo_list_list` | List every MARKETING LIST (static contact list: CSV imports, manual groups, Zapier-subscribed lists) in the authenticated company. |
| `minimo_list_create` | Create a new MARKETING LIST (static contact list) in the authenticated company by name. |
| `minimo_list_subscribe` | Bulk-subscribe contacts into a MARKETING LIST in the authenticated company, CONSENTED CONTACTS ONLY. |
| `minimo_segment_download-link` | Returns a clickable URL the user can open in their browser to download a segment's (or static contact list's) contacts as a CSV file. |
| `minimo_contact-view_list` | List the saved contact views of the current company: the tabs on the Contacts page, in tab order (the first tab, "All Contacts", is built in and not listed). |
| `minimo_contact-view_create` | Create a saved contact view: a new tab on the Contacts page that always shows a slice of the contacts, laid out as a list or as a board. |
| `minimo_contact-view_update` | Change a saved contact view (a Contacts tab): its contacts (`filter`), name, icon, layout (`viewType` list/board), board grouping (`groupBy`), the fields shown… |
| `minimo_contact-view_delete` | Remove a saved contact view (a Contacts tab). |
| `minimo_custom-field_list` | List every custom field defined in the authenticated company. |
| `minimo_custom-field_plan-dynamic-from-prompt` | Plan a computed (Dynamic) custom field from a NATURAL-LANGUAGE description of the value and dry-run a preview, in one call; nothing is persisted. |
| `minimo_custom-field_save-planned` | Persist a computed (Dynamic) custom field whose plan + preview the user just confirmed via minimo_custom-field_plan-dynamic-from-prompt, then backfill it for every… |
| `minimo_custom-field_create-from-query` | Create a computed custom field from an EXPLICIT SQL SELECT against the company's connected database, for agents that know the schema and the exact logic (joins,… |
| `minimo_custom-field_get-backfill-status` | Check how far the values of a computed custom field have been written onto the contacts, after minimo_custom-field_create-from-query answered with backfill 'running'. |
| `minimo_contact_send-email` | Send ONE email to ONE contact now (a personal/1:1 email, not a campaign), at parity with "Send email" in the contact panel. |

### Email templates and editing (24)

| Tool | What it does |
|---|---|
| `minimo_email-template_create` | Generate a transactional email template from a natural-language prompt and persist it. |
| `minimo_template_search` | Search the authenticated company for existing email templates, campaign emails and automation emails by name. |
| `minimo_template_get` | Inspect one existing email by id (from minimo.template.search). |
| `minimo_template_make-active` | Make the draft of a transactional email or an email campaign the version in use. |
| `minimo_template_list` | List the company's emails (default 'template' = transactional), each with the variables ({KEY} custom fields) and CTA links it uses. |
| `minimo_template_set-name` | Rename an email: a transactional template (from minimo.template.search / minimo.template.list) or, with scope 'automation', an automation's email (ids under `emails`… |
| `minimo_template_set-description` | Set or clear the free-text description note on a transactional template (from minimo.template.search / minimo.template.list): a short summary of what it's for or… |
| `minimo_template_set-category` | Set the category of a transactional template (from minimo.template.search / minimo.template.list) or, with scope 'automation', of an automation's email (ids under… |
| `minimo_template_set-subject` | Set or clear the subject line of a transactional template (from minimo.template.search / minimo.template.list) or, with scope 'automation', of an automation's email… |
| `minimo_template_set-background` | Set the WHOLE-EMAIL background color of a transactional template (from minimo.template.search / minimo.template.list). |
| `minimo_template_set-preview` | Set or clear the preview (preheader) text of a transactional template (from minimo.template.search / minimo.template.list) or, with scope 'automation', of an… |
| `minimo_template_set-header-logo` | Enable or disable the LOGO in an email's header: a transactional template (from minimo.template.search / minimo.template.list) or, with scope 'automation', an… |
| `minimo_template_set-sender` | Set or clear the per-email sender of a transactional template (from minimo.template.search / minimo.template.list) or, with scope 'automation', of an automation's… |
| `minimo_template_set-reply-to` | Set or clear the per-email Reply-To of a transactional template (from minimo.template.search / minimo.template.list) or, with scope 'automation', of an automation's… |
| `minimo_email_edit` | Edit an existing email by id: a transactional template, or with scope 'automation' the email of an automation step (ids under `emails` in the… |
| `minimo_email-component_list` | List the company’s reusable email components (sections saved once and reused across emails: a legal footer, a CTA block, a signature…). |
| `minimo_email-component_get` | Get one reusable email component with its full section JSON (email-engine shape), e.g. |
| `minimo_email-component_usage` | Which emails use a component, and how many of them an update would change (campaigns already submitted or sent never change). |
| `minimo_email-component_create` | Save a section of an email as a reusable component. |
| `minimo_email-component_update` | Change a reusable component everywhere it is used. |
| `minimo_email-component_insert` | Add an instance of a reusable component to an email: after the section `afterSectionUuid`, at `index` (0 = top), or at the end. |
| `minimo_email-component_detach` | Detach a component instance in an email: the section keeps its content but is no longer linked to the component, so it can be changed only here with `ai.email.edit`. |
| `minimo_email_send-test` | Send a TEST copy of an email (by templatemessage id: works for transactional templates, automation emails and campaign emails) to one or more addresses, so the user… |
| `minimo_email_smart-cooldown` | Read or change Send Intelligence, the Smart Cooldown setting for marketing email in the authenticated workspace. |

### Campaigns (email, SMS, WhatsApp) (8)

| Tool | What it does |
|---|---|
| `minimo_campaign_create-from-prompt` | Create an EMAIL or SMS campaign DRAFT (never sent/scheduled here: send with minimo_campaign_send or schedule with minimo_campaign_schedule after confirmation). |
| `minimo_campaign_get-creation-status` | Check a campaign-creation job started by minimo_campaign_create-from-prompt (which returns the job_id when generation is still running). |
| `minimo_campaign_send` | SEND an existing campaign for REAL to the audience configured in the version in use (all contacts, or the segment/list): email is submitted for preflight and may… |
| `minimo_campaign_schedule` | SCHEDULE an existing campaign (email or SMS) to send automatically at a future time. |
| `minimo_campaign_list` | List the authenticated company's marketing campaigns bucketed into `sent` (cap 10, ordered newest-first), `scheduled` (cap 5) and `drafts` (cap 5, template exists but… |
| `minimo_campaign_get-performance` | Return a single campaign's numbers, identical to its page in Minimo: over EVERY send of the campaign (all batches, all time; test sends excluded): `sent`,… |
| `minimo_campaign_get-deliverability` | Return the deliverability + engagement roll-up for a single campaign over EVERY send of it (all batches: the same `sent`/`opened`/`clicked` as… |
| `minimo_whatsapp_campaign_send-from-template` | Create and send a WhatsApp campaign using an APPROVED template to an audience. |

### Automations (20)

| Tool | What it does |
|---|---|
| `minimo_automation_create-from-prompt` | Start generating a complete email automation from a natural-language prompt; it is persisted as a DRAFT (enabled:false) that the user reviews and enables in the… |
| `minimo_automation_get-creation-status` | Check an automation-creation job started by minimo_automation_create-from-prompt (which returns the job_id). |
| `minimo_automation_get` | Read the full graph of ONE automation (id from minimo_automation_list or the create result): title, enabled state, replaceRunning run mode, and every node with what… |
| `minimo_automation_delete-draft` | Delete an automation (id from minimo_automation_list or the create result). |
| `minimo_automation_restore` | Restore a soft-deleted automation (the inverse of minimo_automation_delete-draft; also works for automations deleted from the Minimo builder). |
| `minimo_automation_list` | List the authenticated company's automation flows, bucketed into `active` (enabled) and `drafts` (disabled). |
| `minimo_automation_get-performance` | The numbers of ONE automation in a period, identical to its performance view in Minimo: `sent`, `delivered`, `opened`, `clicked`, `failed` with… |
| `minimo_automation_list-performance` | Every automation of the company with its numbers in a period: identical to Analytics › Automations in Minimo: sent, delivered, opened, clicked, failed with… |
| `minimo_automation_get-logs` | Recent per-node execution log for one automation: use it to answer 'is it running?' / 'why did it stop?' / 'did it error?'. |
| `minimo_automation_get-contacts` | Which contacts are currently INSIDE an automation and where they are sitting right now (live state). |
| `minimo_automation_get-node-stats` | Per-node metrics for ONE node in an automation: the granular complement to `minimo_automation_get-performance`. |
| `minimo_automation_set-replace-running` | Turn ON or OFF 'replace the run in progress' on one of the company's automations (id from minimo_automation_list or minimo_automation_create-from-prompt). |
| `minimo_automation_edit-graph` | Edit an existing automation, everything the builder can change on it: the trigger, the audience filter, the settings of a step, the steps and the branches. |
| `minimo_automation_create-blank` | Start a new automation from scratch, as "New automation" in the builder: a DISABLED draft with only its Start node, no LLM and no email generated. |
| `minimo_automation_plan-from-prompt` | Preview what an automation would look like BEFORE creating it: the same planner as minimo_automation_create-from-prompt, but no email is generated and nothing is saved. |
| `minimo_automation_set-exit` | Set or clear the EXIT CRITERIA of an automation: what makes a contact leave the flow. |
| `minimo_automation_update-settings` | Change the settings of an automation, none of its steps: rename it (title), turn it on or off (enabled, starts or stops real sends: only after the user's explicit… |
| `minimo_automation_versions` | The versions of an automation, as in the builder. |
| `minimo_automation_set-active` | Activate (enable) or pause (disable) one of the authenticated company's automation flows. |
| `minimo_automation_event_setup` | Wire an external system to a Minimo automation that starts on an event (trigger { _tag: "EventReceived", event: "<name>" }, created with minimo_automation_create). |

### WhatsApp (13)

| Tool | What it does |
|---|---|
| `minimo_whatsapp_template_list` | List the company's WhatsApp message templates (drafts and submitted), one row per VERSION. |
| `minimo_whatsapp_template_get` | Get one WhatsApp template version by id, including its component tree (header/body/footer/buttons), category, language, status and (if rejected) the rejection reason,… |
| `minimo_whatsapp_template_create` | Create a WhatsApp template DRAFT (not yet submitted to Meta). |
| `minimo_whatsapp_template_update` | Update a WhatsApp template. |
| `minimo_whatsapp_template_submit` | Submit a WhatsApp template draft to the provider (Meta / 360dialog) for approval. |
| `minimo_whatsapp_template_create-version` | Create a NEW VERSION of an approved WhatsApp template: the way to change a template that is already in use without stopping its sends. |
| `minimo_whatsapp_template_publish` | Publish an APPROVED version of a WhatsApp template so every send uses it from the next one: or roll back by publishing an older approved version. |
| `minimo_whatsapp_template_list-approved` | List the company's APPROVED WhatsApp templates from local saved data for enabled catalogue accounts, including imported console templates. |
| `minimo_whatsapp_list-numbers` | List the company's connected WhatsApp numbers (senders) with their live Meta status. |
| `minimo_whatsapp_profile_get` | Read the WhatsApp Business profile of one of the company's WhatsApp numbers, live from Meta: about, description, address, email, websites, vertical (category) and… |
| `minimo_whatsapp_profile_update` | Change the WhatsApp Business profile text of one of the company's WhatsApp numbers (what customers see on its profile): `about` (1-139 chars), `description` (up to… |
| `minimo_whatsapp_profile_set-photo` | Set the profile photo of one of the company's WhatsApp numbers (the picture customers see on the business or AI assistant chat). |
| `minimo_whatsapp_template_status` | Read the saved approval status of a WhatsApp template, including any rejection reason and provider template id. |

### SMS (10)

| Tool | What it does |
|---|---|
| `minimo_sms_get-settings` | Read the active company's SMS channel (Settings → Connections → SMS): the provider ('minimo' = sent through Minimo, no setup; 'infobip' = the company's own account),… |
| `minimo_sms_set-sender` | Set the SMS sender name of the active company (shown to recipients instead of "minimo"), at parity with "Sender name" in Settings → Connections → SMS. |
| `minimo_sms_cancel-sender` | Remove the custom SMS sender name of the active company (active or pending) and go back to the default sender "minimo". |
| `minimo_sms-template_create` | Create a transactional SMS template (OTP, booking confirmation, reminder, …) your code then sends by API. |
| `minimo_sms-template_get` | Read one SMS template by uid or exact name: the published version (number, body, placeholders, segments) that API sends use, and the draft if there are unpublished edits. |
| `minimo_sms-template_list` | List the SMS templates of this workspace with uid, name, published version and draft (if any). |
| `minimo_sms-template_update` | Edit an SMS template. |
| `minimo_sms-template_publish` | Publish the draft of an SMS template as its new version (v1, v2, …): from the next send, API calls without `version` send it. |
| `minimo_sms-template_versions` | List every published version of an SMS template (newest first) with its body and placeholders, which one is published now, and the current draft. |
| `minimo_sms_send` | Send ONE SMS to one number now, from the workspace's SMS sender: either an SMS template (uid or name; the published version unless you pass `version`) with… |

### Inbox (WhatsApp + email conversations) (8)

| Tool | What it does |
|---|---|
| `minimo_activity_list` | List the contact-activity timeline: exactly the events shown in /activity and /developer/logs (GoalAchieved, Exited, Inserted, TagAdded, TagRemoved, Edited, Create,… |
| `minimo_message_list` | List messages (email/SMS/WhatsApp/Telegram): the message log shown in /developer/logs: by default BOTH directions, sent to and received from contacts (each item has… |
| `minimo_inbox_list-threads` | List the conversations (threads) in the workspace inbox, the same ones shown in /inbox: one thread per contact with all its channels together (email, WhatsApp, SMS,… |
| `minimo_inbox_search-threads` | Search the workspace inbox by message content: returns the threads with at least one message whose text (for emails also the HTML body), subject, sender name or… |
| `minimo_inbox_get-thread` | Read one inbox conversation: the thread summary (contact, status, assignee, AI state) and its most recent messages across every channel (email, WhatsApp, SMS,… |
| `minimo_inbox_update-thread` | Update an inbox thread, like an operator in /inbox, acting as the user of this connection. |
| `minimo_inbox_set-ai` | Turn the AI agent off or on for ONE inbox conversation, like the Disable AI / Re-enable AI switch in /inbox. |
| `minimo_inbox_reply` | Reply to the contact of an inbox thread, as the user of this connection (like typing in /inbox). |

### AI assistants and web chat (8)

| Tool | What it does |
|---|---|
| `minimo_assistant_create` | Create a new AI ASSISTANT (a support agent that replies to customers on WhatsApp). |
| `minimo_assistant_update` | Modify an existing AI assistant (support agent). |
| `minimo_assistant_list` | List this company's AI assistants (support agents). |
| `minimo_assistant_data_source_get` | What an AI assistant may read from the company's connected database, to answer a customer about their own orders, plan or account on WhatsApp. |
| `minimo_assistant_data_source_update` | Change what an AI assistant may read from the company's connected database. |
| `minimo_assistant_connect_channel` | Connect an AI assistant to a WhatsApp channel so it starts auto-replying to that number's inbound messages. |
| `minimo_web_chat_get` | Read the company's web chat (the chat bubble on its website): { webChat: { key, enabled, title, position, greeting, headline, welcome, links, colors, domains,… |
| `minimo_web_chat_update` | Change the company's web chat (the chat bubble on its website). |

### Connections: sending domains, senders, database sync (21)

| Tool | What it does |
|---|---|
| `minimo_connection_check-sender` | Check whether an email sender is configured for the authenticated company: returns the provider, from-address / from-name, and whether credentials are stored. |
| `minimo_connection_create-sender` | Add an email address to the company sender whitelist (the Email Senders list in Settings → Connections → Email) so it can be used as a template sender. |
| `minimo_connection_update-sender` | Edit an existing email sender (the Email Senders list in Settings → Connections → Email) in place: change its display name and/or its address, instead of deleting and… |
| `minimo_connection_check-templates` | Count the authenticated company's email templates by type (transactional, campaign, automation, preset) plus a total. |
| `minimo_connection_check-whatsapp` | Check whether the authenticated company has a WhatsApp number connected and what Meta says about each one. |
| `minimo_connection_check-database` | List the authenticated company's external database connections with their persisted state (provider, auth mode, active, healthStatus, reconnectRequired, lastAuthAt). |
| `minimo_connection_connect-database` | Get the authenticated company's database connection state and, when not yet connected, the Supabase OAuth URL to give the user so they can connect (a manual Postgres… |
| `minimo_connection_connect-whatsapp` | Check whether the company has WhatsApp connected and, when not, return a link the user opens to connect their number. |
| `minimo_connection_propose-schema-mapping` | Inspect the connected database schema and propose a mapping of its columns to Minimo contact fields, with confidence scores. |
| `minimo_connection_correct-schema-analysis` | Correct the saved schema analysis when one of its stage rules contradicts the real database: replace, remove or add a single phase / rule / intervention of one subject. |
| `minimo_connection_ensure-dynamic-field` | Ensure a Minimo custom (dynamic) field exists for a column OF THE CONTACTS TABLE of the connected database (e.g. |
| `minimo_connection_save-schema-mapping` | Persist a confirmed column→field mapping for a connected database so the next sync uses it. |
| `minimo_connection_trigger-sync` | Start importing contacts from the connected database using the saved field mapping. |
| `minimo_connection_get-sync-status` | Poll the progress of a contact-sync job started by minimo_connection_trigger-sync. |
| `minimo_connection_list-email-domains` | List the company's sending domains with their SES verification status. |
| `minimo_connection_get-email-domain-records` | Return the DNS records the user must set to verify a sending domain (the SES ownership TXT + the DKIM CNAMEs). |
| `minimo_connection_email-domain-connect-url` | When the domain's DNS provider supports Domain Connect, return a signed ONE-CLICK URL the user opens to auto-install the SES/DKIM records (no manual copy-paste). |
| `minimo_connection_tracking-domain-connect-url` | When the company's saved custom tracking domain (link.<domain>) uses a DNS provider that supports Domain Connect, return a signed ONE-CLICK URL the user opens to… |
| `minimo_connection_add-email-domain` | Connect a NEW sending domain to the current workspace: no need to open the Minimo panel. |
| `minimo_connection_export-email-domain-records` | Export the FULL DNS record set of a connected sending domain (ownership TXT, DKIM CNAMEs, DMARC, custom MAIL FROM MX/SPF) in shareable form. |
| `minimo_connection_detect-dns-provider` | Detect WHERE a domain's DNS is hosted by looking up its nameservers (e.g. |

### Analytics, goals and suggestions (8)

| Tool | What it does |
|---|---|
| `minimo_advisor_list-suggestions` | List the company's AI advisor suggestions (next actions Mo proposed), newest first, capped at 50. |
| `minimo_advisor_suggest-actions` | Generate up to 5 concrete, impact-ranked next actions for the company (new automation, edit to an existing automation, new campaign, or new goal) and persist them as… |
| `minimo_analytics_overview` | What happened across the whole company in a period: identical to Analytics › Overview in Minimo: contacts (total = every non-deleted contact; added), messages (sent… |
| `minimo_goal_list` | List the company's goals (up to 20): the same list and counts as the Goals page: id, name, description, category, status, targetValue, segmentId, the monetary value… |
| `minimo_goal_create` | Create a conversion goal from a natural-language description and persist it immediately (non-destructive; editable from the Goals page). |
| `minimo_goal_update` | Change one of the company's goals (`goalId` from minimo_goal_list): rename it, rewrite its description, set its numeric target (`targetValue`), set or remove its… |
| `minimo_goal_get-attribution` | What drove a goal: total achievements, `totalRevenue` (EUR recorded on those achievements: how much the emails/WhatsApp you send are earning), top sources with… |
| `minimo_goal_get-performance` | Goal conversions in a period: the same numbers as the Goals pages: every goal (or `goalId`) with `achieved` in [from, to), `prevAchieved` (the previous period of the… |

### Brand kit, memory and web research (12)

| Tool | What it does |
|---|---|
| `minimo_memory_list` | Everything remembered about this company (the same list as AI Knowledge › What Mo remembers): how its data and business work, the user's preferences and decisions. |
| `minimo_memory_search` | Search what you remember about this company by meaning (e.g. |
| `minimo_memory_save` | Remember something about this company for later conversations (the memories are shown to you at the start of every conversation and to the user in AI Knowledge). |
| `minimo_memory_forget` | Forget a memory, only when the user asks you to (to correct one, save the right version with `supersedes` instead). |
| `minimo_web_search` | Search the public web and get the top results (title, url, snippet). |
| `minimo_web_scrape` | Read one public web page from its link: title, description, page text as clean markdown (cut at `maxChars`, `truncated` flag), links (same site first) and content… |
| `minimo_web_map` | List the pages of a public website (sitemap + links): url, title, description. |
| `minimo_web_save-image` | Save an image from a public https link (JPEG, PNG, WebP or GIF up to 10 MB) in the company files. |
| `minimo_branding_get` | Read the company's Brand Kit (what Settings › Branding shows): colors, header/body fonts, corner rounding, social links (Facebook, Instagram, LinkedIn, Pinterest, X,… |
| `minimo_branding_update` | Change the company Brand Kit: pass ONLY the fields to change, everything else keeps its value (a merge, nothing is emptied). |
| `minimo_branding_add-media` | Add an image to the company's brand media gallery (the images the AI follows as style references, usable in any email): from a public https link (`imageUrl`) or from… |
| `minimo_branding_remove-media` | Remove an image from the company's brand media gallery by its `mediaId` (from minimo_branding_get or minimo_branding_add-media). |

### Workspace, webhooks, notifications and docs (14)

| Tool | What it does |
|---|---|
| `minimo_system_switch-workspace` | Returns the name of the currently connected Minimo workspace and a URL the user must open in their browser to switch to a different workspace. |
| `minimo_docs_api-reference` | Reference for the Minimo PUBLIC HTTP API used to SEND messages from your own code (WhatsApp template send, WhatsApp flat send, transactional email send). |
| `minimo_docs_guide` | Minimo's hosted documentation, for questions like 'how does Minimo work?' or 'how do I install Minimo transactional emails in my code?'. |
| `minimo_webhook_list` | List all outbound webhook registrations for the authenticated company (id, name, url, status, events, tier, method, headers, hasSecret). |
| `minimo_webhook_get` | Fetch one webhook registration by numeric id for the authenticated company (returns { found: false } if absent). |
| `minimo_webhook_create` | Create an outbound webhook for the authenticated company. |
| `minimo_webhook_update` | Update an existing webhook by numeric id for the authenticated company (cross-tenant attempts fail with NotFound). |
| `minimo_webhook_delete` | Soft-delete a webhook by numeric id for the authenticated company (cross-tenant attempts fail with NotFound). |
| `minimo_webhook_test-fire` | Fire a one-off TEST delivery to a webhook (by numeric id) for the authenticated company. |
| `minimo_company_set_goal` | Set the company's North Star: its single primary business objective (for example 'Increase properties under management' or 'Grow monthly paying customers'). |
| `minimo_company_create` | Create a brand-new Minimo workspace (company) and add the current user as its admin, then return an API key scoped to the new workspace. |
| `minimo_company_switch` | Switch the workspace (company) the agent operates on, among the workspaces the current user belongs to: no browser re-login. |
| `minimo_notifications_list` | List the current user's OWN Minimo notification settings (Settings → Notifications): every notification type Minimo can send them (key, label, description) with its… |
| `minimo_notifications_update` | Turn the current user's OWN Minimo notifications on or off (Settings → Notifications). |

## Links

- Product page: <https://www.minimo.it/mcp> (Italian: <https://www.minimo.it/it/mcp>)
- Connection guide: <https://docs.minimo.it/guides/connect-your-agent>
- Documentation index for agents: <https://docs.minimo.it/llms.txt>
- HTTP API reference: <https://docs.minimo.it/api-reference/overview/introduction>
- Privacy policy: <https://www.minimo.it/privacy-policy> · Terms: <https://www.minimo.it/terms-of-use>

## Support

Email [andrea@minimo.it](mailto:andrea@minimo.it) or open an issue in this repository.

## License

The contents of this repository (this README, `server.json` and the other configuration files) are released
under the [MIT License](LICENSE). The Minimo MCP server and the Minimo platform are proprietary hosted services
of The Bare OÜ and are not covered by this license. The Minimo name and logo are trademarks of The Bare OÜ.
