# Architecture

C4 diagrams for Inbox Triage Bot.

## Context (C4 Level 1)

```mermaid
C4Context
    title System Context: Inbox Triage Bot

    Person(owner, "Small Business Owner", "Uses the bot to manage inbox")
    System(bot, "Inbox Triage Bot", "Reads mailbox, builds daily brief, drafts replies")
    System_Ext(imap, "IMAP Server", "Owner's email provider (Gmail, Zoho, Outlook, etc.)")
    System_Ext(smtp, "SMTP Server", "Owner's email provider for sending")
    System_Ext(llm, "LLM Provider", "Anthropic, OpenAI, OpenRouter, or xAI")

    Rel(owner, bot, "Chats via web UI or MCP")
    Rel(bot, imap, "Reads mailbox (EXAMINE, BODY.PEEK)")
    Rel(bot, smtp, "Sends approved replies")
    Rel(bot, llm, "Generates reply drafts")
```

## Container (C4 Level 2)

```mermaid
C4Container
    title Container: Inbox Triage Bot

    Person(owner, "Owner")

    Container_Boundary(docker, "Docker Container") {
        Container(core, "Bot Core", "Python/FastAPI", "Chat, approvals, memory, admin, scheduling, storage, logging, connectors")
        Container(botpack, "Bot Pack", "Python", "role.md, skills/, tools/inbox.py, services/brief.py")
        ContainerDb(db, "SQLite", "/data/bot.db", "Settings, encrypted secrets, memory, cached mail")
    }

    System_Ext(mail, "Mail Servers", "IMAP + SMTP")
    System_Ext(llm, "LLM Provider")

    Rel(owner, core, "HTTP/MCP")
    Rel(core, botpack, "Loads")
    Rel(core, db, "Reads/writes")
    Rel(botpack, mail, "IMAP read, SMTP send")
    Rel(core, llm, "LLM API calls")
```

## Component (C4 Level 3)

```mermaid
C4Component
    title Component: Bot Pack

    Container_Boundary(botpack, "Bot Pack (bot/)") {
        Component(role, "role.md", "Markdown", "Role prompt: calm inbox clerk, untrusted mail")
        Component(triage_skill, "skills/triage/", "Markdown", "Skill: sort message into category/urgency")
        Component(brief_skill, "skills/daily-brief/", "Markdown", "Skill: build and present the daily brief")
        Component(reply_skill, "skills/reply-draft/", "Markdown", "Skill: draft a reply, send on approval")
        Component(inbox_tools, "tools/inbox.py", "Python", "mail.list, mail.read, brief.build, brief.now")
        Component(brief_svc, "services/brief.py", "Python", "daily_brief job, Brief page /r/inbox-triage/brief")
    }

    Rel(role, triage_skill, "Uses")
    Rel(role, brief_skill, "Uses")
    Rel(role, reply_skill, "Uses")
    Rel(brief_skill, inbox_tools, "Calls brief.build")
    Rel(triage_skill, inbox_tools, "Calls mail.list, mail.read")
    Rel(brief_svc, inbox_tools, "Calls build_brief")
```

## ADRs

Architecture Decision Records go in `adrs/`.
