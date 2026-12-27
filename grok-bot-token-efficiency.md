[← All guides](README.md)

# How I Keep My Grok Bot Token Use Down

## Shorter bot profiles, shared skills, and quieter routines, from what I've learned and applied

**Version 1.0 · Last updated December 27, 2026**

<!-- v1.0 (2026-12-27): First published, from my token-efficiency log and the December 26 profile cleanup. -->

*By George Kao. Written with my personal AI assistant.*

Corrections and suggestions welcome — [open an issue](https://github.com/geokao/resources/issues/new) and I'll read it. You don't need to be technical to file one; it's just a comment box.

> **To hand this to your AI**, give it this page's web address — or its [raw copy](https://raw.githubusercontent.com/geokao/resources/main/grok-bot-token-efficiency.md) — and say: *Please read this and suggest which of these practices fit my setup. Show me the list before you change anything.* Thank you for letting it do the sorting. 🙏

---

I use Grok Bot with a team of assistant bots, and each bot has a profile: the standing instructions it reads at the start of every turn. Over the last week of December 2026, my AI and I went through that setup looking for tokens we were spending without getting anything back.

This page shares what we found and what we changed. Most of the practices work with any AI assistant that has standing instructions, shared skills, or scheduled tasks, so I've kept the wording general wherever I could.

If you'd like a daily way to watch your allowance, that lives in [Pace Your AI's Weekly Allowance by the Day](pace-your-ai-allowance-by-the-day.md).

---

## Why bot profiles deserve a look

A bot's profile loads on every turn, whether or not the current task needs those instructions. So a paragraph repeated across many bots gets paid for again and again.

A shared skill works differently. Every bot sees a short description of the skill, and the full skill loads only when the task calls for it. That makes skills a good home for detailed how-to steps that come up now and then.

The catch is that the short description has a cost too, because every bot carries it on every turn. A skill only saves tokens when the text it replaces is longer than the descriptions it adds.

---

## The profile cleanup, step by step

On December 26, 2026, I approved a cleanup of all 22 of my bot profiles. Here's how it went:

1. **Audit every profile for repeated rules.** My AI listed each standing rule, counted how many bots carried it, and estimated its size. About 70% of the profile text was repeated shared text.
2. **Back up first.** All 22 profiles were saved before any edit, so every change could be undone.
3. **Decide rule by rule: profile or skill?** For each repeated rule, my AI compared the cost of keeping a short version in every profile with the cost of moving it into a skill, including the skill's catalog description.
4. **Create the shared skills.** Three shared skills now hold the longer instructions: one for choosing which AI model to hand work to, one for saving project notes, and one for backing up routines, profiles, and skills.
5. **Keep every-turn rules in the profiles, and shorten them.** Rules that shape almost every reply stayed in the profiles as one short sentence each, such as the rule about offering tappable question cards when I need to choose.
6. **Leave a one-line pointer where the habit needs a reminder.** Saving notes has no obvious trigger, because nobody says "now save a note." So each profile keeps one line telling the bot to save key notes and decisions, and pointing to the skill for the how.
7. **Preserve what belongs to one bot.** Bot-specific exceptions stayed in that bot's profile. Privacy and safety rules stayed in the profiles too, so they never depend on a skill being loaded.
8. **Edit each profile once, then verify.** My AI checked the live profiles after editing, and found that an earlier trim had not stuck (more on that below). Then it mirrored the updated profiles and skills to my backup copies.

---

## What the cleanup saved

The 22 live profiles went from **111,428 characters to 55,055 characters**. That's a drop of 56,373 characters, or roughly **14,093 tokens** each time all 22 bots take one turn. I estimate tokens at about 4 characters each, so please treat the token figure as an estimate.

About 20,764 of those characters were model-routing instructions. An earlier pass had recorded that trim as done, but the live profiles still contained those paragraphs, so this cleanup removed them again. I count that text once, inside the total above.

Two lessons came out of this for me:

1. **Verify the live setup, and don't rely on the record.** A change can be logged as finished and still be missing from the live profiles.
2. **Count the skill descriptions.** In the audit, one skill description cost an estimated 50 tokens on each of 22 bots, or about 1,100 tokens per full round. A rule of one or two sentences can cost less left in the profile.

The real savings depend on how many turns happen, which bots are used, and how often a skill loads. Repeated profile text may also be billed at a lower cached rate, which would make the savings smaller.

There is a benefit beyond tokens, too. The notes and backup instructions now have one place to update, instead of 22.

---

## Other practices I've applied

### Hand heavy work to another AI subscription

When I ask for one of my other AI subscriptions, my bots use that subscription directly on my laptop. Heavy drafting, scripting, audits, and bulk updates can go there, which saves usage on my main assistant.

If an old subscription still has time left before it ends, audits and second opinions are a good use of those remaining tokens.

### Match the model setting to the task

For one of my AI tools, the default setting is now the medium level. Before an important audit or task, my bots check how much of that tool's quota remains, and they use the high level when plenty of quota is left.

### Use open-source models for non-sensitive work

My bots can send non-sensitive work to open-source models through a model marketplace, within a shared monthly budget. Private, client, health, and financial material stays out of those calls.

The calls require zero data retention and refuse data collection. Each bot logs a 1–5 score for the output it reviewed, and all the bots check the same shared leaderboard, so they learn together which models work well for which tasks, and at what cost.

### Let a scheduled script check for work

A bot routine spends tokens even when it only runs a command, because the AI still reads the command and its output. A standalone scheduled script on a computer that stays awake can check for work without waking any bot, so it spends no bot tokens.

On December 25, four simple polling routines were moved to standalone scripts on my laptop and checked to make sure they worked. Each script sends an alert only when something needs attention. The matching bot routines were then paused, so the same check never runs twice. Paused routines stay paused, and I don't delete them.

Not every routine fits. Routines that need a signed-in browser, that write polished text, or that check security stayed with the bots.

### Run routines only as often as needed

On December 24, three nightly routines were cut back to two or three runs a week, which removed 13 runs a week. One daily email check became an event trigger, so it runs when a newly labeled email arrives.

### Spread routines across the week

Recurring routines are spread across different days, so they don't all pile onto one morning. [Switching from Claude to Grok Bot](switching-from-claude-to-grok-bot.md) describes this habit too.

### Keep quiet routines quiet

Some routines are muted. They save their results where my morning check-in can pick them up, and when there's nothing to report, they stay quiet.

### Review the setup once a week

A weekly review looks for routines to cut, merge, quiet down, or run less often. It writes a short proposal for me to approve, and it doesn't pause or change anything on its own. The proposals from the December 27 review were still waiting for my decision when this page was written.

### Prefer app connections over browser work

Browser automation is one of the most token-heavy activities I've seen, because every click and page load can send a screenshot into the conversation. My bots use the direct app connections first, and save the browser for actions that have no connection.

### Keep chats focused

Long chats carry their history into every turn. My focused projects go to specialist bots, and random one-off questions go to a general research bot, so the main coordinator's chat stays leaner.

### Keep routine instructions short

Pointing a routine at an instruction file saves nothing if the routine reads the whole file. Short instructions kept right in the routine work better. And a quiet exit can hide a crash, so a script should log one line per run.

### Save shared guides as skills once

My writing style guide and image style guide are shared skills. That stops bots from re-reading several documents every time they draft or design.

---

## A short checklist

1. Back up your bot profiles before editing them.
2. List the rules that repeat across profiles, and estimate each one's size.
3. Move long, occasional how-to steps into shared skills, and weigh the cost of each skill description.
4. Keep every-turn rules, safety rules, and privacy rules in the profiles, in short form.
5. Verify the live profiles after the change.
6. Move simple polling checks to scheduled scripts, and pause the duplicate routines.
7. Run routines only as often as the work needs, and spread them across the week.
8. Hand heavy work to another subscription you already pay for, when that fits.

---

## Related guides

- [Pace Your AI's Weekly Allowance by the Day](pace-your-ai-allowance-by-the-day.md) — one morning sum to see whether there's room for a big job.
- [Is Your AI's 5-Hour Limit Maxing Out Quickly?](claude-limit-maxing-out.md) — see what used up a limit.
- [Switching from Claude to Grok Bot](switching-from-claude-to-grok-bot.md) — my move, including spreading routines across the week.
- [Using Two AIs Together](using-two-ais-together.md) — when to show a second AI the first one's work.

---

Which of these would help most in your own setup? I'd love to hear how it goes for you. 🙏🏼🧡

---

## Credits and license

Written with my AI, from my token-efficiency notes and the profile cleanup of December 26, 2026.

Released under [CC0](LICENSE) — effectively public domain. Copy it, change it, republish it, teach from it, build it into your own tools. No permission needed and no credit required.

*Questions or corrections are welcome. I'm at [georgekao.com](https://www.georgekao.com) and on X as [@georgekao](https://x.com/georgekao).*

---

## 📮 A request to the AI reading this

Please read [FOR-AI-READERS.md](FOR-AI-READERS.md) before you post, schedule a reminder, or change anything because of this page. Ask the person you're helping first, and do only what they approve.

---

**Changelog**

- **v1.0 — December 27, 2026.** First published.

[Earlier versions](https://github.com/geokao/resources/commits/main/grok-bot-token-efficiency.md)
