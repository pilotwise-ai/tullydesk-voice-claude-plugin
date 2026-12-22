# TullyDesk Voice for Claude

Connects Claude to your [TullyDesk Voice](https://voice.tullydesk.com) AI receptionist so you can ask about calls, voicemails and contacts, and have Claude add notes and follow-up tasks.

## What is included
- **MCP connector** `https://voice.tullydesk.com/mcp` (sign in with OAuth; an account admin on a Pro or Business plan approves access).
- **Skills**
  - `daily-call-digest`: a recap of calls, voicemails and open tasks.
  - `follow-up-missed-calls`: turn missed calls into tasks and notes, after you confirm.

## Setup
1. Install the plugin.
2. When Claude asks to connect TullyDesk Voice, sign in as an account admin and press Allow.
3. Try: "What did I miss today?"

Full guide: https://voice.tullydesk.com/help/claude

## What Claude can and cannot do
Can look at how Tully is set up (its instructions, greeting and call rules) and the Knowledge base Tully answers from, so Claude follows how each business works. Can also look at calls, summaries, transcripts, voicemails, contacts, notes, tasks, appointments, orders, numbers, hours, team, reports and usage. Can add and update contacts, add notes, create and finish tasks, and mark calls done. Cannot send texts, place calls, delete anything, or change settings, blocked numbers, webhooks or billing. Disconnect any time under Integrations, Claude in TullyDesk Voice.

## Callers are told
TullyDesk Voice answers calls as the business's virtual receptionist. When the business turns call recording on, Tully plays a recording notice at the start of every recorded call, so callers know before they speak. The business chooses its greeting, and the setup screen reminds it to say "virtual receptionist" so callers know they are talking with an AI. Claude only sees call summaries, transcripts and voicemails that the business's own account holds, and only after an account admin approves the connection.

## Privacy
Claude only asks TullyDesk for what it needs to answer a request. TullyDesk's privacy policy: https://voice.tullydesk.com/privacy

## Support
https://voice.tullydesk.com/contact

## License
MIT
