# Where Knowledge Workers and Software Developers Lose Time (Hackathon Problem Research)

## Meetings: unnecessary/unproductive meetings, ad hoc calls, scheduling, status meetings

### Takeaway
Meetings are a large, well-measured time sink: Otter.ai's survey puts the average at 18 h/week in meetings, of which ~5.7 h is felt to be wasted. Microsoft telemetry (2025) shows ~57-60% of meetings are now ad hoc with no calendar invite, so there is no agenda and nothing written down. Note-takers capture transcripts, but workers say they would rather get the decisions and action items, and they still sit in meetings they did not need to attend.

### Cited Findings
- The average employee spends 18 hours/week in meetings: 13.7 h for non-managers and 22.2 h for managers with 4+ direct reports. 5.7 h/week of that is in meetings respondents consider "wasted", about $25,400 per employee per year at a $185k median salary. — [Otter.ai, The Cost of Unnecessary Meeting Attendance (2022)](https://public.otter.ai/reports/The_Cost_of_Unnecessary_Meeting_Attendance.pdf)
- In the same study, employees said they would prefer a summary of key decisions, dates and action items over a transcript or a recording of the full meeting. — [Otter.ai report](https://public.otter.ai/reports/The_Cost_of_Unnecessary_Meeting_Attendance.pdf)
- 46% of employees said they have too many unnecessary meetings on their calendar. — [Advisory Board summarizing Otter.ai (2022)](https://www.advisory.com/daily-briefing/2022/10/03/unnecessary-meetings)
- About one-third of meetings are considered unnecessary. — [Otter.ai blog](https://otter.ai/blog/one-third-of-meetings-are-unnecessary-costing-companies-millions-and-no-one-is-happy-about-it)
- Microsoft 365 telemetry (to Feb 2025) shows:
  - 57% of meetings are ad hoc calls without a calendar invite. The methodology section gives 60% unscheduled/ad hoc.
  - 1 in 10 scheduled meetings is booked at the last minute.
  - Meetings after 8 pm are up 16% year over year.
  - 30% of meetings span multiple time zones.
  - Source: [Microsoft WorkLab, Breaking down the infinite workday (June 2025)](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday)
- Survey base for the WTI 2025 report: 31,000 knowledge workers in 31 markets (Edelman DXI, Feb-Mar 2025), plus anonymized M365 telemetry. — [Microsoft WorkLab](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday)
- Developers also name meetings as a top friction: 50% cite meetings, second only to finding information (51%), in Atlassian's 2026 DevEx survey (n=1,500+). — [Network Perspective analysis of Atlassian 2026 report](https://www.networkperspective.io/post/ai-developer-productivity-atlassian-2026-devex-report); the meetings framing is confirmed on [Atlassian's report page](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2026) ("developers still lose hours each week to meetings and finding information")
- Atlassian State of Teams 2024 (as relayed on LinkedIn, not verified on the primary page): ineffective collaboration costs the Fortune 500 about 25 billion work hours a year, and 93% of executives believe teams could halve their time to achieve goals. — [LinkedIn post summarizing Atlassian State of Teams 2024](https://www.linkedin.com/posts/joel-kilgour_state-of-teams-2024-work-life-by-atlassian-activity-7208631665508708353-5jOm). Secondary source; treat with caution.
- Asana says "work about work" includes chasing updates, attending unnecessary meetings and switching tools. — [Asana](https://asana.com/resources/why-work-about-work-is-bad)

### Inferences
- Root cause: status and coordination are done synchronously because there is no trusted async source of truth for "what changed / what's blocked / what do you need from me." More than half of meetings have no invite or agenda (Microsoft), so nothing written exists to replace them, and nothing comes out of them afterwards except a transcript.
- Existing tools (Otter, Fireflies, Zoom/Teams/Meet AI notes) work after the fact: they make attending optional only if someone remembers to read the summary. They do not decide whether a meeting is needed, who must attend, or turn the outcomes into tracked tasks across Jira/GitHub/Asana. Workers explicitly prefer decisions and action items over transcripts (Otter).
- Hackathon MVP options:
  - (a) "Should this be a meeting?" pre-flight. A Google Calendar add-on reads the invite, attendee list and linked docs. It proposes an async status thread in Slack and pre-fills each attendee's update from their GitHub/Jira/Calendar activity. It marks optional vs. required attendees.
  - (b) Status-meeting killer. A Slack bot compiles each person's update from GitHub PRs, Jira tickets and Calendar and posts a digest. The standup becomes 0 minutes for people who only need to read it.
  - (c) Decision/action extractor. It turns a Meet/Zoom transcript into assigned tasks (GitHub Issues / Linear / Asana) and follows up on overdue ones.
- APIs: Google Calendar API (events, attendees, free/busy), Slack Web API + Events API, GitHub REST/GraphQL, Zoom/Meet transcripts. Meet transcripts need Workspace and the Meet REST API; a hackathon can fall back to an uploaded transcript file.

### Gaps
- I did not find a reliable 2020-2026 primary statistic on time spent on scheduling back-and-forth (emails per meeting scheduled, minutes per week). Searches returned only vendor blogs without data. Doodle's State of Meetings and MIT Sloan meeting studies were not verified in this session.
- The Otter.ai numbers are a vendor survey from 2022 (one company, self-reported).
- The Atlassian State of Teams 2024/2025 primary pages were not retrieved; the figures above come from secondary summaries.

## Email/messaging overload, interruptions, searching for information, context switching

### Takeaway
Knowledge workers get about 117 emails and 153 Teams chats a day and are interrupted every 2 minutes (Microsoft, 2025). They toggle between apps about 1,200 times a day, which costs roughly 4 hours/week in reorientation (HBR, 2022). Searching for information is the #1 friction for developers in 2025 and 2026 (Atlassian). Asana measures 60% of time going to "work about work."

### Cited Findings
- Interruptions and message volume, from M365 telemetry, Feb 2025:
  - The average M365 user is interrupted every 2 minutes during core hours, 275 times a day, by meetings, emails or chats.
  - The average worker receives 117 emails a day, and most are skimmed in under 60 seconds.
  - The average worker receives 153 Teams messages per weekday, and about 58 messages per user now arrive outside working hours.
  - Source: [Microsoft WorkLab (June 2025)](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday)
- 40% of employees check email before 6 a.m. — [Microsoft News (June 2025)](https://news.microsoft.com/de-ch/2025/06/17/new-microsoft-study-reveals-the-rise-of-the-infinite-workday-40-of-employees-check-email-before-6-a-m-evening-meetings-up-16/)
- App toggling and reorientation:
  - Workers toggled between apps and websites about 1,200 times a day.
  - Each switch costs a little over 2 seconds.
  - Reorienting after toggles adds up to just under 4 hours a week, about 9% of work time.
  - Study: 137 employees across 20 teams, observed for up to 5 weeks.
  - Sources: [HBR, Aug 2022](https://hbr.org/2022/08/how-much-time-and-energy-do-we-waste-toggling-between-applications); [AAPL reprint](https://www.physicianleaders.org/articles/how-much-time-and-energy-do-we-waste-toggling-between-applications); [Tresorit summary](https://tresorit.com/blog/how-context-switching-hurts-productivity-and-puts-your-data-at-risk)
- Qatalog/Cornell (2021):
  - Professionals report spending 36 minutes a day switching between apps.
  - It takes about 9.5 minutes to get back into a productive workflow after switching.
  - App switching hampers productivity for 45% of workers.
  - Self-reported data.
  - Sources: [CIO Dive](https://www.ciodive.com/news/app-switching-enterprise-productivity-software-qatalog/602082/); [Medium summary](https://medium.com/@shannoncuthrell/counter-productivity-apps-b1cf7aaca7a8); [speakwise summary](https://speakwiseapp.com/blog/context-switching-statistics)
- Asana Anatomy of Work, time split:
  - 60% of time goes to "work coordination" (work about work).
  - 13% goes to strategic planning and 27% to skilled work.
  - Sources: [Asana press release](https://asana.com/fr/press/releases/pr/asana-anatomy-of-work-index-reveals-employees-spend-nearly-two-thirds-of-their-day-on-work-about-work/3db9c41c-4e5a-4531-a55e-2fd38424ae80); [Asana resource](https://asana.com/resources/why-work-about-work-is-bad)
- Asana Anatomy of Work, US findings (2021 index):
  - 61% of time goes to work about work.
  - Workers believe they could save a whole working day each week with better processes.
  - Source: [Asana 2021 infographic](https://asana.com/resources/anatomy-of-work-infographic)
- McKinsey Global Institute: interaction workers spend about 1.8 hours a day (19% of the workday) searching for and gathering information, and about 28% of the workday on email. OLDER STAT (2012). — [CNBC, 2012](https://www.cnbc.com/2012/08/01/workers-spend-onefourth-of-workday-reading-responding-to-email-survey.html)
- Atlassian DevEx 2025: developers' top time-wasters are finding information (services, docs, APIs), adapting to new technology, and context switching between tools. — [Atlassian blog](https://www.atlassian.com/blog/bitbucket/developer-experience-report-2025); [SD Times](https://sdtimes.com/ai/report-ai-productivity-gains-cancelled-out-by-friction-points-in-other-areas-that-slow-developers-down/)
- Atlassian DevEx 2026 friction ranking: finding information 51%, meetings 50%, context switching between tools 45%, technical debt 44%, unclear requirements 40%, silos 31%. — [Network Perspective (chart of Atlassian 2026 data)](https://www.networkperspective.io/post/ai-developer-productivity-atlassian-2026-devex-report)

### Inferences
- Root cause: information is spread across Slack, email, docs, tickets and repos with no cross-tool index tied to the user's current task. Notifications push everything at equal priority, so people triage by switching apps.
- Why existing tools fail:
  - Slack AI, Gmail Gemini and M365 Copilot each summarize or search inside their own silo (Slack AI inside Slack, Gemini inside Gmail).
  - Enterprise search such as Glean is cross-tool but expensive and an IT-led rollout.
  - None of them triages interruptions in real time ("can this wait until my focus block ends?").
  - So the toggling and the 2-minute interruptions remain.
- Hackathon MVP options:
  - (a) Cross-tool "answer this question with sources" bot. It is a Slack slash command that searches Slack, Gmail, Google Drive and GitHub issues and answers with citations.
  - (b) Interruption triage / focus guard. It holds Slack DMs and Gmail during Calendar focus blocks. An LLM classifies each item as urgent vs. batchable and delivers a digest at the end of the block.
  - (c) "Inbox to tasks." It turns email and Slack mentions that need a reply into a single prioritized queue.
- APIs: Slack (search.messages needs a user token; Events API), Gmail API (read-only scopes are sensitive and need OAuth verification for production but are fine in test mode for a hackathon), Google Drive API, GitHub search API, Calendar API (focus-time events).

### Gaps
- No recent (2020-2026) primary replacement for McKinsey's 2012 1.8 hours/day searching figure was found and verified in this session.
- The Asana press release date for the 60% figure could not be confirmed from snippets (it is likely the 2021-2022 index). Asana's newer editions were not retrieved.
- The HBR toggling study is a small sample (137 workers); the Qatalog figures are self-reported.

## Software developers: toil, flaky tests/CI, code review latency, onboarding, AI-review burden

### Takeaway
Developers consistently lose a full working day or more each week to non-coding friction:
- 69% lose 8+ h/week (Atlassian 2024).
- 50% lose 10+ h/week (Atlassian 2025).
- 17.3 h/week goes to maintenance and bad code (Stripe 2018, older).

In 2026 AI has added a new kind of toil: 49% spend 4+ h/week reviewing and correcting AI output. That moves the bottleneck to code review. Onboarding takes more than a month for 72% of orgs to reach 3 meaningful PRs.

### Cited Findings
- Atlassian State of DevEx 2024: 69% of developers lose 8+ hours a week to inefficiencies. The distribution is 0 h: 3%, 4 h: 28%, 8 h: 36%, 12 h: 22%, 16+ h: 11%. — [Atlassian/AWS re:Invent slides](https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/events/approved/reinvent-2025/reinvent/2024/slides/dop/DOP105-S_The-state-of-developer-experience-with-Atlassian-engineering-leaders-sponsored-by-Atlassian.pdf)
- Atlassian State of DevEx 2025 (n=3,500 developers and managers):
  - 68% save more than 10 hours a week with AI, but 50% lose more than 10 hours a week to non-coding inefficiencies.
  - Another 40% lose 6-10 h, and 10% lose less than 5 h.
  - Atlassian's summary: "developers saving 10 hours a week using AI and losing 10 hours a week to inefficiencies."
  - Sources: [SD Times](https://sdtimes.com/ai/report-ai-productivity-gains-cancelled-out-by-friction-points-in-other-areas-that-slow-developers-down/); [Atlassian blog](https://www.atlassian.com/blog/bitbucket/developer-experience-report-2025); [Atlassian report page (sample size)](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2025)
- Atlassian State of DevEx 2026 (n=1,500+), from the report page:
  - 87% say AI helps them ship faster.
  - Only 28% experience noticeably less friction.
  - 49% spend 4+ hours a week reviewing AI output, correcting prompts and similar work.
  - 75% have more responsibility for validating AI output.
  - Only 17% say their org has a clear AI strategy.
  - Source: [Atlassian](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2026)
- Atlassian State of DevEx 2026, from the companion blog: 65% regularly spend time correcting AI output. — [Atlassian blog](https://www.atlassian.com/blog/development/developer-experience-report-2026)
- A Reddit summary claims the share of developers saving 10+ h/week with AI fell from 68% to 25% in 2026. This is not verified on the primary page. — [Reddit r/atlassian](https://www.reddit.com/r/atlassian/comments/1xhk2ic/atlassians_2026_state_of_developer_experience/)
- One telemetry dataset reports merged PRs up 98% and review time up 91% with AI, while company-level metrics stayed flat. This is Network Perspective's own claim, attributed in its article, not Atlassian's. — [Network Perspective](https://www.networkperspective.io/post/ai-developer-productivity-atlassian-2026-devex-report)
- Google Cloud's CTO office (Apr 2026): AI-driven coding has shifted the bottleneck from writing to reviewing, with merge conflicts multiplying and giant PRs that no single reviewer can grasp. — [Google Cloud Transform](https://cloud.google.com/transform/when-ai-writes-the-code-who-reviews-it-cto-google-cloud)
- Code review latency at Meta:
  - Median time in review was a few hours, but the slowest 25% (P75) took up to a day longer.
  - P75 Time In Review correlated with engineer dissatisfaction.
  - A "Stale Diff Nudgebot" cut average Time In Review by 7% and diffs waiting more than 3 days by 12%.
  - Better reviewer recommendation raised top-3 accuracy from under 60% to about 75%.
  - Slow reviews cause authors to context switch.
  - Source: [Meta Engineering (Nov 2022)](https://engineering.fb.com/2022/11/16/culture/meta-code-review-time-improving/)
- Google's guidance is that one business day is the maximum time to respond to a review request, and "most complaints about the code review process are actually resolved by making the process faster." — [Google eng-practices](https://github.com/google/eng-practices/blob/master/review/reviewer/speed.md)
- Flaky tests:
  - At Google, 16% of tests show some flakiness.
  - 84% of pass-to-fail transitions were caused by flakes.
  - 1.5% of all test executions are flaky.
  - OLDER (2016). Source: [Google Testing Blog](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html), via [TestDino benchmark](https://testdino.com/blog/flaky-test-benchmark)
- 59% of surveyed developers deal with flaky tests monthly, weekly or daily. 56% call them a moderate problem and 23% a serious problem. Of sampled test bug reports, 97% were false alarms, and 53% of those were flaky tests. — [ACM TOSEM, "A Survey of Flaky Tests" (2021)](https://dl.acm.org/doi/fullHtml/10.1145/3476105)
- Google's coding time lost to flaky-test investigation is put at about 2% (secondary analysis). 77% say flaky tests are time-consuming (LambdaTest survey of 1,600+ QA professionals, a vendor survey). — [TestDino](https://testdino.com/blog/flaky-test-benchmark)
- CAUTION: A VirtusLab page claims Google found "16% of developer time" consumed by flaky tests. This appears to conflate it with the "16% of tests are flaky" figure. Do not cite it. — [VirtusLab](https://visdom-maturity-matrix.virtuslab.com/guides/development/flaky-tests-16-of-dev-time-google-data); contradicted by the [Google Testing Blog](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- Onboarding: 72% of engineering leaders say new hires take more than 1 month to submit their first 3 meaningful PRs; 54% say 1-3 months and 18% say more than 3 months. Survey of about 50 engineering leaders, so a small sample. — [Cortex 2024 State of Developer Productivity](https://www.cortex.io/report/the-2024-state-of-developer-productivity); [sample size per upraisit summary](https://upraisit.com/beyond-code-takers-with-autonomous-software-specialists-who-drive-engineering-velocity/)
- Stripe Developer Coefficient: developers spend 17.3 h of a 41.1 h week (42%) on maintenance, technical debt (13.5 h) and bad code (3.8 h), about $85B a year in cost. Survey of 1,000+ developers and 1,000 C-level executives in 5 countries. OLDER (2018). — [Stripe PDF](https://stripe.com/files/reports/the-developer-coefficient.pdf); [technicaldebtcost.com breakdown](https://technicaldebtcost.com/productivity)

### Inferences
- Root causes:
  - (1) Knowledge about services, owners, docs and "why" lives in people's heads and Slack threads. This drives "finding information," onboarding time and review latency.
  - (2) Review capacity has not scaled while AI multiplied PR volume and size.
  - (3) CI gives no signal on whether a failure is real or flaky, so developers re-run and investigate by hand.
- Why existing tools fail:
  - Copilot, Cursor and Claude Code speed up writing code, the part that was already fast. Atlassian 2026 shows friction unchanged for 72%.
  - AI code-review bots comment on diffs but do not route PRs to the right reviewer, nudge stale PRs, or split giant AI PRs.
  - CI dashboards show failures but rarely classify flake vs. real with history.
  - Onboarding docs go stale.
- Hackathon MVP options:
  - (a) PR review router + stale-PR nudger. A GitHub App picks reviewers by CODEOWNERS and git blame history, posts a Slack DM at the reviewer's next calendar gap, and escalates PRs past 24 h. It generates a "review guide" summary that splits a large AI PR into logical chunks. Meta's data supports nudges and reviewer recommendation as proven levers.
  - (b) Flaky-test triager. A GitHub Actions workflow plus app reads check-run history and marks a failure as likely flaky when the same test passed on retry or on the same SHA. It auto-reruns and comments with evidence, then opens a quarantine issue.
  - (c) Codebase onboarding guide. It ingests a repo plus its issues and PRs and answers "where is X / who owns Y / why was Z done" with links to PRs, aiming to cut time to first PR.
  - (d) "Where did my 10 hours go" developer time audit. It combines Calendar, GitHub and Slack activity into a weekly friction report.
- APIs and constraints:
  - GitHub REST/GraphQL: pulls, reviews, checks/check-runs, Actions workflow runs and logs, CODEOWNERS, blame via GraphQL.
  - GitHub App webhooks need a public URL; smee.io or ngrok works for a hackathon.
  - Slack chat.postMessage.
  - Google Calendar free/busy.
  - Rate limits are 5,000 req/h for an authenticated GitHub App installation.

### Gaps
- No verified 2020-2026 primary statistic on hours per week developers spend waiting on CI builds specifically. Google DORA 2024/2025 and GitHub Octoverse/developer surveys were not retrieved in this session.
- Stripe's 17.3 h figure is from 2018 and has not been re-measured by Stripe.
- No verified figure for local environment setup time.
- Total population counts (how many developers or knowledge workers are affected worldwide) were not sourced. Only survey sample sizes are cited.

## What Copilot, meeting note-takers, Slack AI etc. still leave unsolved (and candidate problem statements)

### Takeaway
Current AI tools speed up individual production (writing code, drafting email, transcribing meetings) but leave coordination untouched: deciding whether to meet, routing reviews, finding cross-tool context and triaging interruptions. That is where the data says the hours go. Atlassian 2026 is the clearest evidence: 87% ship faster with AI, but only 28% feel less friction, and the top frictions are finding information (51%), meetings (50%) and context switching (45%).

### Cited Findings
- 87% say AI helps them ship faster, but only 28% experience noticeably less friction. — [Atlassian DevEx 2026](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2026)
- Atlassian attributes the persistent losses to leaders banking AI time savings without fixing underlying issues. — [SD Times](https://sdtimes.com/ai/report-ai-productivity-gains-cancelled-out-by-friction-points-in-other-areas-that-slow-developers-down/)
- Five of the six top friction categories in 2026 are coordination-related, not coding. — [Network Perspective](https://www.networkperspective.io/post/ai-developer-productivity-atlassian-2026-devex-report)
- Microsoft frames the 2-minute interruption cadence as "a key barrier" to unlocking AI's potential. — [Microsoft WorkLab](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday)
- Employees prefer decisions and action items over transcripts or recordings. — [Otter.ai](https://public.otter.ai/reports/The_Cost_of_Unnecessary_Meeting_Attendance.pdf)
- AI moved the bottleneck from writing to reviewing. — [Google Cloud (Apr 2026)](https://cloud.google.com/transform/when-ai-writes-the-code-who-reviews-it-cto-google-cloud)

### Inferences: candidate problem statements

**1. "Status meetings that should have been a digest"**
- Who and how much: knowledge workers in 18 h/week of meetings, 5.7 h of it wasted (Otter). 57-60% of meetings are ad hoc with no invite (Microsoft). 50% of developers cite meetings as friction (Atlassian 2026).
- Root cause: there is no automatically assembled, trusted async status, so people meet to sync.
- Why tools fail: note-takers only record meetings after they happen and do not prevent them.
- MVP: a Slack + Calendar + GitHub/Jira bot that auto-drafts each person's update and recommends cancelling or making the meeting optional when updates have no blockers.
- APIs: Calendar, Slack, GitHub/Jira.

**2. "Find it without leaving where you are"**
- Who and how much: finding information is the #1 developer friction (51%, Atlassian 2026). About 1,200 app toggles a day cost ~4 h/week (HBR 2022). The older McKinsey figure is 1.8 h/day searching (2012).
- Root cause: knowledge is fragmented across tools, and the search inside each tool is siloed.
- Why tools fail: Slack AI, Gemini and Copilot are each limited to their own suite. Cross-tool search such as Glean is enterprise-priced.
- MVP: a Slack/command-palette agent that federates search over Slack + Gmail + Drive + GitHub and answers with citations.
- APIs: Slack search (user token), Gmail, Drive, GitHub search.

**3. "Interruption firewall"**
- Who and how much: an interruption every 2 minutes, 275 a day; 117 emails and 153 chats a day (Microsoft 2025). About 9.5 minutes to refocus after a switch (Qatalog/Cornell, self-reported).
- Root cause: every notification is delivered immediately at equal priority.
- Why tools fail: do-not-disturb is binary, and AI summaries come after the fact.
- MVP: an LLM triage layer on Slack DMs and Gmail during Calendar focus blocks. It breaks through only for urgent items and batches the rest into an end-of-block digest.
- APIs: Slack Events, Gmail push (Pub/Sub watch), Calendar.

**4. "PRs waiting on humans"**
- Who and how much: 49% of developers spend 4+ h/week reviewing and correcting AI output (Atlassian 2026). Meta's slowest-quartile reviews take up to a day longer, which correlates with dissatisfaction. Merged PRs are up 98% and review time up 91% (Network Perspective telemetry).
- Root cause: AI multiplied PR volume while reviewer routing and attention stayed manual.
- Why tools fail: AI review bots comment on code but do not route, nudge, split or prioritize.
- MVP: a GitHub App with reviewer recommendation, Slack nudges timed to calendar gaps, and AI "review guides" that chunk large PRs.
- APIs: GitHub App webhooks, Slack, Calendar.

**5. "Is this CI failure real?"**
- Who and how much: 59% of developers deal with flaky tests at least monthly (ACM TOSEM 2021). At Google (2016), 84% of pass-to-fail transitions were flaky.
- Root cause: CI has no memory of test history, so each red build is investigated from scratch.
- Why tools fail: commercial flake detection exists in some paid CI/test platforms but is absent in default GitHub Actions.
- MVP: a GitHub Action that keeps test-result history, flags likely flakes with evidence, and auto-reruns or quarantines.
- APIs: GitHub Checks/Actions, test JUnit XML artifacts.

- Alternative #5 for a less dev-heavy hackathon: a codebase onboarding guide. 72% of orgs take more than a month to reach 3 meaningful PRs (Cortex 2024, n≈50).

### Gaps
- No independent (non-vendor) measurement was found of how much time Copilot, Slack AI or note-takers actually save end to end. Most figures are self-reported vendor surveys (Atlassian, Otter, Asana, Microsoft all sell productivity tools).
- No sourced comparison of feature coverage for Glean, Slack AI or Gemini was retrieved. The claims under "why tools fail" are reasoned inferences, not cited findings.
