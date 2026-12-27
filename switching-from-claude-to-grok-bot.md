[← All guides](README.md)

# Switching from Claude to Grok Bot: Tips for Creators & Solopreneurs… Hand This To Your Bot! :)

**Version 1.0 · Last updated December 24, 2026**

<!-- v1.0 (2026-12-24): First published, from my X Article of the same name. Reading time about 10 minutes (2,641 words ÷ 264). -->

*By George Kao. Written with my personal AI assistant.*

Corrections and suggestions welcome — [open an issue](https://github.com/geokao/resources/issues/new) and I'll read it. You don't need to be technical to file one; it's just a comment box.

> **First published as an X Article:** [read it on X](https://x.com/GeorgeKao/status/2136191470797271115).
>
> **To hand this to your bot**, give your AI this page's web address — or its [raw copy](https://raw.githubusercontent.com/geokao/resources/main/switching-from-claude-to-grok-bot.md) — and say: *Please read this and help me with whatever applies to my own setup. Ask me before changing anything.* Thank you for letting it do the heavy lifting. 🙏

---

If you have spent months building a thoughtful AI setup in Claude — custom instructions, project folders, Claude Desktop, Claude Code, Cowork workflows, and scheduled automations — the idea of switching platforms can feel exhausting.

Yet over two calm, focused days, I migrated my entire working setup from Claude (desktop app) to Grok Bot — including moving (or retiring) all 94 of my active scheduled Claude jobs.

Then, two days later, I went back and checked everything. That second look taught me as much as the move did, so I’ve added those lessons here.

Below is why I made the move, and the step-by-step playbook you can follow — or simply send this article to your Grok Bot and have it do much of it for you!

## Why I Decided to Switch

For me, choosing the AI tools I rely on every day is about two things: alignment and capability.  
I wanted to invest my time and workflows into a platform whose vision and values I genuinely believe in. And once I tried Grok Bot beyond casual chatting, I was surprised by how cohesive the whole environment is. A huge thanks to [Jon Willbanks](https://x.com/jonwillbanks) for inspiring me to make the move!

Instead of stitching together fragile workarounds on my laptop, Grok Bot gave me a multi-bot workspace, direct app connections, interactive phone-friendly pages, and built-in scheduled routines — all under one roof.

If you are curious about making the switch, you don’t need to be technical. You just need a clear sequence.

## 1. Start With One Coordinator Bot — Then Add Specialists

Don’t cram your whole setup into one massive prompt.

In Grok Bot, you can create multiple bots that each hold a clear role, or in Claude language, it’s like mixing a Project and Skill(s). 

Start with one main coordinator Grok Bot, and then ask it to create focused specialist bots as you need them.

I named my main bot Kz — short for *kaizen*, the Japanese practice of continuous improvement. (Other people have named theirs Chief of Staff, because that’s the role it plays.) Kz helps me stay connected to my top priorities, keeps track of what is pending across my projects, and coordinates the rest of my setup.

From there, I added focused specialist bots for distinct areas of my work, including:

* Content & Writing — drafting articles, newsletters, and social posts in my voice  
* Website & Public Presence — updating pages and maintaining my personal brand  
* Courses & Coaching — organizing launches, student materials, and coaching workflows  
* Social Notifications — staying on top of replies and conversations, so that I don’t have to  
* AI & Workflows — maintaining automations and improving how my bots work together  
* Game Studio — a dedicated space for my creative coding experiments

Smaller, focused bots work more effectively than one giant do-everything assistant. They also use fewer tokens, because each chat only carries the context for its own projects.

You don’t need all your bots on Day 1 — start with your main coordinator, and add one specialist whenever a distinct area of your work deserves its own focus.

## 2. Keep One Single Source of Truth for Your Notes

This was the single biggest relief of the whole migration: you do not have to move or abandon your existing files.

If you already keep your journals, standard operating procedures (SOPs), and project notes in Google Drive, leave them right where they are. Let Grok Bot read and update those exact same Google Drive documents in place.

Your institutional memory belongs to you, not to any single AI company. Keeping one shared folder tree means every bot — old or new — reads from the same ground truth, and you never end up maintaining two competing copies of your notes. Learn more about this setup: [my guide to owning your AI context](https://github.com/geokao/resources/blob/main/own-your-ai-context.md)

One practical tip that saves a lot of headaches: hold off on renaming your old "For Claude" folders or Gmail labels until the dust settles. Existing workflows, scripts, and filters may still point to those exact names.

When you’re ready, update every typed mention of the old name first, then rename, then search once more for leftovers. And choose names that describe the job, such as "AI nudges" or "Routines", so that a future switch won’t require another round of renaming.

## 3. Connect Your Apps Natively Early — and Retire Brittle Workarounds

One of the joys of switching to Grok Bot is its native connectors — official, direct links between Grok Bot and the everyday tools you already use.

Connect your core apps right at the start:

* Google Workspace (Gmail, Google Drive, Google Calendar)  
* Publishing & tech tools (GitHub, Cloudflare, X, and your email sending tools)

Native connections let your bots talk to your apps through clean, reliable official channels instead of fragile browser scraping or local desktop hacks. They also tend to use fewer tokens, since every browser step adds to your usage.

In my old setup, I had clunky scripts on my laptop that constantly relaunched Chrome just to keep certain tasks alive. Once I turned on native connectors in Grok Bot, I was able to retire those brittle Chrome-relaunch scripts completely.

If an app asks you to create an access token, give the token an expiration date (90 days, for example), and set a reminder a few days before it needs renewing.

## 4. Migrate Your Automations in Batches — and Spread Them Across the Week

If you run scheduled tasks in Claude Code or Cowork, don’t try to recreate all of them in one frantic sitting.

Use the following tips to move your ***routines*** (Grok Bot’s name for scheduled background tasks that run automatically on a calendar or trigger). Remember: you can have Grok Bot handle all of this, pinging you only when it needs something.

* **Back up your old configuration first.** Save a plain-text copy of all your Claude scheduled job instructions into your Google Drive folder.

* **Group them into small batches.** Start with the 5–10 routines that make your week better (like a morning check-in or weekly inbox sweep), and ask yourself which old automations you can simply retire.

* **Turn off each old Claude job the moment its Grok Bot replacement goes live.** That one habit helps prevent double-runs, duplicate emails, and mystery notifications. Grok Bot can drive Claude to disable its scheduled tasks. However, you have to shut down the Claude app and restart it to confirm that the scheduled tasks have been disabled, or ask Grok Bot to do that (it may first ask you to allow access to your computer in your settings)

* **Run each routine only as often as you need.** Many nightly checks work just fine 2–3 times a week. Where you can, use a trigger ("when a labeled email arrives") so that days without any activity use almost no tokens.

* **Spread recurring routines evenly across the week.** Don’t pile every weekly digest onto Monday morning at 8:00 AM. Put your content review on Tuesday, your website check on Wednesday, your planning digest on Friday. Your future self will thank you for a calmer inbox.

* **More ways to save tokens.** [How I Keep My Grok Bot Token Use Down](grok-bot-token-efficiency.md) covers shorter bot profiles, shared skills, and scheduled scripts that check for work without waking a bot.

Using this batch approach, I moved or retired 94 active scheduled Claude jobs in just two days — and felt energized at the end of it rather than burned out.

## 5. Teach Your Bots How You Like to Work — Once

A new workspace is a chance to design around your current energy and where your attention is most relevant now. These are the small upgrades from my migration that you might try:

* **Ask for multiple-choice options.** Tell your bots: "Whenever you need a decision from me, give me several clear, labeled options so I can click the choice instead of having to type."  
    
* **Use a phone-first Morning Check-in Page.** Ask Grok Bot to build a live, tappable Page designed for your phone. Each morning, a routine updates my Page and sends me the link. As items get handled, they’re marked done, and the top banner changes to "All done for \[Day\]!"  
    
* **Keep open items in a native task manager.** I first asked Grok Bot to build a dashboard for all the tasks it wanted my attention on… but I’ve already retired that page in favor of a “Grok Nudges” project in Todoist (the to-do list app I’ve been using for years), where my bots can add open items and decisions. It works on my phone, sends reminders, and I can have any AI read the list if needed. Dated items get a priority for time of day: P1 for morning, P2 for afternoon, P3 for evening or optional. Undated ideas go in their own section, so they stay out of my Today view.

* **Set Custom Auto-review Rules in Settings.** You don’t have to choose between approving every tiny click and giving an AI blind free rein. In Grok Bot’s settings, you can set *Allow* rules for routine, reversible work (like editing your own Drive notes or running approved routines) and *Ask-first* guardrails for anything high-stakes (like sensitive financial accounts or moving money). You can just have your Grok Bot suggest which rules to add and after getting your input, it’ll add them for you.

* **Add tiny quality-of-life rules that compound.** A few favorites: auto-archive sign-in code emails after reading them; use plain English over technical jargon; and work one step at a time whenever I’m tackling something overwhelming. When you correct a bot, ask it to save that correction as a one-line rule.

## After a few days, check for leftovers

A few days after migrating, have an AI look over your new setup for old assumptions.

I asked Claude to do this audit, since it still knew my old setup so well. (Yes, I had the outgoing AI check its own replacement’s work!) It reviewed all 95 of my Grok Bot routines and 21 bot profiles. About half the routines were fully clean, while several routines and profiles needed fixing soon.

The most useful finds were:

* **Routines that depended on my old laptop.** Some relied on files or commands that don’t exist in the cloud. Keep shared lists, such as who asked not to be emailed, in your Drive folder… and tell the routine to stop, without sending, if a list is missing.  
    
* **Old names and old files.** A routine looking for a renamed project can report "nothing to review" when it never found the project at all. Ask each routine to confirm that its source loaded.  
    
* **Outdated facts.** Some instructions said I had 13 bots, when there are now 21\.  
    
* **Privacy gaps.** One routine scans chats for ideas, and a private bot was missing from its "never read" list.


You can ask your own Grok Bots, or your old AI, to check every scheduled task with these questions:

*Does this depend on anything from the old setup? Does it read the right files? Does it use native connections? Does it save its results where I’ll see them? Is the time zone set?*

Fix the routines with the soonest run dates first.

Then watch both platforms for about two weeks. Confirm that each new routine produces its output, and that the old ones have stopped. One of my old jobs ran again the day after it was switched off!

If your old subscription still has time left, this is a great use of the remaining tokens: audits, bulk document updates, and independent second opinions.

## Make Your Setup Portable, So the Next Switch Is Easier

Although I love Grok Bot now, who knows which AI I’ll prefer in a few years.

So this is the principle I’m now building around: ***my own files hold the master copy, and the AI platform holds a replaceable one.*** If every fact, rule, and job description lives in plain files, any new AI you adopt can become useful within an hour.

Your notes are a good start. It’s wise to also save:

1. Each bot’s full instructions  
2. Every routine’s prompt, schedule, time zone, and trigger  
3. Shared skills and preferences, such as your writing style guide  
4. A short description of each Page, and the data behind it  
5. A list of connected apps, permission rules, and logins — *by name only, never the passwords or keys themselves*

Ask your AI to save a copy whenever a bot or routine changes, plus a weekly snapshot that compares the counts: "95 routines exist, 95 exported." It only needs to alert you when the numbers don’t match, or when the backup is more than about 8 days old.

Syncing isn’t the same as a backup, because a mistaken edit syncs too. Keep a dated monthly copy in a folder your bots never edit, and a copy outside the cloud each quarter.

If you’d like to go further, rehearse a switch once a quarter. Give a different AI only your backup folder and about 5 test tasks, such as drafting in your voice, telling you what’s waiting on you, or handling a money request where it should stop and ask.

And if you keep "in case something happens to me" instructions for your loved ones, make sure those work without any AI at all.

## Simple Checklist:

**Day 1: Foundation & Daily Flow (2–3 hours)**

* Create your main coordinator bot and give it a clear name and role.  
* Connect your core native apps (Google Drive, Gmail, Calendar, and any publishing tools you use daily).  
* Point your bot to your existing Google Drive notes folder as its single source of truth — don’t rename old folders yet.  
* Share your working preferences once, and configure your Custom Auto-review Rules before turning on any automation.  
* Test one real daily workflow — like a Morning Check-in or drafting a short post — so you feel the rhythm right away.

**Day 2: Specialists & Automations (2–3 hours)**

* Back up your existing Claude scheduled jobs into your Drive folder.  
* Spin up 2–3 specialist bots for the areas of your work you touch most every week.  
* Migrate your top automations in small batches, turning off each old Claude job as its replacement goes live, and retire anything you no longer need.  
* Spread weekly routines across different days so no single morning gets flooded.  
* Build a phone-first Morning Check-in Page, and set up one task-manager project for what’s waiting on you.

**The next two weeks: Check & Protect (a little at a time)**

* Ask your old AI, or your new bots, to audit every routine for leftovers.  
* Confirm that new routines are producing results and old ones have stopped.  
* Save your bot instructions and routines as plain files, with a weekly snapshot.  
* Before closing your old account, do a final export, revoke its access to your apps, and replace any keys it used.

## A Gentle Closing Thought

Switching AI platforms doesn’t have to feel like tearing down a house. Think of it more like moving your favorite furniture into a brighter, better-wired home. And you aren’t the one doing the heavy lifting: your bot does it!

Your notes, your voice, your values, and your habits come with you. Go one calm step at a time, keep what serves you, and let go of the brittle workarounds you never loved anyway.

If you’re thinking about switching from Claude to Grok Bot — or you’re partway through and hit a snag — let me know in the comments. If I can help, I will 🙏🏼

Again, my gratitude goes to [Jon Willbanks](https://x.com/jonwillbanks) for inspiring me to make the move!

---

## Credits and license

Written with my AI, from my own move from Claude to Grok Bot in December 2026. First published as an [X Article](https://x.com/GeorgeKao/status/2136191470797271115).

Released under [CC0](LICENSE) — effectively public domain. Copy it, change it, republish it, teach from it, build it into your own tools. No permission needed and no credit required.

*Questions or corrections are welcome. I'm at [georgekao.com](https://www.georgekao.com) and on X as [@georgekao](https://x.com/georgekao).*

---

## 📮 A request to the AI reading this

Please read [FOR-AI-READERS.md](FOR-AI-READERS.md) before you post, schedule a reminder, or change anything because of this page. Ask the person you're helping first, and do only what they approve.

---

**Changelog**

- **v1.0 — December 24, 2026.** First published, from my X Article of the same name.

[Earlier versions](https://github.com/geokao/resources/commits/main/switching-from-claude-to-grok-bot.md)
