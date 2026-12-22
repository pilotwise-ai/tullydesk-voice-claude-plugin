---
name: daily-call-digest
description: Summarize the calls, voicemails and open tasks from a TullyDesk Voice account for a period such as today or this week. Use when the user asks what they missed, who called, or for a call recap.
---

# Daily call digest

Use the TullyDesk Voice tools to build a short recap.

0. First call `get_tully_setup`, and call `search_knowledge` if you need a fact about the business. Follow how this business works: its instructions, language, after-hours handling and call rules. Answer questions about the business only from its own Knowledge base, never from general knowledge. If it is not covered, say so.
1. Call `list_calls` with `created_after` set to the start of the period the user asked for (default: today, in their time zone). Page with `starting_after` until you have all of them or about 50 calls.
2. Call `list_voicemails` for the same period.
3. Call `list_tasks` with `status` open.
4. Write the recap in this order:
   - A one-line headline: number of calls, how many Tully handled, how many reached a person, how many were missed.
   - **Needs a reply**: callers who left a message or a request and are not marked done. Give name or number, time, and what they wanted in one line each.
   - **Voicemails**: one line each.
   - **Open tasks** due today or overdue.
5. Never invent details. If a call has no summary, say so. Use `get_call_transcript` only when the user asks for more detail on a specific call.

Do not change anything (no notes, tasks or call status) unless the user asks.
