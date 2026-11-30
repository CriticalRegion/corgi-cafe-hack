| id | owner | status | deps | ref |
|---|---|---|---|---|
| ui-kit | @sanjiv | doing | - | files: corgi-cafe-ui/app,corgi-cafe-ui/vite.replit.config.ts,corgi-cafe-ui/.replit; done: private repo CriticalRegion/corgi-cafe-ui imports into Replit, app at / and gallery at /site/ run, every registry entry reachable |
| contracts | @sanjiv | doing | - | files: corgi-cafe-ui/app/lib/types.ts; done: shared types Ticket, Journey, Delay, Claim exported, plus 3 sample tickets |
| rail-data | - | todo | contracts | files: corgi-cafe-ui/app/lib/rail.ts; done: mock UK rail timetable + actual arrival times; delayFor(journey) returns minutes late; FAKE: no live rail API |
| ticket-parse | - | todo | contracts | files: corgi-cafe-ui/app/lib/tickets.ts; done: parseTicket(text) turns a pasted e-ticket email into a Ticket (regex first, LLM optional), works on the 3 sample emails |
| refund-rules | - | todo | contracts | files: corgi-cafe-ui/app/lib/refund.ts; done: Delay Repay bands (15-29 25%, 30-59 50%, 60-119 100% single, 120+ 100% return) -> refund amount; draftClaim() returns filled claim text |
| screens | - | todo | ui-kit,contracts | files: corgi-cafe-ui/app/pages; done: ticket wallet, 'You're owed £X' banner, one-tap claim drafts, using registry components and the corgi theme |
| demo-pitch | - | todo | screens | files: corgi-cafe-hack/DEMO.md; done: 60-90s demo script + pitch ('This month you were owed £47. It took you 0 minutes.'), README updated, submission text |
