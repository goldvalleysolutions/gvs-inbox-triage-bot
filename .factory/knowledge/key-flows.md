# Key flows

Flows where a defect costs the most. Test planning and the coverage audit treat these as key.

## 1. Daily brief flow

1. Owner says "brief me" or the 7:00 AM job triggers.
2. Bot syncs mailbox read-only via IMAP (EXAMINE + BODY.PEEK).
3. Bot purges cached messages older than retention window.
4. Bot classifies each message: category (clients, billing, vendors, newsletters, other) and urgency (now, today, FYI).
5. Bot builds brief text: needs-reply list, then each category with items.
6. Bot presents brief in chat or saves to Brief page.
7. If "Email the brief to me" is on, bot sends brief via SMTP to owner's address.

**Risk**: Incorrect classification could miss urgent client requests. Covered by `test_inbox_triage_rules.py`.

## 2. Reply draft flow

1. Owner asks for a reply to message #uid.
2. Bot reads message from cache (or syncs if not cached).
3. Bot drafts reply using LLM (never auto-sends).
4. Owner reviews draft in chat.
5. Owner says "send" → bot calls `email.send` → approval card shown.
6. Owner clicks Approve → email sent via SMTP.

**Risk**: Sending without owner approval. Covered by `approval_required: [email.send]` and e2e tests.

## 3. Setup flow

1. User opens unconfigured bot at `/`.
2. Bot redirects to `/setup`.
3. User enters bot-admin password, AI model, mail account credentials.
4. User clicks Test connection → bot tests IMAP/SMTP.
5. User runs self-test.
6. Bot stores credentials encrypted in `/data`.

**Risk**: Credentials in plaintext. Covered by Core's encrypted storage.

## 4. Triage single message

1. Owner asks to triage message #uid or pastes email text.
2. Bot reads message and classifies it.
3. Bot reports category, urgency, summary, needs-reply.
4. If needs reply, bot offers to draft.

**Risk**: Phishing/injection from mail content. Covered by SEC-003/SEC-004 (treat mail as untrusted).
