---
name: influencer-reply
description: Use when handling creator, influencer, KOL, or ambassador program replies after outreach, including classifying inbound replies, matching creator context from CSV or user-provided records, drafting human negotiation responses, handling rates, affiliate/commission requests, usage rights, whitelisting, brief questions, WhatsApp handoff, close/waitlist follow-ups, and outreach tracking. Supports Codex and Claude Code skill usage.
---

# Influencer Reply — KOL 邮件回复工作流

处理品牌 Ambassador Program 的创作者邮件回复。适用于品牌冷邮件触达创作者之后的跟进阶段。

## Compatibility

This skill uses standard `SKILL.md` frontmatter and can be used by Codex and Claude Code.

- Codex: `~/.codex/skills/influencer-reply`
- Claude Code: `~/.config/claude-code/skills/influencer-reply`

Do not assume Gmail automation exists. If `scripts/gmail_client.py` is absent, classify, draft, and suggest tracker updates only. Do not send email.

## Required Files

Always read:

1. `brand-config.yaml` for brand, sender, product, program, payment, and data paths.
2. `policy-config.yaml` for exclusions, negotiation posture, rights, disclosure, tracking, and reactivation rules.
3. The relevant file in `templates/` for the reply path.

Read additional references only when needed:

| Situation | Read |
|-----------|------|
| Placeholder mapping or final response format is unclear | `references/placeholders.md` |
| Usage rights, whitelisting, paid usage, affiliate, commission, disclosure, tracking, or deeper fit judgment comes up | `references/influencer-workflow.md` |
| Revising or validating the skill behavior | `references/test-cases.md` |

## Workflow

### 1. Get The Reply

If the user pasted the email, use it directly.

Only run Gmail commands when `scripts/gmail_client.py` exists, `.env` is configured, and the user asks you to process the inbox:

```bash
python3 scripts/gmail_client.py inbox --unread-only --limit 20
```

Filter out system emails, newsletters, bounces, receipts, and platform notifications. Keep only creator replies. Never send a reply without user confirmation.

### 2. Match Creator Context

Match by sender email against `data.outreach_csv` if configured. If no CSV is available, use the user-provided creator details and state what is missing.

Recommended creator fields:

```text
name, username, platform, region, followers, profile_url, recipients, niche, last_contact_date, status, notes
```

### 3. Check Eligibility And Priority

Use `policy-config.yaml` for excluded regions and aliases. Unknown region is allowed by default.

Make a lightweight judgment using:

- audience fit
- content quality
- follower tier
- reply intent
- brand safety
- region eligibility
- tracking value
- partnership mode: paid influencer, creator program, affiliate hybrid, or product exchange

Do not output a full scoring report unless the user asks.

### 4. Classify The Reply

| Reply type | Path |
|------------|------|
| Interested / wants to know more, >100k followers | A |
| Interested / wants to know more, 10k-100k followers | B |
| Interested / wants to know more, <10k followers | C |
| Gives a rate, acceptable or close | D |
| Gives a rate, high but negotiable | E |
| Gives a rate, far above range | F |
| Asks what product is or asks for details | G |
| Busy / maybe later | H |
| Friendly not interested | I |
| Excluded region, deadlock, no-response close | Close |

Templates:

- `templates/interested.md` for A/B/C
- `templates/pricing.md` for D/E/F
- `templates/details-and-close.md` for G/H/I, special objections, and close/reactivation

### 5. Draft The Reply

Use the creator's language. If they write in English, reply in English. If they write in Chinese, reply in Chinese.

Replace placeholders using `references/placeholders.md`. Keep one clear CTA per email: beta email, rate floor, manager email, usage add-on rate, or WhatsApp number.

Never:

- volunteer TapVid's rate before asking the creator's floor
- invite a video call
- say "I'll send the brief today" or "you can start whenever"
- promise exact start dates, payment dates, contract terms, exclusivity, paid usage, whitelisting, or guaranteed performance
- make unapproved commitments such as saved spots, priority placement, budget increases, featured creator placement, or future campaign access

### 6. Review Before Presenting

Check the draft:

- no em dash in the email body
- no AI filler words: seamless, vibrant, crucial, delve, showcase, foster, tapestry, groundbreaking, leverage, transformative
- no template-style opener: "Great question!", "Of course!", "Certainly!"
- no three-part rhetorical list
- no over-eager or begging tone
- at least one specific content reference when available
- one CTA only

### 7. Present To The User

Use this structure:

1. Creator snapshot
2. Classification path and reason
3. Risk/fit notes if relevant
4. Draft reply
5. Suggested tracker update
6. Handoff checklist if terms are moving toward brief/contract
7. Ask: "要发这版吗？或者需要调整？"

### 8. Send And Track

Only send after explicit user approval and only if a real Gmail script exists:

```bash
python3 scripts/gmail_client.py reply --uid <uid> --body "<approved_body>"
```

If no script exists, output the approved subject/body and tracker update. Use `policy-config.yaml` for pipeline stage names, next-action rules, reactivation cadence, rights status, tracking status, and disclosure fields.

## File Structure

```text
influencer-reply/
├── SKILL.md
├── brand-config.yaml
├── policy-config.yaml
├── agents/
│   └── openai.yaml
├── references/
│   ├── influencer-workflow.md
│   ├── placeholders.md
│   └── test-cases.md
└── templates/
    ├── interested.md
    ├── pricing.md
    └── details-and-close.md
```
