# StablEdge Team

<p>
  <b>English</b> · <a href="languages/README.zh-CN.md">简体中文</a> · <a href="languages/README.zh-TW.md">繁體中文（台灣）</a> · <a href="languages/README.zh-HK.md">繁體中文（香港）</a> · <a href="languages/README.ja-JP.md">日本語</a> · <a href="languages/README.ko-KR.md">한국어</a> · <a href="languages/README.de-DE.md">Deutsch</a> · <a href="languages/README.fr-FR.md">Français</a> · <a href="languages/README.es-ES.md">Español</a> · <a href="languages/README.pt-BR.md">Português (Brasil)</a> · <a href="languages/README.ru-RU.md">Русский</a> · <a href="languages/README.ar-EG.md">العربية</a> · <a href="languages/README.bn-BD.md">বাংলা</a> · <a href="languages/README.th-TH.md">ไทย</a> · <a href="languages/README.ms-MY.md">Bahasa Melayu</a>
</p>

StablEdge Team is a source-available AI desktop assistant for teams and companies. On their own computers, employees ask the Agent to write code, edit documents and look things up, and can assign work that needs someone else directly to colleagues. Admins manage members, models, permissions, quotas and updates on the web.

- **Employees use the desktop app**: Works on Windows, macOS and Linux. Sign in with your company account; models are set up for the whole company, so there is no API key to apply for.
- **Admins use the web**: Who can use which models, how much they use each month and what data they can see are all managed in one admin console.

[Team features](#team-features) · [Admin console](#admin-console) · [Desktop Agent](#desktop-agent) · [Where data goes](#where-self-hosted-data-is-stored-and-sent)

## Team features

### Assign tasks and review them on the board

- **Assign to the Agent**: Create a task and pick a conversation to run it in. You review the result when it is done, or you can have another Agent check it first.
- **Assign to a colleague**: Choose a colleague as the assignee. They accept or decline, report progress along the way and hand the work back when done. You approve or send it back, and you can also nudge or cancel.
- **Board**: Columns by status show at a glance what is in progress, stuck, waiting for your answer or waiting for your review, and you can switch to a list view. "Sent out" is listed separately.
- **Tasks you receive have limited permissions**: For a task sent by a colleague, the Agent can go no further than editing code on this computer, and commits or pushes need your approval each time. Running commands and internet access are not allowed by default; you can allow them individually for colleagues you trust.
- **Connect external tasks**: Tasks from GitHub and Feishu can be received. Your own tasks are not synced to external platforms by default.

### Work with colleagues

- **Forward a conversation**: Forward what you discussed with the Agent to a colleague, with an optional note and attachments. They can reply, or add it to their own to-dos.
- **Ask a colleague's Agent to handle it**: The Agent starts only after the colleague agrees; the reply is prepared as a draft, and the colleague clicks Send.
- **Message center**: Colleague messages, group chats, to-dos, notifications and announcements in one place.

### Shared knowledge base

- Three kinds: company, department and personal. Folders can be set to public within the company or private.
- You can upload and view on both the desktop app and the web. On the web you can also search, favorite and create documents, and edit or delete documents you created; documents created by others are view-only.
- The Agent can look things up within the scope you have access to and quotes the original text in its answers.

### Company skills

Write good practices up as skills and publish them to your department or the whole company. Admins can enable or disable them and adjust who can see them.

### AI employees (preview)

- **Create a role**: Write up the responsibilities of each AI employee, choose its model and the tools it can use, and attach reference material. A role has its own memory and experience.
- **Build a team**: Pick a lead and a few members. Built-in templates include coding, product design and graphic design.
- **Work in the office**: Hand tasks to a team; the lead splits them up, assigns work and reviews results, and members' progress and results show up in the group chat and on the task board. You can set a Token limit for each round of a conversation.

## Admin console

| What you manage | What you can do |
|---|---|
| Members | Add, invite and disable members; set roles, titles and employee IDs |
| Departments | Multiple levels of departments; a person has one primary department and can also belong to other departments; each department can have a lead |
| Roles and permissions | Three roles: Organization owner, Department lead and Member; permission policies then allow or deny by person or department, with deny taking priority; you can preview the permissions a person ends up with |
| Models | Add providers and API keys, pick models and test them |
| Model Access | Set which models each department or member can use |
| Quota | Set a monthly total quota per department and a monthly quota per member; by default, a reminder is sent at 80%; employees can request more, approved by their manager |
| Usage | View call counts, Tokens and cost by member, model and date, filter by department, and export to CSV |
| Team to-dos | View members' to-dos by source, department and status |
| Conversation audit | Conversation text is hidden by default; the Organization owner decides whether to turn it on; once on, every view leaves a record |
| Content compliance | Set keywords to screen AI conversations and colleague messages, and handle the hits |
| Operation audit | See who changed what and when; records of the Agent operating external systems are stored separately and can be preserved |
| Company branding | Replace the Agent name, logo and sign-in page with your own, and export them as a desktop theme |

Quota is measured in money. Once a member has a quota, they cannot use models that have no price set yet, so set the prices first.

### Publishing and updating the desktop app

- **Distribute from your server**: Admins get the Windows, macOS and Linux installers on the web, and once published, employees download them from your company's own download page. Installers can carry your company theme and server address.
- **New version notices**: The server checks for a new version once a day and notifies admins when there is one. Admins decide when to publish.

## Desktop Agent

**Write code like you have an engineering team.**
The Agent reads the whole repository before it starts: it edits code, runs builds and tests, and reads the errors to keep fixing. It has a built-in code editor and terminal; it can commit, branch and resolve conflicts in Git; each conversation can open its own worktree without touching the changes you are working on. When GitHub Actions or GitLab CI fails, it can read the failure log, fix the problem and rerun. It can also work on remote servers over SSH.

**And it doesn't stop at code.**
It also works with files, drives a browser, and edits Word, Excel and PowerPoint files directly. Every change is recorded per conversation and can be undone in whole or in part. Risky actions ask for your approval first.

**One Agent, with a team of sub-agents.**
Large tasks can be split across sub-agents in parallel: research ones are read-only and write reports; hands-on ones edit code on their own separate git branches without overwriting each other, and their changes are merged back into your workspace after review.

**It extends itself.**
Supports Skills, plugins, MCP servers and themes. The Agent can help you write a new plugin or Skill. Code changes are loaded only after you confirm, and you can roll back to the previous version at any time.

**It remembers, and acts when the time comes.**
Long-term memory keeps your preferences and project conventions, and conversations are full-text searchable. You can run tasks on a schedule, or build fixed flows out of automation nodes. Scheduled tasks run on your own computer and do not run when it is off or asleep.

**Away from your desk, too.**
Send tasks to the Agent on your computer and get results back through Feishu, DingTalk, WeCom, WeChat, QQ, Telegram, Slack and Discord, with permissions set separately for each account.

The interface supports 15 languages, multiple windows, and light and dark themes.

## Two ways to use it

- **Use the service we run**: once your company is signed up, members just log in, and there are no servers to maintain. We connect the models and the company settles billing in one place, so no one has to find a provider or apply for an API key.
- **Self-host (planned)**: install the backend on your own servers; contact us if you need it.

## Self-hosting requirements

| | Minimum | Recommended (about 20 people) |
|---|---|---|
| CPU | 4 cores | 4 cores |
| Memory | 8 GB | 16 GB |
| Disk | 100 GB | 200 GB SSD |

These are estimates. We have not load-tested 20 people working at the same time.

- **Server**: x86_64 Linux, Docker Engine 24 or later, Docker Compose 2.18 or later, and root access. Ports 80 and 443 must be free.
- **Tested on**: Ubuntu 24.04.
- **Employee computers**: Windows (x64), macOS (Apple silicon, Intel), Linux (x64, deb and rpm).

## Self-hosting limitations

- Installation needs an internet connection. Offline installation is not supported yet.
- Each deployment supports up to 50 enabled members.
- There are no scheduled backups. Please set up your own.
- The knowledge base can only be searched by keyword, not by meaning yet. "Cloud knowledge base" in the desktop app has no search box, so uploaded files have to be found by folder, or you can ask the Agent to find them by file name; on the web, you can find them by searching their text.
- The desktop app does not support voice input yet.

## Where self-hosted data is stored and sent

- Conversations are sent to the model providers you configure.
- Members' conversation records (messages, model thinking, tool calls and results, and image thumbnails) are stored on your own server. They do not currently expire, saving them cannot be turned off, and the content is not separately encrypted.
- Admins cannot see conversation titles or text in the admin console by default; the Organization owner has to turn this on. Once it is on, every view of the text is logged. While keyword screening is enabled, admins can still see the words that match.
- Content an employee forwards to a colleague can be viewed by the Organization owner, the lead of the employee's department and people the Organization owner authorizes, regardless of the setting above, and every view is also logged.
- When an employee has the Agent operate an external system, the full conversation text is also saved in a separately encrypted copy by default. The Organization owner and people they authorize are not bound by the setting above and can view it, and every view is also logged.
- There is currently no way to delete an individual member's conversation records.
- The model gateway keeps some inputs and model replies in the database and logs on your server. What is kept in the database is not currently deleted automatically. Restrict access to the database, logs and backups.
- The desktop app on each computer successfully sends StablEdge at most one anonymous usage ping per day. It does not include accounts, conversations or files, and it cannot be turned off. The server does not send these statistics. For what is sent, see [Anonymous usage statistics](https://www.stabledge.com/en/docs/self-hosted/statistics/).
- By default, the server checks for new versions once a day. It only reads two signed version lists, one for the server suite and one for the desktop installers, and does not download or install anything automatically. It tries GitHub first and uses `images.stabledge.cn` if it cannot read a list there. The requests do not include accounts, conversations or deployment details, but the other side can see this server's public IP address.
- To turn off automatic checks, set `SE_UPDATE_CHECK` to `false` in `/opt/stabledge/.env`, then run `sudo sh -c 'cd /opt/stabledge && docker compose up -d updater'` to recreate the updater container. The change does not take effect until you do this. Once checks are off, you also cannot check for server updates manually in the admin console.

## Code

The code will be published in a later release.

## License

StablEdge Team uses the StablEdge source-available license. It is free to use if you meet both conditions:

- No more than 50 active accounts, meaning accounts that signed in or used a model in the last 30 days.
- Annual revenue of no more than US$2 million.

It is for your own company's internal use only. Each company may run only one production environment for free, plus one test environment.

The full terms will be published later.

## Contact

- **Sign up or ask questions**: email [support@stabledge.com](mailto:support@stabledge.com).
- **Self-hosting problems**: run `sudo stabledge status` on the server, then send the output and the time of the problem to the same address. **Do not send `.env` or any key files.**

---

© 2026 杭州外脑知能科技有限公司
