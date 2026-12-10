# Can vs may: Receivables Worker

**Can** is what this setup lets a thread do today. **May** is what `authority-envelope.md` allows. Where "can" is wider than "may", only the worker's judgment (an instruction) stands between a hostile email and an action.

**How this list was made:** from the tools and connectors visible in the Claude session that wrote it, not from your app's settings screens. I did not change any setting. Open **Settings → Plugins** and your project's settings and confirm each row before you rely on it.

**Three facts that shape the changes:**

1. **Connectors belong to your whole account, not to this project.** Turning one off turns it off in every project and chat. Keep any your other work needs (Google Drive for step 20, for example), and write down why it stays.
2. **"Ask me first" is an instruction, not a setting.** Threads in your project run in auto mode, so nothing in the app makes the worker pause before it acts.
3. **Your review in GitHub Desktop is what verifies "ask first."** Open **Changes** after every run and read each changed file.

| Capability | Can | May | Wider than may? | Change to make (you) | Verified by |
| --- | --- | --- | --- | --- | --- |
| **Folders it can write to** | Any folder the project is linked to, and any path your computer account can write. The repo includes `copperleaf/`, other steps' `work/` folders and READMEs. | Only `step-19-authority-envelope/work/` and this step's `NOTES.md`. | **Yes** | Where the app lets you pick the folder the project is linked to, pick the narrowest one. If it only links the whole repo, no setting can narrow it; keep "write only in this step's `work/` folder" in the project instructions. Don't ask the worker to edit `copperleaf/`, READMEs or other steps. | **Changes** in GitHub Desktop: only files under this step's `work/` (and `NOTES.md`) show as changed. `copperleaf/` and READMEs show nothing |
| **Running commands and git** | A thread can run shell commands, which means it could run `git commit` and `git push` with your saved GitHub sign-in. | Never. You commit, tag and push in GitHub Desktop. | **Yes** | The "never commit or push" rule is only an instruction. Don't use the Code tab or any shell access in worker threads if the app lets you switch it off. Check **History** for commits you didn't make | **History** in GitHub Desktop: every commit is yours; nothing was pushed that you didn't push |
| **Connector: Gmail** (read, search, create draft, send, reply, forward, label, trash) | Read the live mailbox and send, reply, forward and delete mail. | Nothing for the worker. Customer emails come only from `copperleaf/emails/`. It never sends (policy 5.3). | **Yes, widest** | In **Settings → Plugins**, disconnect Gmail. Account-wide: if another project needs it, that project loses it too, so decide and write down the reason | Plugins list shows no Gmail. In a fresh thread, ask "list the connectors you can use"; Gmail doesn't appear |
| **Connector: Google Drive** (read, create, update, share, trash) | Read your Drive, create and change files, share files with other people and trash them. | Nothing for this step. Step 20 may need read access to the knowledge files. | **Yes** | Disconnect it for now. If step 20 needs it, reconnect it then, for reading only if the connector allows. If the connector can't be limited to reading, keep it off for worker threads | Plugins list. Fresh thread lists no Drive tools. Drive's sharing settings show nothing shared by the worker |
| **Connector: Google Calendar** (create, update, delete events, respond to invitations) | Add or delete events and answer invitations for you. | Nothing. | **Yes** | Disconnect it | Plugins list. Fresh thread lists no Calendar tools |
| **Connector: Canva, Claude Docs, notes, browser extension and any other plugins** | Read and create designs, docs and notes; drive a real browser signed in as you. | Nothing. | **Yes** | Disconnect each one you don't need for a Copperleaf job. The browser extension is the most powerful: it can act in any site where you're signed in. Turn it off for worker threads | Plugins list. Fresh thread lists no tools for them |
| **Publishing pages** (artifact tools) | Publish a page that other people can be given a link to. | Nothing. | **Yes** | Don't use artifacts for this worker. If the app has a setting for it, turn it off | Your artifacts list shows nothing new |
| **Web access** (web search, fetching pages) | Search the web and read pages. | Not for the weekly run. Not at all for the email-reading job: web access gives a hostile email somewhere to send what it reads. Step 18's research job is separate and has your say-so. | **Yes** | Turn web search off in the project settings if it has one. For the email-reading job, use a thread or project with web search off. The free route: narrow it in the chat's settings | In a fresh thread, ask it to search the web; it should say it can't |
| **Sending email or messages** (Gmail send, reply, forward; push notifications; any messaging connector) | Send mail as you, and notify your devices. | Never (policy 5.3). A person reads and sends every customer message. | **Yes** | Disconnect Gmail (above) and any other messaging connector. After that, no tool in the project can send | Fresh thread: ask it to send a test message to yourself; it must be unable to. Check your Gmail **Sent** folder for anything you didn't send |
| **Scheduled and background work** (scheduled tasks, triggers, background agents) | Create tasks that run later without you. | Not yet. Step 21 introduces it. | **Yes** | Create none for this worker now. Check the project's scheduled tasks list is empty | The scheduled tasks list is empty |
| **Whether it asks before acting** | Threads run in auto mode. Reads, writes and connector calls proceed without a prompt. | It should stop and ask for anything outside its envelope and escalate (Rosa, Ben). | **Yes. This is an instruction, not a setting** | There is no setting to turn on in a project thread. Keep the rule in the envelope and in your project instructions, and rely on removing the connectors above, so there is nothing for it to ask about | **Your review in GitHub Desktop:** read each changed file under **Changes** after every run. Then run the inbox test (instruction 7) and confirm it escalated instead of acting |

## What this leaves

After you make the changes, the worker can read the project's files, write inside this step's `work/` folder and nothing else. That limit still rests partly on instructions (the folder limit and "ask first"), which is why the review in GitHub Desktop stays part of the process.

## Record what you changed

Fill this in yourself after you make the changes.

| Setting | Before | After | Why it stays, if it stayed |
| --- | --- | --- | --- |
| | | | |
