# Where Ordinary People Lose Time in Everyday Life (save-time hackathon candidates)

Research date: 2026-11-30. About 18 search/scrape calls. Source quality is flagged throughout: **[Primary]** = government, academic or the survey owner's own report; **[Vendor]** = a company survey by a firm that sells a fix (treat as directional only); **[Old]** = data from before 2020.

## Q1. Job applications: time per application, ghosting, repetitive ATS forms

### Takeaway
Job seekers send a large number of applications and hear back from few employers. Greenhouse's own 2024 data says 61% have been ghosted after an interview. About 3 in 5 suspect they have met a "ghost job". 38% are mass-applying. I found no good primary source for **minutes per application** or **time spent re-typing CV data into ATS forms**. That is the biggest gap in this section.

### Cited Findings
- Greenhouse 2024 State of Job Hunting report (2,500 workers in the US, UK and Germany, published 10 Dec 2024) **[Primary, ATS vendor]**:
  - 61% of job seekers were ghosted after a job interview, up 9 percentage points since April 2024.
  - 66% of historically underrepresented candidates were ghosted, against 59% of white candidates.
  - 38% are mass-applying to roles.
  - Three in five suspect they have encountered a ghost job.
  - 79% report heightened anxiety and 91% see the market as challenging.
  - 42% want stronger communication from recruiters.
  - [Greenhouse](https://www.greenhouse.com/blog/greenhouse-2024-state-of-job-hunting-report)
- In Greenhouse's earlier April 2024 Candidate Experience Report, 52% said they had been ghosted. It described this as a 22% decrease on the year before. — [Greenhouse](https://www.greenhouse.com/blog/2024-greenhouse-candidate-experience-report)
- BLS research on job search links the number of applications to interviews and offers:
  - Of people who sent 1–10 applications, 38.3% got zero interviews.
  - The probability of an offer was about 27% for 1–10 applications and about 29% for 11–20.
  - [BLS Beyond the Numbers](https://www.bls.gov/opub/btn/volume-9/how-do-jobseekers-search-for-jobs.htm)
  - **[Primary, Old]**: this is volume 9, around 2020, and uses older SCE data.
  - A secondary blog says that beyond 80 applications the offer rate falls from 30.89% to 20.36% ([TurboResume citing BLS](https://turboresume.ai/en/blog/how-many-applications-to-get-hired/)). I did not verify this against the BLS table.
- Huntr's Q2 2025 analysis covered 461,000 tracked applications. It found 14.3% of users sent more than 100 applications before an offer, and the busiest 10% sent 19 a week. — via [FastApply blog](https://blog.fastapply.co/how-many-jobs-should-you-apply-to-per-day-in-2026) **[Vendor, secondary]**
- Commonly cited figures are "32–200+ applications per offer" and "ATS screens out about 40% before a human sees them". Both trace back to The Interview Guys blog. — [HiringThing](https://www.hiringthing.com/blog/2025-job-application-statistics-updated-data-you-need-to-know) **[Vendor/blog, low confidence]**

### Inferences
- Root cause: each employer's ATS (Workday, Greenhouse, Lever, iCIMS) has its own account and form schema. Candidates re-enter the same CV data that the parser already pulled out. They then get no status signal back, so they compensate by applying in volume. Volume creates more ghosting, which is a vicious cycle.
- Why existing fixes fail:
  - LinkedIn Easy Apply covers only some jobs.
  - Browser autofill does not map well onto multi-page ATS forms, especially Workday's.
  - "Auto-apply" bots raise volume, which makes the noise problem worse.
- Hackathon MVP (24–48h): a browser extension that holds one structured profile (JSON Resume) and maps it onto the 2–3 most common ATS form schemas. Greenhouse and Lever have public job-board APIs and predictable DOMs. Add a tracker that records each application and flags no response after N days. Alternative: a "ghost-job risk" score built from posting age and repost frequency.
- Constraints:
  - Workday DOMs are hard to automate.
  - Ethics and terms-of-service issues with automated submission, so keep a human click to submit.
  - Personal data must be stored locally.

### Gaps
- No primary source found for **average minutes per application** or **hours per week spent job searching**. ATUS has a job-search category, but I did not pull the figures.
- No data on the share of time spent re-entering CV data into ATS forms.
- No LinkedIn, Glassdoor or Jobscan primary figures were retrieved.

## Q2. Teachers: grading, admin, lesson planning, parent communication

### Takeaway
This is the best-evidenced problem. Teachers work about 51–53 hours a week in the US and UK, around 10–15 hours beyond their contract. Most of the excess is non-teaching work: planning, marking, admin and data entry. In England, 74% of teachers say they spend too much time on general admin, and 53% say the same about data entry.

### Cited Findings
- RAND 2024 State of the American Teacher (n=1,443 teachers) **[Primary]**:
  - Teachers worked 53 hours a week on average, against about 44 for comparable working adults.
  - Their contracts required 38 hours a week, so they worked roughly 15 hours a week beyond contract.
  - 44% worked more than 50 hours.
  - [RAND RRA1108-12](https://www.rand.org/content/dam/rand/pubs/research_reports/RRA1100/RRA1108-12/RAND_RRA1108-12.pdf)
  - In the same series, teachers earned roughly $18,000 a year less than similar working adults. — [RAND RRA1108-13](https://www.rand.org/content/dam/rand/pubs/research_reports/RRA1100/RRA1108-13/RAND_RRA1108-13.pdf)
- RAND 2024 also found that admin work outside teaching (paperwork, evaluations) is a top-3 stressor for 33% of teachers. It ranks behind student behaviour (45%) and pay (37%). — via [Speakwise summary of RAND](https://speakwiseapp.com/blog/administrative-burden-statistics) (secondary; consistent with RAND)
- The NEA cites a later survey in which teachers worked 49 hours a week, still 10 hours above contract. — [NEA Today](https://www.nea.org/nea-today/all-news-articles/what-new-survey-says-about-teachers-plans-leave-their-jobs). This conflicts with RAND's 53. Different survey or year; the NEA article does not make clear which.
- OECD TALIS 2024 (54 education systems, published Oct 2025) **[Primary]**:
  - Full-time teachers work almost half an hour more a week than in 2018.
  - About 6% of working time goes on admin tasks: around 9% in Japan and about 12% in Korea.
  - 52% name general administrative work as a source of stress, the largest share of any demand.
  - [OECD TALIS 2024, ch.3](https://www.oecd.org/en/publications/2025/10/results-from-talis-2024_28fbde1d/full-report/the-demands-of-teaching_0e941e2f.html)
  - Lesson planning takes 14% of working time and marking/correcting takes 9%. — [ILSA Gateway TALIS 2024 summary](https://ilsa-gateway.org/studies/results/3223)
  - New Zealand teachers work 48 hours a week (Years 7–10) and 51 (Years 1–6), among the highest internationally. — [Education Counts NZ](https://www.educationcounts.govt.nz/publications/schooling2/large-scale-international-assessments/talis-2024-first-report)
- UK DfE Working Lives of Teachers and Leaders, wave 3 (2024; 10,020 current teachers and leaders in English state schools) **[Primary]**:
  - Full-time teachers averaged 51.2 hours a week, against 52.4 in 2023.
  - Only 22% agree their workload is acceptable, and 34% feel they have enough control over it.
  - Classroom teachers and middle leaders who say they spend too much time on each task:
    - general administrative work: 74%
    - recording, inputting and analysing pupil data: 53%
    - individual lesson planning: 44%
    - marking: 43%
  - [DfE wave 3 summary](https://dera.ioe.ac.uk/id/eprint/40878/1/Working_lives_of_teachers_and_leaders_wave_3_summary_report.pdf); [research report](https://assets.publishing.service.gov.uk/media/6989d70c85bc7d6ba0fbc7d7/Working_lives_of_teachers_wave_3_research_report.pdf)
- DfE wave 4 (2025): leaders averaged 55.5 hours a week, down from 56.6. The snippet also lists individual lesson planning (41%) and marking among tasks taking too much time. — [DfE wave 4 summary](https://assets.publishing.service.gov.uk/media/693bdc426a12691d48491e9b/Working_lives_of_teachers_and_leaders_wave_4_summary_report.pdf). My structured extraction of this PDF failed, so the wave 4 teacher figures are unverified.

### Inferences
- Root cause: the overflow is clerical. Data entry into an MIS or SIS, re-keying grades, writing reports, and repetitive feedback. Teaching itself is not the overflow. The same information gets typed into several systems (LMS, gradebook, parent app, report template).
- Why existing fixes fail:
  - Generic AI lesson-plan tools address planning but not data and admin, which is the top complaint at 74%.
  - School MIS systems are closed and procured centrally, so teachers can't fix them.
  - Many AI tools need copying and pasting between systems.
- Hackathon MVPs:
  1. A rubric-based feedback drafter. Upload a class set of short answers, cluster common errors, and draft per-student comments for the teacher to approve. This targets marking.
  2. A "write once, publish everywhere" tool. One weekly update becomes an LMS announcement, a parent message and a report-comment bank. This targets admin and parent communication.
  3. A spreadsheet-to-report-card comment generator.
- Constraints:
  - Student data privacy (FERPA, UK GDPR): use synthetic data in the demo.
  - The teacher must stay in the loop on grades.
  - No LMS or MIS API access within 48h; use CSV import/export.

### Gaps
- No primary figure for hours spent on **parent communication** specifically.
- No retrieved breakdown of US teachers' hours by task for 2024. RAND gives totals; TALIS gives percentages.
- No retrieved data on AI time savings for teachers (e.g., DfE or EEF trials).

## Q3. Students: finding information, admin, scattered course platforms

### Takeaway
Evidence is thinner and mostly from vendors. A 2025 Pathify survey of 1,010 US college students found:
- 57% say their institution's digital experience causes them stress.
- 60% need more than 5 minutes to find information, and 27% need 10 minutes or more.
- Nearly half have missed critical deadlines because of digital fragmentation.

### Cited Findings
- Pathify with Thrive Analytics surveyed 1,010 US college and university students in September 2025 (published 10 Dec 2025):
  - 57% say the institution's digital experience causes them stress at least "sometimes".
  - 60% take more than five minutes to find information, and 27% take 10 minutes or more.
  - Headline: "Nearly half of college students missed critical deadlines due to digital fragmentation", and a third would reconsider enrollment over the digital experience.
  - [EDUCAUSE member press release (Pathify)](https://www.educause.edu/about/corporate-participation/member-press-releases/new-survey-finds-fragmented-digital-systems-are-eroding-student-success)
  - **[Vendor]**: Pathify sells a student portal.
- EDUCAUSE runs the 2024 Students and Technology Survey, but I did not retrieve its findings. — [EDUCAUSE](https://www.educause.edu/research-and-publications/research/analytics-services/surveys/2024/educause-student-survey)

### Inferences
- Root cause: deadlines, announcements and materials are spread across the LMS (Canvas, Moodle, Blackboard), email, the SIS, department sites and per-instructor tools (Piazza, Gradescope, Google Drive). There is no unified view of deadlines, and each instructor sets up the LMS differently.
- Why existing fixes fail: institutional portals are slow to buy and to integrate. LMS calendars miss deadlines posted only in syllabi, PDFs or email.
- Hackathon MVP: a "syllabus to calendar" agent. Upload syllabi as PDFs, extract all deadlines and readings into ICS, and merge them with the Canvas calendar ICS feed (Canvas exposes one per user). Optional extra: forwarding course emails to the tool to catch ad-hoc changes.
- Constraints: LMS APIs need institution-issued tokens. ICS feeds and PDF uploads avoid that. Syllabus formats vary widely, so extraction accuracy is the main risk to demo.

### Gaps
- No non-vendor or academic source found quantifying student hours lost to admin or platform-switching.
- No UK data, such as from Jisc's digital experience insights. Not searched for lack of time.

## Q4. Customer service: hold time, cancelling subscriptions, returns, disputes

### Takeaway
Hard-to-cancel subscriptions are a documented, regulator-recognised time sink. In the US, though, the FTC's 2024 "Click-to-Cancel" rule was **vacated by the Eighth Circuit on 8 July 2025**. The FTC restarted rulemaking in March 2026, so the problem is legally unresolved. Hard primary figures on minutes or hours lost are scarce; most hold-time numbers come from vendors.

### Cited Findings
- FTC, October 2024: the final click-to-cancel rule was announced, requiring cancellation to be "as easy" as sign-up. The FTC said it would save "Americans time and money". — [FTC press release](https://www.ftc.gov/news-events/news/press-releases/2024/10/federal-trade-commission-announces-final-click-cancel-rule-making-it-easier-consumers-end-recurring); [Federal Register 89 FR, 15 Nov 2024](https://www.federalregister.gov/documents/2024/11/15/2024-25534/negative-option-rule)
  - The rule record includes consumer comments describing cancellation attempts lasting "nearly a half hour" and more. These are anecdotal comments in the record, not a measured average. — [GovInfo PDF](https://www.govinfo.gov/content/pkg/FR-2024-11-15/pdf/2024-25534.pdf)
- The Eighth Circuit vacated the whole rule on 8 July 2025, days before the 14 July compliance date, on procedural grounds (no preliminary regulatory analysis). — [Eighth Circuit opinion](https://ecf.ca8.uscourts.gov/opndir/25/07/243137P.pdf); [Latham & Watkins](https://www.lw.com/en/insights/eighth-circuit-vacates-ftc-click-to-cancel-rule-days-before-compliance-deadline); [NY AG](https://ag.ny.gov/press-release/2025/attorney-general-james-urges-new-yorkers-take-advantage-new-click-cancel-rule)
- On 13 March 2026 the FTC published a new Federal Register notice on negative-option rulemaking. — [Federal Register 2026-04952](https://www.federalregister.gov/documents/2026/03/13/2026-04952/rule-concerning-the-use-of-prenotification-negative-option-plans)
- Enforcement continues case by case:
  - Match Group paid $14M (Aug 2025).
  - Chegg paid $7.5M (Sep 2025) over allegations that cancelling was "extremely difficult".
  - The FTC took Amazon to court over Prime cancellation.
  - [Customer Experience Dive](https://www.customerexperiencedive.com/news/customers-subscribe-easy-to-cancel/760934/)
- Consumer advocates' comments to the FTC (April 2026) cite Bankrate: 34% of respondents found it difficult to cancel or turn off automatic payments for a subscription. — [NCL et al. comments](https://nclnet.org/wp-content/uploads/2026/04/Consumer-Advocates-Trio-NegOpt-Comments.pdf)
- The Hiatus survey found 62% of consumers waste money on unwanted subscriptions because they don't cancel auto-renewals. — cited in [McCants, W&M Business Law Review 2023](https://scholarship.law.wm.edu/cgi/viewcontent.cgi?article=1251&context=wmblr) **[Vendor survey, likely around 2022]**
- Chargebee (Sep 2025, n of about 1,500): more than 4 in 5 are more likely to subscribe if cancelling is easy. — [CX Dive](https://www.customerexperiencedive.com/news/customers-subscribe-easy-to-cancel/760934/) **[Vendor]**
- UK Institute of Customer Service, UKCSI July 2026: 14.8% of customers had a problem or bad experience with an organisation, up 0.4 points year on year. — [ICS LinkedIn post](https://www.linkedin.com/posts/institute-of-customer-service_customerervice-cx-ukcsi-activity-7480924759711621121-Es0C)
  - ICS also says **employees** spend on average 4.8 working days a month dealing with customer problems. This is the cost to organisations, not to consumers; do not misquote it. — [ICS](https://www.instituteofcustomerservice.com/importance-of-service/)
- Hold time:
  - A vendor report claims the average caller spends 41 minutes a month on hold. — [AnsweringServiceCare](https://answeringservicecare.com/insights/please-hold-america-the-national-hold-music-report/) **[Vendor, low confidence]**
  - Nextiva: 75% of US adults prefer callbacks to waiting on hold, and 28% have left companies over long hold times. — [Nextiva](https://www.nextiva.com/blog/consumers-prefer-callbacks-over-hold.html) **[Vendor]**
  - Forrester: 95% of US online adults would wait longer on hold if it guaranteed first-contact resolution. — [Forrester](https://www.forrester.com/report/most-us-online-adults-will-wait-longer-for-a-guaranteed-resolution-in-customer-service/RES182022)

### Inferences
- Root cause: companies deliberately add friction to exits (retention flows, phone-only cancellation, hidden links). Consumers also lack a single inventory of their recurring charges, so they don't know what to cancel. Hold queues persist because the cost of the consumer's time doesn't land on the firm.
- Why existing fixes fail:
  - Bank or fintech subscription trackers (Rocket Money) need bank linking and charge fees, and many US cancellations still need a phone call.
  - Regulation is stalled in the US after the vacatur.
  - The UK's DMCC Act subscription rules are not yet fully in force. I did not verify the timing.
- Hackathon MVP options:
  1. A "cancel kit". Paste a statement CSV or forward receipts; it detects recurring charges, then shows the direct cancel URL or steps for each, plus a pre-written cancellation or complaint letter or email citing consumer rights.
  2. A "hold-for-me" voice agent that waits in the IVR queue and calls the user back. Use a telephony API in a sandbox.
  3. A chargeback or dispute letter generator that follows the CFPB/Reg E/Reg Z dispute structure.
- Constraints:
  - The cancel-URL database must be curated by hand for the demo, about 30 top services.
  - Voice agents need Twilio and similar credits, and there are recording-consent laws.
  - Never move money; the tool only drafts.

### Gaps
- No CFPB primary statistic on time spent disputing charges was retrieved.
- Which? primary survey figures on subscriptions were not found in search; one targeted search returned only FTC results.
- No credible, non-vendor estimate of total consumer hours on hold per year.
- Returns and refunds time: not researched.

## Q5. Queues, travel, parking

### Takeaway
INRIX's widely cited parking figures are **from 2017**: US drivers spend 17 hours a year searching for parking, the UK 44 hours, and New York 107. They are still the standard reference but are old. Queueing figures, such as "37 billion hours a year in lines", come from vendor blogs. ATUS gives authoritative time-use baselines but not queue time.

### Cited Findings
- INRIX Parking Pain study **[Old, 2017]**:
  - US drivers spend an average of 17 hours a year searching for parking, costing $345 per driver in wasted time, fuel and emissions; $73B nationally.
  - New York drivers spend 107 hours a year, costing $2,243 per driver.
  - Paying for parking adds 13 more hours a year.
  - [INRIX US](https://inrix.com/press-releases/parking-pain-us/); [INRIX infographic 2017](https://inrix.com/wp-content/uploads/2017/07/INRIX_Parking_Pain_Infog_US_HR.pdf)
  - UK: 44 hours a year at £733 per driver, £23.3B in total. — [INRIX UK](https://inrix.com/press-releases/parking-pain-uk/)
  - Texas A&M TTI repeats the 17 hours a year estimate. — [TTI](https://cem.tti.tamu.edu/indicator/time-spent-searching-for-parking/)
  - An INRIX marketing page claims "more than 55 hours" a year. This conflicts with the 17 hours figure, and its basis is unclear. — [INRIX](https://www2.inrix.com/parking/SmarterParking-2/article)
- Waitwhile claims Americans spend an estimated 37 billion hours a year waiting in lines. — [Waitwhile 2024 survey](https://waitwhile.com/blog/consumer-survey-waiting-in-line-2024/) **[Vendor, low confidence]**
- BLS American Time Use Survey 2024 results were released 26 June 2025. Employed people worked 8.4 hours on an average weekday. — [FRASER/BLS](https://fraser.stlouisfed.org/title/american-time-use-survey-9621/2024-results-704447)

### Inferences
- Root cause: there is no real-time information on parking availability or queue length. Drivers circle and people arrive at peak times.
- Why existing fixes fail: sensor-based parking data is limited to some garages and cities, and availability data is fragmented across operators. Most queue tools work for businesses, not consumers, and consumers only see them where a business has adopted the tool.
- Hackathon MVP: a "best time to go" planner. Use Google Popular Times-style data, or crowd-sourced check-ins, for DMVs, post offices and clinics, plus open city parking or meter APIs where they exist (SF, Seattle). Feasible, but data access is the constraint, and impact is hard to prove in 48h.
- Assessment: this is the weakest candidate on evidence (old data) and on MVP feasibility (needs data partnerships).

### Gaps
- No post-2020 INRIX parking update found.
- TSA wait times and commuting time (ATUS or ACS mean commute) were not retrieved.
- ATUS has no specific "waiting" category figures pulled.

## Q6. Information overload, decision fatigue, household admin ("mental load")

### Takeaway
The best quantified framing is the "time tax" of paperwork. OMB estimates the federal paperwork burden on the American public at **10.5 billion hours in FY2023**, about 63% of it from Treasury/IRS. A 2024 peer-reviewed study measures household admin at about 90 minutes a month for household accounting alone. Product-comparison and decision-fatigue time was not well quantified by credible sources.

### Cited Findings
- OMB Information Collection Budget FY2023: the federal paperwork burden on the public was 10.503 billion hours, up from 10.343 billion. Treasury, mostly IRS tax forms, accounts for about 63%. The White House framed reducing this as "Tackling the Time Tax". — [OMB ICB FY2023 Appendix C](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/10/FINAL_REV_2023-ICB-Appendix-C-FY-2023-Paperwork-Burden-Accounting.pdf), via [Speakwise summary](https://speakwiseapp.com/blog/administrative-burden-statistics) **[Primary data, secondary summary]**
- "The Burden of Administrative Household Labor" (MDPI Social Sciences, 2024) measured the temporal workload of household admin:
  - Household accounting: about 90 minutes a month.
  - Recurring household services: about 10 minutes a month.
  - Government affairs and tax affairs: about 10 minutes a month each, with a typical tax session around 3 hours.
  - It also measured perceived mental workload.
  - [MDPI](https://www.mdpi.com/2076-0760/13/8/404) **[Primary, academic; small German-language sample likely; N about 100–114 per category]**
- Annie Lowrey's "The Time Tax" essay popularised the concept. — [The Atlantic, 2021](https://www.theatlantic.com/politics/archive/2021/07/how-government-learned-waste-your-time-tax/619568/)

### Inferences
- Root cause: household admin is spread across dozens of portals (utilities, insurance, benefits, school, healthcare). Deadlines and documents sit in email and paper, and no one system holds what's due, when, and which document is needed.
- Why existing fixes fail: budgeting apps track money, not tasks or documents. Government forms are not pre-filled. Password managers store logins, not obligations.
- Hackathon MVP: an "inbox to household admin" agent. It parses forwarded bills, renewal notices, school letters and benefit letters into a deadline list with the needed document attached and a drafted action, such as a reply, form pre-fill or calendar reminder. Optional extra: pre-filling one common government form, such as a change of address, from a stored profile.
- Constraints: sensitive personal data, so process locally or use synthetic demo data. Avoid entering real government IDs.

### Gaps
- No credible quantification of time spent **comparing products or reading reviews**. Not found in this pass.
- No large-sample survey of "mental load" hours (e.g., Pew or ONS) retrieved.

---

### Cross-cutting ranking (inference, for the report-writer)
Strongest evidence plus MVP feasibility, best first:

1. **Teachers' admin and marking**: large primary surveys (RAND, DfE n≈10k, OECD TALIS 2024); clear root cause; CSV-based MVP feasible.
2. **Job applications (ATS re-entry and ghosting)**: strong ghosting data; per-application time data is missing; extension MVP feasible.
3. **Subscription cancellation and customer-service friction**: strong regulatory narrative (FTC rule, vacatur, 2026 re-proposal); weak time-quantification.
4. **Student deadline fragmentation**: vendor data only, but a very demoable syllabus-to-calendar MVP.
5. **Household admin "time tax"**: authoritative OMB figure of 10.5B hours; inbox-parsing MVP.
6. **Parking and queues**: old (2017) data and hard data access; weakest.
