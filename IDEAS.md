# Fifteen Ways Paperwork Steals Our Hours

> **Hackathon theme:** *Save time.* This file is our team's idea bank: 15 problems where people or organizations demonstrably lose significant time, the evidence behind each, and a product we could build in 24-48 hours that goes after the root cause rather than the symptom.

The hours people lose are mostly not spent on the hard part of their work. They go on **re-entering information that already exists, tracking deadlines nobody else tracks, and chasing responses that never arrive**. The evidence is strongest where governments and researchers have measured it directly. US teachers work about **53 hours a week against a 38-hour contract** ([RAND 2024](https://www.rand.org/content/dam/rand/pubs/research_reports/RRA1100/RRA1108-12/RAND_RRA1108-12.pdf)). About **69% of Medicaid "unwinding" disenrollments were for paperwork or procedural reasons**, not ineligibility ([KFF](https://www.kff.org/medicaid/medicaid-enrollment-tracker/)). Medical practices spend about **13 hours a week per physician on prior authorization** ([AMA 2024 via AJMC](https://www.ajmc.com/view/ama-survey-highlights-growing-burden-of-prior-authorization-on-physicians-patients)). UK small businesses hit by late payment spend an average of **86 hours a year chasing it** ([Small Business Commissioner](https://www.smallbusinesscommissioner.gov.uk/late-payments-research-2/)). The same pattern runs through all 15 ideas: an official document or data feed arrives, a human has to turn it into a deadline, a checklist and a reply, and that conversion is where the time goes. That conversion step is also what a small team can build in a weekend with OCR, an LLM and a sandbox API. Evidence quality varies, though. The workplace and job-seeking problems rest largely on vendor surveys, and several consumer problems have strong prevalence data but no good minutes-per-task measurement. Each idea below flags this so we pitch honestly. **Our recommended top three are MarkMate (teacher marking and admin), RenewalRescue (benefit renewals) and ChaseLess (late invoices)**: each pairs primary evidence with a low-liability build and a demo where time saved is easy to measure.

---

## Summary table: evidence strength and buildability decide the ranking

Rank reflects **evidence strength × 48h buildability × demo clarity**. "Evidence" is **Strong** (government, peer-reviewed or large primary survey, 2020+), **Moderate** (credible but vendor-run, older, or missing a direct time measure) or **Weak** (vendor-only or anecdotal). "Buildability" is how much of the real thing a team of 3-4 can demo in 48 hours on synthetic or sandbox data.

| Rank | Idea | Domain | Who | Time lost (headline) | Buildability | Evidence |
|---:|---|---|---|---|---|---|
| 1 | **MarkMate** | Education | Teachers | ~15 h/week beyond contract; 74% say too much admin | High | Strong |
| 2 | **RenewalRescue** | Government / benefits | Medicaid and SNAP households | Applications take 15-120 min by state; 69% of disenrollments procedural | High | Strong |
| 3 | **ChaseLess** | Small business | SMB owners | 86 h/year chasing late invoices (UK) | High | Strong |
| 4 | **AuthPack** | Healthcare (clinics) | Practice staff and physicians | ~13 h/week per physician on prior auth | Medium | Strong |
| 5 | **Shoebox** | Tax | Self-employed and side-income filers | 24 h/year vs 8 h for non-business filers | High | Strong |
| 6 | **AppealKit** | Healthcare (patients) | Insured patients with denied claims | Prevalence data only (18% denied/yr); no per-appeal time figure | High | Strong prevalence, no time data |
| 7 | **AnswerBack** | Legal | Tenants facing eviction | Default judgments: ~35-39% unrepresented vs ~2-3% represented | Medium | Strong outcome data, no time data |
| 8 | **CareLoop** | Caregiving | Family caregivers | 27 h/week of care on average | Medium | Strong |
| 9 | **ClaimCheck** | Government / benefits | Eligible non-claimants (UK and US) | £24.1B unclaimed (UK); ~1 in 5 EITC-eligible don't claim | Medium | Strong |
| 10 | **InboxSort** | Healthcare (clinicians) | Primary care physicians | 7.8 min of inbox per visit; portal messages +153% (2020-25) | Medium | Strong |
| 11 | **ReviewRadar** | Software development | Developers | 49% spend 4+ h/week reviewing AI output | High | Moderate (vendor) |
| 12 | **Standdown** | Workplace meetings and messaging | Knowledge workers | 18 h/week in meetings, 5.7 h felt wasted | High | Moderate (vendor, 2022) |
| 13 | **CancelKit** | Consumer / subscriptions | Subscribers | 34% find cancelling difficult; time data anecdotal | High | Moderate prevalence, weak time |
| 14 | **ApplyOnce** | Job seeking | Job seekers | 61% ghosted after interview; no per-application time data | Medium | Moderate (ATS vendor) |
| 15 | **SyllaSync** | Students | College students | 60% need 5+ min to find info; ~half missed deadlines | High | Weak (vendor) |

---

## Tier 1: paperwork that primary data says costs whole days (ranks 1-5)

### 1. MarkMate: teachers lose evenings to marking and data entry

> **Problem statement:** Teachers in the US and England work roughly **10-15 hours a week beyond their contracts** because marking, feedback and pupil data entry are done by hand and re-typed into several systems.

**Evidence.** RAND's 2024 State of the American Teacher survey (n=1,443) found teachers worked **53 hours a week against a 38-hour contract**, versus about 44 hours for comparable working adults, and **44% worked more than 50 hours** ([RAND RRA1108-12](https://www.rand.org/content/dam/rand/pubs/research_reports/RRA1100/RRA1108-12/RAND_RRA1108-12.pdf)). England's Department for Education Working Lives wave 3 (2024, n=10,020) found full-time teachers averaged **51.2 hours a week** and only 22% called their workload acceptable. Among classroom teachers and middle leaders, **74% said they spend too much time on general admin, 53% on recording and analysing pupil data, 44% on lesson planning and 43% on marking** ([DfE wave 3 summary](https://dera.ioe.ac.uk/id/eprint/40878/1/Working_lives_of_teachers_and_leaders_wave_3_summary_report.pdf)). Internationally, OECD TALIS 2024 found **52% of teachers name administrative work as a source of stress**, the largest share of any demand ([OECD TALIS 2024](https://www.oecd.org/en/publications/2025/10/results-from-talis-2024_28fbde1d/full-report/the-demands-of-teaching_0e941e2f.html)), with marking taking 9% of working time and planning 14% ([ILSA Gateway](https://ilsa-gateway.org/studies/results/3223)). One caveat: the NEA cites a different survey putting hours at 49 a week ([NEA Today](https://www.nea.org/nea-today/all-news-articles/what-new-survey-says-about-teachers-plans-leave-their-jobs)), so we should quote a range, not a single number.

**Root cause.** The overflow is clerical, not pedagogical. A teacher writes near-identical feedback 30 times because most students make the same five mistakes, then re-keys the marks into a gradebook, a report template and a parent message. The same information is typed into several systems that don't talk to each other.

**Why existing solutions fail.** AI lesson-plan generators target planning, which is not the top complaint. School management systems are procured centrally and closed, so teachers can't fix them. Most AI tools require copy-and-paste between systems, which recreates the re-keying problem.

**The product.** MarkMate takes a class set of short written answers, clusters them by the misconception they show, and lets the teacher write feedback **once per cluster** instead of once per student. The core loop is: upload answers → review 4-6 clusters → write or approve one comment per cluster → MarkMate personalises each student's comment and exports marks plus comments as a gradebook CSV, report-comment bank and a short parent-update draft.

**Why it hits the root cause.** It removes both duplication points: repeated feedback (clustering) and repeated data entry (one export in the formats the other systems already import). The teacher stays the decision-maker on every grade.

**24-48h MVP scope.** CSV or pasted upload of 30 synthetic answers to one question; a rubric input; embedding-based clustering with an LLM label per cluster; a cluster-review screen where the teacher edits the comment; per-student personalisation; export to CSV (Google Classroom / generic gradebook columns) and a downloadable comment bank. Skip LMS integration.

**Demo script.** (1) Show 30 student answers to "Why do seasons happen?" in a spreadsheet and time a teammate marking five by hand. (2) Upload to MarkMate; it shows five clusters ("distance from sun misconception", "correct with axial tilt", and so on). (3) Teacher edits one comment per cluster. (4) Click export; open the gradebook CSV and the parent update. (5) Show the stopwatch comparison.

**Data and APIs.** Synthetic student answers generated by us (never real pupil data); any embedding model plus an LLM; CSV export. Optional: Google Classroom API in test mode.

**Risks and constraints.** Student data privacy (FERPA in the US, UK GDPR) means synthetic data only in the demo and local or school-controlled storage in reality. The teacher must approve every grade; MarkMate drafts, it never assigns. Clustering errors on edge-case answers need an "unclustered" bucket the teacher reviews individually.

**Measuring time saved.** Time a teammate marking 10 answers manually (feedback plus gradebook entry), extrapolate to 30, then time the same person completing all 30 in MarkMate. Report minutes per class set and the count of comments written (30 vs about 5).

---

### 2. RenewalRescue: eligible families lose coverage over a missed letter

> **Problem statement:** Low-income households lose **15-120 minutes per benefits application, and often lose the benefit itself**, because renewal notices are confusing, arrive late, and require re-submitting documents the agency already has, with the deadline tracked only by the individual.

**Evidence.** During the Medicaid "unwinding," **69% of people disenrolled were terminated for paperwork or procedural reasons versus 31% found ineligible** (as of September 2024) ([KFF Medicaid Enrollment Tracker](https://www.kff.org/medicaid/medicaid-enrollment-tracker/)); MACPAC puts procedural terminations at about **68.7%** ([MACPAC data brief](https://www.macpac.gov/wp-content/uploads/2024/11/State-Reported-Medicaid-Unwinding-Data-Brief.pdf)). Code for America's 50-state research found online benefits applications take **15 minutes in some states and 120 in others** ([Code for America Scorecard](https://codeforamerica.org/explore/scorecard/the-national-safety-net-scorecard/)); Oregon cut its combined Medicaid/SNAP/TANF application from about **80 minutes to as little as 15** after integrating it ([CfA Field Guide](https://codeforamerica.org/explore/benefits-enrollment-field-guide/)). A 2025 cross-national study found people average **7.6 hours a month on admin** across health, benefits, care and tax, with benefits among the most time-consuming domains and people with low financial well-being spending more time ([Public Administration](https://onlinelibrary.wiley.com/doi/full/10.1111/padm.70019)). At the national scale, the US public spent **10.5 billion hours on federal paperwork in FY2023** ([OMB ICB FY2023 Appendix C](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/10/FINAL_REV_2023-ICB-Appendix-C-FY-2023-Paperwork-Burden-Accounting.pdf)).

**Root cause.** The individual is the only system tracking the deadline and the document list. Notices go to stale addresses, are written in agency language, and ask for documents already supplied. The 15-to-120-minute range across states shows the burden is a design choice, not a legal requirement.

**Why existing solutions fail.** State portals are fragmented and often not mobile-friendly: applicants had only a **1-in-3 chance of a mobile-responsive application** (date unclear, likely 2019-2021) ([Code for America](https://codeforamerica.org/news/the-missed-opportunity-in-online-benefits-applications-mobile-first/)). Navigators are scarce, and there is no public API into state eligibility systems.

**The product.** RenewalRescue turns a photo of a benefits notice into a plan. Core loop: snap the letter → get a plain-language summary, the deadline with a countdown, and a checklist of required documents → match each item to a document already in the user's encrypted wallet → generate a ready-to-submit packet and SMS/calendar reminders until it's done.

**Why it hits the root cause.** The loss happens at comprehension and deadline tracking, not at eligibility. RenewalRescue makes the deadline and checklist explicit and reuses stored documents, which goes directly at "eligible but dropped." It does not attempt eligibility determination.

**24-48h MVP scope.** Image upload with OCR plus LLM extraction (program, deadline, required items, return address); plain-language summary at a 6th-grade reading level; a document wallet with 5-6 synthetic documents (pay stub, lease, ID placeholder); auto-matching of checklist items to wallet documents; a combined PDF packet; an .ics reminder and a mocked SMS. One state's notice format is enough.

**Demo script.** (1) Hold up a synthetic Medicaid renewal letter. (2) Photograph it; RenewalRescue shows "Renew by 14 Jan: 23 days left" with four required items. (3) Three items turn green from the wallet; one is flagged missing with a "take a photo" button. (4) Snap the missing pay stub; download the packet. (5) Show the reminder schedule.

**Data and APIs.** Synthetic notices modelled on public sample notices; OCR (Tesseract or a vision LLM); calendar ICS; Twilio in trial mode or a mocked SMS. No state APIs.

**Risks and constraints.** Sensitive PII: store locally or encrypted, never use real IDs in the demo. Add a "verify with your agency" guardrail on every summary because LLM misreads are high-stakes. Do not give eligibility determinations. RenewalRescue does not submit to the state.

**Measuring time saved.** Give two testers the same synthetic letter and document pile. One works out the deadline, list and packet manually; the other uses RenewalRescue. Compare minutes and checklist errors (missed items). Also report "time to understand the letter" (seconds until the tester can state the deadline correctly).

---

### 3. ChaseLess: small businesses spend two working weeks a year chasing money

> **Problem statement:** UK small businesses affected by late payment lose an average of **86 hours a year** chasing invoices because follow-up is manual and emotionally awkward, and escalation requires legal knowledge owners don't have.

**Evidence.** Research by London Economics for the Department for Business and Trade found late payments affect **1.5M+ UK businesses (28%) a year**, cost the economy about **£11B**, contribute to **14,000 business closures a year**, and that affected businesses spent an average of **86 hours a year chasing payment, 133 million hours economy-wide** ([Small Business Commissioner](https://www.smallbusinesscommissioner.gov.uk/late-payments-research-2/)). In the US, Intuit's QuickBooks 2026 Late Payments Report (vendor, ~5,000 quarterly sample) found **59% of small businesses have invoices overdue 30+ days, averaging $17.7K owed**; 39% said one late payment made it hard to cover payroll or bills and 26% delayed their own salary ([QuickBooks 2026](https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2026/)). The UK government has announced a crackdown it calls the "toughest late payment laws in the G7" ([GOV.UK](https://www.gov.uk/government/news/time-to-pay-up-toughest-crackdown-on-late-payments-in-a-generation-unveiled-in-plan-to-back-small-businesses)).

**Root cause.** Chasing is manual and socially uncomfortable, so owners delay it. The escalation steps that actually change payer behaviour (statutory interest, a formal letter before action, small claims) need legal knowledge most owners lack.

**Why existing solutions fail.** Xero and QuickBooks send polite automated reminders, yet 59% of US small businesses still carry 30+ day overdue invoices, so reminders alone don't solve it. Debt collectors are costly and damage relationships.

**The product.** ChaseLess connects to the accounting system, ranks overdue invoices by amount, age and the customer's payment history, and runs an **escalation ladder**: friendly nudge → firm reminder → statutory-interest notice with the amount calculated → letter-before-action draft. The owner approves each step with one click.

**Why it hits the root cause.** It removes both the decision ("who do I chase, how firmly?") and the drafting, and it supplies the missing escalation knowledge, which is the step existing reminders skip.

**24-48h MVP scope.** Xero or QuickBooks Online sandbox via OAuth, with CSV upload as a fallback; an overdue-invoice dashboard with priority scores; LLM-generated emails at four tone levels; a UK statutory late-payment interest and fixed-compensation calculator (look up the current published rate on GOV.UK before demo day rather than hard-coding from memory); a letter-before-action PDF template; an approval queue. Emails sent only to our own test inboxes.

**Demo script.** (1) Connect a sandbox org with 12 overdue invoices. (2) ChaseLess ranks them; top one is £4,200, 47 days late. (3) Show the escalation ladder and the calculated interest. (4) Approve three chasers in one click; they land in a test inbox. (5) Generate a letter before action for the worst one. (6) Compare against a teammate doing the same manually.

**Data and APIs.** Xero API or QuickBooks Online API developer sandboxes (both public with OAuth; confirm current terms); an email provider in test mode. Synthetic invoices.

**Risks and constraints.** Drafting demand letters edges toward legal services, so present them as templates with a "not legal advice" note. Sending email on a user's behalf needs explicit consent per send. UK and US rules differ; scope the statutory piece to the UK.

**Measuring time saved.** Time a teammate triaging the 12 invoices and writing three chasers plus one formal letter by hand versus with ChaseLess. Report minutes per chaser and extrapolate against the 86 hours a year baseline.

---

### 4. AuthPack: clinics spend a third of a work week on prior authorization

> **Problem statement:** Physician practices spend about **13 hours a week per physician** on roughly 39-40 prior authorizations because payer criteria live in PDFs and portals, and staff hunt through the chart for evidence and re-key it for each payer.

**Evidence.** The AMA's 2024 survey of 1,000 physicians found **39 prior authorizations per physician per week, costing about 13 hours of physician and staff time** ([AJMC](https://www.ajmc.com/view/ama-survey-highlights-growing-burden-of-prior-authorization-on-physicians-patients); [AMA 2024 PDF](https://fixpriorauth.org/sites/default/files/2025-02/2024_AMA_Prior-Authorization-Physician_Survey.pdf)). The 2025 survey reports **40 per week**, says prior auth delays care for **97% of physicians**, leads patients to abandon treatment for 79%, and that only **24% have electronic prior auth for prescriptions in their EHR**; phone is still the most common channel for medical services ([AMA 2025 PDF](https://www.ama-assn.org/system/files/prior-authorization-survey.pdf)). A phone prior-auth request takes about **24 minutes** per the CAQH Index (secondary source) ([Becker's](https://go.beckershospitalreview.com/ascwp/prior-auth-is-draining-asc-resources-5-steps-to-reverse-the-trend)). Electronic adoption for medical prior auth was only **40%** in the 2025 CAQH Index ([AJMC](https://www.ajmc.com/view/caqh-index-finds-20-billion-in-cost-savings-opportunities)).

**Root cause.** Every payer publishes its criteria differently, and the evidence needed (prior therapies tried, lab values, imaging) is scattered across the chart. A human matches criteria to evidence by hand, and missing items cause denials and resubmissions.

**Why existing solutions fail.** ePA covers only part of the volume, and the CMS rule that forces payers to offer FHIR prior-auth APIs (CMS-0057-F) **doesn't generally take effect until 1 January 2027** ([CMS fact sheet](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f)). That makes 2026-27 a well-timed window for tooling.

**The product.** AuthPack reads a payer policy and a patient record and builds the submission. Core loop: pick the payer and service → AuthPack extracts the criteria → maps each criterion to cited evidence in the chart → flags what's missing **before** submission → outputs a pre-filled form or Da Vinci PAS-shaped JSON.

**Why it hits the root cause.** The time goes on matching criteria to evidence and re-keying. AuthPack automates the matching with citations a human can verify, and catches gaps that would otherwise cause a denial-and-resubmit cycle.

**24-48h MVP scope.** One synthetic payer policy PDF (for example, MRI of the lumbar spine); 3-4 Synthea FHIR patient bundles, one deliberately missing evidence; LLM criterion extraction; a criterion-to-FHIR-resource mapper with clickable citations; a "missing evidence" checklist; export to a filled PDF and JSON.

**Demo script.** (1) Show the 6-page policy and a 200-resource patient bundle. (2) AuthPack lists five criteria, four with green citations ("6 weeks of PT: Procedure resources dated…"). (3) One criterion is flagged red: "No documented NSAID trial." (4) Switch to the complete patient; export the packet. (5) Compare to a stopwatch of a teammate doing it manually.

**Data and APIs.** Synthea synthetic patients; SMART on FHIR sandbox; Da Vinci CRD/DTR/PAS implementation guides for output shape. Real payer APIs are mostly not live yet, so mock them.

**Risks and constraints.** Real use needs a HIPAA business associate agreement and clinical governance. Demo only on synthetic data. A wrong "criterion met" is dangerous, so every match must show its source and require human sign-off.

**Measuring time saved.** Time a teammate assembling the packet from the raw PDF and bundle versus AuthPack, for three patients. Compare against the 24-minute phone benchmark and count resubmission-causing gaps caught.

---

### 5. Shoebox: side-income filers spend three times longer on taxes

> **Problem statement:** Self-employed and side-income filers spend **24 hours and $620 a year** on their US tax return, versus 8 hours for non-business filers, because income and expenses aren't captured as they happen and must be reconstructed at year end.

**Evidence.** The IRS's own burden estimate for 168.8 million Form 1040 returns is **2.129 billion hours**, averaging 13 hours and $290 per filer; **business filers (Schedule C/E/F) average 24 hours and $620** versus 8 hours and $160 for non-business filers ([Federal Register, IRS ICR, Dec 2024](https://www.federalregister.gov/documents/2024/12/19/2024-30074/revision-of-information-collection-request-submitted-for-public-comment-comment-request-on-burden)). Treasury accounts for about **63% of all federal paperwork hours** ([OMB FY2023](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/10/FINAL_REV_2023-ICB-Appendix-C-FY-2023-Paperwork-Burden-Accounting.pdf)). In the UK, **about 1 million people miss the Self Assessment deadline** each year ([LITRG](https://www.litrg.org.uk/news/missed-self-assessment-deadline-dont-panic-heres-what-do-next)) out of 11.48 million who filed on time in January 2026 ([GOV.UK](https://www.gov.uk/government/news/1148-million-beat-the-self-assessment-deadline)), triggering a **£100 penalty rising to £10 a day** after three months ([GOV.UK](https://www.gov.uk/self-assessment-tax-returns/penalties)).

**Root cause.** The 16-hour gap between business and non-business filers is recordkeeping, not form-filling: receipts and income from multiple platforms aren't categorised when they occur.

**Why existing solutions fail.** Bookkeeping apps are built for incorporated small businesses, cost money and require discipline. Gig workers have several income sources. Filing software only helps at the end, when the reconstruction work is already due. The market is crowded (QuickBooks Self-Employed, Keeper, FreeAgent), so our angle must be the capture moment.

**The product.** Shoebox captures expenses at the moment they happen. Core loop: snap a receipt or drop a bank CSV → Shoebox categorises each line to a Schedule C (or UK SA103) box → updates a running "set aside for tax" estimate → at year end, exports a box-by-box summary for the filer or their preparer.

**Why it hits the root cause.** It moves the work from a year-end reconstruction to a five-second capture, which is where the extra 16 hours come from.

**24-48h MVP scope.** Receipt photo OCR; bank-statement CSV import (Plaid sandbox optional); LLM categorisation to Schedule C lines with confidence and a correction UI; a running set-aside estimate clearly labelled as an estimate; year-end export as CSV/PDF; quarterly deadline reminders.

**Demo script.** (1) Drop in a synthetic year of bank transactions (400 lines) for a freelance designer. (2) Shoebox categorises them; 20 low-confidence items are queued for review. (3) Snap a paper receipt live. (4) Show the Schedule C summary and set-aside figure. (5) Time-compare against a teammate categorising 50 lines by hand.

**Data and APIs.** Plaid or TrueLayer sandboxes (confirm current terms); synthetic transactions; OCR.

**Risks and constraints.** Tax-advice liability: present figures as estimates and never file. Bank data is sensitive, so use sandbox only. The market is crowded, which judges may raise.

**Measuring time saved.** Time to categorise 50 transactions manually versus reviewing Shoebox's output, then extrapolate to a year's volume. Report categorisation accuracy against our labelled synthetic set.

---

## Tier 2: high-stakes problems where outcomes are measured better than minutes (ranks 6-10)

These problems have excellent prevalence or outcome data but no reliable minutes-per-task figure. The pitch is "people lose money, coverage or their home because they ran out of time or know-how," and our demo must create its own time measurement.

### 6. AppealKit: denied patients rarely appeal because the paperwork defeats them

> **Problem statement:** Roughly **1 in 5 insured US adults gets a claim denied each year, but only about 15% of them formally appeal**, because denial codes are unreadable, appeal rights vary by plan type, and assembling the evidence falls on the patient.

**Evidence.** KFF's 2023 consumer survey found **58% of insured adults had a problem using their insurance** and **18% had a claim denied** in the past year. Of those, 84% took some action but **only 15% filed a formal appeal**; **69% didn't know their appeal rights** and **86% didn't know which agency to contact** ([KFF](https://www.kff.org/affordable-care-act/consumer-survey-highlights-problems-with-denied-health-insurance-claims/)). HealthCare.gov insurers denied **19% of in-network and 37% of out-of-network claims in 2023** (secondary summary of KFF data) ([summary](https://medicalmalpracticelawyers.com/kaiser-family-foundation-report-health-care-claim-denials-insurers-2023/)). In an older survey (fielded 2019, **pre-2020**), billing tasks led **9% of adults to delay care and 6% to miss it** ([Kyle & Frakt, ICPSR](https://bibliography.icpsr.umich.edu/bibliography/citations/data/184480/fileDownload)). **Gap:** we found no reliable 2020+ figure for minutes spent per claim dispute.

**Root cause.** Explanation-of-benefits documents use CARC/RARC codes, deadlines and rights depend on whether a plan is ERISA, ACA, Medicare or Medicaid, and the patient must work all of this out alone.

**Why existing solutions fail.** Portals show the denial without a next step. Billing advocates charge fees. Chatbots explain but don't produce a filed artifact.

**The product.** AppealKit turns a denial into a submitted-ready appeal. Core loop: upload EOB or denial letter → AppealKit decodes the reason codes, identifies plan type and calculates the appeal deadline → generates an appeal letter citing the relevant rule, plus an evidence checklist → drafts a request to the doctor for a letter of medical necessity.

**Why it hits the root cause.** Patients don't appeal because they don't know they can or how. AppealKit supplies the rights, the deadline and the finished letter, which collapses the know-how barrier into minutes.

**24-48h MVP scope.** Synthetic EOB PDFs for three denial types; extraction of codes, dates and plan type; a lookup table of the 20 most common CARC codes; a deadline countdown; templated letters for two plan types (ACA marketplace and employer ERISA); a doctor-request email draft.

**Demo script.** Upload a synthetic out-of-network ER denial → AppealKit decodes it in plain English → shows "58 days left to appeal" → generates the letter and checklist → compare with a teammate trying to work out the same from the raw EOB.

**Data and APIs.** Synthetic EOBs; public CARC/RARC code lists; OCR and an LLM.

**Risks and constraints.** A consumer app is generally not a HIPAA covered entity, but the FTC Health Breach Notification Rule and state privacy laws apply. Frame as information, not legal advice. Use synthetic data only.

**Measuring time saved.** Time for a tester to correctly state the denial reason, deadline and next step from the raw EOB versus with AppealKit, plus time to a complete letter.

---

### 7. AnswerBack: tenants lose eviction cases by missing a deadline

> **Problem statement:** Unrepresented tenants **lose roughly 35-39% of eviction cases by default** (versus ~2-3% for represented tenants) because court papers are confusing, answer deadlines are short, and almost no tenants have a lawyer to track them.

**Evidence.** Tenants are represented in about **4% of eviction cases versus 84% of landlords** ([NCCRC](https://civilrighttocounsel.org/resources/organizing_around_right_to_counsel/)); in Virginia in 2023 the split was **1% versus 68%** ([LSC Civil Court Data](https://civilcourtdata.lsc.gov/research/our-work/va-2023-eviction-and-debt/)). In Philadelphia FY2023, default judgments hit **2.8% of represented tenants versus 38.7% of unrepresented ones** ([PMC12396838](https://pmc.ncbi.nlm.nih.gov/articles/PMC12396838/)); the NYC-area figure is **1.7% versus 35.5%** ([NCCRC](https://civilrighttocounsel.org/resources/organizing_around_right_to_counsel/)). LSC's 2022 Justice Gap study found **74% of low-income households had a civil legal problem** in a year and **92% of substantial problems got no or insufficient legal help**; LSC-funded organisations can't fully help about **71% of problems** brought to them ([LSC](https://justicegap.lsc.gov/resource/executive-summary/)). A 2026 Stanford Law article frames eviction explicitly as administrative burden ([Martin & von Geldern](https://law.stanford.edu/wp-content/uploads/2026/01/Martin-and-von-Geldern-No-Right-to-Counsel.pdf)). **Gap:** no data on time spent navigating court forms.

**Root cause.** Default judgments are a procedural loss: the tenant didn't file an answer or appear by the deadline. That's a comprehension, deadline and form-filling problem, not necessarily the merits.

**Why existing solutions fail.** Legal aid capacity covers a fraction of need. Court self-help forms vary by jurisdiction and are rarely guided.

**The product.** AnswerBack reads the summons and walks the tenant to a filed answer. Core loop: photo of summons → extract court, hearing date and answer deadline → plain-language explanation → guided interview that fills the jurisdiction's answer form → referral to local legal aid and rental assistance → reminders until the hearing.

**Why it hits the root cause.** It targets the procedural failure point (no answer, no appearance) that drives default rates, without needing to win on the merits.

**24-48h MVP scope.** One jurisdiction only; synthetic summons; extraction plus countdown; a Docassemble-style guided interview producing the court's answer form as PDF; a static legal-aid directory for that city; ICS reminders.

**Demo script.** Photograph a synthetic summons → "Answer due in 5 days, hearing on 12 March" → 8-question interview → completed answer PDF → legal aid referral card.

**Data and APIs.** Docassemble (open source) or a simple form engine; the court's public blank answer form; OCR and an LLM.

**Risks and constraints.** The highest-risk idea on the list. Unauthorized practice of law rules mean legal information only, never advice. Forms are jurisdiction-specific, court e-filing APIs are generally unavailable, and errors carry severe consequences. Partner framing ("built to hand off to legal aid") helps.

**Measuring time saved.** Time from receiving the summons to a completed answer form, manually (finding the right form on the court website, filling it) versus with AnswerBack. Also report completeness errors.

---

### 8. CareLoop: family caregivers run a part-time job with no shared system

> **Problem statement:** US family caregivers give an average of **27 hours of care a week**, and a quarter give 40+, while coordinating medications, appointments and paperwork across providers that don't share information.

**Evidence.** AARP and the National Alliance for Caregiving's 2025 report counts **63 million US family caregivers**, averaging **27 hours a week**; **24% give 40+ hours** ([AARP press release](https://www.aarp.org/press/releases/2025-07-24-new-report-reveals-crisis-point-for-americas-63-million-family-caregivers.html); [AARP/NAC 2025 PDF](https://www.aarp.org/content/dam/aarp/ppi/topics/ltss/family-caregiving/caregiving-in-us-2025.doi.10.26419-2fppi.00373.001.pdf)). Caregivers of adults 50+ now give **26 hours a week, up from 22 in 2020** ([Caregiving in the US 2025 series](https://www.caregivingintheus.org/wp-content/uploads/2026/07/family-caregivers-of-adults-age-50-plus-caregiving-in-us-2025-series.doi_.10.26419-2fppi.00412.001.pdf)). **55% perform medical or nursing tasks but only 22% were trained**, and only **58% say coordinating with health professionals is easy**, a figure AARP describes as continuing a downward trend ([AARP PPI](https://www.aarp.org/pri/topics/ltss/family-caregiving/caregiving-in-the-us-2025/)). **Gap:** the surveys do not split out hours spent specifically on admin and coordination.

**Root cause.** The caregiver is the only integration layer across multiple portals, pharmacies and insurers, and proxy access is hard to obtain. Med lists and appointments are reconciled by hand, often among several siblings.

**Why existing solutions fail.** Patient portals are single-patient and single-health-system and assume the user is the patient. Caregiver apps are mostly calendars and journals with no document ingestion.

**The product.** CareLoop builds one shared record from the paper the caregiver already has. Core loop: photograph a discharge summary, pharmacy label or appointment letter → CareLoop extracts meds, doses, refill dates and appointments → reconciles them into one med list with duplicate flags → shares a timeline with siblings → generates a question list before each appointment.

**Why it hits the root cause.** It replaces manual reconciliation across fragmented sources with ingestion, and it is built for the caregiver as a separate person from the patient.

**24-48h MVP scope.** Upload of 4-5 synthetic documents; extraction to a structured med list (FHIR MedicationStatement shape); a duplicate check (same ingredient, two brand names); refill-due dates; a shared timeline with two family logins; pre-visit question generator.

**Demo script.** Upload a synthetic hospital discharge summary and three pill-bottle photos → CareLoop shows the unified list and flags "metoprolol listed twice under two names" → sibling account sees the same timeline → generate questions for tomorrow's cardiology visit.

**Data and APIs.** Synthetic documents; Synthea; RxNorm (public) for ingredient matching. Later: patient-access FHIR APIs.

**Risks and constraints.** Drug-interaction flags carry clinical risk; flag duplicates for pharmacist review rather than advising. Real data pulls need proxy consent and HIPAA authorisation. Synthetic data only.

**Measuring time saved.** Time to build an accurate combined med list and appointment calendar from the same document pile, manually versus CareLoop, and count reconciliation errors caught.

---

### 9. ClaimCheck: billions go unclaimed because nobody tells people they qualify

> **Problem statement:** At least **7.5 million UK residents miss out on a benefit (£24.1B a year)** and about **1 in 5 EITC-eligible US workers don't claim it**, because eligibility rules are complex and nobody carries people from "you might qualify" to a finished claim.

**Evidence.** Policy in Practice's *Missing Out 2025* estimates **£24.1B of income-related benefits and social tariffs unclaimed in 2025/26**, with **Universal Credit alone £11.1B (+23% year on year)**, and names lack of awareness and complexity as drivers ([Policy in Practice](https://policyinpractice.co.uk/publication/missing-out-2025/); [BBC](https://www.bbc.com/news/articles/c5yv0e9yjexo)). In the US, EITC participation was **78% in tax year 2021** ([IRS SOI](https://www.irs.gov/pub/irs-soi/24rpeitcunderclaimsty2021census.pdf)), about **19.2% of eligible taxpayers didn't claim in TY2022** ([IRS](https://www.irs.gov/tax-professionals/eitc-central/eitc-participation-rate-by-state)), and the average credit was **$2,743** in TY2023 ([IRS EITC Central](https://www.irs.gov/credits-deductions/individuals/earned-income-tax-credit/earned-income-tax-credit-eitc-central)). The time burden of benefits admin is documented in the cross-national 7.6-hours-a-month study ([Public Administration](https://onlinelibrary.wiley.com/doi/full/10.1111/padm.70019)).

**Root cause.** People don't know they're eligible, and the gap between a calculator's "yes" and a finished claim is where they drop off.

**Why existing solutions fail.** Calculators exist (entitledto, Turn2us, Policy in Practice's own), yet unclaimed totals are rising, which suggests the bottleneck is the application step, plus discovery by people who don't know to look.

**The product.** ClaimCheck screens and then carries the user to the claim. Core loop: a 10-question conversational screener → ClaimCheck runs open rules → shows likely benefits with estimated amounts → for each, a step-by-step "how to claim" with a pre-filled information sheet of everything the official form will ask.

**Why it hits the root cause.** It targets both drop-off points: discovery (the screener) and the post-calculator step (the claim-ready sheet).

**24-48h MVP scope.** UK or US only; PolicyEngine's open-source rules engine for 3-4 benefits; a chat-style screener; results with ranges and confidence; a printable claim-prep sheet per benefit.

**Demo script.** A synthetic persona (part-time carer, two children) answers 10 questions → ClaimCheck finds three benefits she isn't claiming → open the Carer's Allowance claim-prep sheet with the fields already gathered.

**Data and APIs.** PolicyEngine (UK and US; confirm API access); synthetic personas.

**Risks and constraints.** Rules change annually and false positives raise false hopes; show ranges and "check with the agency." No submission APIs exist (UC claims go via the DWP portal only).

**Measuring time saved.** Time to identify eligible benefits and gather claim information for a persona manually (government websites) versus ClaimCheck; count benefits missed by the manual tester.

---

### 10. InboxSort: patient messages now land on doctors after hours

> **Problem statement:** Primary care physicians spend about **7.8 minutes of inbox work per visit plus 6.2 minutes of after-hours "pajama time"** because every portal message and refill request lands on the physician regardless of type.

**Evidence.** The AMA reports about **36.2 minutes of EHR time per ~30-minute primary care visit**, including **7.8 minutes of inbox and 6.2 minutes after hours** ([AMA](https://www.ama-assn.org/practice-management/digital-health/primary-care-visits-run-half-hour-time-ehr-36-minutes)); the exact source study is attributed inconsistently (Rotenstein vs. Arndt et al.), so verify before citing. Patient-written portal messages rose from **0.99 to 2.50 per patient per year between 2020 and 2025 (+153%)** across Epic data from 2,000+ hospitals (JAMA 2026, via [Healthcare Dive](https://www.healthcaredive.com/news/patient-portal-messages-clinicians-skyrockets-jama/823785/)), and higher volume is associated with more after-hours EHR work ([Health Affairs 2025](https://www.healthaffairs.org/doi/10.1377/hlthaff.2025.01416)). Ambient AI scribes cut note time by only about **0.36 hours a day** in a pragmatic randomized trial ([NEJM AI](https://ai.nejm.org/doi/abs/10.1056/AIoa2500945)) and leave the inbox untouched.

**Root cause.** Messages aren't triaged by type before they reach the physician, and routine refills require manual protocol checks (last visit, labs due) that could be pre-computed.

**Why existing solutions fail.** Scribes target notes, not the inbox. AI draft replies still require the physician to open and review every message.

**The product.** InboxSort triages before the physician sees anything. Core loop: classify each message (refill, scheduling, admin, clinical question, results) → run refill protocol rules against the record → route non-clinical items to staff queues → present refills pre-staged as "approve/deny with reason."

**Why it hits the root cause.** It stops routine work from reaching the physician at all, rather than making each message slightly faster to answer.

**24-48h MVP scope.** 50 synthetic portal messages; LLM classifier; refill rules for three common drug classes against Synthea data; a three-queue UI (physician, nurse, front desk); one-click approve.

**Demo script.** Load 50 messages → InboxSort routes 31 away from the physician → 8 refills pre-checked ("last visit 4 months ago, A1c current: protocol met") → physician clears the rest.

**Data and APIs.** Synthea; SMART on FHIR or Epic sandbox; synthetic messages.

**Risks and constraints.** Clinical safety governance, HIPAA and EHR integration make this a demo, not a deployable product. A misrouted urgent message is dangerous; always include an "urgent keywords" override.

**Measuring time saved.** Count of messages removed from the physician queue and time to clear the queue with versus without pre-staging.

---

## Tier 3: knowledge-work and consumer friction with weaker but usable evidence (ranks 11-15)

These problems are relatable and easy to demo, but their evidence comes mostly from vendor surveys or lacks direct time measurement. We should say so when pitching.

### 11. ReviewRadar: AI multiplied pull requests but not reviewers

> **Problem statement:** Developers lose **10+ hours a week to non-coding friction** (50% of them, per Atlassian 2025), and **49% now spend 4+ hours a week reviewing and correcting AI output**, because AI multiplied PR volume while reviewer routing and follow-up stayed manual.

**Evidence.** Atlassian's 2025 State of Developer Experience (n=3,500, **vendor**) found **50% of developers lose more than 10 hours a week to non-coding inefficiencies** ([SD Times](https://sdtimes.com/ai/report-ai-productivity-gains-cancelled-out-by-friction-points-in-other-areas-that-slow-developers-down/)). The 2026 edition (n=1,500+) found **87% say AI helps them ship faster but only 28% feel noticeably less friction**, and **49% spend 4+ hours a week reviewing AI output** ([Atlassian 2026](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2026)). Google Cloud's CTO office says AI has shifted the bottleneck from writing to reviewing ([Google Cloud](https://cloud.google.com/transform/when-ai-writes-the-code-who-reviews-it-cto-google-cloud)). Meta (2022) found its slowest-quartile reviews took up to a day longer and correlated with dissatisfaction; a **stale-diff nudge bot cut average time in review by 7%** and better reviewer recommendation lifted top-3 accuracy from under 60% to about 75% ([Meta Engineering](https://engineering.fb.com/2022/11/16/culture/meta-code-review-time-improving/)).

**Root cause.** Review capacity and routing haven't scaled with AI-generated volume; PRs wait because the right reviewer doesn't know, and large AI PRs are hard to review in one sitting.

**Why existing solutions fail.** AI review bots comment on diffs but don't route, nudge, prioritise or split.

**The product.** ReviewRadar is a GitHub App that picks the right reviewer from CODEOWNERS and blame history, nudges them via Slack at their next calendar gap, escalates PRs past 24 hours, and attaches a "review guide" that chunks large PRs into logical sections.

**Why it hits the root cause.** It applies the two levers Meta measured (reviewer recommendation and stale nudges) and addresses PR size directly.

**24-48h MVP scope.** GitHub App with webhooks (smee.io/ngrok); reviewer scoring; Slack DM nudges; 24h escalation; LLM review guide on a seeded 1,500-line PR.

**Demo script.** Open a large PR in a demo repo → ReviewRadar comments a 4-section review guide and assigns the top-scored reviewer → Slack DM arrives → fast-forward a simulated 24h → escalation fires.

**Data and APIs.** GitHub REST/GraphQL (5,000 requests/hour per installation), Slack Web API, Google Calendar free/busy.

**Risks and constraints.** Evidence is largely vendor (Atlassian) and one company's 2022 data (Meta). Nudges can feel like surveillance; make them opt-in.

**Measuring time saved.** On a seeded repo, measure time-to-first-review with and without ReviewRadar across simulated PRs, and reviewer-reported time to understand the large PR with vs. without the guide.

---

### 12. Standdown: status meetings that should have been a digest

> **Problem statement:** Knowledge workers spend about **18 hours a week in meetings, 5.7 of which they consider wasted**, because there is no trusted async source of truth for status, so teams meet to sync.

**Evidence.** Otter.ai's 2022 report (**vendor, self-reported**) found employees spend **18 hours a week in meetings (22.2 for managers with 4+ reports)**, with **5.7 hours considered wasted**, and that workers would prefer a summary of decisions and action items over a transcript ([Otter.ai](https://public.otter.ai/reports/The_Cost_of_Unnecessary_Meeting_Attendance.pdf)). Microsoft 365 telemetry (2025) shows **57% of meetings are ad hoc with no calendar invite**, workers are **interrupted every 2 minutes**, and they receive **117 emails and 153 Teams messages a day** ([Microsoft WorkLab](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday)). **50% of developers cite meetings as a top friction** ([Atlassian 2026](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2026)). App toggling costs **just under 4 hours a week** in reorientation (HBR, 137-person study) ([HBR 2022](https://hbr.org/2022/08/how-much-time-and-energy-do-we-waste-toggling-between-applications)).

**Root cause.** Status lives in people's heads and scattered tools, so the cheapest way to assemble it is a synchronous meeting.

**Why existing solutions fail.** Note-takers act after the meeting and don't prevent it; Slack AI and Copilot summarise within their own silo.

**The product.** Standdown auto-drafts each person's update from GitHub, Jira and Calendar activity, posts a digest to Slack before the standup, and recommends cancelling or making attendance optional when nobody has blockers.

**Why it hits the root cause.** It produces the async source of truth automatically, so the meeting's reason to exist disappears.

**24-48h MVP scope.** Slack bot; GitHub and Google Calendar ingestion (Jira optional); LLM drafts per person with a 30-second edit window; digest post; a "cancel standup?" recommendation that edits the calendar event with approval.

**Demo script.** Three teammates' seeded activity → 9:45 digest appears in Slack → no blockers → bot proposes cancelling the 10:00 standup → approve → calendar updates.

**Data and APIs.** Slack Web/Events API, GitHub API, Google Calendar API.

**Risks and constraints.** Vendor evidence (Otter sells note-taking; Microsoft sells Copilot). Auto-drafted updates may feel like monitoring; keep them user-editable and opt-in. An "interruption firewall" for Slack/Gmail during focus blocks is a natural stretch goal using the same plumbing.

**Measuring time saved.** Meeting minutes avoided per week × attendees, plus time each person spends writing an update manually versus editing Standdown's draft.

---

### 13. CancelKit: cancelling is built to be harder than subscribing

> **Problem statement:** About **one in three consumers find it difficult to cancel a subscription or stop auto-payments**, because companies deliberately add exit friction and consumers lack a single inventory of their recurring charges.

**Evidence.** Consumer advocates' April 2026 comments to the FTC cite Bankrate: **34% found it difficult to cancel or turn off automatic payments** ([NCL et al.](https://nclnet.org/wp-content/uploads/2026/04/Consumer-Advocates-Trio-NegOpt-Comments.pdf)). The FTC's 2024 click-to-cancel rule record includes consumer accounts of cancellations taking "nearly a half hour" or more (anecdotal, not a measured average) ([GovInfo](https://www.govinfo.gov/content/pkg/FR-2024-11-15/pdf/2024-25534.pdf)). The rule was **vacated by the Eighth Circuit on 8 July 2025** ([Eighth Circuit](https://ecf.ca8.uscourts.gov/opndir/25/07/243137P.pdf)), and the FTC restarted rulemaking in March 2026 ([Federal Register](https://www.federalregister.gov/documents/2026/03/13/2026-04952/rule-concerning-the-use-of-prenotification-negative-option-plans)). Enforcement continues case by case, including Match ($14M) and Chegg ($7.5M) ([CX Dive](https://www.customerexperiencedive.com/news/customers-subscribe-easy-to-cancel/760934/)). A vendor survey (Hiatus, likely around 2022) found **62% waste money on unwanted subscriptions** ([W&M Business Law Review](https://scholarship.law.wm.edu/cgi/viewcontent.cgi?article=1251&context=wmblr)). **Gap:** no credible measured minutes-per-cancellation.

**Root cause.** Deliberate exit friction (phone-only cancellation, retention flows, hidden links) plus no inventory of what's recurring.

**Why existing solutions fail.** Rocket Money-style trackers need bank linking and charge fees; many cancellations still require a call; US regulation is stalled.

**The product.** CancelKit finds and kills unwanted subscriptions. Core loop: upload a statement CSV → detect recurring charges → for each, show the direct cancel URL or steps from a curated database → generate a cancellation email or complaint letter citing consumer rights where needed.

**Why it hits the root cause.** It removes the discovery problem and pre-computes the hidden exit path for each service.

**24-48h MVP scope.** CSV parser and recurring-charge detection; hand-curated cancel database for ~30 top services; letter generator; a "money saved per year" total.

**Demo script.** Upload a synthetic statement → 11 subscriptions found, 3 forgotten → one click opens the buried cancel page for one; another gets a generated cancellation email.

**Data and APIs.** Synthetic statements; our curated JSON database; optional Plaid sandbox.

**Risks and constraints.** Never move money or log in on the user's behalf. The curated database goes stale. Weak time evidence, so lead with money and the regulatory story.

**Measuring time saved.** Time for a tester to find and reach the cancel page for five services manually versus with CancelKit.

---

### 14. ApplyOnce: job seekers re-type the same CV into every ATS

> **Problem statement:** Job seekers mass-apply and still get ghosted by **61% of employers after an interview**, because every applicant tracking system demands the same data in a different form and sends no status signal back.

**Evidence.** Greenhouse's December 2024 report (2,500 workers, US/UK/Germany; **ATS vendor**) found **61% were ghosted after an interview**, **38% are mass-applying**, three in five suspect they've met a "ghost job," and **79% report heightened anxiety** ([Greenhouse](https://www.greenhouse.com/blog/greenhouse-2024-state-of-job-hunting-report)). BLS research (**older data**, around 2020) found **38.3% of people who sent 1-10 applications got zero interviews** ([BLS](https://www.bls.gov/opub/btn/volume-9/how-do-jobseekers-search-for-jobs.htm)). **Gap:** no primary source for minutes per application or time spent re-typing CV data.

**Root cause.** Each ATS (Workday, Greenhouse, Lever, iCIMS) has its own account and form schema, candidates re-enter parsed CV data, and with no status signal they compensate with volume, which worsens ghosting.

**Why existing solutions fail.** Easy Apply covers only some jobs; browser autofill breaks on multi-page ATS forms; auto-apply bots increase noise.

**The product.** ApplyOnce is a browser extension holding one structured profile (JSON Resume) that maps onto Greenhouse and Lever forms, keeps a tracker of every application, and flags "no response after N days" so the user can follow up or move on.

**Why it hits the root cause.** It removes the re-entry step and replaces "apply to more" with a status loop.

**24-48h MVP scope.** Chrome extension; profile editor; field mapping for Greenhouse and Lever forms; tracker dashboard; follow-up reminders. Human always clicks submit.

**Demo script.** Open a Greenhouse posting → one click fills 22 fields → tester reviews and submits → tracker updates; a two-week-old application shows "follow up?"

**Data and APIs.** Greenhouse and Lever public job-board APIs; JSON Resume schema.

**Risks and constraints.** Workday is hard to automate; terms-of-service concerns with automated submission (keep a human click); store personal data locally.

**Measuring time saved.** Time to complete three real-format application forms (on test postings) manually versus with ApplyOnce; fields typed versus fields reviewed.

---

### 15. SyllaSync: students miss deadlines scattered across a dozen platforms

> **Problem statement:** Nearly half of US college students say they've **missed critical deadlines due to digital fragmentation**, and 60% need more than 5 minutes to find information, because deadlines live in syllabi PDFs, emails and several course platforms.

**Evidence.** A Pathify and Thrive Analytics survey of 1,010 US students (September 2025; **vendor, Pathify sells a student portal**) found **57% say their institution's digital experience causes stress**, **60% need more than five minutes to find information (27% need 10+)**, and nearly half missed critical deadlines due to fragmentation ([EDUCAUSE member release](https://www.educause.edu/about/corporate-participation/member-press-releases/new-survey-finds-fragmented-digital-systems-are-eroding-student-success)). **Gap:** no non-vendor source.

**Root cause.** Deadlines are spread across the LMS, email, syllabi PDFs and tools such as Gradescope and Piazza, and LMS calendars miss deadlines posted only in syllabi.

**Why existing solutions fail.** Institutional portals are slow to procure; LMS calendars only show what instructors entered.

**The product.** SyllaSync uploads every syllabus, extracts all deadlines and readings, merges them with the Canvas calendar feed, and outputs one subscribable calendar.

**Why it hits the root cause.** It creates the single deadline view no single platform provides.

**24-48h MVP scope.** PDF syllabus upload; LLM extraction to events with source-page citations; Canvas ICS feed merge; dedupe; ICS export; a weekly "what's due" view.

**Demo script.** Upload four real-format syllabi → 63 deadlines extracted → merge with a Canvas ICS feed → 9 deadlines that weren't in Canvas are highlighted → subscribe in Google Calendar.

**Data and APIs.** Canvas per-user ICS feed; public sample syllabi; ICS libraries.

**Risks and constraints.** Extraction accuracy across syllabus formats is the main demo risk; show citations so students can verify. Evidence is vendor-only.

**Measuring time saved.** Time to manually enter all deadlines from four syllabi into a calendar versus SyllaSync, plus count of deadlines missed in the manual pass.

---

### Ideas we considered and dropped

**Parking search** rests on INRIX's **2017** figure of 17 hours a year ([INRIX](https://inrix.com/press-releases/parking-pain-us/)) and needs data partnerships. **Flaky-test triage** has a 2021 ACM survey showing **59% of developers deal with flaky tests at least monthly** ([ACM TOSEM](https://dl.acm.org/doi/fullHtml/10.1145/3476105)) but older time data; it's a good backup for a dev-heavy team. **Cross-tool search** and an **interruption firewall** have solid Microsoft and Atlassian signals but compete with enterprise products such as Glean and fold naturally into Standdown. **Queue and hold-time** tools rely on low-confidence vendor numbers.

---

## Our top three picks balance evidence, buildability and a clean stopwatch demo

**1. MarkMate (teachers).** It has the strongest and most consistent evidence base on the list: three independent primary sources (RAND, England's DfE with n≈10,000, OECD TALIS) agree that teachers work 10-15 unpaid hours a week and that admin and marking are the overflow. The build is pure CSV-in, CSV-out, with no API approvals or regulated data, and the demo writes itself: "30 comments become 5." Judges have all been students, so the problem lands instantly.

**2. RenewalRescue (benefit renewals).** This is the most compelling story for judges: **69% of people lost Medicaid over paperwork, not eligibility**, and Code for America's 15-versus-120-minute spread proves the burden is a design choice. The "photo of an official letter → deadline, checklist, packet" pattern is buildable in 24 hours with OCR plus an LLM, and the same engine could later serve AnswerBack and AppealKit, which gives us a credible "platform" slide. The main risk (LLM misreads) is manageable with citations and a verify-with-agency guardrail.

**3. ChaseLess (late invoices).** It has the cleanest numbers to quote (**86 hours a year, 133 million hours economy-wide**, from a government-commissioned study), real developer sandboxes (Xero, QuickBooks) that make the demo feel like a shipped product, and low liability. The escalation ladder is a clear answer to "why don't existing reminders solve this?"

**If our team is health-tech heavy**, swap ChaseLess for **AuthPack**: the AMA's 13-hours-a-week figure and the January 2027 CMS deadline make it the most timely idea here, though FHIR plumbing adds risk to a 48-hour build.

## Conclusion

The common thread across all fifteen problems is that time is lost converting an incoming document into an action, not doing the action itself. A Medicaid notice, a payer policy, a summons, an EOB, an overdue invoice and a syllabus all share one shape: someone must extract a deadline, assemble evidence and produce a response. That suggests a team that builds one excellent "document → deadline → checklist → draft" engine can credibly demo it across several domains, which is a stronger pitch than a single-purpose app.

The second lesson is about honesty in the pitch. The best-measured time losses (teachers, tax, prior auth, late payment) come from governments, professional bodies and peer-reviewed work; the most relatable ones (meetings, job applications, subscriptions) come mostly from companies selling a fix. Judges reward a team that can say exactly where its number came from, so every demo should include its own stopwatch measurement rather than leaning only on borrowed statistics.

---

## Sources

**Education**
- [RAND, State of the American Teacher 2024 (RRA1108-12)](https://www.rand.org/content/dam/rand/pubs/research_reports/RRA1100/RRA1108-12/RAND_RRA1108-12.pdf)
- [DfE, Working Lives of Teachers and Leaders wave 3 summary](https://dera.ioe.ac.uk/id/eprint/40878/1/Working_lives_of_teachers_and_leaders_wave_3_summary_report.pdf)
- [OECD TALIS 2024, The demands of teaching](https://www.oecd.org/en/publications/2025/10/results-from-talis-2024_28fbde1d/full-report/the-demands-of-teaching_0e941e2f.html)
- [ILSA Gateway TALIS 2024 summary](https://ilsa-gateway.org/studies/results/3223)
- [NEA Today](https://www.nea.org/nea-today/all-news-articles/what-new-survey-says-about-teachers-plans-leave-their-jobs)
- [Pathify student survey via EDUCAUSE (vendor)](https://www.educause.edu/about/corporate-participation/member-press-releases/new-survey-finds-fragmented-digital-systems-are-eroding-student-success)

**Government, benefits and tax**
- [KFF Medicaid Enrollment Tracker](https://www.kff.org/medicaid/medicaid-enrollment-tracker/)
- [MACPAC Unwinding Data Brief, Nov 2024](https://www.macpac.gov/wp-content/uploads/2024/11/State-Reported-Medicaid-Unwinding-Data-Brief.pdf)
- [Code for America National Safety Net Scorecard](https://codeforamerica.org/explore/scorecard/the-national-safety-net-scorecard/)
- [Code for America Benefits Enrollment Field Guide](https://codeforamerica.org/explore/benefits-enrollment-field-guide/)
- [Code for America, Mobile First](https://codeforamerica.org/news/the-missed-opportunity-in-online-benefits-applications-mobile-first/)
- [Public Administration, cross-national admin burden survey (2025)](https://onlinelibrary.wiley.com/doi/full/10.1111/padm.70019)
- [OMB ICB FY2023 Appendix C](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/10/FINAL_REV_2023-ICB-Appendix-C-FY-2023-Paperwork-Burden-Accounting.pdf)
- [Federal Register, IRS burden ICR (Dec 2024)](https://www.federalregister.gov/documents/2024/12/19/2024-30074/revision-of-information-collection-request-submitted-for-public-comment-comment-request-on-burden)
- [GOV.UK, 11.48 million beat the Self Assessment deadline](https://www.gov.uk/government/news/1148-million-beat-the-self-assessment-deadline)
- [LITRG on missed Self Assessment deadline](https://www.litrg.org.uk/news/missed-self-assessment-deadline-dont-panic-heres-what-do-next)
- [GOV.UK Self Assessment penalties](https://www.gov.uk/self-assessment-tax-returns/penalties)
- [Policy in Practice, Missing Out 2025](https://policyinpractice.co.uk/publication/missing-out-2025/)
- [BBC on unclaimed benefits](https://www.bbc.com/news/articles/c5yv0e9yjexo)
- [IRS SOI EITC participation TY2021](https://www.irs.gov/pub/irs-soi/24rpeitcunderclaimsty2021census.pdf)
- [IRS EITC participation by state](https://www.irs.gov/tax-professionals/eitc-central/eitc-participation-rate-by-state)
- [IRS EITC Central](https://www.irs.gov/credits-deductions/individuals/earned-income-tax-credit/earned-income-tax-credit-eitc-central)

**Healthcare and caregiving**
- [AMA 2024 Prior Authorization Survey via AJMC](https://www.ajmc.com/view/ama-survey-highlights-growing-burden-of-prior-authorization-on-physicians-patients)
- [AMA 2024 Prior Authorization Survey PDF](https://fixpriorauth.org/sites/default/files/2025-02/2024_AMA_Prior-Authorization-Physician_Survey.pdf)
- [AMA 2025 Prior Authorization Survey PDF](https://www.ama-assn.org/system/files/prior-authorization-survey.pdf)
- [AJMC on 2025 CAQH Index](https://www.ajmc.com/view/caqh-index-finds-20-billion-in-cost-savings-opportunities)
- [Becker's on CAQH phone prior auth time](https://go.beckershospitalreview.com/ascwp/prior-auth-is-draining-asc-resources-5-steps-to-reverse-the-trend)
- [CMS-0057-F fact sheet](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f)
- [KFF consumer survey on denied claims](https://www.kff.org/affordable-care-act/consumer-survey-highlights-problems-with-denied-health-insurance-claims/)
- [Summary of KFF 2023 marketplace denial data](https://medicalmalpracticelawyers.com/kaiser-family-foundation-report-health-care-claim-denials-insurers-2023/)
- [Kyle & Frakt, patient administrative work (ICPSR; 2019 data)](https://bibliography.icpsr.umich.edu/bibliography/citations/data/184480/fileDownload)
- [AARP press release, Caregiving in the US 2025](https://www.aarp.org/press/releases/2025-07-24-new-report-reveals-crisis-point-for-americas-63-million-family-caregivers.html)
- [AARP/NAC Caregiving in the US 2025 PDF](https://www.aarp.org/content/dam/aarp/ppi/topics/ltss/family-caregiving/caregiving-in-us-2025.doi.10.26419-2fppi.00373.001.pdf)
- [Caregiving in the US 2025: caregivers of adults 50+](https://www.caregivingintheus.org/wp-content/uploads/2026/07/family-caregivers-of-adults-age-50-plus-caregiving-in-us-2025-series.doi_.10.26419-2fppi.00412.001.pdf)
- [AARP PPI overview](https://www.aarp.org/pri/topics/ltss/family-caregiving/caregiving-in-the-us-2025/)
- [AMA on 36 minutes of EHR time per visit](https://www.ama-assn.org/practice-management/digital-health/primary-care-visits-run-half-hour-time-ehr-36-minutes)
- [Healthcare Dive on JAMA portal message study](https://www.healthcaredive.com/news/patient-portal-messages-clinicians-skyrockets-jama/823785/)
- [Health Affairs 2025, portal message distribution](https://www.healthaffairs.org/doi/10.1377/hlthaff.2025.01416)
- [NEJM AI pragmatic RCT of ambient AI scribes](https://ai.nejm.org/doi/abs/10.1056/AIoa2500945)

**Legal**
- [NCCRC right-to-counsel data](https://civilrighttocounsel.org/resources/organizing_around_right_to_counsel/)
- [LSC Civil Court Data, Virginia 2023](https://civilcourtdata.lsc.gov/research/our-work/va-2023-eviction-and-debt/)
- [Philadelphia default judgment data (PMC12396838)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12396838/)
- [LSC Justice Gap executive summary](https://justicegap.lsc.gov/resource/executive-summary/)
- [Martin & von Geldern, Stanford Law (2026)](https://law.stanford.edu/wp-content/uploads/2026/01/Martin-and-von-Geldern-No-Right-to-Counsel.pdf)

**Small business**
- [Small Business Commissioner, late payments research](https://www.smallbusinesscommissioner.gov.uk/late-payments-research-2/)
- [QuickBooks 2026 Late Payments Report (vendor)](https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2026/)
- [GOV.UK late payment crackdown](https://www.gov.uk/government/news/time-to-pay-up-toughest-crackdown-on-late-payments-in-a-generation-unveiled-in-plan-to-back-small-businesses)

**Workplace and software development**
- [Otter.ai, The Cost of Unnecessary Meeting Attendance (2022, vendor)](https://public.otter.ai/reports/The_Cost_of_Unnecessary_Meeting_Attendance.pdf)
- [Microsoft WorkLab, Breaking down the infinite workday (2025)](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday)
- [HBR, time lost toggling between applications (2022)](https://hbr.org/2022/08/how-much-time-and-energy-do-we-waste-toggling-between-applications)
- [Atlassian State of Developer Experience 2026 (vendor)](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2026)
- [SD Times on Atlassian DevEx 2025](https://sdtimes.com/ai/report-ai-productivity-gains-cancelled-out-by-friction-points-in-other-areas-that-slow-developers-down/)
- [Google Cloud, when AI writes the code, who reviews it (2026)](https://cloud.google.com/transform/when-ai-writes-the-code-who-reviews-it-cto-google-cloud)
- [Meta Engineering, improving code review time (2022)](https://engineering.fb.com/2022/11/16/culture/meta-code-review-time-improving/)
- [ACM TOSEM, A Survey of Flaky Tests (2021)](https://dl.acm.org/doi/fullHtml/10.1145/3476105)

**Consumer and job seeking**
- [NCL et al. comments to FTC citing Bankrate (2026)](https://nclnet.org/wp-content/uploads/2026/04/Consumer-Advocates-Trio-NegOpt-Comments.pdf)
- [FTC negative option rule, Federal Register (GovInfo PDF)](https://www.govinfo.gov/content/pkg/FR-2024-11-15/pdf/2024-25534.pdf)
- [Eighth Circuit opinion vacating click-to-cancel](https://ecf.ca8.uscourts.gov/opndir/25/07/243137P.pdf)
- [Federal Register, FTC negative option rulemaking (March 2026)](https://www.federalregister.gov/documents/2026/03/13/2026-04952/rule-concerning-the-use-of-prenotification-negative-option-plans)
- [Customer Experience Dive on cancellation enforcement](https://www.customerexperiencedive.com/news/customers-subscribe-easy-to-cancel/760934/)
- [McCants, W&M Business Law Review (Hiatus survey)](https://scholarship.law.wm.edu/cgi/viewcontent.cgi?article=1251&context=wmblr)
- [Greenhouse 2024 State of Job Hunting (vendor)](https://www.greenhouse.com/blog/greenhouse-2024-state-of-job-hunting-report)
- [BLS, How do jobseekers search for jobs](https://www.bls.gov/opub/btn/volume-9/how-do-jobseekers-search-for-jobs.htm)
- [INRIX Parking Pain (2017)](https://inrix.com/press-releases/parking-pain-us/)

---

# Delay Repay Bot

**Problem:** UK rail passengers are owed compensation for delays, but most never claim because the forms are tedious.

**How it works:** connect ticket email or upload a ticket photo → check actual train times → work out the refund band (15 / 30 / 60 min delay) → generate the filled-in claim.

**Screens:**
- Ticket wallet
- "You're owed £X" banner
- One-tap claim drafts

**Parallel agents:**
1. Ticket parsing from emails/photos
2. Delay lookup (mock rail data)
3. Refund rules + claim generator
4. UI
5. Demo data + pitch

**Demo line:** "This month you were owed £47. It took you 0 minutes."

**Risk:** live rail APIs need keys, so use mocked data for the demo.
