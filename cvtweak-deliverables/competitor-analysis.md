# CV Tweak: competitor analysis

_Prepared 11 December 2026. Every price and limit below was checked on that date and should be re-checked before quoting publicly._

**How to read this.** Numbers in square brackets, like [21], point to the Sources list at the end. "Not found" means I looked and could not find a reliable source, so I did not guess.

**One honest caveat about the research.** My research tools could not open most competitor websites directly (the network blocked them). So the facts come from search-engine snapshots of the competitors' own pages (pricing pages, help centres, tool pages) plus third-party reviews (Trustpilot, G2, Capterra, Product Hunt and review blogs). Where sources disagree, I say so. Many "review" blogs are written by rival resume companies, so I treat their opinions carefully and rely mostly on their factual claims.

**Two inconsistencies inside CV Tweak's own documents** that are worth fixing because they affect trust:
- The brief says the bigger pack is ₹299. The live code (`lib/site.ts`) and `PRODUCT.md` say **₹249 for 10**. I use ₹249 below. _Founder's call which is right._
- The brief says 40 templates. `HANDOVER.md` says 82. Use one number everywhere on the site.

---

## 1. Executive summary: the 5 things to do next

**My headline finding:** CV Tweak already beats most global competitors on the thing users hate most about them: hidden paywalls and surprise subscription renewals. It gives a free PDF and DOCX with no watermark and no sign-up, and it plans one-time packs instead of a subscription. It also has a feature no competitor I checked has: an AI coach that **interviews you** about your work and turns your answers into resume bullets. The weak spots are not the product. They are **reach** (too few pages for Google and AI assistants to find), **proof** (no reviews, testimonials or third-party listings), and **India-specific landing pages at scale**.

Ranked by expected impact on traffic and user love. Effort: S = days, M = 1 to 3 weeks, L = a month or more.

| # | Do this | Why it matters | Effort |
|---|---|---|---|
| 1 | **Launch 6 to 8 free, no-sign-up "tool" pages**: resume bullet generator, resume summary generator, Naukri resume headline generator, job-description keyword finder, resume length/word checker, and a **CGPA-to-percentage calculator** (no AI, so zero running cost). | Every global leader ranks with free tool pages (Rezi, Teal, Enhancv, Jobscan, Resume Worded, Kickresume all have them [4][17][34][69][71][63][26]). They pull in people searching for a quick fix and hand them to the builder. CV Tweak has the AI already; these are new doorways, not new engines. Keep the AI ones on a cheaper model with a daily limit so they fit the US$100/month AI cap. | M |
| 2 | **Grow resume example pages from 30 to 150+, India-first**: fresher variants by degree (B.Tech CSE, B.Com, BBA, MBA, Diploma), and "fresher resume for TCS / Infosys / Wipro"-style pages tied to the 61 companies already in the jobs section. | Resume-example-by-job pages are the single biggest page type in this category: Teal advertises 2,000+ [16], Resume.io 500+ [50], Kickresume 1,500 to 3,000+ [25], Zety one page per role [45][46]. None of them write for Indian roles, degrees or companies. Each page must be genuinely useful (real bullets, India-specific tips), or Google treats it as thin. | M to L |
| 3 | **Build the trust layer**: put the founder's real beta-user quotes on the site, add an About page (who is behind CV Tweak, Zereh Ventures), a "How our ATS score works" page, and get CV Tweak listed on Product Hunt, G2 and Capterra India, asking real users for honest reviews. Add a plain promise strip: "Free PDF and Word. No watermark. No sign-up. No subscription, no auto-renew." | Users choose resume tools on trust. Competitors with weak practices still win because they show thousands of Trustpilot reviews [43][47]. Small Indian rivals are already listed on Capterra India [107][104]. CV Tweak has zero third-party reviews today. Never invent reviews or counts. | S |
| 4 | **Make CV Tweak easy for AI assistants to cite (AEO)**: add `llms.txt` and a "CV Tweak facts" page (Rezi and Resume Worded already do this [8][9][61][62], Novoresume too [54]); publish honest comparison pages ("CV Tweak vs Zety", "vs Resume.io", "vs Canva", "vs Naukri Resume Maker"); and pitch inclusion in Indian "best resume builder" round-ups. | Studies of AI citations show ranked lists and comparison pages are what ChatGPT, Perplexity and Google AI Overviews quote most [115][116]. Rivals already write "X vs Y" and "alternative to X" pages about each other [10][11][28][19]. | S to M |
| 5 | **Make Spotlight Coach the hero, with a "Fresher mode"**: a guided 10 to 15 minute flow where the coach asks about projects, internships, CGPA, college events and certifications, then builds the first draft. Put it on the homepage as the main call to action for freshers. | The hardest moment for a fresher is the blank page ("I have nothing to write"). Competitors' AI either writes generic text from a job title (Kickresume [25]) or runs mock interviews, not resume interviews (Rezi [5]). CV Tweak's coach is the clearest product differentiator I found, and it is currently one feature among many. | M |

Also important, but not in the top 5 because they are founder decisions or depend on other work: switch on payments (premium templates currently show a lock that nobody can open, see Section 5), and add a way to save a resume across devices.

---

## 2. Comparison table

Key: **Yes** / **No** / **Partly** / **Not found** (could not verify).
"Sign-up wall" means you must create an account before you get any value.

| Product | Free PDF, no watermark | Sign-up wall | Pricing model | ATS checker | AI coach-style questioning | DOCX | India-specific |
|---|---|---|---|---|---|---|---|
| **CV Tweak** | **Yes** | **No** (no accounts; ATS checker says "no sign-up") | **One-time packs**: ₹99 for 3, ₹249 for 10 (not live yet) | **Yes**, 3 free a day | **Yes** (Spotlight Coach) | **Yes, free** | **Yes**: INR, UPI, Naukri profile optimiser, CGPA field, fresher-first layout, Indian examples |
| Rezi | Partly: 3 free PDF downloads, 1 resume [1][2] | Not found | Subscription US$29/month, or lifetime US$149 (GetApp lists US$129) [2][3] | Yes (Rezi Score) [4] | No. "AI Interview" is a mock job interview, not a resume interview [5] | Not found | No |
| Teal | Partly: free PDF reported; free AI capped (e.g. 10 bullets, 2 summaries) [15][18] | Not found | Subscription: about US$9/week, US$29/month, US$79/quarter [13] | Partly: match score; free shows top 5 keywords [15] | No | **No** [15] | No |
| Kickresume | Partly: own page says unlimited free downloads after a free account [24]; another source says free files carry branding [24b] | Yes, free account to download [24] | Subscription US$24/month or US$96/year (monthly rose from US$19 in Oct 2026) [21][22] | Yes, free overall score [27] | No: AI writer drafts from a job title [25] | Not confirmed (PDF only on free) [25] | No (free for verified students via ISIC/UNiDAYS) [23] |
| Enhancv | **No**: free resumes carry branding; free access 7 days; 12 section items [29][30] | Not found | Subscription; prices conflict (US$24.99/month to US$39/month) [32][33] | Partly: free checker page; full check is Pro [31][34] | No | Not found | No |
| Zety | **No**: free download is plain text only [44] | Build free, pay at download | 14-day trial (about US$1.95) that auto-renews to about US$25.95 every 4 weeks [40][42] | Not found | No | Paid only | No |
| Resume.io | **No**: PDF sends you to a paid plan [51] | Build free, pay at download | US$2.95 trial, then US$29.95 every 4 weeks [47] | Not found | No | Paid only [52] | No |
| Novoresume | Partly: one free one-page resume; format of free export disputed [55] | Not found (no card needed) [55] | Premium; its FAQ says not a subscription [53]; prices conflict | Not found | No | Not found | No |
| Resume Worded | n/a (mainly a resume scorer) | Not found | Subscription about US$49/month, US$99/quarter, US$229/year [59][60] | Yes; free score, full report paid [59] | No | Word/Google Docs templates [63] | No |
| Jobscan | Partly: free builder with 9 templates [72] | Yes (scans behind a login) [65] | Subscription US$49.95/month or US$89.95/quarter [65][66] | Yes, about 5 free scans a month [65] | No | Word templates [70] | No |
| FlowCV | **Yes**, unlimited, no watermark [75] | Not found | Subscription Pro (about US$5/month billed yearly reported; figures conflict) [76][78] | Not found | No | **No** [76] | No |
| Reactive Resume | **Yes**, free and open source [79][81] | Not found | Free, no paid tier [81] | Partly: optional AI analysis with your own AI key [79] | No | **Yes** [79] | No |
| Canva | Reported yes [118] | Yes (Canva account) | Freemium (Canva Pro); India price not found | No; ATS-safety widely questioned [83][85][57] | No | **No** (PDF/JPG/PNG) [83] | No (has an India "ATS resume" page [82]) |
| Careerflow | Not found | Not found | Subscription US$8.99/week to US$172.99/year [88] | Partly: keyword matching | No (AI mock interview in a higher tier) [87] | Not found | No |
| Hiration | Not found | Not found | Subscription about US$19 to US$20+/month (unverified) [94] | Yes, ATS review [94] | No | Not found | INR pricing not found [92] |
| Naukri Resume Maker | Yes: free PDF, 3 templates, 3 AI attempts in total [98] | Not found (likely Naukri login) | Free; Naukri Pro (paid) gives 100 AI attempts a day [98] | Not found | No | Not found | **Yes** (Naukri ecosystem, fresher content [100]) |
| Internshala Resume Maker | Yes, free PDF [102][103] | Yes, registration [103] | Free | Not found | No | Not found | **Yes** (students, freshers) |
| Small Indian AI tools (CV Prime, ResumeGyani, ResumeFast, ResumeOS, QuickHire) | CV Prime: 3 free clean PDFs [105] | Mixed | INR: CV Prime ₹999 lifetime with UPI [104][105]; ResumeGyani ₹199 one-time / ₹499 a month [107]; ResumeFast ₹149 one-time / ₹399 a month [108]; ResumeOS ₹299 a month [111]; QuickHire from ₹49 per PDF [109] | Mostly yes (claimed) | No | Mixed | Yes (INR) |

**What the table says in one line:** only CV Tweak combines free PDF + free DOCX + no sign-up + one-time pricing + an AI coach that asks questions. The free-and-generous tools (FlowCV, Reactive Resume) have no India focus and weaker AI. The India tools are small, mostly new, and mostly copy the global "builder + ATS score" pattern.

---

## 3. How the top competitors get traffic

"SEO" means showing up in Google results. These are the page types that work in this category, with real URL patterns. **Bold = CV Tweak lacks it.**

| Page type | Who does it (example URL pattern) | CV Tweak today |
|---|---|---|
| **Resume examples by job title, at scale** | Zety `zety.com/blog/{role}-resume-example` [46]; Resume.io `resume.io/resume-examples/{category}` (500+) [50]; Teal `tealhq.com/resume-examples` (2,000+) [16]; Rezi `rezi.ai/resume-examples/{role}` [12]; Enhancv `enhancv.com/resume-examples` [39]; Jobscan `jobscan.co/resume-examples/{field}` [73] | Has it, but only **30** pages. Gap is scale and India variants (degree, fresher, company). |
| **Free single-purpose tool pages** | Rezi `rezi.ai/tools/resume-bullet-point-generator` [4]; Teal `tealhq.com/tool/resume-reviewer`, `/tool/resume-fixer` [17]; Enhancv `enhancv.com/resources/resume-checker`, `/resume-scanner`, `/resume-critique` [34][35]; Jobscan `jobscan.co/lp/ats-resume-scanner`, `jobscan.co/tools` [69][71]; Resume Worded free headline and summary generators [63]; Kickresume `kickresume.com/en/resume-tools` [26] | Has the ATS checker, LinkedIn/Naukri optimiser and interview prep. **Lacks bullet, summary and headline generators, a JD keyword finder, and any calculator.** |
| **Template gallery with one page per template or style** | Jobscan `jobscan.co/resume-templates/ats-templates` [70]; Kickresume `kickresume.com/en/templates/resume/free` [24]; Teal `tealhq.com/resume-templates` [16] | One gallery page only (`/resume-templates`). **No page per template or per style** ("simple resume format", "resume format for freshers PDF", "one page resume"). |
| **"X vs Y" and "alternative to X" pages** | Rezi `rezi.ai/rezi-vs-teal`, `/rezi-vs-jobscan` [10][11]; Kickresume `kickresume.com/en/help-center/alternative-to-teal/` [28] | **None.** |
| **Reviews of rival products** | Teal `tealhq.com/post/zety-review`, `/post/rezi-review` [19][7]; Enhancv `enhancv.com/blog/resume-io-review/`, `/blog/canva-resume-builder-review/` [51][83] | **None.** (Only do this honestly and fairly.) |
| **Long-form advice blog** | Every leader; Naukri runs a large fresher "career guidance" section `naukri.com/campus/career-guidance/...` [100]; Internshala blog [103] | Has 11 posts. Good topics, small volume. |
| **AI-assistant fact pages** | `rezi.ai/llms.txt`, `rezi.ai/ai-llm-info` [8][9]; `resumeworded.com/llms.txt`, `resumeworded.com/llm-info` [61][62]; `novoresume.com/llms.txt` [54] | **None.** |
| **Self-published "best resume builders in India" round-ups** | cv-prime.in, resumegyani.in, myjobb.ai, hirend.in, jobrise.io each publish one ranking themselves [105][114][113][110][86] | **None**, and CV Tweak is not mentioned in the ones I found. |
| Country sub-sites in English | Zety `zety.com/UK/...`, `zety.com/au/...` [45]; Enhancv `enhancv.com/uk/...` | Not needed: CV Tweak is India-only by design. |

**Not sourced, so not claimed:** I could not find reliable traffic numbers for any competitor. Ignore any blog that quotes them without a source.

**What CV Tweak should copy first** (in order): free tool pages, India example pages at scale, comparison pages, per-template pages, `llms.txt`. Skip cover-letter pages entirely (founder's rule), even though every global competitor uses them as a traffic source.

---

## 4. What users hate about competitors, and how CV Tweak turns it into a selling point

| What users hate | Evidence | CV Tweak's answer (only claim what is true) |
|---|---|---|
| **"Free" builder that charges at the download step** | Trustpilot reviews of ResumeBuild describe being charged only at PDF download [117]; Resume.io reviewers say "free" templates need payment to download [48][51]; Zety's free export is plain text [44]; a guide lists "download paywall", "watermark" and "text-only export" as the standard tricks [118] | Headline it: "Free PDF and Word download. No watermark. No card." This is already true. Put it above the fold on every tool and example page. |
| **Cheap trial that silently becomes a monthly subscription** | Zety's own help centre: the 14-day trial auto-renews into a 4-week paid plan [40]; Resume.io: US$2.95 trial then US$29.95 every 4 weeks, with complaints from people who did not realise [47][48][49]; Jobscan reviewers report being charged after cancelling [68]; Enhancv reviewers report renewal charges without notice [36] | "One-time UPI payment. No subscription. Nothing renews." Make this a visible promise on the pricing page and at checkout. _Pricing wording is the founder's call._ |
| **Hard to cancel, refunds refused** | Resume.io: refunds refused citing policy [49][48]; Jobscan: "cancelled 3 times, still charged" [68] | With one-time packs there is nothing to cancel. Publish a short, human refund rule (the refund-policy page exists; link it from pricing). |
| **AI writes generic or inaccurate text** | Rezi users say AI content is "not always accurate" [7]; a Hiration review warns AI text can sound generic [95]; Teal's AI writing called underdeveloped [20] | CV Tweak's AI never invents facts and marks missing numbers as [X%] for the user to fill (stated on the homepage FAQ). Spotlight Coach writes only from the user's own answers. Show a before/after example on the homepage. |
| **Pretty templates that fail ATS** | Canva resumes widely criticised for ATS parsing [83][85][57] | "Every template is text-based and ATS-readable" plus a free ATS check. Show a sample parse ("this is what the ATS reads"). |
| **Free tier is too small to be useful** | Careerflow's free plan called "extremely limited" on Capterra [91]; Enhancv free is 7 days and 12 items [29][30]; Resume Worded free report hides most issues [59] | 3 free ATS checks every day, free builder, free DOCX. Say "free forever" only if the founder commits to it. |
| **Bugs and lost work** | Careerflow users report bugs and lost progress [91]; Enhancv "occasional software bugs" [38] | Risk for CV Tweak too: resumes live only in the browser. Clearing the browser or switching phone to laptop loses them. Fix before claiming reliability (see Section 5). |
| **US prices in dollars, cards only** | Global tools price in USD (see table); an Indian review site calls US tools "prohibitive" for freshers [110] | ₹99 by UPI. This is the strongest India-specific advantage. |

---

## 5. Gaps in CV Tweak

### Product
- **Premium templates are a dead end today.** The builder locks premium templates at download and sends users to pricing, but payments are not live ("Payments opening soon"). A user can build their whole resume in a premium template and then be unable to download it. Fix: until payments go live, either make premium templates free or mark them "coming soon" before the user starts. _Founder's call: touches pricing._
- **No save across devices.** Everything is in browser local storage. A student who starts on a phone and finishes on a college laptop starts over. Lightweight sign-in to save (Google, after the user has seen value, not before) or an "email me my resume file" option would fix this.
- **Accounts: documents disagree.** `PRODUCT.md` says sign-in is required before using tools; `HANDOVER.md` and the live site say no accounts. Recommendation: **keep "no sign-up before value"**. It is a real advantage over Kickresume, Jobscan and Internshala, which ask for an account first [24][65][103]. Ask for sign-in only to save or to pay.
- **AI cost ceiling.** At about US$0.08 per AI action and a US$100/month cap, roughly 1,000 to 1,500 AI actions a month. New free AI tool pages could use that up fast. Put free tools on a cheaper model with per-day limits.
- **Chrome extension not published.** It is built but not on the Chrome Web Store (founder action, US$5).

### UX
- **No guided "fresher" path.** The homepage lists many tools. A fresher needs one obvious path: "Start with the coach, get a draft, check ATS, download."
- **Template count unclear** (40 vs 82 in different documents). Pick one number.
- **No sample ATS report on the ATS page** before the user uploads, to show what they will get (worth checking; I did not see one in the code).

### Trust
- **No testimonials or reviews anywhere.** `PRODUCT.md` says beta quotes exist and the founder will supply them. This is the cheapest trust win available.
- **No About page** (no `/about` route). Who built this and why matters for a product that handles CVs.
- **No third-party listings**: not on Product Hunt, G2, Capterra India or Trustpilot as far as I found. Rivals such as ResumeGyani and CV Prime are already on Capterra and review directories [107][104].
- **Privacy is a hidden strength.** The privacy page says resumes stay in the browser and AI requests are not stored. Few competitors can say this. Surface it on the homepage in one line.

### SEO (Google)
- **No free bullet, summary or headline generator pages.**
- **No CGPA-to-percentage calculator** or other zero-cost utility page.
- **No JD keyword-finder page** (the ATS checker does it inside; it has no page of its own).
- **No page per template or per format** ("resume format for freshers PDF", "simple resume format", "one page resume format").
- **Only 30 example pages**; no degree-based fresher pages; no company-based pages.
- **No comparison or "alternative to" pages.**
- **Blog is small** (11 posts). Next topics are already listed in `docs/SEO_KEYWORDS.md`.
- Before building any of the above, connect **Google Search Console** and check real search volumes in Keyword Planner (the SEO plan already says this). I have not invented any volumes here.

### AEO (being cited by ChatGPT, Perplexity, Google AI Overviews)
- **No `llms.txt` and no "facts about CV Tweak" page.** Rezi, Resume Worded and Novoresume have them [8][9][61][62][54].
- **Not mentioned in any "best resume builder India" list I found.** AI assistants lean on ranked lists and comparison pages when they answer "which tool should I use" [115][116].
- **FAQ markup is partial.** Home, blog, jobs, job tracker and the ATS page have FAQs; check every tool and example page has a short FAQ with clear one-sentence answers, because AI assistants quote those.
- **No original data.** If CV Tweak publishes real, anonymised aggregate findings (for example, "the most common missing section in fresher resumes we checked"), that is the kind of fact AI assistants cite. Only publish numbers measured from real usage.

---

## 6. Solving the user's problem better: the job-seeker journey in India

### Fresher (final year or recent graduate)

| Step | What they do today | Pain | Where CV Tweak can be clearly best |
|---|---|---|---|
| 1. "I need a resume" (placement drive, Naukri, internship) | Google "resume format for freshers", copy a Word file, or use Canva | Blank page; Canva templates may not pass ATS [83] | Coach-led **Fresher mode**: asks about projects, internships, CGPA, events, certifications and writes the draft. Nobody else does this. |
| 2. Fill education | Unsure of CGPA vs percentage, order of sections | Companies ask for percentage | CGPA field exists; add a **CGPA-to-percentage tool** and a tip that education goes first for freshers (already automatic). |
| 3. Make it ATS-safe | Guess, or pay for a checker | Global checkers are paid or capped (Jobscan 5 a month [65]) | 3 free checks a day, no sign-up. |
| 4. Download | Hit a paywall or watermark on global tools | Frustration, abandons | Free PDF and Word, no watermark. |
| 5. Naukri / LinkedIn profile | Writes a headline from scratch | Naukri resume headline and profile summary matter for recruiter search | Profile optimiser exists. Add a free **Naukri resume headline generator** page as the entry point. |
| 6. Apply and interview | Mass applications; "tell me about yourself" panic | No tracking, no prep | Job tracker, interview prep from JD, blog posts on HR questions already exist. Link them as next steps after download. |

### 1 to 5 years' experience (job switch)

| Step | Pain | Where CV Tweak can be best |
|---|---|---|
| Import old resume | Re-typing everything | Import from PDF/Word exists. Make it the first button for this group. |
| Turn duties into achievements | "Managed X" bullets with no numbers | Rewrite with [X%] placeholders and the coach's questions ("how many, how much, how fast?"). This is exactly where generic AI tools are criticised [7][95]. |
| Tailor for each job | Takes hours per application | Versions per job + JD keyword match. A one-time ₹99 pack fits a 2-to-3-week job hunt better than a US$29 monthly plan. _Pricing is the founder's call._ |
| Notice period, CTC questions, interviews | Not covered by resume tools | Interview prep from JD; blog posts. (Keep scope lean; no new product here.) |

**Where CV Tweak can be clearly the best in India:** the first draft for freshers (coach), honest AI that never invents, genuinely free download, ₹ by UPI, and Naukri-aware help. Lead every page with these.

---

## 7. Recommended 30/60/90-day roadmap

### Days 1 to 30: trust and quick wins (mostly S)
1. Connect Google Search Console; pull real keyword volumes for the pages below.
2. Add the founder's real beta-user quotes and an About page.
3. Add `llms.txt` and a "CV Tweak facts" page (what it does, what is free, prices, privacy, company).
4. Add the promise strip ("Free PDF and Word. No watermark. No sign-up. No subscription.") to home, pricing, builder and ATS pages.
5. Fix the premium-template dead end while payments are off. _Founder's call._
6. Publish the Chrome extension (founder action).
7. Ship the first 3 free tool pages: **CGPA-to-percentage calculator** (no AI cost), **Naukri resume headline generator**, **resume bullet generator** (cheap model, daily limit).
8. List CV Tweak on Product Hunt, G2 and Capterra India; invite real users to review.

### Days 31 to 60: traffic engine (M)
1. Three more tool pages: summary generator, JD keyword finder, resume length/word checker.
2. Resume examples from 30 to about 80: fresher pages by degree first, then the most-searched roles from Search Console.
3. Per-format template pages: "resume format for freshers", "simple resume format", "one page resume".
4. Four honest comparison pages: vs Zety, vs Resume.io, vs Canva, vs Naukri Resume Maker. Facts only, with dates and sources.
5. Launch **Fresher mode** (coach-first flow) and make it the homepage call to action for students.
6. Switch on payments if the founder decides to (UPI pay links; no Razorpay). _Founder's call._

### Days 61 to 90: scale and defend (M to L)
1. Examples to 150+, including "fresher resume for {company}" pages linked to the 61 companies in Jobs.
2. Save-across-devices (sign-in to save, never before value).
3. Publish one original, real-data insight page from anonymised ATS checks (only with genuine numbers).
4. Outreach: ask Indian career bloggers, college placement cells and "best resume builder India" list authors to review CV Tweak.
5. Review Search Console and analytics: double down on the page types that rank; prune pages that get no impressions.
6. Track: organic visits, tool-page to builder conversion, downloads, coach sessions completed, reviews collected.

**Respecting the founder's rules throughout:** no cover letters, no Hindi or other languages, no Razorpay, no fake reviews or invented statistics, and every pricing decision is the founder's call.

---

## Sources

All accessed 11 December 2026. Many vendor pages were seen through search-engine snapshots because direct access was blocked.

**Rezi**
1. https://www.rezi.ai/rezi-docs/subscription-plans
2. https://techyorker.com/products/rezi/
3. https://www.getapp.com/all-software/a/rezi-1/
4. https://www.rezi.ai/tools/resume-bullet-point-generator
5. https://www.rezi.ai/tools/ai-interview-practice and https://intercom.help/rezihelp/en/articles/12128484-ai-interview
6. https://dev.to/nitinfab/reziai-review-worth-the-hype-or-just-another-ai-resume-builder-198a
7. https://tealhq.com/post/rezi-review
8. https://rezi.ai/llms.txt
9. https://www.rezi.ai/ai-llm-info
10. https://www.rezi.ai/rezi-vs-teal
11. https://www.rezi.ai/rezi-vs-jobscan
12. https://www.rezi.ai/resume-examples/logistics-coordinator

**Teal**
13. https://resumegenius.com/reviews/teal-resume-builder-reviews
14. https://www.g2.com/products/teal-resume-builder/pricing
15. https://frontdeskreview.com/software/resume-builders/teal.md and https://hackceleration.com/labs/free/ai-resume-builder
16. https://tealhq.com/resume-examples and https://www.tealhq.com/resume-templates
17. https://www.tealhq.com/tool/resume-reviewer and https://www.tealhq.com/tool/resume-fixer
18. https://www.tealhq.com/free
19. https://tealhq.com/post/zety-review
20. https://www.resumecoach.com/reviews/tealhq-resume-builder-review/

**Kickresume**
21. https://kickresume.com/en/pricing/
22. https://toolradar.com/tools/kickresume/pricing
23. https://intercom.help/kickresume/en/articles/3549088-is-kickresume-free
24. https://kickresume.com/en/templates/resume/free
24b. https://pitchmeai.com/blog/kickresume-free-tier-features
25. https://geekflare.com/ai/kickresume-review/
26. https://www.kickresume.com/en/resume-tools/
27. https://kickresume.com/en/help-center/best-ats-resume-checkers/
28. https://www.kickresume.com/en/help-center/alternative-to-teal/

**Enhancv**
29. https://help.enhancv.com/en/articles/1208865-what-is-included-in-the-free-version
30. https://help.enhancv.com/en/articles/1208865-what-is-included-in-the-trial
31. https://help.enhancv.com/other/why-upgrade-to-pro
32. https://academy.techpresso.co/reviews/is-enhancv-worth-it
33. https://resumehog.com/blog/posts/enhancv-review-late-2026-the-7-day-free-plan-pricing-and-ats-risks.html
34. https://enhancv.com/resources/resume-checker/
35. https://enhancv.com/resources/resume-scanner and https://enhancv.com/resources/resume-critique
36. https://www.reviews.io/company-reviews/store/enhancv-com/dE
37. https://uk.trustpilot.com/review/enhancv.com
38. https://www.saasworthy.com/product/enhancv/reviews
39. https://www.enhancv.com/resume-examples

**Zety**
40. https://zety.com/help-center/billing
41. https://tealhq.com/post/zety-review
42. https://pitchmeai.com/blog/zety-pricing-plans
43. https://www.trustpilot.com/review/zety.com?page=7
44. https://resufit.com/blog/zety-review-pricing-is-it-worth-it/index.md
45. https://zety.com/blog/resume-examples
46. https://zety.com/blog/product-manager-resume-example

**Resume.io**
47. https://pitchmeai.com/blog/is-resume-io-legit-or-scam
48. https://www.trustpilot.com/review/resume.io?page=6
49. https://www.producthunt.com/products/resume-io/reviews
50. https://resume.io/resume-examples
51. https://enhancv.com/blog/resume-io-review/
52. https://www.livecareer.com/resources/product-reviews/resume-io-reviews

**Novoresume**
53. https://novoresume.com/pricing
54. https://novoresume.com/llms.txt
55. https://bestjobsearchapps.com/articles/en/novoresume-free-vs-paid-features-2026-guide
56. https://www.livecareer.com/resources/product-reviews/novoresume-reviews
57. https://novoresume.com/career-blog/are-canva-resumes-ats-friendly

**Resume Worded**
58. https://resumeworded.com/get-pro.php
59. https://www.tealhq.com/post/resume-worded-review
60. https://pitchmeai.com/blog/resume-worded-pricing-premium-worth-it
61. https://resumeworded.com/llms.txt
62. https://resumeworded.com/llm-info
63. https://resumeworded.com/
64. https://www.trustpilot.com/review/resumeworded.com?page=3

**Jobscan**
65. https://resumegenius.com/faq/is-jobscan-free
66. https://pitchmeai.com/blog/jobscan-pricing-plans
67. https://jobscan.co/video-jobscan-premium
68. https://uk.trustpilot.com/review/jobscan.co?page=7
69. https://www.jobscan.co/lp/ats-resume-scanner
70. https://www.jobscan.co/resume-templates/ats-templates
71. https://www.jobscan.co/tools
72. https://jobscan.co/resume-builder
73. https://www.jobscan.co/resume-examples/legal
74. https://blog.loopcv.pro/jobscan-review/

**FlowCV**
75. https://flowcv.com/pricing
76. https://www.mobileappdaily.com/product-review/flowcv
77. https://www.producthunt.com/products/flowcv/reviews?page=2
78. https://dupple.com/learn/best-free-ai-resume-builders

**Reactive Resume**
79. https://docs.rxresu.me/
80. https://github.com/AmruthPillai/Reactive-Resume
81. https://rxresu.me

**Canva**
82. https://www.canva.com/hi_in/banaye/ats-resume/
83. https://enhancv.com/blog/canva-resume-builder-review/
84. https://resume.io/blog/canva-resume-templates-review
85. https://indeedflex.com/career-hub/guides/canva-resume-builder-ats
86. https://jobrise.io/en/blog/best-free-resume-builders-india-2026/

**Careerflow**
87. https://www.careerflow.ai/pricing-page
88. https://www.capterra.com/p/10015230/Careerflow-ai/pricing/
89. https://www.careerflow.ai/faq
90. https://help.careerflow.ai/en/articles/10605570-free-vs-premium-access
91. https://www.capterra.com/p/10015230/Careerflow-ai/

**Hiration**
92. https://hiration.com/pricing
93. https://www.g2.com/products/hiration-online-resume-builder/pricing
94. https://www.loopcv.pro/directory/hiration/
95. https://scale.jobs/blog/hiration-review-is-it-worth-it
96. https://g2.com/products/hiration-online-resume-builder/reviews
97. https://au.trustpilot.com/review/hiration.com

**Naukri Resume Maker and Internshala**
98. https://www.naukri.com/resume-maker
99. https://www.tribuneindia.com/news/business/naukri-launches-ai-powered-resume-maker-to-help-job-seekers-build-professional-recruiter-ready-cvs-effortlessly
100. https://naukri.com/campus/career-guidance/online-resume-maker-for-freshers
101. https://resume.naukri.com/frequently-asked-questions-faq/category/online-resume-builder
102. https://internshala.com/resume-maker
103. https://internshala.com/blog/internshala-resume-maker-guide/

**Indian AI resume tools**
104. https://www.itechguides.com/products/cv-prime/
105. https://www.cv-prime.in/best-resume-builders-india
106. https://resumegyani.in/pricing
107. https://www.capterra.com/p/10041312/ResumeGyani/
108. https://resumefast.in/blog/best-free-resume-builder-freshers-india-2026
109. https://www.quickhireai.in/
110. https://hirend.in/best-ai-resume-tools
111. https://www.producthunt.com/p/resumeos
112. https://www.workindia.in/resume-builder/
113. https://myjobb.ai/blog/best-resume-builders-india-2026
114. https://resumegyani.in/best-ai-resume-builder-india

**AI search (AEO) and general**
115. https://searchengineland.com/ai-search-loves-listicles-what-25000-urls-reveal-about-citations-477682
116. https://learn.g2.com/winning-the-zero-click-serp-a-playbook-for-securing-citations-in-ai-overviews
117. https://au.trustpilot.com/review/resumebuild.com
118. https://resufit-site.pages.dev/blog/actually-free-resume-builders-no-hidden-paywalls/ and https://resumevera.com/blogs/why-free-resume-builders-charge-download

**CV Tweak (read-only, from the code in /home/user/app1)**
- `PRODUCT.md`, `HANDOVER.md`, `docs/SEO_KEYWORDS.md`, `lib/site.ts` (prices and free limits), `app/sitemap.ts` (page list), `app/privacy/page.tsx`, `components/Builder.tsx` (free DOCX, premium-template lock), `app/page.tsx` and `app/ats-score-checker/page.tsx` (no-watermark and no-sign-up claims).
