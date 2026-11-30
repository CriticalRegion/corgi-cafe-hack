| id | owner | status | deps | ref |
|---|---|---|---|---|
| ui-kit | @sanjiv | done | - | corgi-cafe-ui/app/App.tsx:1 |
| contracts | @sanjiv | done | - | corgi-cafe-ui/app/lib/types.ts:1 |
| rail-data | @ntizzy | doing | contracts | files: corgi-cafe-ui/app/lib/rail.ts; done: mock UK rail timetable + actual arrival times; delayFor(journey) returns minutes late; FAKE: no live rail API |
| ticket-parse | @ntizzy | doing | contracts | files: corgi-cafe-ui/app/lib/tickets.ts; done: parseTicket(text) turns a pasted e-ticket email into a Ticket (regex first, LLM optional), works on the 3 sample emails |
| refund-rules | @ntizzy | doing | contracts | files: corgi-cafe-ui/app/lib/refund.ts; done: Delay Repay bands (15-29 25%, 30-59 50%, 60-119 100% single, 120+ 100% return) -> refund amount; draftClaim() returns filled claim text |
| screens | @sanjiv | doing | ui-kit,contracts | files: corgi-cafe-ui/app/pages; done: ticket wallet, 'You're owed £X' banner, one-tap claim drafts, using registry components and the corgi theme |
| demo-pitch | @sanjiv | done | screens | corgi-cafe-hack/DEMO.md:1; files: corgi-cafe-hack/DEMO.md; done: 60-90s demo script + pitch ('This month you were owed £47. It took you 0 minutes.'), README updated, submission text |
| screen-banner | @sanjiv | doing | contracts,ui-kit | files: corgi-cafe-ui/app/components/OwedBanner.tsx; done: 'You're owed £X' banner summing refunds across tickets using delayFor + refund fn |
| deploy | - | todo | ui-kit | files: corgi-cafe-ui/replit.md; done: app deployed on Replit with a live public URL, written into PLAN.md Live URL; smoke-check the demo path on it |
| demo-seed | - | todo | contracts | files: corgi-cafe-ui/app/lib/seed.ts; done: seeded wallet of ~5 tickets from SAMPLE_EMAILS with varied delays so the banner reads about £47 on first load |
| screen-empty-states | - | todo | ui-kit | files: corgi-cafe-ui/app/components/States.tsx; done: empty, loading and 'no delay found' states with real copy, corgi theme |
| submission-video | - | todo | deploy | files: corgi-cafe-hack/DEMO.md; done: screen recording of the 60-90s demo path on the live URL, link added to submission text |
