---
name: follow-up-missed-calls
description: Turn missed calls and unanswered requests in TullyDesk Voice into follow-up tasks and contact notes. Use when the user wants to create call-back tasks or log what a caller wanted.
---

# Follow up missed calls

0. Read the business's rules first: call `get_tully_setup` (its instructions, tone and call rules) and use `search_knowledge` for business facts such as service area, hours and policies. Follow them when you word notes and tasks, and never promise anything the business's instructions rule out. Answer questions about the business only from its Knowledge base; if it is not covered, say the team will check.
1. Find the calls: use `list_calls` (filter `handled_by` for missed or voicemail, and `created_after` for the period asked).
2. For each call that needs a response and is not marked done, show the user a short list: caller, time, what they wanted.
3. **Ask before writing.** Confirm which calls should get a task, the due date, and the priority.
4. For confirmed calls:
   - If the caller is not yet a contact, use `create_contact` with the phone number and name if known.
   - Use `create_task` with a clear title such as "Call back Pat about the quote", the due date, the `contact_id` and the `call_id`.
   - Use `add_contact_note` to record what the caller asked, with the `call_id`.
5. When the user says a call is handled, use `mark_call` with status `done`.

Only act on calls the user confirmed. You cannot send texts or place calls with this connector, so tell the user the call-back itself is theirs to make.
