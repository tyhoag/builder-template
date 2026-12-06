# Sprint 3 Review

**Window:** 2026-11-24 to 2026-12-05
**Sessions reviewed:** 43 across 15 projects (Claude Code 25, Codex 18; 52 sessions excluded at your request)
**Active session time:** about 27.0 hours (gaps under 15 minutes, parallel sessions counted once). This counts only back-to-back activity in the 43 sessions above. It leaves out the team meetings, testing in WhatsApp, the Vercel dashboard, and work outside Claude Code and Codex.
**Not visible to this review:** Team meetings every weekday of the last week (Monday to Friday, 15 to 60 minutes each) to get the bot ready for team test use. WhatsApp itself, where the bot runs and where the builder tested it. Work in the Vercel dashboard: setting environment variables and changing project settings. Slack threads with the team, except the ones the sessions read or posted.

## Work files and links

| Repo or link | Builder's commits in the window | Shared with sdmurff |
|---|---|---|
| `tyhoag/builder-template` (this repo) | 2: the Sprint 3 plan (Nov 24) and its Dec 5 change, plus a course skills update | Public |
| `Ensign-College/mena-mockup-1` (team repo, Maia WhatsApp bot) | 43 commits on Nov 30 to Dec 3, on 32 PRs listed below | Invited as a read-only collaborator on 2026-11-16; invite not yet accepted |
| `tyhoag/electric-portfolio-website` (portfolio) | 54 commits on Nov 24, 25, 26, 27, 30 and Dec 5 | Private, not shared. The live site is public |
| Portfolio, live | https://ty-hoagland-portfolio.vercel.app | Public: anyone with the link. Last production deploy Dec 5 |

Builder's PRs in the team repo opened in the window (numbers, titles and status only):

| PR | What it does | Status |
|---|---|---|
| #203 | Quiz as buttons: the AI writes a 2-answer check question, a tap is graded without an AI call (part of #174) | Merged Nov 30 |
| #204 | Copilot reviews every PR using the repo rules | Merged Nov 30 |
| #205 | Chat with Maia from the terminal | Merged Nov 30 |
| #208 | Keep stray button taps out of the AI's history | Merged Nov 30 |
| #215 | 1.1: stop at startup without AI keys, deploy version on every AI call (part of #167) | Merged Dec 1 |
| #216, #222 | 1.2: roster import, mentor history, consent records, socio memory (part of #168; re-landed in #222) | Merged Dec 1 and Dec 2 |
| #217 | 1.3: "Maia está pensando…" after 4 seconds; record replies blocked by WhatsApp's 24-hour window (part of #169) | Merged Dec 1 |
| #218 | A retried message never gets a second reply (#198) | Merged Dec 1 |
| #219 | Recheck prices when a model changes (part of #197) | Merged Dec 1 |
| #220 | A follow-up needs a pending check question | Merged Dec 1 |
| #221 | Fix the database migration fork that blocked deploys | Merged Dec 1 |
| #224 | Messages from one socio are answered in order across instances and retries (closes #68, #69) | Merged Dec 2 |
| #227 | 2.2: welcome, consent and language buttons, behind `CONSENT_FLOW_ENABLED` (part of #173) | Merged Dec 2 |
| #228 | Answer record-keeping and selling-on-credit questions; refer loan advice (#209) | Merged Dec 2 |
| #238 | 2.1: mentor intro and opt-in link (part of #172) | Merged Dec 5 |
| #239 | 2.4: in-chat 👍/👎 rating with reasons (part of #175) | Merged Dec 5 |
| #234 to #237, #240 to #249 | Evals and release gates, mentor alerts, answer engine with sources, voice notes and error states, trace and cost logging, the mentor dashboard (4.1 to 4.6), schema, test and production pipeline | Open, in review |
| #231 | Draft integration branch, not for review | Open |

Other team-repo activity in the window: the builder reviewed and merged a teammate's PRs #166, #202, #207, #212, #213 and #214. PR #154 (the starter-topic buttons that blocked Sprint 2) was approved and merged on Nov 20, before this window opened.

## When you worked

9 of the 12 days in the window had sessions: Nov 24, 25, 27, 30 and Dec 1 to 5. The portfolio sessions came first, on Nov 24, 25 and 27, mostly in Codex. The bot work came after, on Nov 30 to Dec 5. Nov 30 and Dec 1 had the most prompts of any days in the window. There were no sessions on Nov 26, 28 or 29.

## Where you got stuck

1. **The portfolio's look, Nov 24 to 27.** The builder rejected several versions of the site and the skier animation as generic, said the copy was "corny", and told the agent to fix problems instead of asking about them. It ended with a "hero reset": the builder wrote the decisions down, chose the Bluebird palette and the target frames, and approved the result on Nov 27. The copy was rewritten plainly on Dec 5.
2. **The bot stopped answering in WhatsApp, Nov 30 to Dec 1.** After a batch of merges, the builder texted the bot and got no reply, more than once. The causes found were a fork in the database migrations that blocked deploys and missing environment variables. It ended when #221 fixed the migration chain and the builder deployed from the Vercel dashboard with the new variables on Dec 1.
3. **Usage limits and large sessions, Dec 1 to 3.** Sessions hit the usage limit on Dec 1, Dec 2 and twice on Dec 3, and context grew large. The builder decided on Dec 2 to run smaller sessions and handed tickets to four parallel sessions. On Dec 3 the parallel PRs showed merge conflicts with each other. #238 and #239 were merged on Dec 5; the others are open.

## What took the most time

By prompt volume, the bot tickets on Nov 30 and Dec 1 in the `whatsapp-integration-prototypes` worktree: the quiz buttons, the 1.1 to 1.3 tickets, the deploy fix, and the consent flow. Second was the portfolio in `Ty's live Resume` (23 sessions, 18 of them Codex), mostly the hero animation and visual design. On Dec 4 the builder ran the full flow on a phone end to end with a fresh database, through step 7, and asked for wording fixes.

## Builder tools you used

| Building block | What it is | This sprint |
|---|---|---|
| Skills you wrote | Skills you made yourself or added | code-review (7), visual-review (4), chrome-browser (3), humanize-writing (3), docx (1) |
| Course skills | sprint-plan, sprint-review, sprint-coach, learn, eli5 | none in the scanned sessions (this review is run with sprint-review) |
| Plugins | Skills or subagents from a plugin | anthropic-skills (5), humanize-writing (2) |
| Slash commands | Commands typed with / | auto-mode-setup (4), autocompact (2), model (1) |
| Hooks | Scripts the harness runs on events | none ran in Claude Code (a Codex stop hook checked AGENTS.md) |
| Subagents, named | Defined in `.claude/agents`, by a plugin, or by you | verify (12), web-fetch (3) |
| Subagents, built-in | Ship with Claude Code; Claude may start them | general-purpose (3) |
| Messages to other sessions | Messages to subagents or other sessions | yes, to the parallel ticket sessions (6 each to several sessions) |
| Plan mode | Plan tool calls and turns in plan mode | 6 turns in plan mode, ExitPlanMode (4) |
| Permission mode | Raw mode names, turns in each | auto (679), bypassPermissions (10), plan (6) |
| Permission prompts and denials | Prompts answered, calls a rule or check denied | allowed by a rule (1089), approved at a prompt (32), blocked by auto mode (11), declined at a prompt (2), denied by a rule (2) |
| Where sessions ran | Interactive, `claude -p`, desktop app, VS Code | Claude desktop app (25); Codex (18) |
| Worktrees | Separate git worktrees | none recorded by the scan (team-repo sessions ran in `.claude/worktrees` folders) |
| Memory and instructions | Files loaded and edited | Loaded: user CLAUDE.md (62), MEMORY.md (39), project CLAUDE.md (34), AGENTS.md (31). Edited: CLAUDE.md (8) and memory files on team process, Slack, copy style and the portfolio's 3D setup |
| Reaching outside the repo | Service CLI tools, MCP servers and connectors, direct API calls | CLI: gh (792), vercel (14), twilio (2). MCP: desktop task list, built-in browser (723), Slack (124), iOS Simulator (66), PR status (42), session management (50), Vercel (23), docs (16), Chrome (7). Direct API calls: curl (82), http (1) |

Codex sessions do not show these. Not used this sprint: course skills in the scanned sessions, Claude Code hooks.

Scan version: sprint_scan 2026-10-16.

## Users this sprint

| Date | What happened | Change that followed |
|---|---|---|
| During the sprint (reported by the builder in the retro) | A staff member at the AI Foundry reviewed the portfolio site and gave feedback on what to change | No change recorded yet; the builder plans the changes for next sprint |

The scan's other hits were tickets from the team's product managers, a teammate's request, and the builder's own phone test on Dec 4. Those are the team, not outside users.

## Learning sessions

None logged this sprint. The sprint's work was Application Architecture (see Axis).

## Axis

**Application Architecture.** Most of the time went to the bot's data model and migrations, deploys and environment variables, message ordering and retries, and tests, plus deploying the portfolio.

## Plan compared with the work

**Goal was:** The WhatsApp bot's buttons are connected to the AI brain and work for real, not just as a demo. The portfolio website is live at a link anyone can open to see my resume and portfolio. I want the site to be interactive.

The plan changed once, on Dec 5: carousels were dropped from the goal because the team decided version 1 doesn't need them.

**Build for Mentors International, engineering (WhatsApp bot messaging and front end, connected to the AI brain):** Matches. The buttons now go through the AI brain in merged code: quiz buttons the AI writes and grades on tap (#203), welcome, consent, language and topic taps (#227), the opt-in link (#238), and in-chat ratings (#239). The PR that blocked Sprint 2 (#154) is merged. The builder ran the full flow on a phone on Dec 4. Consent is behind `CONSENT_FLOW_ENABLED` and the quiz buttons need prompt version `core_es_v3`; whether those are on in production was set in the Vercel dashboard, which this review cannot see. The Loom shows what works.

**Build for the Foundry, a personal portfolio website:** Matches. The site is live at https://ty-hoagland-portfolio.vercel.app, opens for anyone, and has the resume, sections and statistics, an animated skier intro, and a color palette toggle. The repo is private, so the site is the way to check it.

---

## Your sprint retrospective

*The builder's own answers, recorded word for word. At the builder's request, the last three sentences of the report answer were removed and "celebrations" was corrected to "subagents". A person's name in the client answer is replaced with their role.*

**Did you hit the goal?** Yes, I hit my goal. I'd say yes, mostly. For MENA and for Mentors International, 100% hit my goal to get things to actually work within the AI brain. For my portfolio website, a lot of amazing things did happen. I did get to see lots of progress. I got to work with different MCPs and to build with Blender a full 3D rendered mock-up of some animations that I wanted to do on my website. That was really cool, but I haven't finished a lot of the wording that I like to use on my website to make it look and feel really good because it's more of a resume in a way, and so I want it to sound professional and sound good. That's a part of the work that I still have to do. But overall, I would say yes, I did hit my goal.

**What did the client or your users say?** I got some good feedback for my portfolio website from [a staff member at the AI Foundry], and I've been working with him to figure out some best practices and how I can make my personal website feel as both professional and personal as possible. He was pretty stoked with my early progress. He also gave me some great feedback for things that I can change and things that I will be working on from now until the next sprint, and into Christmas break as well. With Mentors International, the goal has been to alpha test our product within the team and with a few outside mentors sometime this next week. There's definitely some pressure to get it up and running to the specification that they desire. That's been good and also slightly stressful.

**What did the report show you?** I still think that I could be building out a better harness that could be doing more things. I'm using skills and subagents and things like that, but I think that I could have a better orchestration and clearer-defined tasks so that my agents can deliver more clear deliverables.

**If the plan changed, why?** As to why the plan changed, it was only changed to drop the carousels just because, in rereading the V1 spec document, the main purpose of this version 1 prototype of Mena is for question-and-answer delivery rather than lesson delivery or teaching the mentees. That was just a decision the team made that carousels were a better fit for lesson delivery rather than question-and-answer type of interactions.

**Actual difficulty:** I would say this was a 4.5, primarily because it took a lot of time, and I was very busy this week with finals and with a big project that I was doing. The creative work that went into trying to craft a good experience on my portfolio website took a very long time, and it was a lot harder than I predicted. I've learned this week with an AI Foundry member that was talking to me previously about my website, that a big part of it is going through the creative process yourself and figuring out what you want people to feel, this aesthetic of your website, for example. Going through that hard process was a lot more difficult than I predicted, and it's not something you can just prompt over and over into claude to get a good answer. That was something that was definitely a challenge for me and brought up the difficulty significantly of the entire sprint.

**What will you change next sprint?** Honestly, that was a pretty good sprint. I think a big thing that I'm learning to do is to have AI tutor me more and more so that I can understand a lot more of the logic and the infrastructure of all of these projects that are happening. As I understand more deeply what is actually happening, I'm better fit to make better changes. It leads to more inspired changes as well, and it leads me to becoming a better product manager and AI engineer.
