# Time Lost to Bureaucracy, Government Forms, Legal Paperwork, Taxes and Small-Business Admin (US/UK)

## 1. The "time tax" of government admin (benefit applications, renewals, overall paperwork burden)

### Takeaway
The US federal government's own estimate is ~10.3-10.5 billion hours/year of public paperwork burden, and the biggest real-world harm is concentrated in benefits: online applications range from 15 to 120 minutes by state, and ~69% of the ~25M Medicaid "unwinding" disenrollments were for procedural/paperwork reasons rather than ineligibility. The root cause is that people must repeatedly re-supply information the state already has, on non-mobile, non-integrated forms.

### Cited Findings
- OMB Information Collection Budget: public spent 11.4, 11.0, 11.6 and 10.0 billion hours responding to federal paperwork in FY2018-FY2021 respectively — [OMB ICB 2018-2021](https://bidenwhitehouse.archives.gov/wp-content/uploads/2023/05/2018-2021-ICB.pdf)
- FY2022 total paperwork burden was 10.34 billion hours vs 9.97 billion in FY2021 (CRS summarising OMB) — [CRS IF11837](https://www.congress.gov/crs-product/IF11837)
- FY2023 burden was 10.503 billion hours; Treasury (mostly IRS) accounted for 6,657.1 million hours (~63%). (Reported via secondary blog quoting OMB's "Tackling the Time Tax" FY2023 ICB Appendix C; primary PDF not opened directly) — [Speakwise summary citing OMB FY2023 ICB](https://speakwiseapp.com/blog/administrative-burden-statistics); primary: [OMB FY2023 ICB Appendix C](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/10/FINAL_REV_2023-ICB-Appendix-C-FY-2023-Paperwork-Burden-Accounting.pdf)
- OLDER (FY2017): 11.5 billion hours of federal paperwork = average of 45 hours per adult, unevenly distributed — [Center for American Progress](https://www.americanprogress.org/article/how-to-address-the-administrative-burdens-of-accessing-the-safety-net/)
- The term "time tax" popularised by Annie Lowrey, "The Time Tax," The Atlantic, July 27, 2021; Herd & Moynihan define administrative burden as learning, compliance and psychological costs — [CAP endnotes](https://www.americanprogress.org/article/how-to-address-the-administrative-burdens-of-accessing-the-safety-net/); [Atlantic article](https://www.theatlantic.com/politics/archive/2021/07/how-government-learned-waste-your-time-tax/619568/)
- Cross-national 2025 survey (Public Administration): participants averaged 7.6 hours/month on admin tasks across health, benefits, care work and tax; US and Mexico respondents spent considerably more time than other countries; benefits and care work were the most time-consuming domains; people with low financial well-being spent more time, especially on benefits — [Public Administration, padm.70019](https://onlinelibrary.wiley.com/doi/full/10.1111/padm.70019)
- Code for America 50-state research: time to complete online benefits applications ranges from 15 minutes in some states to 120 minutes in others; GetCalFresh averages 15 minutes — [Code for America National Safety Net Scorecard](https://codeforamerica.org/explore/scorecard/the-national-safety-net-scorecard/)
- Oregon in 2019 needed ~80 minutes for Medicaid + combined SNAP/TANF applications; after integration, as little as 15 minutes. 35 states now offer integrated applications for 3+ programs (updated Sept 2025) — [Code for America Benefits Enrollment Field Guide](https://codeforamerica.org/explore/benefits-enrollment-field-guide/)
- Applicants for Medicaid, SNAP, TANF, WIC or LIHEAP had only a 1-in-3 chance of using a mobile-responsive online application (date of claim not stated on page; likely ~2019-2021) — [Code for America, Mobile First](https://codeforamerica.org/news/the-missed-opportunity-in-online-benefits-applications-mobile-first/)
- Medicaid unwinding: 69% of people disenrolled were terminated for paperwork/procedural reasons vs 31% found ineligible (as of Sept 12, 2024) — [KFF Medicaid Enrollment Tracker](https://www.kff.org/medicaid/medicaid-enrollment-tracker/); MACPAC: ~68.7% of terminations procedural, falling from 79.3% to 65.3% over the period — [MACPAC data brief, Nov 2024](https://www.macpac.gov/wp-content/uploads/2024/11/State-Reported-Medicaid-Unwinding-Data-Brief.pdf)
- CMS through Jan 2024: 62.3 million renewals due, 33.7 million (54%) renewed — [CMS National Summary Jan 2024](https://www.medicaid.gov/resources-for-states/downloads/january-2024-national-summary-renewal-outcomes.pdf)
- OLDER: survey of SNAP-eligible non-participants found 40% deterred by paperwork and 37% said application too time-consuming; Arkansas 2018 Medicaid work requirements removed 17,000 people though >95% appeared to qualify for an exemption — [CAP](https://www.americanprogress.org/article/how-to-address-the-administrative-burdens-of-accessing-the-safety-net/) (underlying SNAP survey date not given; treat as dated)
- Health admin: Kyle & Frakt (2021) found 57% of patients spent time seeking information from insurers/providers; US workers' time on health care administration valued at $21.6B/yr — [Health Services Research, PMC8522557](https://pmc.ncbi.nlm.nih.gov/articles/PMC8522557/)

### Inferences
- Renewals (not first applications) are the highest-leverage target: the dominant loss is eligible people dropped for missed/incorrect paperwork, which is a deadline-tracking and document-gathering problem a hackathon tool can address without touching eligibility determination.
- Huge state-to-state variance (15 vs 120 min) shows the burden is design, not legal necessity.

### Gaps
- Could not retrieve UK-specific time-to-claim figures for Universal Credit (NAO/DWP) or DMV/passport/immigration hour estimates within the call budget.
- No direct per-household hour figure for Medicaid renewal found; OMB ICR entries per form would provide this but were not pulled.

## 2. Tax filing time (IRS and HMRC)

### Takeaway
IRS estimates the average Form 1040 filer spends 13 hours and $290; business-income filers 24 hours and $620 — about 2.13 billion hours across ~168.8M returns. In the UK, ~11.5M Self Assessment returns are filed each January and ~1M people miss the deadline annually, triggering automatic £100+ penalties.

### Cited Findings
- IRS (FY2025 estimate): 168.8 million 1040 returns; 2.129 billion total burden hours; average 13 hours and $290 per filer; nonbusiness 8 hours/$160; business filers (Sch C/E/F etc.) 24 hours/$620 — [Federal Register, Dec 19 2024, IRS ICR](https://www.federalregister.gov/documents/2024/12/19/2024-30074/revision-of-information-collection-request-submitted-for-public-comment-comment-request-on-burden)
- Tax Foundation: tax complexity costs the US economy over $544B annually (methodology is Tax Foundation's own monetisation) — [Tax Foundation](https://taxfoundation.org/data/all/federal/irs-tax-complexity-costs-us-economy-over-544-billion-annually/)
- HMRC: 11.48 million Self Assessment returns filed by 31 Jan 2026 deadline (2024/25 tax year); ~1 million estimated to have missed it — [GOV.UK](https://www.gov.uk/government/news/1148-million-beat-the-self-assessment-deadline); [LITRG](https://www.litrg.org.uk/news/missed-self-assessment-deadline-dont-panic-heres-what-do-next); [BBC](https://www.bbc.com/news/articles/c150882d9vzo)
- UK late filing penalties: £100 initial, then £10/day after 3 months up to £900, plus further charges — [GOV.UK Penalties](https://www.gov.uk/self-assessment-tax-returns/penalties)
- Unclaimed tax credits: EITC participation 78% in TY2021 (dollar participation 81%); ~19.2% of eligible taxpayers didn't claim in TY2022; ~23M received $64B (Dec 2024), average $2,743 in TY2023 — [IRS SOI TY2021](https://www.irs.gov/pub/irs-soi/24rpeitcunderclaimsty2021census.pdf); [IRS EITC by state](https://www.irs.gov/tax-professionals/eitc-central/eitc-participation-rate-by-state); [IRS EITC Central](https://www.irs.gov/credits-deductions/individuals/earned-income-tax-credit/earned-income-tax-credit-eitc-central)
- IRS: more than $1 billion in 2021 tax refunds unclaimed by non-filers — [IRS newsroom](https://www.irs.gov/newsroom/more-than-1-billion-in-2021-tax-refunds-still-unclaimed-taxpayers-should-act-now-to-see-if-they-are-eligible)
- Cross-national survey found tax had by far the lowest pro-rated monthly time use among admin domains (0.3-0.6 h/month) — [Public Administration](https://onlinelibrary.wiley.com/doi/full/10.1111/padm.70019)

### Inferences
- Time is concentrated in recordkeeping for self-employed/side-income filers (24 h vs 8 h), which suggests the pain is year-round receipt/expense capture, not the form itself. UK Making Tax Digital for Income Tax (quarterly reporting for sole traders/landlords from April 2026) likely increases this burden — not verified in this research.
- Directly filing taxes is a high-liability, crowded space (TurboTax, HMRC online); a hackathon is better aimed at recordkeeping or "am I eligible for EITC" screening.

### Gaps
- No HMRC estimate of hours per Self Assessment return found; no data on IRS Direct File status in 2026 retrieved.

## 3. Small business admin (bookkeeping, invoicing, late payments, compliance)

### Takeaway
Late payment is the best-quantified SMB time sink: UK government-commissioned research finds affected businesses spend 86 hours/year chasing late payments (133M hours economy-wide), and US QuickBooks data shows 59% of small businesses have invoices 30+ days overdue, averaging $17.7K owed. General admin estimates (22-36% of owner time) come from vendor surveys and are weaker.

### Cited Findings
- London Economics for DBT / Office of the Small Business Commissioner: late payments cost UK economy ~£11B/yr; 14,000 business closures/yr (38/day); 1.5M+ businesses (28%) affected annually; £26B owed at any time, avg £17,000 per affected business; 22% of surveyed businesses spent staff time chasing, avg 86 hours per affected business per year = 133 million hours economy-wide — [Small Business Commissioner](https://www.smallbusinesscommissioner.gov.uk/late-payments-research-2/)
- UK government announced (2025) "toughest late payment laws in the G7" — [GOV.UK](https://www.gov.uk/government/news/time-to-pay-up-toughest-crackdown-on-late-payments-in-a-generation-unveiled-in-plan-to-back-small-businesses); FSB coverage — [FSB](https://www.fsb.org.uk/media-centre/national-news/time-to-pay-up-MCHSANOWBJARDDROLCCX5XUL7WQI)
- QuickBooks 2026 US Late Payments Report (published July 2026; ~5,000 quarterly sample): 59% have invoices overdue 30+ days; avg $17.7K owed; 22% have 20%+ of invoices past 30 days; 39% say one late payment made it hard to cover payroll/bills; 26% delayed their own salary; 19% took on debt; 18% paid a bill late and incurred a fee; 26% say their most useful digital tools help chase/collect faster — [QuickBooks 2026](https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2026/)
- QuickBooks 2025: 56% owed money from unpaid invoices, avg $17.5K (survey of 2,487 US SMBs, Jan 2025) — [QuickBooks 2025](https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2025/)
- Vendor surveys on overall admin: Time etc/Censuswide 2023 (251 US entrepreneurs) — 36% of the work week on admin tasks (invoicing, data entry); UENI May 2024 (837 US microbusinesses) — 22.4% of time on admin/legal/compliance, median 60 h week; Sage 2024 — UK owners work 51 h/week, 51% want less admin. evy.so notes the oft-cited "16 hours/week" is a derived figure and the "23 hours/week (SCORE)" figure has no primary source — [Forbes on Time etc](https://www.forbes.com/sites/barnabylashbrooke/2023/11/28/new-survey-reveals-productivity-blind-spot-for-entrepreneurs/); [evy.so source audit](https://evy.so/facts/small-business-owner-hours/)

### Inferences
- Late-payment chasing is a strong hackathon target: well-sourced gov data, clear root cause (manual follow-up, no escalation path, fear of upsetting customers), and low legal risk for reminder/escalation tooling. Existing tools (Xero/QuickBooks reminders) exist, but 59% still have 30+ day overdue invoices, implying reminders alone don't solve it; escalation (statutory interest calculation under UK Late Payment of Commercial Debts Act, letter-before-action drafting, small claims prep) is the underserved step.
- Vendor admin-share surveys should be presented as indicative, not authoritative.

### Gaps
- No NFIB or FSB primary data retrieved on hours spent on compliance/payroll specifically; no Xero data retrieved.

## 4. Legal paperwork (contracts, leases, tenant disputes, small claims)

### Takeaway
74% of low-income US households had a civil legal problem in a year and 92% of substantial problems got no or insufficient legal help (LSC 2022). Eviction is the sharpest case: tenants are represented in ~4% of cases vs 84% of landlords, and unrepresented tenants default (no-show/no answer) at ~35-39% vs ~2-3% for represented ones — i.e., outcomes are driven by procedural navigation, not merits.

### Cited Findings
- LSC Justice Gap (2022, survey fielded 2021): 74% of low-income households had 1+ civil legal problem in the past year; 39% had 5+, 20% had 10+; 92% of substantial problems received no/insufficient legal help; people sought help for only 25% of problems; 46% cited cost; 53% don't know if they could find and afford a lawyer; common types: consumer, health care, housing, income maintenance — [LSC Executive Summary](https://justicegap.lsc.gov/resource/executive-summary/); [LSC Justice Gap Research](https://www.lsc.gov/initiatives/justice-gap-research)
- LSC-funded organisations unable to provide any/enough help for ~1.4M problems (71%) brought to them annually — [LSC Executive Summary](https://justicegap.lsc.gov/resource/executive-summary/)
- NCCRC data: tenant representation ~4% vs landlord 84% in eviction cases — [NCCRC](https://civilrighttocounsel.org/resources/organizing_around_right_to_counsel/)
- Virginia 2023 (LSC civil court data): tenants represented in 1% of eviction/debt cases vs 68% of landlords — [LSC Civil Court Data](https://civilcourtdata.lsc.gov/research/our-work/va-2023-eviction-and-debt/)
- Philadelphia FY2023: default judgment rate 2.8% for represented tenants vs 38.7% unrepresented — [PMC12396838](https://pmc.ncbi.nlm.nih.gov/articles/PMC12396838/); NYC-area figure: default rate 1.7% represented vs 35.5% unrepresented — [NCCRC](https://civilrighttocounsel.org/resources/organizing_around_right_to_counsel/)
- Kansas City right-to-counsel (2022-2024): default judgments fell from 45.9% to 37.5% of filings — [NCCRC citing Journal of Urban Affairs](https://civilrighttocounsel.org/resources/organizing_around_right_to_counsel/)
- Stanford Law article (Jan 2026) frames evictions explicitly as administrative burden; nearly 40% of cases from Jan-Feb 2024 (jurisdiction per article) ended in default judgments — [Martin & von Geldern, Stanford](https://law.stanford.edu/wp-content/uploads/2026/01/Martin-and-von-Geldern-No-Right-to-Counsel.pdf)

### Inferences
- The default-judgment gap means a large share of tenants lose simply because they don't file an answer or appear by a deadline — a navigation/deadline/form-filling problem a guided self-help tool can address without giving legal advice.
- "Reading contracts/T&Cs" is a commonly cited time sink but I found no rigorous 2020+ measurement; prefer eviction/small-claims framing.

### Gaps
- No UK equivalent (e.g., Legal Services Board / Law Society legal needs survey) retrieved; no reliable stats on time spent reading leases/contracts or on small-claims filing time; no wills data.

## 5. Unclaimed benefits / missed money from admin friction

### Takeaway
UK: £24.1B of income-related benefits and social tariffs will go unclaimed in 2025/26, with 7.5M+ people missing at least one benefit (Universal Credit alone £11.1B). US: ~1 in 5 EITC-eligible workers don't claim. Complexity and lack of awareness are named drivers.

### Cited Findings
- Policy in Practice "Missing Out 2025": £24.1B unclaimed in 2025/26; at least 7.5M people missing out on at least one benefit; Universal Credit unclaimed £11,148M (+23% YoY); Pension Credit £1,615M; Carer's Allowance £2,354M; Child Benefit £1,483M; like-for-like unclaimed rose from £17.3B to £20B (+15.6%); reasons include lack of awareness and complexity — [Policy in Practice](https://policyinpractice.co.uk/publication/missing-out-2025/); [PDF](https://policyinpractice.co.uk/wp-content/uploads/2025/09/MO25-24bnUnclaimed-PolicyinPractice-Sept25.pdf); [BBC](https://www.bbc.com/news/articles/c5yv0e9yjexo)
- US EITC: 78% participation TY2021; ~19.2% of eligible didn't claim TY2022 — [IRS SOI](https://www.irs.gov/pub/irs-soi/24rpeitcunderclaimsty2021census.pdf); [IRS](https://www.irs.gov/tax-professionals/eitc-central/eitc-participation-rate-by-state)
- Medicaid procedural disenrollment (~69%) is the renewal-side equivalent of non-take-up — [KFF](https://www.kff.org/medicaid/medicaid-enrollment-tracker/)

### Inferences
- Existing UK calculators (entitledto, Turn2us, Policy in Practice's own tool) exist, yet unclaimed totals are rising — suggesting the bottleneck is the application step after the calculator, plus discovery by people who don't know to look.

### Gaps
- No UK data on time to complete a Universal Credit claim or Pension Credit form length retrieved; no US SNAP take-up rate (USDA) pulled this session.

## 6. Candidate problem statements for a "save time" hackathon

### Takeaway
Five candidates, ordered by strength of evidence x hackathon feasibility. Strongest: (A) benefit renewal "don't lose coverage over paperwork," (B) SMB late-payment chasing/escalation, (C) eviction/court-deadline navigator.

### Cited Findings
(All supporting stats cited in sections 1-5 above; summaries below reference those sources.)

**A. "Renewal Rescue": eligible people lose benefits because of paperwork, not eligibility**
- Who/how many: ~69% of Medicaid unwinding disenrollments were procedural — [KFF](https://www.kff.org/medicaid/medicaid-enrollment-tracker/); applications take 15-120 min depending on state — [Code for America](https://codeforamerica.org/explore/scorecard/the-national-safety-net-scorecard/)
- Root cause: renewal notices are mailed to stale addresses, are hard to understand, require re-submitting documents already supplied, and deadlines are tracked by the individual.
- Why existing solutions fail: state portals are fragmented and often not mobile-first (1-in-3 mobile-responsive per CfA); navigators are scarce.
- 24-48h MVP: photo-of-notice -> plain-language summary + deadline + checklist of required docs (LLM + OCR), SMS/calendar reminders, document wallet that pre-assembles the packet. Doesn't submit to the state.
- Constraints: no public APIs to state eligibility systems; PII/PHI handling (store locally/encrypted); must avoid giving eligibility determinations; accuracy of LLM summaries needs "verify with agency" guardrails.

**B. "Get Paid": small businesses lose ~86 hours/year chasing late invoices**
- Who/how many: UK 1.5M businesses affected, 133M hours/yr, £26B outstanding — [Small Business Commissioner](https://www.smallbusinesscommissioner.gov.uk/late-payments-research-2/); US 59% with 30+ day overdue invoices, $17.7K avg — [QuickBooks 2026](https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2026/)
- Root cause: chasing is manual, emotionally awkward, and escalation (statutory interest, letter before action, small claims) requires legal knowledge owners lack.
- Why existing solutions fail: accounting tools send polite reminders but stop there; debt collectors are costly; owners fear damaging client relationships.
- 24-48h MVP: connect to Xero/QuickBooks sandbox API (or CSV upload), rank overdue invoices, generate escalating tone-appropriate chasers, auto-calculate UK statutory late-payment interest + fixed compensation, draft letter-before-action.
- Constraints: Xero and QuickBooks Online have public developer APIs with sandboxes (OAuth); drafting demand letters edges toward legal services — present as templates; sending email on users' behalf needs consent.

**C. "Answer the Summons": tenants lose eviction cases by default**
- Who/how many: tenant representation ~4% vs landlords 84% — [NCCRC](https://civilrighttocounsel.org/resources/organizing_around_right_to_counsel/); default rate ~35-39% unrepresented vs ~2-3% represented — [PMC12396838](https://pmc.ncbi.nlm.nih.gov/articles/PMC12396838/); 92% of low-income civil legal problems get insufficient help — [LSC](https://justicegap.lsc.gov/resource/executive-summary/)
- Root cause: court papers are confusing; tight answer/appearance deadlines; people don't know they have defenses or where free help is.
- Why existing solutions fail: legal aid capacity covers only a fraction (LSC orgs turn away 71% of problems); court self-help forms vary by jurisdiction and are not guided.
- 24-48h MVP: upload/photo of summons -> extract court, hearing date, answer deadline; plain-language explainer; guided answer-form filler for ONE jurisdiction (e.g., use Docassemble-style interview); referral to local legal aid/rental assistance.
- Constraints: unauthorized practice of law (UPL) rules — must be legal information not advice; jurisdiction-specific forms; court e-filing APIs are generally unavailable; high stakes for errors.

**D. "Claim What's Yours": £24.1B UK / ~20% of US EITC goes unclaimed**
- Who/how many: 7.5M+ UK people missing at least one benefit — [Policy in Practice](https://policyinpractice.co.uk/publication/missing-out-2025/); ~19% of EITC-eligible don't claim — [IRS](https://www.irs.gov/tax-professionals/eitc-central/eitc-participation-rate-by-state)
- Root cause: people don't know they're eligible; complexity; the gap between "calculator says yes" and completing a claim.
- Why existing solutions fail: calculators exist but don't carry users through applications; one-off rather than triggered by life events.
- 24-48h MVP: conversational screener using published rules (e.g., PolicyEngine open-source rules engine for UK/US) + step-by-step "how to claim" with pre-filled info sheet.
- Constraints: eligibility rules complex and change annually; risk of false-positive eligibility advice; no submission APIs (UC claims are via DWP portal only).

**E. "Shoebox to Schedule C": self-employed filers spend 24 h/yr (vs 8 h) on tax, mostly recordkeeping**
- Who/how many: business 1040 filers average 24 hours and $620 vs 8 h/$160 nonbusiness; 168.8M returns, 2.13B hours total — [Federal Register IRS ICR](https://www.federalregister.gov/documents/2024/12/19/2024-30074/revision-of-information-collection-request-submitted-for-public-comment-comment-request-on-burden); UK ~1M miss SA deadline yearly — [LITRG](https://www.litrg.org.uk/news/missed-self-assessment-deadline-dont-panic-heres-what-do-next)
- Root cause: receipts and income are not captured/categorised as they happen; year-end reconstruction.
- Why existing solutions fail: bookkeeping apps are built for incorporated SMBs, cost money, require discipline; gig workers have multiple income sources.
- 24-48h MVP: receipt photo / bank CSV -> categorised expenses mapped to Schedule C or SA103 boxes, running tax set-aside estimate, deadline reminders.
- Constraints: tax-advice liability (present as estimates); bank data access via Plaid/TrueLayer/Open Banking sandboxes; crowded market (QuickBooks Self-Employed, FreeAgent, Keeper).

### Inferences
- A and C have the most dramatic "people lose because of paperwork, not merit" evidence (procedural disenrollment; default judgments) — compelling for judges. B has the cleanest API story (Xero/QBO sandboxes) and lowest liability. D and E are evidence-strong but crowded or rules-heavy.
- Common MVP pattern across A/C: "photo of an official letter -> plain-language summary, deadline, checklist, reminder" is buildable in 24h with OCR + LLM and directly attacks the root cause (comprehension + deadline tracking).

### Gaps
- Feasibility notes on APIs (Xero, QBO, PolicyEngine, Plaid, TrueLayer, Docassemble) are based on general knowledge, not verified in this session; confirm current sandbox availability and terms.
- Did not find quantified hours for DMV, passport or immigration paperwork (e.g., USCIS form burden estimates exist in OMB ICRs but were not pulled).
