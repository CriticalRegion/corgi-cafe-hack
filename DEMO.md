# Delay Repay Bot: demo and pitch

## One-liner
For UK rail passengers who never claim delay compensation because the forms are tedious, Delay Repay Bot finds what they're owed and drafts the claim in one tap.

## Demo script (75 seconds)

| Time | Screen | Say |
|---|---|---|
| 0:00-0:12 | Title / ticket wallet | "Your train was late last week. You're probably owed money. Most people never claim it, because claiming means digging out the ticket, checking the delay, working out the band and filling in a form before the 28-day deadline." |
| 0:12-0:25 | Paste an e-ticket email into the wallet | "Delay Repay Bot reads your e-ticket email. Operator, route, times, price and booking reference are pulled out automatically." |
| 0:25-0:40 | Wallet fills with journeys, each tagged with minutes late and a band | "It checks what actually happened to each train and applies the Delay Repay bands: 15 to 29 minutes gets 25%, 30 to 59 gets 50%, an hour or more gets the full single fare, and two hours or more gets the full return." |
| 0:40-0:52 | "You're owed £X" banner | "This month you were owed £47. It took you 0 minutes to find out." |
| 0:52-1:05 | Tap a journey: drafted claim with booking ref, times, delay and amount, plus the 28-day deadline | "One tap gives you a finished claim, ready to paste into the operator's form, with the deadline so nothing expires." |
| 1:05-1:15 | Back to the banner | "Delay Repay Bot: the refunds you're owed, without the paperwork. Built on Replit." |

Demo path for judges: open the app, see the seeded wallet and banner, paste a sample email, open a claim draft, copy it.

## Pitch (30 seconds)
UK rail passengers are entitled to Delay Repay compensation whenever a train is 15 minutes or more late, but claiming means finding the ticket, checking the delay, working out the band and filling in a form within 28 days. So most people don't. Delay Repay Bot turns that into one tap: it reads your e-tickets, checks each journey's delay, calculates what you're owed and drafts the claim. This month you were owed £47. It took you 0 minutes.

## Submission text
**Delay Repay Bot** finds the train delay compensation you're owed and drafts the claim for you.

- **Problem:** UK rail passengers are owed money for delayed trains but rarely claim it. The process is manual: find the ticket, check the delay, work out the band, fill in the form, beat the 28-day deadline.
- **What it does:** Paste an e-ticket email. The bot extracts the journey, checks how late the train arrived, applies the Delay Repay bands, totals what you're owed and drafts a ready-to-submit claim for each journey.
- **How we built it:** React 19 + Tailwind v4 on Replit, using a corgi-themed component registry. Ticket parsing is regex-first with an optional LLM fallback; refund bands and claim drafting are pure functions shared by every screen.
- **Mocked for the demo:** rail delay data comes from a mock timetable, not a live rail API, and claims are drafted, not submitted to operators.
- **Next:** live arrival data, inbox import, automatic submission and reminders before the 28-day deadline.

Team: Sanjiv Karthikeyan (@sanjiv), Naman (@ntizzy).
