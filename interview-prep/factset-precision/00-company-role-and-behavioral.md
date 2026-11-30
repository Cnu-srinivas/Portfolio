# 00 — Company, Role and Behavioral Prep

**Role:** Python AI/ML Engineer – GenAI & LLM Systems (JD title says "Junior", overview says "Senior"; 4 years experience; full-time)
**Employer of record:** Precision Technologies Corp (vendor / IT services)
**End client:** FactSet Research Systems
**Candidate:** Srinivas Dharavath
**Research date:** 23 November 2026. Every company fact below has a source link and a date. Anything I could not confirm is marked **[UNVERIFIED]**.

> How to use this file: read sections 1–7 once to understand the companies, the vocabulary and the setup. Practise sections 8–10 out loud. Skim sections 11–14 the day before.
>
> Rule used throughout: no invented numbers about your work. Where a number would make an answer stronger, you will see a placeholder like `[your number: e.g. p95 latency]`. Fill it in only with a number you can defend. The few numbers that *do* appear (for example ~70% less manual effort on the ticket system, 600 HRMS users) come straight from your own portfolio. Be ready to explain how each one was measured.

---

## Table of Contents

1. [Quick facts: FactSet, Precision, Arionix](#1-quick-facts-factset-precision-arionix) (includes 1.4 Arionix in plain words)
2. [Glossary of business and industry terms](#2-glossary-of-business-and-industry-terms)
3. [FactSet's products and AI initiatives, explained](#3-factsets-products-and-ai-initiatives-explained)
4. [FactSet's AI story, 2024–2026 (timeline)](#4-factsets-ai-story-20242026-timeline)
5. [What FactSet probably wants this role for](#5-what-factset-probably-wants-this-role-for)
6. [How the vendor/client setup works, and the likely interview rounds](#6-how-the-vendorclient-setup-works-and-the-likely-interview-rounds)
7. [The Junior vs Senior title, and the 4-year requirement](#7-the-junior-vs-senior-title-and-the-4-year-requirement)
8. ["Tell me about yourself": 60-second and 2-minute versions](#8-tell-me-about-yourself)
9. [Project deep-dive stories (STAR)](#9-project-deep-dive-stories-star)
10. [Behavioral, HR and manager questions with model answers](#10-behavioral-hr-and-manager-questions-with-model-answers)
11. ["What do you know about us?" questions](#11-what-do-you-know-about-us-questions)
12. [Smart questions to ask the interviewer](#12-smart-questions-to-ask-the-interviewer)
13. [Red flags and gotchas](#13-red-flags-and-gotchas)
14. [Day-before checklist](#14-day-before-checklist)
15. [Sources](#15-sources)

---

## 1. Quick facts: FactSet, Precision, Arionix

### 1.1 FactSet (the end client)

| Item | Fact | Source |
|---|---|---|
| What it does | Financial data, analytics and software for investment professionals: buy-side (asset managers, hedge funds), sell-side/dealmakers (investment banks), wealth managers, corporates, and partners. | FactSet IR boilerplate in FY2026 Q4 release (30 Sep 2026) |
| Founded / HQ | Founded 1978; headquartered in Norwalk, Connecticut. Listed as FDS (NYSE and Nasdaq). | Widely reported; Hartford Business coverage refers to "Norwalk financial data provider" |
| Size | More than **9,200 clients** and **260,000+ individual users**. | FY2026 Q4 earnings release, 30 Sep 2026 |
| Retention | Annual ASV retention **above 95%**. LinkedIn page: "95% of asset managers who use FactSet continue to use FactSet, year after year". | Q4 FY2026 release; FactSet LinkedIn |
| Offices | LinkedIn says 60+ offices in 23 countries. Other FactSet pages give smaller numbers (35 offices / 20 countries; 43 offices). **Use "60+ offices in 23 countries" only as "according to your LinkedIn page"**. | FactSet LinkedIn; go.factset.com/careers/our-regions |
| Headcount | About 12,444 at 31 Aug 2026, down ~2.8% from ~12,800 (third-party summary of the 10-K). FactSet recorded **$46.2M restructuring and severance** costs in FY2026. | Stratrix summary of 10-K; Hartford Business Journal |
| Fiscal year | Ends **31 August**. FY2026 = Sep 2025 – Aug 2026. FY2027 started 1 Sep 2026. | FY2026 10-K (period ending 2026-08-31) |
| FY2026 revenue | **$2,476.3M**, up 6.7% (organic 6.7%). Q4 revenue $634.7M, up 6.3%. | FY2026 Q4 earnings release (SEC 8-K), 30 Sep 2026 |
| Organic ASV | **$2,568.2M**, up **7.0%** ($168.2M) year on year. | Same |
| Margins / EPS | FY2026 adjusted operating margin 34.5% (GAAP 28.3%); adjusted EPS $18.01. | Same |
| AI revenue signal | "AI solutions ASV added in fiscal 2026 more than doubled year over year." On the Q4 call the CFO said more than 10% of Q4 organic ASV came from new AI-enabled offerings ("AI SKUs"). | Q4 release; Q4 FY2026 earnings call transcript |
| FY2027 guidance | Revenue $2.600–2.625B; organic ASV growth 5.0–6.5%. | Q4 release |
| Medium-term targets | Investor Day, 10 Nov 2026 (New York): organic revenue CAGR ~6% and adjusted operating margin ≥36% by FY2029. | GlobeNewswire, 10 Nov 2026 |
| CEO | **Sanoke Viswanathan**, CEO since 8 Sep 2025 (succeeded Phil Snow). About 15 years at JPMorgan Chase before FactSet. | FactSet IR; CEO succession release |
| Chief AI Officer | **Kate Stepp**, effective 2 Mar 2026 (a new role). She was CTO from Sep 2022 and joined FactSet in 2008 as a software engineer. | FactSet 8-K, 4 Mar 2026; WatersTechnology, 13 May 2026 |
| CTO | **Bob Stolte**, effective 2 Mar 2026. Leads global technology: engineering, platform, cybersecurity. | Same 8-K |
| CFO | **Joshua (Josh) Warren**, from 13 Apr 2026 (replaced Helen Shan). | FactSet IR, CFO transition release |
| Chief People & Workforce Transformation Officer | Di Hirji (July 2026). | FactSet IR |
| Recent acquisitions | **BCC Group International** (German real-time market data software, announced ~22–23 Sep 2026; value not disclosed). **LiquidityBook** (buy-side/sell-side trading tech, $246.5M cash, closed 7 Feb 2025). **Irwin** (investor-relations software, announced 2024). Also **LogoIntern** and **TableTop Data** (pitch-deck workflow tools). | Finviz/The TRADE (BCC); TipRanks (LiquidityBook); StreetInsider (Irwin, LogoIntern) |
| Main products | **FactSet Workstation** (desktop/web terminal), **data feeds** (Standard DataFeeds, cloud delivery to Snowflake / Databricks / S3 / Redshift / Azure), **APIs** (Developer Portal; Python SDKs on PyPI under `fds.sdk.*`), **portfolio analytics** (Portfolio Analysis, attribution, risk), **trading/OMS** (via LiquidityBook), **real-time market data** (plus BCC), wealth and banking workflow tools. | FactSet APIs brochure; PyPI; FactSet job posts |
| Tech stack signals | Job posts mention **Python, SQL, AWS (S3, Glue, Step Functions, DMS, Redshift), Terraform, Snowflake, Databricks, Go, C++, Linux**. One team is migrating from Perl to Python. A UK posting asks for LLM/AI solution experience plus Databricks notebooks. On the Q4 call the CEO said FactSet moved **from a single cloud provider to multi-cloud**; Google Cloud was added in June 2026. | foundit / bayt / builtin job posts; Q4 call; Google Cloud release |
| Culture (what employees say) | Collaborative, good learning, good work-life balance; common complaints are pay below market and slow promotions; a 2026 review mentions "a major overhaul" and uncertainty. FactSet's careers pages talk about "going above and beyond for our clients and each other". Official value names: **[UNVERIFIED]** (the values brochure PDF could not be read). | Indeed, Glassdoor reviews; FactSet careers pages |

### 1.2 Precision Technologies Corp (your employer, the vendor)

| Item | Fact | Source |
|---|---|---|
| What it is | IT services and staffing firm. Its website now calls itself an **"AI-first transformation partner"** (engineering plus delivery leadership to put AI into production). | precisiontechcorp.com (fetched 23 Nov 2026) |
| Since / HQ | "Since 2010". Offices: **Monmouth Junction, NJ** (1100 Cornwall Road, Princeton Park Corporate Center); **Southlake (Dallas), TX**; **Hyderabad, India**. | precisiontechcorp.com; Built In |
| Leadership | **Deepali Khadakban, Founder & CEO**. | Crunchbase; Built In |
| Size | ~300–370 employees (third-party estimates differ: Built In says 298, others say 372; Welcome to the Jungle says 201–500). | Built In; Welcome to the Jungle |
| Ownership | Women- and minority-owned (WBENC, NMSDC, NJ MWBE certified). | precisiontechcorp.com; Built In |
| Awards (self-reported) | Inc. 5000 (4x), Deloitte Technology Fast 500 (3x), Best of Staffing – Client Satisfaction (1x), USPAACC Fast 100 (2020, 2023). I could not find the Inc. 5000 listing on a third-party page: **[UNVERIFIED independently]**. | precisiontechcorp.com; USPAACC |
| Services | AI Services and Digital Services; practices in Agile Transformation, PMO, Automation, Application Development, BI & Analytics, Salesforce (Salesforce partner), niche staffing. | precisiontechcorp.com; Built In |
| Industries | BFSI, Retail & E-commerce, Healthcare, Manufacturing (website); older listings also mention telecom, logistics, fintech. | precisiontechcorp.com; Built In |
| Named clients | **FactSet**, 7-Eleven, Carelon, Anthem, Bank of America, Oracle, Pacific Life, Lantern ("40+ enterprise clients"). Older listings mention AT&T and Verizon Wireless. | precisiontechcorp.com; Built In |
| Other | Runs "training and placement" programs (for example Python/Django tracks with 6–8 weeks of training). Has posted AI roles such as "AI Platform Engineer" and "AI SME/Architect". | Built In job listings; career.com |

### 1.3 Arionix (Precision's new AI entity)

| Item | Fact | Source |
|---|---|---|
| What it is | "Enterprise context intelligence platform". Tagline: **"One context layer for every agent in your enterprise."** | arionix.ai / arionix.com (fetched 23 Nov 2026) |
| Problem it names | Silos (each agent sees a slice), IP exposure ("every prompt carries your processes, rules and decision logic to a model you don't own"), token cost growing with usage rather than value, agents acting outside guardrails. | arionix.ai |
| How it works | Read-only **connectors and event feeds** (Jira, Git, CI/CD, ITSM, monitoring, wikis, data platforms) → a **context graph** that links a story, its code, tests and release into one trace → small, cited, permission-scoped, PII-stripped **context bundles** per task → an **act-and-learn loop** (works with any LLM or SLM; write-backs need human approval; outcomes update the graph). | arionix.ai / arionix.com |
| Layers | Six "intelligence layers"; **Procedure** and **Engineering** are the pilot starting points; Function, Operational, Decision Systems and Memory come later. | arionix.com |
| Deployment | Runs in the customer's VPC, on-prem, or air-gapped Kubernetes; uses the customer's IdP, keys and SIEM; "nothing listens on the public internet". | arionix.com |
| Company | HQ Monmouth Junction (same town as Precision); 11–50 employees; ~17 people listed (AI 5, software 3, QA 2). No named leaders, customers or case studies. | theorg.com/org/arionix |
| Link to Precision | The websites **do not mention Precision**. The link comes from the JD/recruiter and the shared HQ town. **[UNVERIFIED publicly]**. | — |

### 1.4 Arionix in plain words

**The problem in one sentence:** a big company now has many AI tools (a coding copilot, a testing agent, a security scanner, an observability assistant), and each one sees only its own slice: the copilot sees code, the observability tool sees logs, nobody sees the requirement. So each tool gives half-informed answers.

**"Connected Context layer": what it means**
- *Context* = the background facts an AI needs to do a task well: what the requirement was, which code changed, which tests ran, what broke.
- *Connected* = those facts are **linked** to each other, not just stored side by side. The Jira ticket is linked to the commits that implemented it, which are linked to the build, the deploy and the log errors that followed.
- *Layer* = it sits **between** the company's systems and its AI agents. Agents ask the layer for context instead of each one integrating with Jira, Git, Jenkins and Splunk separately.
- Analogy: instead of every new employee asking ten teams for background, there is one well-organised colleague who knows how everything connects and gives each person only what they need and are allowed to see.

**"Inside the enterprise perimeter": what it means**
- The software runs **in the customer's own network**: their cloud account (VPC), their data centre, or even a machine with no internet (air-gapped). It uses the customer's login system (IdP), encryption keys and security logging (SIEM).
- Why it matters: Jira tickets, source code and logs contain trade secrets and personal data. Banks and similar firms will not send them to a vendor's cloud. Arionix also says only small, task-scoped prompts go to a model, and PII is removed in both directions.

**"Connective Enterprise Intelligence": what it means**
- The intelligence comes from the **connections** between systems, not from any single system. A log error alone says "something broke". Connected to the deploy, the commit, the ticket and the requirement, it says "*this* change, made for *this* requirement, broke *this* behaviour, and here is who owns it."
- It's "continuously updated": event feeds (webhooks) keep the graph current as people commit, deploy and close tickets.

**A worked example: tracing a production incident back to the requirement**

Imagine a payments company using Arionix.

```text
 14:05  CloudWatch/Splunk log:  ERROR RefundService  "amount exceeds original charge"  (500s rising)
          │  linked by: service name + version tag in the log line
          ▼
 13:50  Deploy event (CD pipeline): refund-service v2.14.0 → production, build #8812
          │  linked by: build #8812 → Git commit SHA
          ▼
 13:20  Commit a1b2c3d  "PAY-1423 support partial refunds with fees"  (author: dev X, reviewed by Y)
          │  linked by: Jira key PAY-1423 in the commit message / branch name
          ▼
        Jira story PAY-1423  "Allow partial refunds that include processing fees"
          │  linked by: Jira "implements" link → requirement page
          ▼
        Requirement REQ-88 (Confluence): "A refund, including fees, must never exceed the original charge."
          │
          ▼
        Test results for build #8812: unit tests passed; NO test covered "refund + fee > charge"
```

What happens with Arionix:
1. The on-call engineer asks the incident agent: *"Why are refunds failing since 14:05?"*
2. Arionix builds a **context bundle**: the 3 most relevant log lines, deploy v2.14.0, commit a1b2c3d and its diff summary, story PAY-1423, the rule in REQ-88, and the missing test. Every item is **cited** and **scoped** to what this engineer may see, with customer card numbers in the logs **redacted**.
3. The agent answers: *"Likely cause: commit a1b2c3d (PAY-1423) adds the fee after the cap check, so refunds + fees can exceed the charge, breaking REQ-88. Suggested actions: roll back to v2.13.2, and add a test for refund + fee > charge."*
4. The agent proposes a rollback and a Jira bug. Nothing happens until a **human approves** (the write-back rule).
5. The outcome (rollback fixed it; bug PAY-1430 created) is written back into the graph, so next time a similar error appears, the context already includes this incident. That's the "act-and-learn loop".

Without the connected layer, the engineer would open five tools and spend `[typically tens of minutes]` finding the same chain by hand. Each AI tool alone would only see its own piece.

**How this relates to your experience:** your MCP ticket system linked emails, SharePoint documents and tickets with parent/child relationships and dedup. That's a small version of the same idea: connect signals from several systems into one picture before an agent acts.

---

## 2. Glossary of business and industry terms

You will hear these words in every round. You don't need to be a finance expert, but you should never have to ask "what does ASV mean?". Each term has a one-line meaning and a concrete example.

### 2.1 FactSet's business and financial terms

| Term | Meaning (one line) | Concrete example |
|---|---|---|
| **ASV (Annual Subscription Value)** | The yearly value of all subscriptions active at a point in time. It's FactSet's main growth number, because almost all revenue is recurring subscriptions. | A bank pays $1.2M a year for 100 Workstation seats plus a data feed. That adds $1.2M to ASV. If it adds 10 seats, ASV goes up even before the revenue shows in the accounts. |
| **Organic ASV / organic growth** | Growth without acquisitions and currency effects, i.e. growth from the existing business. | FY2026 organic ASV was up 7.0% to $2,568.2M. The BCC Group acquisition will not count as "organic" in its first year. |
| **ASV retention** | The percentage of last year's subscription value that clients kept. | Retention "above 95%" means that out of every $100 of subscriptions, clients renewed more than $95. |
| **Fiscal year (FY)** | The company's accounting year. FactSet's ends on 31 August. | "FY2026" = 1 Sep 2025 – 31 Aug 2026. "Q4 FY2026" = Jun–Aug 2026. |
| **Adjusted operating margin** | Operating profit as a % of revenue, excluding one-off items like restructuring costs or acquisition amortisation. | FY2026 GAAP margin was 28.3%, adjusted was 34.5%. The gap is mostly one-off costs such as the $46.2M restructuring. |
| **EPS (earnings per share)** | Profit divided by the number of shares. "Adjusted EPS" excludes one-offs. | FY2026 adjusted EPS was $18.01. |
| **Guidance** | The company's own forecast for the next year. | FY2027 guidance: revenue $2.600–2.625B, organic ASV growth 5–6.5%. |
| **SKU** | A sellable product line item. | The CFO said more than 10% of Q4 new ASV came from "AI SKUs", i.e. AI products sold as separate line items. |
| **Seat / subscription vs consumption pricing** | Seat = pay per user per year. Consumption = pay for how much you use (API calls, tokens, agent runs). | The CEO described a move to "subscription plus consumption": a fixed base plus extra charges when an agent pulls more data than the base allows. |
| **Restructuring** | A planned reorganisation, usually with job cuts and one-off costs. | FactSet booked $46.2M restructuring and severance in FY2026. |

### 2.2 Who FactSet's clients are

| Term | Meaning (one line) | Concrete example |
|---|---|---|
| **Buy-side** | Firms that invest money (buy securities) for themselves or their clients. | Asset managers, hedge funds, pension funds, insurers. A portfolio manager at a mutual fund deciding whether to buy Apple shares. |
| **Sell-side** | Firms that sell services to investors: research, trading, capital raising, M&A advice. | Investment banks and brokers. An equity research analyst at a bank who publishes "Buy" ratings, or a banker building a pitch book. |
| **Asset manager** | A firm that manages pooled money (funds) for many investors and charges a fee. | A firm running a $5B global equity fund. Its analysts use FactSet for fundamentals and estimates; its risk team uses portfolio analytics. FactSet says 95% of asset managers who use it keep using it. |
| **Hedge fund** | A less regulated fund using varied strategies (long/short, leverage, quant). | A quant fund pulling 20 years of FactSet fundamentals through a data feed into Snowflake to backtest a model. |
| **Wealth manager** | Advises individuals and families on their money. | A financial adviser at a private bank who needs a one-page summary of a client's portfolio and the news affecting it. FactSet's TIFIN partnership targets this group. |
| **Dealmakers / investment bankers** | Bankers who advise on M&A, IPOs and debt deals. | A junior banker building "comps" (comparable companies) and a pitch book overnight. FactSet's Mercury beta and AI for Banking were aimed at them. |
| **Corporates** | Non-financial companies using FactSet for investor relations, treasury or strategy. | An investor-relations team checking who owns their stock (ownership data) and what analysts expect (consensus). Irwin, an IR software firm, was acquired for this segment. |
| **Partners** | Firms that redistribute or build on FactSet data. | A fintech app that shows FactSet prices and fundamentals inside its own product. |
| **AUM (assets under management)** | Total money a firm manages. | "A $50B AUM asset manager." Used as a measure of client size. |

### 2.3 Financial data terms

| Term | Meaning (one line) | Concrete example |
|---|---|---|
| **Fundamentals** | Reported financial statement data: revenue, net income, assets, cash flow, margins, standardised so companies can be compared. | "Microsoft's revenue for FY2025 and its operating margin, next to Google's, on the same definitions." |
| **Estimates / consensus** | Analysts' forecasts for a company. "Consensus" is the average (or median) of all analysts' forecasts. FactSet's estimates product collects these from brokers. | 25 analysts forecast next quarter's EPS for Nike; the consensus is $0.82. |
| **Earnings surprise (beat / miss)** | Actual result vs consensus. | Nike reports $0.90 vs $0.82 consensus: a "beat" of about 10%. Analysts then read the call transcript to see why. |
| **Earnings call** | The quarterly call where a company's CEO/CFO present results and answer analysts' questions. It has a prepared-remarks part and a Q&A part. | FactSet's own Q4 FY2026 call on 30 Sep 2026, where the CEO talked about MCP usage. |
| **Transcript** | The written text of an earnings call or conference, with speaker labels. | "CFO, Joshua Warren: more than 10% of Q4 organic ASV came from AI SKUs." Transcripts are prime RAG material. |
| **10-K** | US annual report filed with the SEC: business description, risk factors, MD&A, audited financials. Often 100–300 pages. | FactSet's FY2026 10-K for the year ending 31 Aug 2026. |
| **10-Q** | US quarterly report (unaudited) for Q1–Q3. | A company's Q2 10-Q showing six-month results. |
| **8-K** | US filing for a significant event, filed within days. | FactSet's 8-K announcing the new Chief AI Officer and CTO (4 Mar 2026), or an 8-K carrying the earnings press release. |
| **MD&A** | "Management's Discussion and Analysis", the section of a 10-K/10-Q where management explains the numbers in words. | "Revenue rose 7% due mainly to data solutions..." A favourite target for RAG questions. |
| **Proxy statement (DEF 14A)** | Filing before the annual shareholder meeting: board, executive pay, votes. | Where CEO compensation is disclosed. |
| **20-F / annual report** | The non-US company equivalent of a 10-K. | A European company listed in the US files a 20-F. |
| **Tick data** | Every individual trade and quote change, time-stamped, often to the microsecond. Huge volume. | Every Apple trade on 12 Mar: price, size, time, exchange. BCC Group (acquired Sep 2026) is about real-time market data handling. |
| **Real-time vs delayed vs end-of-day data** | Real-time = live; delayed = usually 15–20 minutes late; end-of-day = closing prices only. | A trader needs real-time; a monthly portfolio report needs end-of-day. Real-time data is licensed separately and costs more. |
| **Reference data / symbology** | Data that identifies things: company names, tickers, identifiers, exchanges, sectors. | Mapping "Alphabet Inc.", "GOOGL", "GOOG" and an ISIN to the same company. |
| **Identifiers (ticker, CUSIP, ISIN, SEDOL, FactSet Permanent ID)** | Codes that uniquely identify a security or company. Tickers can change or be reused; permanent IDs don't. | Facebook's ticker changed from FB to META, but its permanent ID stayed the same. Joining datasets on ticker alone is a classic bug. |
| **Concordance / entity mapping** | Linking the same entity across datasets and sources. | Linking a news article that says "Big Blue" to IBM's fundamentals and estimates. This is one of FactSet's strengths and is key to RAG over financial text. |
| **Alternative data** | Non-traditional data used for investing: web traffic, card spending, satellite images, job postings, app downloads. | A fund tracking a retailer's foot traffic to predict quarterly sales before the earnings call. |
| **ESG data** | Environmental, social and governance scores and metrics. | A fund filtering out companies with high carbon emissions. FactSet has an ESG API (`fds.sdk.FactSetESG`). |
| **Ownership data** | Who holds a company's shares (institutions, insiders, funds). | An IR team seeing which funds bought their stock last quarter. |
| **Private markets data** | Data on private companies, private equity and venture deals. | FactSet said it re-engineered its private-markets data pipeline with agent-assisted engineering and cut processing time by 75%+. |
| **Benchmark** | An index a portfolio is compared to. | A US large-cap fund is measured against the S&P 500. |
| **Portfolio attribution** | Explains *why* a portfolio beat or lagged its benchmark: stock selection vs sector allocation. | "The fund beat the S&P 500 by 1.2% last quarter: +0.9% from picking stocks in tech, +0.3% from being overweight healthcare." Portfolio Commentary turns this into text. |
| **Risk model / factor exposure** | Measures a portfolio's sensitivity to factors like value, momentum, size, interest rates. | "This portfolio is heavily exposed to the momentum factor." |
| **OMS / EMS** | Order Management System / Execution Management System: software to create, route and track trades. | LiquidityBook (acquired 2025) provides cloud OMS/EMS. |
| **Comps / pitch book** | Comparable-company tables and the slide deck a banker shows a client. | A banker compares five software companies on EV/EBITDA for a pitch. LogoIntern and TableTop Data (acquired) speed up pitch decks. |

### 2.4 FactSet product and technology terms

| Term | Meaning (one line) | Concrete example |
|---|---|---|
| **Workstation (terminal)** | FactSet's main desktop/web application where users search, chart, screen and analyse data. | An analyst types a ticker, sees price, fundamentals, estimates, news and transcripts on one screen. |
| **Data feed** | Bulk delivery of datasets to a client's own systems (files, databases or cloud shares) instead of viewing them in an app. | A quant fund receives FactSet Fundamentals daily into its Snowflake account and runs its own models. |
| **Cloud share / cloud delivery** | Data shared directly into the client's cloud warehouse (Snowflake, Databricks, Redshift, S3) without file transfers. | FactSet job posts describe pipelines that distribute content to Snowflake, Databricks, S3, Azure Blob and Redshift. |
| **API** | A programmatic interface for requesting specific data on demand. | A Python script calls the FactSet Fundamentals API for "AAPL revenue, last 8 quarters" and gets JSON back. FactSet publishes Python SDKs on PyPI under `fds.sdk.*`. |
| **Developer Portal** | The site documenting FactSet's APIs, SDKs and sample notebooks. | developer.factset.com. |
| **Entitlements** | The rules that say which user or client may see which dataset. Data is licensed, so this is a legal requirement, not just a nice-to-have. | Client A pays for estimates but not for real-time prices. Its AI assistant must not answer with real-time prices, even if the vector store contains them. Enforce this *before* retrieval. |
| **MCP (Model Context Protocol)** | An open standard that lets AI agents discover and call external tools and data in a consistent way. | An agent in Gemini Enterprise calls FactSet's MCP tool `get_fundamentals(ticker="NKE", metric="revenue")` instead of a custom integration. |
| **AI-ready / machine-ready data** | Data cleaned, documented, linked and formatted so models and agents can use it reliably. | Instead of a PDF table, the agent gets clean JSON with field definitions, units and currency. |
| **Vectorized data** | Content pre-split into chunks and turned into embeddings, ready for semantic search. | FactSet's "vectorized data API" lets a client run RAG over transcripts without building its own chunking and embedding pipeline. |
| **Multi-cloud** | Running on more than one cloud provider. | FactSet said it moved from one provider to multi-cloud, and added Google Cloud in June 2026. |
| **Token governance** | Rules and monitoring to control how many LLM tokens are spent, by whom, on what. | Per-team token budgets, dashboards, and routing easy questions to cheaper models. FactSet said this held token-spend growth to half the rate of coding-assistant token use. |

### 2.5 Employment, vendor and SDLC terms

| Term | Meaning (one line) | Concrete example |
|---|---|---|
| **End client** | The company where the work is actually done and which pays the vendor. | FactSet. |
| **Vendor / implementation partner / staffing partner** | The company that employs you (or contracts you) and places you on the client's project. "Implementation partner" usually means it also owns delivery, not just staffing. | Precision Technologies. |
| **Prime vendor vs sub-vendor (layers)** | Sometimes there's a chain: client → prime vendor → sub-vendor → you. Each layer takes a margin. | Ask: "Is Precision directly contracted with FactSet?" Its website lists FactSet as a client, which suggests direct, but confirm. |
| **SOW (Statement of Work)** | The contract between client and vendor describing the work, duration and rates. | A 12-month SOW for "GenAI engineering support, 3 engineers". |
| **Bill rate vs pay rate** | What the client pays the vendor vs what the vendor pays you. | Normal for a vendor; the difference covers its costs and margin. |
| **Full-time via vendor** | You're a permanent employee of the vendor (salary, benefits, leave) deployed to a client. | You join Precision's payroll and work on FactSet's team. |
| **W-2 (US)** | US employment where the employer withholds taxes; you're on their payroll. | "W-2 with Precision" = you're Precision's employee in the US. |
| **C2C (Corp-to-Corp, US)** | You bill through your own company; no benefits; the vendor pays your company. | Common for independent US contractors. Not usual for a "full-time" role. |
| **1099 (US)** | Independent contractor paid directly, without tax withholding. | Freelance consulting. |
| **C2H (Contract-to-Hire)** | Start as a contractor; may convert to the client's employee later. | "6 months C2H, then possible FactSet conversion". Check for a vendor non-solicit clause. |
| **Bench** | Time when a vendor employee is between client projects. | Ask: "Am I paid while on the bench, and for how long?" |
| **BGV (background verification)** | Checks of employment history, education, address, sometimes criminal records. | The client may require it before day one. CV dates must match your documents. |
| **Non-solicit / non-compete** | A clause stopping you from joining the client directly (or a competitor) for a period. | "You may not join FactSet directly for 12 months after leaving this project." |
| **SDLC (Software Development Life Cycle)** | The stages software goes through: requirements → design → build → test → release → operate. | A Jira story → code in Git → tests in CI → deploy via CD → monitoring and incidents. Arionix connects all of these. |
| **CI/CD** | Continuous Integration (auto-build and test on every change) / Continuous Delivery or Deployment (auto-release). | A GitHub Actions pipeline that runs unit tests and an LLM eval set on every pull request, then deploys to staging. |
| **IaC (Infrastructure as Code)** | Defining cloud infrastructure in code files. | Terraform files that create the S3 buckets, IAM roles and ECS services. |
| **ITSM** | IT Service Management: ticketing for incidents and changes. | ServiceNow or Jira Service Management tickets for a production incident. |
| **SRE / on-call** | Site Reliability Engineering: keeping production reliable; on-call means being reachable for incidents. | Being paged at 2 a.m. because the RAG API's error rate spiked. |
| **Enterprise perimeter / VPC** | The network boundary a company controls; a VPC is a private network inside a cloud account. | "Runs inside the perimeter" = the software runs in the customer's own network, and data never goes to the vendor's servers. |
| **Air-gapped** | A system with no connection to the internet at all. | Defence or some bank environments; updates are carried in manually. |
| **IdP / SSO** | Identity Provider / Single Sign-On: the system that logs users in and says who they are. | Okta or Azure AD (Entra ID). |
| **SIEM** | Security Information and Event Management: central security log collection and alerting. | Splunk or Microsoft Sentinel. Arionix sends its audit logs to the customer's SIEM. |
| **PII** | Personally identifiable information. | Names, emails, phone numbers in Jira tickets or logs. Must be redacted before going to an LLM. |


---

## 3. FactSet's products and AI initiatives, explained

For each one: **what it is**, **what problem it solves**, **who uses it**, and **a worked example**. The worked examples are illustrative: they show how an analyst would plausibly use the product, based on FactSet's public descriptions, not on a FactSet demo. Don't present them as official screenshots.

### 3.1 Core products

#### FactSet Workstation
- **What it is:** FactSet's main desktop/web application. One place to search companies, see prices, fundamentals, estimates, ownership, news, filings and transcripts, build screens and charts, and run analytics.
- **Problem it solves:** Without it, an analyst jumps between exchange sites, SEC EDGAR, broker emails and spreadsheets. Workstation puts it all on linked screens with consistent definitions.
- **Who uses it:** Equity analysts, portfolio managers, investment bankers, wealth advisers, IR teams.
- **Worked example:** An analyst covering Nike opens Nike in Workstation the morning after earnings. Screen 1: price reaction (−6% pre-market). Screen 2: actual EPS vs consensus. Screen 3: the call transcript. Screen 4: how peers Adidas and Puma trade on P/E. Since 2024–2026, AI features sit on top: an assistant to summarise the transcript, and Document Search to ask "What did management say about China inventory?"

#### Data feeds and cloud delivery
- **What it is:** Bulk datasets (fundamentals, estimates, prices, ownership, reference data and more) delivered to the client's own systems as files or cloud shares (Snowflake, Databricks, Redshift, S3, Azure).
- **Problem it solves:** Quant teams and data teams need *all* the data in their own warehouse to run models, not one screen at a time.
- **Who uses it:** Quant funds, data engineering teams at asset managers and banks, fintech partners.
- **Worked example:** A quant fund wants to backtest "buy companies whose consensus EPS was revised up 3 months in a row". It needs 20 years of estimates history for 10,000 companies. It gets FactSet Estimates as a Snowflake share and runs SQL. Engineering point for you: **point-in-time** data matters. The backtest must only use estimates *as they were known on each date*, not later corrections, or it "cheats" with look-ahead bias.

#### APIs and the Developer Portal
- **What it is:** REST APIs (with Python SDKs on PyPI under `fds.sdk.*`, using OAuth 2.0 client credentials) for on-demand data: fundamentals, estimates, prices, ESG, analytics engines and more.
- **Problem it solves:** Apps and scripts need specific data on demand, e.g. "last 8 quarters of revenue for these 5 tickers", without downloading whole datasets.
- **Who uses it:** Developers at clients and partners, internal FactSet teams, and now AI agents.
- **Worked example:** A wealth app shows a client's holdings with live fundamentals. On every page load it calls the Fundamentals API for 30 tickers. Engineering point: batch requests, cache results, respect rate limits, and retry 429/5xx errors with exponential backoff and jitter. This is the JD's concurrency section in practice.

#### Portfolio analytics (Portfolio Analysis, attribution, risk)
- **What it is:** Tools and engines that compute portfolio performance, attribution versus a benchmark, risk and factor exposures.
- **Problem it solves:** A fund must explain to clients and regulators *why* it performed as it did, and what risks it carries.
- **Who uses it:** Portfolio managers, risk teams, performance analysts, client-reporting teams.
- **Worked example:** At quarter end a fund ran +4.1% vs the benchmark's +2.9%. The attribution report shows +0.8% from stock selection in technology and +0.4% from overweighting healthcare. The client-reporting team must turn this into a written commentary for 200 client reports. That is the job of Portfolio Commentary (below).

#### Trading and real-time (LiquidityBook, BCC Group)
- **What it is:** LiquidityBook (acquired Feb 2025, $246.5M) provides cloud trading systems (OMS/EMS). BCC Group (announced Sep 2026) adds real-time market data management for FactSet's Real-Time Solution Suite.
- **Problem it solves:** Lets FactSet support the trading workflow and serve live market data at enterprise scale, not just research.
- **Who uses it:** Traders and operations teams at buy-side and sell-side firms.
- **Worked example:** A portfolio manager decides in Workstation to buy 50,000 shares; the order flows into the OMS, which routes it to a broker and tracks fills, with live prices from the real-time feed.

### 3.2 AI initiatives

#### FactSet Mercury
- **What it is:** FactSet's LLM-based "knowledge agent" / conversational engine. It was first shown in beta for junior bankers, and later described as a conversational knowledge engine with agentic orchestration that gives auditable answers.
- **Problem it solves:** Users had to know which screen or code to use. Mercury lets them ask in plain English and get an answer grounded in FactSet data, with sources.
- **Who uses it:** Initially junior bankers; then the wider Workstation user base through the Intelligent Platform assistant.
- **Worked example:** A junior banker asks: *"Show me US software companies with revenue between $500M and $2B, growing over 20%, and their EV/Sales."* Mercury turns this into a screen query on FactSet fundamentals, returns a table and suggests next steps ("Add to comps sheet?"). Engineering view: an agent with a **text-to-query tool**, a **fundamentals tool** and a **citation step**.

#### Transcript Assistant (Mar 2024)
- **What it is:** A GenAI tool, powered by Mercury, that summarises earnings call transcripts and answers questions about them. FactSet says client queries are not used to train models.
- **Problem it solves:** In peak earnings season an analyst may need to read 30+ transcripts in a few days, each 10,000+ words.
- **Who uses it:** Equity analysts, portfolio managers, IR teams tracking peers.
- **Worked example:** Analyst: *"Summarise what Nike's CFO said about gross margin and tariffs, and list any guidance changes."* The assistant retrieves the relevant passages (prepared remarks + the Q&A answer to an analyst's tariff question), answers in 5 bullets, and links each bullet to the exact transcript line. Engineering view: **RAG over speaker-labelled text**. Chunk by speaker turn and Q&A pair, keep the speaker and role as metadata, and cite.

#### Portfolio Commentary (Apr 2024)
- **What it is:** Generates draft, source-linked written commentary for any attribution report in about 30–60 seconds, inside Portfolio Analysis.
- **Problem it solves:** Writing quarterly commentary for many portfolios is slow, repetitive work.
- **Who uses it:** Portfolio managers, client-reporting and performance teams.
- **Worked example:** From the attribution numbers above, it drafts: *"The portfolio outperformed by 1.2 percentage points, driven mainly by stock selection in Information Technology (+0.8 pp)..."* The writer edits and approves. Engineering view: **structured data → grounded text**. Numbers must come from the report, not the model, so check every number in the output against the input table.

#### Intelligent Platform (Nov 2024)
- **What it is:** An initiative that connects an enhanced Mercury with FactSet's AI features through one global assistant inside Workstation.
- **Problem it solves:** Separate AI features in separate apps are hard to discover; one assistant routes the user to the right capability.
- **Who uses it:** All Workstation users.
- **Worked example:** The user asks one assistant *"Why did my portfolio lag last month, and what did the biggest detractor's CEO say on the call?"* The assistant routes the first half to portfolio analytics and the second half to Transcript Assistant, then combines them. Engineering view: **agent routing / supervisor pattern**.

#### AI-enabled Document Search (beta to 85,000+ users, Mar 2026)
- **What it is:** Natural-language search over transcripts, filings, news and other unstructured content in Workstation. Phased global rollout through late spring 2026.
- **Problem it solves:** Keyword search misses meaning. "Supply chain problems" won't match "logistics constraints" or "inventory build-up".
- **Who uses it:** Analysts and PMs researching themes across many companies.
- **Worked example:** *"Which US retailers mentioned tariffs as a margin headwind in their last two earnings calls?"* The system runs hybrid search (keywords + embeddings) across transcripts filtered to US retailers and the last two quarters, reranks, and returns companies with quoted passages and links. Engineering view: **metadata filters + hybrid search + reranking + Recall@K evaluation**. This is the JD's vector-DB section exactly.

#### MCP server and AI-ready data (Dec 2025 onward)
- **What it is:** FactSet's Model Context Protocol server gives AI agents governed, direct access to FactSet data. It launched with nine datasets (fundamentals, consensus estimates, pricing and others). It was later extended with an **unstructured-data MCP**, a **vectorized data API**, and in June 2026 a **Portfolio Analytics MCP**. By the Q4 FY2026 call: 650+ clients engaged, usage up 7x in the quarter, "a couple dozen" datasets available with "hundreds more to go".
- **Problem it solves:** Clients are building their own agents in tools like Gemini Enterprise, Copilot or in-house frameworks. Without MCP, each client must hand-build integrations to FactSet APIs and handle auth, schemas and entitlements. MCP makes FactSet data a plug-in tool for any agent, and keeps FactSet in the workflow even when users aren't in Workstation.
- **Who uses it:** Client AI/engineering teams, AI platforms (Gemini Enterprise; an OpenAI plugin listing also exists), FactSet's own agents.
- **Worked example:** A bank's internal research agent receives *"Compare Nike's and Adidas's next-year EPS consensus and how it changed in the last 30 days."* The agent discovers FactSet's MCP tools, calls the estimates tool twice (once per company, with a date range), gets JSON, and writes the answer with "Source: FactSet Estimates". Engineering view: an MCP/FastAPI-style service with **auth, entitlements, rate limits, bounded concurrency, caching and telemetry on every call**. FactSet says it collects feedback and telemetry from agent calls.

#### FactSet AI for Banking (with Finster AI, Mar 2026)
- **What it is:** An "agentic ecosystem" for investment bankers: proprietary agents, task automation and broad data access, in Workstation and integrated with Microsoft Office. Alpha/private preview, wider rollout through 2026. On the Q4 call: a bulge-bracket bank picked the full stack three months after launch.
- **Problem it solves:** Banking work involves many repetitive, multi-step tasks: comps, company profiles, precedent transactions, pitch pages.
- **Who uses it:** Investment bankers, especially analysts and associates.
- **Worked example:** *"Build a 1-page profile of Company X with a business description, last 3 years of financials, top shareholders and recent M&A, as a PowerPoint slide."* A planner agent splits the task: a profile agent (filings), a financials agent (fundamentals), an ownership agent, an M&A agent, then a formatting agent writes into PowerPoint. A human banker reviews before it goes to a client. Engineering view: **multi-agent LangGraph-style workflow with checkpoints and human-in-the-loop**.

#### Client-assist agent
- **What it is:** An agent that handles FactSet users' support requests. Per the Q4 FY2026 call it is fully rolled out and resolves 30%+ of user-initiated requests with no human.
- **Problem it solves:** FactSet is known for strong human support, which is expensive. The agent handles routine questions and frees experts for hard ones.
- **Who uses it:** Every FactSet user who asks for help.
- **Worked example:** User: *"How do I get quarterly EBITDA in Excel for these 20 tickers?"* The agent retrieves help docs, returns the exact formula syntax and an example, and hands off to a human specialist if the user says it didn't work. Engineering view: **RAG over help content + intent classification + escalation**, like your MCP ticket system.

#### Partnerships: Google Cloud (Jun 2026), TIFIN.AI (Jun 2026), Amazon Quick Research (Dec 2025)
- **What they are:**
  - **Google Cloud:** Gemini models and Google enterprise search inside Workstation through the Gemini Enterprise Agent Platform; jointly built agents for portfolio operations, deal advisory and corporate finance; FactSet MCP live inside Gemini Enterprise (Aug 2026); Google Cloud added to FactSet's cloud providers.
  - **TIFIN.AI:** FactSet data in agentic wealth-management workflows.
  - **Amazon Quick Research:** clients link their FactSet subscription to Amazon's research agent inside their AWS account.
- **Problem they solve:** Clients choose different AI platforms. FactSet wants its data to be the trusted source *inside* whichever platform the client uses.
- **Who uses them:** Clients standardised on Google, AWS or TIFIN tools.
- **Worked example:** A corporate-finance team using Gemini Enterprise asks *"What multiples were paid in the last 5 European packaging acquisitions?"* Gemini calls FactSet's MCP for the deal data, then writes a summary with sources, without the user opening Workstation.

> **How to talk about all this in one breath:** "FactSet started by adding assistants inside its own product (Mercury, Transcript Assistant, Portfolio Commentary), then made its data machine-ready so any agent can use it (MCP, vectorized data), and now builds agentic workflows with partners (AI for Banking, Google, TIFIN). The common thread is trusted, entitled, cited financial data."


---

## 4. FactSet's AI story, 2024–2026 (timeline)

For what each product is and a worked example of using it, see section 3. Learn this as a story, not a list: **"Assistants inside Workstation → AI-ready data for other people's agents (MCP) → agentic platforms with partners."**

| Date | What happened | Why it matters for you |
|---|---|---|
| Mar 2024 | **Transcript Assistant** launched, powered by **FactSet Mercury** (FactSet's LLM-based knowledge agent, first shown in beta for junior bankers). Summarises earnings call transcripts and answers typed questions. FactSet says client queries are not used to train models. | Classic RAG over long, semi-structured documents, with a data-privacy promise. |
| Apr 2024 | **Portfolio Commentary**: generates source-linked commentary for any attribution report in ~30–60 seconds, inside Portfolio Analysis. | Structured data (attribution numbers) → grounded text. Hallucination control and citations matter. |
| Nov 2024 | **Intelligent Platform** initiative: an enhanced Mercury connected to FactSet's AI features through a global assistant. | Multi-tool assistant = agent routing. |
| Dec 2025 | **Amazon Quick Research** integration: a FactSet subscription can be linked into a client's AWS account. | Shows an AWS relationship. |
| 16 Dec 2025 | **MCP server** ("first to announce MCP sans intermediary"): governed, production access to FactSet data for AI systems. It started with nine datasets (fundamentals, consensus estimates, pricing and others). The earlier "Explorer" beta had 45 firms and 800+ users. | This is the core of FactSet's AI strategy: data built to be read by agents. |
| 2 Mar 2026 | **Chief AI Officer** role created (Kate Stepp); new CTO (Bob Stolte). | AI now has its own exec owner. |
| 26 Mar 2026 | **AI beta deployed to 85,000+ users**; **AI-enabled Document Search** (natural-language search over transcripts, filings, news and other unstructured content). Phased global release through late spring 2026. | RAG at scale: retrieval quality, latency and cost. |
| 30 Mar 2026 | **FactSet AI for Banking**, built with **Finster AI**: an agentic workflow ecosystem for bankers, in Workstation, integrated with Microsoft Office. Alpha/private preview, wider rollout through 2026. | Multi-agent systems with tool calling and human review. |
| 13 May 2026 | WatersTechnology interview: Kate Stepp on a **vectorization service** to improve agent accuracy; a new engineering team building a standard platform for agents. | Vector DBs, chunking and embeddings are a priority. |
| 26 Jun 2026 | **Portfolio Analytics MCP**, building on an **unstructured-data MCP** and a **vectorized data API**. | Agents calling analytics engines as tools. |
| 29 Jun 2026 | **TIFIN.AI** partnership: agentic wealth-management workflows. | More agent partners. |
| 30 Jun 2026 | **Google Cloud partnership**: Gemini models and enterprise search inside Workstation through the Gemini Enterprise Agent Platform; jointly built finance agents; FactSet MCP inside Gemini Enterprise; Google Cloud added to FactSet's cloud providers. | Multi-model, multi-cloud. Expect questions on model routing and vendor neutrality. |
| 25 Aug 2026 | FactSet's MCP integration **live in Gemini Enterprise for Financial Services**. | — |
| 30 Sep 2026 | Q4 FY2026 call: **650+ clients** engaged with MCP under contracts or trials; MCP usage up **7x** quarter on quarter (13x the quarter before); a **client-assist agent** resolves **30%+** of user requests with no human; **token governance** held token-spend growth to half the rate of coding-assistant token use; a private-markets data pipeline re-engineered with agent-assisted engineering cut processing time by **75%+**; move from single cloud to **multi-cloud**; pricing moving toward "subscription plus consumption". | Very useful talking points: cost control, agents in production, data pipelines. |
| 10 Nov 2026 | **Investor Day** (two weeks ago): the "FactSet Intelligence" strategy (connected data + analytics + intelligent workflows = "trusted AI"); FY2029 targets. | **Watch the replay or read the slides on investor.factset.com before the client round.** I could not read the full deck: **[UNVERIFIED details]**. |

> One line to remember: *"FactSet's edge is not the model. Anyone can rent a model. The edge is 40+ years of clean, licensed, connected financial data, now made machine-ready through MCP, APIs and vectorized content, plus the workflows (Workstation, portfolio analytics, banking) that sit around it."*

---

## 5. What FactSet probably wants this role for

The JD is a long list of skills. Read together, they describe a **production GenAI engineer who can also handle data at scale**. These are the likely use cases, all based on what FactSet has announced. The exact team is **[UNVERIFIED]**, so ask in the interview.

### 5.1 Likely use cases

| # | Likely use case | What it looks like day to day |
|---|---|---|
| A | **RAG over financial documents**: filings (10-K, 10-Q, 8-K), earnings call transcripts, broker research, news, press releases | Parse PDFs and HTML, chunk by section (MD&A, risk factors, Q&A part of a call), embed, run hybrid search, rerank, answer with citations. Measure Recall@K and faithfulness. |
| B | **Agents for analysts and bankers** (AI for Banking, Mercury-style assistants) | LangGraph agents that call tools: fundamentals API, estimates API, document search, portfolio analytics. State, checkpoints, human-in-the-loop before anything is sent or saved. |
| C | **MCP / AI-ready data services** | FastAPI or MCP servers that expose FactSet data to agents safely: auth, entitlements (who may see which dataset), rate limits, bounded concurrency, retries, caching, telemetry on every agent call. |
| D | **Data pipelines** to prepare content for AI | Backfills of years of transcripts and filings, Parquet partitioned by date/company, Spark or Polars jobs, handling skew (mega-caps produce far more documents), incremental updates as new filings arrive. |
| E | **Structured + unstructured fusion** | Join numbers (estimates, fundamentals, prices) with text (what management said). Example: "Did revenue beat consensus, and how did the CFO explain it?" |
| F | **Email and document triage** (internal ops, client support) | The client-assist agent already resolves 30%+ of requests. Classify, extract, route, draft replies. |
| G | **Cost control** | Token budgets, semantic caching of common questions (every analyst asks about the same 50 tickers on earnings day), routing simple questions to small models, batching offline jobs. FactSet already tracks token spend. |
| H | **Domain tuning** | SFT/LoRA/QLoRA for narrow tasks: financial entity extraction, classifying transcript sentences, house-style commentary. |

### 5.2 How each JD skill maps to FactSet's work (and to your proof)

| JD skill | Why FactSet needs it | Your strongest proof (portfolio) | Honest gap to prepare |
|---|---|---|---|
| **Python concurrency** (asyncio, GIL, threads vs processes, bounded concurrency, retries with jitter, backpressure, graceful shutdown) | Agents fan out to many APIs; backfills call LLMs millions of times; MCP servers serve many agents at once. | Voice agent: async WebSocket streaming with OpenAI Realtime; SSE token streaming in Anya; multi-model retry/failover. | Be ready to code `asyncio.Semaphore` + `gather` + exponential backoff with jitter on a whiteboard, and to explain the GIL. See the technical files in this pack. |
| **FastAPI** | Serving RAG/agent endpoints and data services. | Metadata extraction service (GPT-4o / Claude) on FastAPI; conversational API for Anya. | Know dependency injection, lifespan events, background tasks, streaming responses, Pydantic v2. |
| **Large-scale data** (Pandas/Polars/Spark, Parquet, partitioning, skew, backfills) | Decades of documents and time series. | pandas/NumPy analytics; enterprise RAG ingestion for 10+ formats; AWS data work. | Spark and Polars at real scale are probably your weakest area. Say so honestly and show you know the concepts (partition pruning, salting skewed keys, idempotent backfills). |
| **Structured + unstructured data** (PDFs, emails) | Filings, transcripts, emails. | Intelligent document processing (OCR + Document Intelligence); MCP ticket system reading Outlook emails; RAG over PDF/Excel/images/audio/video. | Table extraction from financial PDFs is hard. Prepare one example. |
| **Vector DBs** (HNSW, IVF, hybrid search, reranking, Recall@K) | Document Search; vectorized data API. | FAISS and ChromaDB in Counsello AI; MongoDB holding chunks; advanced chunking in enterprise RAG. | Be ready to explain HNSW vs IVF trade-offs, BM25 + dense fusion (RRF), cross-encoder rerankers, and how you would build an eval set. |
| **LangChain + LangGraph** (tools, state, checkpointing, HITL, multi-agent) | AI for Banking; assistants; MCP-consuming agents. | Anya (LangGraph, checkpointing, rolling summaries); enterprise RAG planner; MCP ticket system; CrewAI TPRM. | Practise drawing a LangGraph graph with an `interrupt` for human approval. |
| **Testing / CI/CD / IaC / observability** | Regulated clients; production SLAs. | Terraform + CI/CD (Open Data Fabric); CloudWatch structured logging; per-call token/latency/cost tracking. | Prepare how you test LLM code: unit tests with mocked LLMs, golden-set evals, regression gates in CI. |
| **AI cost optimisation** | FactSet is openly managing token spend. | Per-call cost observability in Anya; bounded-token memory; rolling summarisation; model failover. | Prepare semantic caching (embedding similarity threshold, cache invalidation when new filings land) and model routing. |
| **SFT / LoRA / QLoRA** | Domain tasks. | LLaMA 3 8B LoRA continual pretraining on ~9.75M tokens of Indian law textbooks, A100. | Your work was continual pretraining, not instruction SFT. Explain the difference clearly. Know QLoRA (4-bit NF4 base + LoRA adapters). |
| **AWS** (your addition) | FactSet uses AWS heavily (job posts) plus multi-cloud. | S3, SES, CloudFront, RDS, CloudWatch (PTBuddy); Lambda, Pinpoint (Kollect AI); EC2, SageMaker ml.g5.24xlarge (Qwen 2.5 7B); Bedrock, Textract in skills. | Prepare Step Functions / Glue basics, since FactSet data teams use them. |

#### Technical terms used above, in one line each

| Term | Meaning | Example |
|---|---|---|
| **GIL** | CPython's Global Interpreter Lock: only one thread runs Python bytecode at a time. | Threads help for I/O (API calls wait on the network), not for CPU-heavy parsing. Use processes for that. |
| **Bounded concurrency** | Capping how many tasks run at once. | `asyncio.Semaphore(20)` so only 20 LLM calls are in flight, even if 10,000 are queued. |
| **Retries with jitter** | Retry failed calls after a growing wait plus a random extra, so clients don't retry in sync. | Wait 1s, 2s, 4s (+ random 0–1s) after HTTP 429s from the LLM provider. |
| **Backpressure** | Slowing producers when consumers can't keep up, instead of piling up memory. | A bounded `asyncio.Queue(maxsize=1000)`: the PDF reader blocks when the embedder is behind. |
| **Graceful shutdown** | On stop, finish or hand back in-flight work, then exit cleanly. | On SIGTERM during a deploy, stop taking new jobs, finish current LLM calls, commit checkpoints. |
| **Parquet / partitioning** | Columnar file format; partitioning splits data into folders by a key so queries read less. | `transcripts/year=2026/quarter=Q3/…`, so a Q3 query skips all other folders. |
| **Skew** | A few keys have far more data than others, so one worker does most of the work. | Apple and Microsoft have many more documents than small caps. Fix with salting or splitting hot keys. |
| **Backfill** | Re-processing historical data, e.g. after a new embedding model. | Re-embed 15 years of transcripts. Must be idempotent and resumable. |
| **HNSW** | Graph-based approximate nearest-neighbour index. Fast and accurate, uses more memory. | Default index in many vector DBs (pgvector, Qdrant, OpenSearch). |
| **IVF** | Clusters vectors and searches only the nearest clusters. Less memory, needs tuning (`nlist`, `nprobe`). | FAISS IVF index for 100M+ vectors. |
| **Hybrid search** | Combine keyword search (BM25) and vector search, often merged with RRF (reciprocal rank fusion). | "EBITDA guidance" matches exact terms via BM25 and paraphrases via embeddings. |
| **Reranking** | A second, more accurate model re-orders the top results. | A cross-encoder rescores the top 50 chunks and keeps the best 8. |
| **Recall@K** | Share of questions where a correct source chunk is in the top K results. | Recall@10 = 0.92 means 92% of test questions had the right passage in the top 10. |
| **Tool calling** | The LLM outputs a structured call to a function you define. | `get_estimates(ticker="NKE", metric="EPS")`. |
| **Checkpointing (LangGraph)** | Saving graph state after each step so a run can resume, replay or wait for a human. | Postgres checkpointer keyed by `thread_id`. |
| **Human-in-the-loop (HITL)** | The graph pauses for a person to approve or edit before continuing. | LangGraph `interrupt()` before sending an email or writing to Jira. |
| **Prompt caching** | The provider reuses the processed form of a repeated prompt prefix, so it's cheaper and faster. | A long system prompt + tool list reused across calls. |
| **Semantic caching** | Return a stored answer when a new question is close in meaning to an old one. | "Nike Q3 EPS?" and "What was Nike's EPS last quarter?" hit the same cache entry. Invalidate when new data lands. |
| **Model routing** | Send each request to the cheapest model that can handle it. | Classification → small model; multi-step analysis → large model. |
| **SFT** | Supervised fine-tuning on input → ideal output pairs. | 5,000 transcript sentences labelled "guidance / not guidance". |
| **LoRA / QLoRA** | Train small low-rank adapter matrices instead of all weights. QLoRA does this on a 4-bit quantised base model to save GPU memory. | Fine-tune an 8B model on one 24–48 GB GPU with QLoRA. |
| **Continual pretraining** | Keep training on raw domain text (next-token prediction) to learn vocabulary and style. | Your LLaMA 3 legal work. |
| **SSE** | Server-Sent Events: one-way streaming from server to browser over HTTP. | Streaming tokens to the chat UI as they're generated. |


---

## 6. How the vendor/client setup works, and the likely interview rounds

### 6.1 The setup in plain words

```text
             FactSet (end client)
     decides the work, the team, the tech bar
                       ▲
                       │  statement of work / contract
                       │  (FactSet pays Precision an hourly or monthly rate)
                       │
        Precision Technologies Corp (vendor)
     employs you, pays your salary and benefits,
     handles HR, leave, appraisal, background check
                       ▲
                       │  your employment contract
                       │
                     You
     work day to day inside a FactSet team,
     on FactSet systems, under FactSet's manager
```

What this means for you:

- **Two "customers" in the interview.** Precision needs to know you will pass the client and stay. FactSet needs to know you can do the work from week one.
- **Your manager for the work is at FactSet.** Your HR, salary and appraisals sit with Precision. Ask who does your performance review.
- **Client rules apply.** Expect FactSet's security training, a background check (employment history, education), and NDA/IP terms. Some clients don't allow moonlighting. This matters for you, see section 13.
- **The client can end the engagement.** Ask what Precision does if the project ends (bench policy, redeployment). This is a fair and normal question.
- **Title on paper vs title on the project.** Precision's title for you and FactSet's role label can differ. This explains part of the Junior/Senior mismatch.

### 6.2 Likely rounds (typical pattern; the exact process is **[UNVERIFIED]**, so ask the recruiter)

| Round | Who | Length | What they check | How to win it |
|---|---|---|---|---|
| 0. Recruiter call | Precision recruiter | 15–30 min | Notice period, location/remote, salary expectations, visa/work authorisation, total experience, communication. | Be clear and consistent. Confirm the job details in writing: level, location, contract type, client. |
| 1. Vendor technical screen | Precision tech lead or architect (maybe Arionix people) | 45–60 min | Can you pass FactSet's round? Python basics, a short coding task, RAG/agents concepts, one project deep dive. | Lead with production stories. Keep answers structured. Show you know asyncio, FastAPI and RAG evaluation. |
| 2. Client technical round 1 | FactSet engineer(s) | 60 min | Python coding (Glassdoor reports mention DSA plus Python and RAG questions), concurrency, data handling, maybe live coding. | Talk while you code. Write tests or at least edge cases. Mention complexity. |
| 3. Client technical round 2 / system design | FactSet senior engineer or architect | 60 min | Design a RAG or agent system over financial documents: ingestion, vector store, evals, cost, failure modes, security/entitlements. | Use the 7-step design script in the system-design file of this pack. Always cover evaluation and cost. |
| 4. Client manager / hiring manager | FactSet engineering manager | 30–45 min | Ownership, communication, working across time zones, handling ambiguity, culture fit, why FactSet. | Use the STAR stories in section 9 and the answers in section 10. |
| 5. HR / offer | Precision HR | 15–30 min | Salary, joining date, documents, background check consent. | Know your minimum number before this call. |

Reports on Glassdoor and aggregators (small samples, **treat as indicative**): FactSet ML engineer interviews are rated about 3/5 for difficulty, are Python-heavy, include DSA plus RAG questions, and take about 3–4 weeks.

---

## 7. The Junior vs Senior title, and the 4-year requirement

### 7.1 What is going on

The JD title says **"Junior Python AI/ML Engineer"** but the overview says **"Senior Python AI/ML Engineer"**, and it asks for **4 years**. Common reasons:

1. The JD was copied from another role and not cleaned up.
2. The FactSet band is mid-level (often "Software Engineer II/III" at FactSet), and the vendor mixed up words.
3. The vendor posts "Junior" to keep the rate low, while the client expects senior-level output.

### 7.2 Your experience count

- Professional, full-time since **July 2022** (AWS / backend at AIML Data Analytics Solutions / Open Data Fabric) → Bluekyte (Feb 2024) → Atlas Systems (Dec 2024) → Bridgetown (May 2026).
- That is about **4 years 4 months** as of Nov 2026, so you **meet the 4-year requirement**. About 2 years 9 months of it is hands-on GenAI/LLM work (since Feb 2024).
- Earlier internships (Statinfer data science, Mazagon Dock, MedTourEasy, Villageagro) are extra. Don't count them in the "4 years".

### 7.3 What to do

- **Ask the recruiter early, politely:** *"The JD title says Junior but the overview says Senior. Could you confirm the level and the band FactSet has approved for this role? I want to be sure my expectations match."*
- **Don't fight the title. Talk about scope:** *"Whatever the title, I can own a feature end to end: design, build, test, deploy and monitor. I've done that for RAG and agent systems."*
- **Don't over-sell "Senior" in the client round.** FactSet engineers will judge you by your answers, not your current title. Say "I currently hold a Senior AI Engineer title" once, then let the work speak.
- **Tie salary to the band, not the title** (see Q31 in section 10).
- **If they say "this is really a junior role":** decide in advance whether you would accept it. A reasonable answer is: *"I'm open to it if the work is hands-on GenAI on FactSet's data and the compensation reflects 4+ years. Can we talk about how growth to the next level works on this engagement?"*

---

## 8. Tell me about yourself

Structure for both versions: **Present → Past (how you got here) → Proof (1–2 projects) → Why this role.** Don't recite your CV. Pick what matches the JD.

### 8.1 The 60-second version

> "I'm Srinivas, an AI engineer with a little over four years of professional experience, the last two and a half to three focused on production GenAI and LLM systems in Python.
>
> I studied Naval Architecture at IIT Madras, a dual-degree B.Tech and M.Tech. I started my career as a backend and AWS engineer, building serverless systems with Lambda, Django REST APIs and Terraform. Since 2024 I've worked on LLM systems end to end: RAG platforms, LangGraph and CrewAI agents, a LoRA fine-tune of LLaMA 3, and FastAPI services.
>
> Two examples. At Atlas Systems I built an enterprise multi-agent RAG platform over ten-plus file types, PDFs, spreadsheets, images, audio, using LangGraph with a planner that routes to specialist agents. I also built an MCP-based system that reads emails and creates tickets, which cut manual effort by about 70%. Today, as a Senior AI Engineer at Bridgetown, I own a stateful LangGraph assistant on AWS, with checkpointing, streaming, model failover and per-call cost tracking.
>
> This role fits because FactSet's AI work is exactly that mix: RAG over documents like filings and transcripts, agents that call data APIs, and doing it at scale with tight cost and quality control."

### 8.2 The 2-minute version

> "I'm Srinivas Dharavath. I'm an AI engineer with about four years and four months of professional experience. My focus is taking LLM systems from prototype to something reliable, observable and cost-controlled in production.
>
> **Background.** I did a dual degree, B.Tech and M.Tech, in Naval Architecture at IIT Madras. That training gave me a habit of modelling systems carefully and checking the numbers before trusting them. In 2022 I joined AIML Data Analytics Solutions as an application developer and AWS solution architect. I built a serverless customer-engagement platform on Lambda and Pinpoint across SMS, WhatsApp, email and IVR, plus Django REST APIs and Terraform-based CI/CD. Load testing and tuning there improved responsiveness by about 30%.
>
> **Move into GenAI.** In 2024 I joined Bluekyte, working on Counsello AI, a legal research assistant. I fine-tuned LLaMA 3 8B with LoRA continual pretraining on about 9.75 million tokens of Indian law textbooks on an A100. I also built RAG with FAISS and ChromaDB, a FastAPI metadata-extraction service using GPT-4o and Claude, and deployed Qwen 2.5 7B on SageMaker with auto-scaling.
>
> **Atlas Systems.** At Atlas I worked on multi-agent systems: a CrewAI system for third-party risk management that runs the whole assessment chain, from inherent risk to control mapping to compliance checks; an enterprise multimodal RAG platform on LangGraph deployed as microservices on Azure Container Apps; real-time voice agents on Twilio and the OpenAI Realtime API; and an MCP ticket system reading Outlook and SharePoint that cut manual review by about 70%.
>
> **Now.** Since May 2026 I'm a Senior AI Engineer at Bridgetown Consulting Group. I built Anya, a stateful LangGraph assistant on Gemini 2.5 Flash, with checkpointing, rolling summarisation, a strict JSON contract, SSE streaming, multi-model failover and full token, latency and cost tracking on AWS. I also built the backends for an HRMS used by 600 employees across five business units and an AI-enabled ATS. Alongside that, I'm a teaching assistant for an AI/ML engineering course at Masai School, which keeps my fundamentals sharp.
>
> **Why this role.** FactSet is turning decades of trusted financial data into something agents can use, through MCP, document search and agentic workflows. The JD asks for concurrency, data at scale, vector search, LangGraph agents and cost control. That's the work I like most, and doing it on high-quality financial data, where accuracy really matters, is the next step I want."

**Tips**
- Practise with a timer. 60s ≈ 150 words; 2 min ≈ 300 words.
- End on "why this role" so the interviewer's next question is about the work, not about gaps.
- If the interviewer is from Precision, add one line: *"and I'm comfortable working in a client-facing consulting model. I've delivered for clients like Walker Sands through a partner firm."*

---

## 9. Project deep-dive stories (STAR)

Use these for "Walk me through a project", "Tell me about a hard technical problem", and the system-design follow-ups. Each story has: **Situation, Task, Action, Result**, the **JD skills it proves**, and **follow-up questions to expect**.

> Placeholders like `[your number: ...]` are for you to fill in with real figures. If you don't have a number, say *"we didn't formally measure that; what we saw was..."*. That honest answer is better than a made-up figure.

---

### Story 1 — Enterprise multi-agent, multimodal RAG platform (Atlas Systems)

**JD skills:** RAG, vector search, LangGraph multi-agent, structured + unstructured data, microservices, scale.

- **Situation.** Enterprise users had knowledge spread across 10+ file types: PDFs, Excel/CSV, images, audio, video. Simple "chunk and embed everything" RAG gave weak answers on tables and spreadsheets, and the platform had to serve many concurrent users with fast responses.
- **Task.** Design and build a RAG platform that handles every format, picks the right retrieval strategy for each question, and checks answer quality before returning.
- **Action.**
  - Built format-specific ingestion: PDF text and layout, CSV/Excel kept as tables (not flattened text), OCR/vision for images, transcription for audio/video.
  - Used advanced chunking (by structure, section and table rather than fixed size) and an embedding pipeline. `[detail: chunk size / overlap / embedding model you used]`
  - Built a **LangGraph RAG planner** that routes each query to a PDF agent, a CSV agent (runs analysis on the table itself) or web search, then merges the results.
  - Added a **QA evaluation step** that checks the answer against the retrieved context before responding.
  - Deployed as microservices on **Azure Container Apps**, designed for thousands of concurrent users with sub-second response targets.
- **Result.** One platform handled all formats. Tabular questions, which plain RAG got wrong, were answered by the CSV agent. `[your number: e.g. answer accuracy on a test set before vs after, p95 latency, concurrent users in load test]`
- **FactSet link.** *"This is close to Document Search plus data: filings are PDFs with tables, and an analyst question often needs both the text and the numbers."*
- **Expect follow-ups.** How did you evaluate retrieval (Recall@K, how you built the gold set)? Why route instead of a single index? How do you handle a table that spans pages? What was the slowest step, and how did you cut latency? How would you add hybrid search and a reranker?

---

### Story 2 — MCP intelligent ticket management (Atlas Systems)

**JD skills:** unstructured data (emails, transcripts), LangChain + LangGraph, tool calling, dedup, production automation.

- **Situation.** A B2B support team read emails and call transcripts by hand and created tickets manually. Duplicates and missed follow-ups hurt SLAs.
- **Task.** Automate reading, ticket creation, categorisation, de-duplication and response drafting, integrated with Outlook and SharePoint.
- **Action.**
  - Built **MCP tools** for Outlook (read mail, threads), SharePoint (fetch related documents) and the ticketing system, so agents call them as tools.
  - A **LangGraph** workflow: retrieve → analyse content → categorise → **detect duplicates** → build **parent/child** links between related tickets → create ticket → follow-up automation → draft response.
  - Made the MCP tools reusable across workflows, so new automations used the same tools.
  - `[detail: how dedup worked, e.g. embedding similarity on subject+body plus thread ID; threshold you chose]`
  - Human review: `[detail: did a human approve drafted responses before sending? If yes, say so. It's a strong HITL point.]`
- **Result.** About **70% less manual effort** in email review and ticket creation, and about **40% less coding effort** for new automations thanks to reusable MCP tools (both from your portfolio). Be ready to say how these were measured: `[how measured: e.g. hours logged before vs after over N weeks]`.
- **FactSet link.** *"FactSet bet early on MCP for its data. I've built MCP tools myself, so I know the practical side: tool schemas, auth, errors and retries."* Also maps to the client-assist agent that resolves 30%+ of requests.
- **Expect follow-ups.** How do you stop an agent from creating duplicate tickets on a retry (idempotency keys)? What happens when Outlook's API rate-limits you? How did you test it? What were the false-positive dedup cases?

---

### Story 3 — Anya: stateful LangGraph assistant on AWS (Bridgetown, current)

**JD skills:** LangGraph state + checkpointing, FastAPI-style conversational API, streaming, retries/failover, cost optimisation, observability, AWS, guardrails.

- **Situation.** PTBuddy users needed an assistant that already knows their pain history, programme and progress, so they don't repeat themselves. In a health context it must never suggest remedies for serious symptoms.
- **Task.** Build a production assistant that is stateful, safe, fast to respond, resilient to model outages, and cheap enough to run per user.
- **Action.**
  - **LangGraph** stateful agent with **graph checkpointing**, so a conversation resumes exactly where it stopped.
  - **Rolling conversation summarisation** + a **bounded-token memory** strategy: old turns are summarised and the prompt stays under a fixed token budget.
  - **Strict structured-JSON response contract** (answer + follow-up chips), validated before sending, so the app never breaks on malformed output.
  - **SSE token streaming** for a fast first token.
  - **Multi-model retry and failover**: if the primary call fails or times out, retry with backoff, then fall back to another model. A **deterministic keyword-scoring fallback** keeps programme ranking working even if all LLMs fail.
  - **Clinical guardrails**: escalate to "please consult a doctor" for serious symptoms.
  - **Observability**: token usage, latency and cost per LLM call, structured logs in **CloudWatch**.
  - AWS: S3 (presigned uploads), CloudFront + HLS video, RDS PostgreSQL, SES with SMTP fallback.
- **Result.** Built and in testing with doctors ahead of public launch. `[your number: e.g. avg tokens per conversation before vs after summarisation; p95 time-to-first-token; cost per active user per month]`
- **FactSet link.** *"An analyst assistant has the same problems: long sessions, strict output formats for the UI, model outages and token cost. Here I've built the controls myself."*
- **Expect follow-ups.** Where is the checkpoint stored, and how do you clean it up? How does the summary avoid losing key facts? How do you validate JSON and what happens on failure (re-ask, repair, fallback)? How are retries bounded so they don't multiply cost? How would you add semantic caching?

---

### Story 4 — Multi-agent Third-Party Risk Management (TPRM) automation (Atlas Systems)

**JD skills:** multi-agent orchestration, document analysis, validation, tool use (RAG, web scraping), compliance-style accuracy.

- **Situation.** TPRM assessments are long, multi-stage reviews: inherent risk, risk identification, control mapping, checking the vendor's answers, residual risk, compliance. Done by hand they are slow and inconsistent.
- **Task.** Automate the end-to-end workflow while keeping it reliable enough for risk and compliance teams.
- **Action.**
  - **CrewAI** multi-agent pipeline, one agent per stage: Inherent Assessment → Risk Identification → Control Mapping → Vendor Response Validation → Residual Assessment → Compliance Validation.
  - Tools: FileReadTool (vendor documents), RagTool (policies and control frameworks), FirecrawlSearchTool and ScrapeWebsiteTool (public info about the vendor).
  - Designed a **QA agent framework** that checks each stage's output before it moves on.
  - `[detail: where a human reviewer signed off]`
- **Result.** End-to-end automated assessment with QA checks at each stage. `[your number: e.g. assessment time before vs after; % of agent outputs accepted by reviewers]`
- **FactSet link.** *"Financial clients live with audit and compliance. The pattern of staged agents, each with a validator and a human sign-off, is how I'd build anything that produces numbers or text an analyst might rely on."*
- **Expect follow-ups.** Why CrewAI here and LangGraph elsewhere? How do you stop errors compounding across six agents? How would you rebuild it in LangGraph with checkpoints and `interrupt` for human review? How did you test it?

---

### Story 5 — LLaMA 3 8B LoRA domain adaptation (Bluekyte / Counsello AI)

**JD skills:** LoRA (SFT/QLoRA by extension), data preparation, GPU training, evaluation.

- **Situation.** General LLMs were weak on Indian legal language and concepts for a legal research assistant.
- **Task.** Adapt an open model to the legal domain within one-GPU budget.
- **Action.**
  - Built a dataset from **15 Indian law textbooks (~9.75M tokens)**: extraction, cleaning, de-duplication, formatting. `[detail: how you cleaned headers/footers, footnotes, citations]`
  - **LoRA continual pretraining** of **LLaMA 3 8B** on an **NVIDIA A100**, 20+ hours of training. `[detail: rank r, alpha, target modules, learning rate, sequence length]`
  - Paired it with RAG (FAISS / ChromaDB, chunks stored in MongoDB) so answers cite sources.
- **Result.** A legal-domain model used in the assistant. `[your number: e.g. perplexity on held-out legal text before vs after; human preference rate]`
- **Be precise.** This was **continual pretraining** (next-token prediction on raw domain text) using LoRA. It was not instruction SFT. Explain: *"Continual pretraining teaches vocabulary and style. SFT teaches the task format. For FactSet I'd likely start with RAG, then SFT with LoRA or QLoRA only for narrow, high-volume tasks like classifying transcript sentences, where a small tuned model is cheaper than a large general one."*
- **Expect follow-ups.** LoRA vs QLoRA memory maths; catastrophic forgetting; how you evaluated; when fine-tuning is worth it vs RAG; how you'd serve LoRA adapters (merge vs multi-adapter serving).

---

### Story 6 — AWS: serverless engagement platform + LLM inference on SageMaker (Open Data Fabric, Bluekyte)

**JD skills:** AWS, IaC, CI/CD, load testing, performance, model serving.

- **Situation (Kollect AI).** A customer-engagement platform had to reach customers over SMS, WhatsApp, email and IVR and track callbacks across channels for reporting.
- **Action.** Built it serverless on **AWS Lambda + Pinpoint + Twilio**, with cross-channel callback tracking and Power BI reporting. Infrastructure in **Terraform** with **CI/CD**. Ran **load tests** and tuned the slow paths.
- **Result.** About **30% better responsiveness** after load testing and optimisation (from your portfolio). `[detail: what you changed: e.g. Lambda memory, cold starts, batching, connection reuse]`
- **Second half (Qwen 2.5 7B).** Deployed **Qwen 2.5 7B** on **EC2 / SageMaker (ml.g5.24xlarge)** with auto-scaling and inference optimisation. `[detail: serving container (e.g. TGI / vLLM / LMI), tokens/sec, scale-out policy]`
- **FactSet link.** *"FactSet job posts list S3, Glue, Step Functions, Redshift and Terraform, and the company is now multi-cloud. I'm comfortable with AWS serverless and with hosting open models, which matters when you route cheap tasks to a self-hosted small model."*
- **Expect follow-ups.** Lambda limits (timeout, concurrency, payload); SQS for backpressure; how you'd run a large backfill (Step Functions Map state / Batch / EMR); GPU sizing for a 7B model; cost of always-on GPU endpoints vs serverless inference.

---

### Bonus short stories (have them ready, 30 seconds each)

| Story | Use it for | Key points |
|---|---|---|
| **HRMS for 5 business units, 600 users** (Bridgetown) | Data isolation, access control, owning a backend, working with a separate frontend team | RBAC scoped per business unit; strict no-cross-unit data access; single group admin; AI-assisted leave and AI attendance reports. Maps to **entitlements** at FactSet (who may see which dataset). |
| **Multi-department RAG for Walker Sands** (via Balihans) | Client-facing consulting, permissions in RAG | Department admins connect Google Drive; users pick folders/documents as chat context; PostgreSQL on Supabase. Shows you have worked in a vendor → client model. |
| **Real-time voice agent** (Atlas, delivered for CRM feedback calls) | Async I/O, WebSockets, latency, handling failures | Twilio + OpenAI Realtime over WebSockets; call-status callbacks and fallback URLs so failed calls are logged, not lost; turn detection and interruption handling. |
| **Document processing pipeline** (Atlas) | PDFs, OCR, tables | Microsoft Document Intelligence + Computer Vision; OCR → semantic processing → structured output. |
| **Teaching AI/ML at Masai School** | Communication, mentoring, explaining simply | TA for an AI/ML engineering course with a community of 800+ students. |

---

## 10. Behavioral, HR and manager questions with model answers

How to answer: **STAR** for stories (Situation, Task, Action, Result), keep it to **60–90 seconds**, and **end with what you learned or what you'd do again**. Model answers are written in your voice. Change the wording so it sounds like you, but keep the facts.

### 10.A Motivation and fit

**Q1. Why FactSet?**
*What they're really testing: Have you researched us, and are you motivated by our work, not just any job?*

> "Three reasons. First, the data. FactSet has decades of clean, licensed financial data, fundamentals, estimates, transcripts, filings, and in AI the data is the moat, not the model. Second, FactSet is clearly serious about production AI, not just demos: the MCP server with 650+ clients engaged, Document Search rolled out to 85,000+ users, AI for Banking, and the Google Cloud partnership. Third, the bar for accuracy. In finance, a wrong number in an answer is a real problem, so evaluation, citations and guardrails are core work. That's the kind of engineering I want to get better at."

**Q2. Why Precision Technologies, and why through a vendor rather than directly?**
*What they're really testing: Do you understand the vendor model and will you represent Precision well, or will you jump to the client?*

> "Precision gives me access to a client like FactSet on exactly the kind of GenAI work I want, and Precision itself is moving to be AI-first, with Arionix on the product side. I've worked in a consulting model before. At Atlas and through Balihans for Walker Sands I delivered for clients, so I'm comfortable representing a vendor and owning the client relationship on the technical side. If the engagement goes well, I'd like to grow with Precision's AI practice too."

**Q3. What do you know about this role?**
*What they're really testing: Did you read the JD, and can you connect it to FactSet's real business?*

> "It's a hands-on Python GenAI role: building RAG and agent systems with LangChain and LangGraph, on financial data at scale. Production concerns are a big part of it: concurrency, FastAPI services, vector search quality, cost, testing and observability. Fine-tuning comes in where it's worth it. My guess is the team works on things like document search over filings and transcripts, or agents that call FactSet's data APIs and MCP tools. Could you tell me which product area this team supports?"

**Q4. Why are you leaving your current job after about six months?**
*What they're really testing: Are you a flight risk, and will you speak badly about employers?*

*(Expect this. You joined Bridgetown in May 2026.)*
> "I joined Bridgetown to build products from zero, and that phase has gone well. PTBuddy and the Anya assistant are built and in testing with doctors, and the HRMS and ATS backends are live. What I want next is depth and scale: production GenAI on large, high-quality data, with a strong engineering team and higher standards for evaluation and reliability. Bridgetown is a recruitment business, so AI is a support function there. At FactSet, AI on data *is* the product. It's not about leaving something bad, it's about the next step."
>
> Don't criticise Bridgetown. Keep it forward-looking.

**Q5. Your CV shows several moves in four years. Why should we believe you'll stay?**
*What they're really testing: Stability. Will you stay long enough to justify onboarding you onto a client project?*

> "Each move was a step up in AI depth: backend and AWS, then LLMs and fine-tuning at Bluekyte, then multi-agent and RAG systems at Atlas, then owning products end to end at Bridgetown. I was learning fast and following the work. Now I'm looking for a place where I can go deep for several years, and a long client engagement on FactSet's AI platform is exactly that. I'd rather prove it with my work than promise it."

**Q6. Where do you see yourself in 3–5 years?**
*What they're really testing: Do your goals match what this role and engagement can offer?*

> "Technically deep in production AI systems, retrieval, agents and evaluation, and leading a small group of engineers on a platform others rely on. In this setup, that could mean becoming the person FactSet trusts on this engagement and helping Precision grow its AI practice."

**Q7. What kind of work energises you most?**
*What they're really testing: What motivates you, and does it match the day-to-day of this job?*

> "Taking something that works in a notebook and making it reliable: adding the eval set, finding where it fails, making it fast and cheap, then watching real users use it."

### 10.B Ownership, delivery and problem solving

**Q8. Tell me about the hardest technical problem you've solved.**
*What they're really testing: Depth. Did you personally solve something hard, and can you explain it clearly?*

> Use **Story 1** (multimodal RAG with tables) or **Story 3** (stateful assistant with bounded memory and failover). Explain the specific failure, how you found it, what you changed, and how you checked it worked.

**Q9. Tell me about a production incident you handled.**
*What they're really testing: How you behave under pressure: diagnosis, communication, and learning afterwards.*

> *Pick a real one. Use this structure and fill in the facts:*
> "**Situation:** `[e.g. the primary LLM provider started timing out / returning 429s during peak use of Anya]`. **Task:** keep the assistant usable without blowing up cost. **Action:** I checked CloudWatch logs and per-call latency metrics, confirmed it was the provider and not our code, and the retry-with-backoff and failover path moved traffic to the fallback model. Then I `[e.g. tightened the timeout, capped retries, added a circuit breaker so we stop hammering a failing provider]`. **Result:** `[e.g. users saw slower answers but no errors; time to recover]`. **Learning:** design failover before you need it, and log enough per call to diagnose in minutes."
>
> If you have no big incident, use a smaller one honestly, such as a webhook storm (Stripe), duplicate tickets on retries, or a failing call-status callback in the voice agent.

**Q10. Tell me about a failure or a mistake.**
*What they're really testing: Self-awareness and honesty. Do you own mistakes and change your process?*

> "**Situation:** On an early RAG build I chunked documents at a fixed size and judged quality by reading a few answers myself.
> **Task:** The system had to answer real users' questions over PDFs and spreadsheets reliably.
> **Action:** In front of real users it failed on tables and on questions that needed two sections of a document. My mistake was not building an evaluation set first. I built a small gold set of questions with known source passages, measured retrieval separately from generation, and moved to structure-aware chunking, keeping tables whole and splitting by section.
> **Result:** `[your number: e.g. retrieval hit rate on the gold set before vs after]`. The lesson stuck: I now build the eval set in the first week of any RAG project."
>
> (Use this only if it's true for one of your projects. It matches the advanced chunking + QA evaluation in your enterprise RAG work. Otherwise choose another real one.)

**Q11. Tell me about a time you disagreed with a design decision.**
*What they're really testing: Can you disagree respectfully and decide with evidence rather than ego?*

> "**Situation:** `[Real example: e.g. a teammate wanted to put every agent step into one big prompt / use one framework for everything / skip structured outputs]`.
> **Task:** We had to pick one approach before the sprint ended, and I thought theirs would break in production.
> **Action:** I didn't argue opinions. I built a quick comparison on `[N]` real examples, measured `[accuracy / latency / cost]` for both options, and shared the results in a short note.
> **Result:** `[Outcome: we went with X / we compromised on Y]`. If the data had gone the other way, I'd have gone with their approach. The point was to decide on evidence, and we kept a good working relationship."
>
> Good real-world candidates from your work: **CrewAI vs LangGraph** (you've used both: CrewAI for TPRM, LangGraph for RAG and Anya), **strict JSON contract vs free text**, **fine-tuning vs RAG** for the legal assistant.

**Q12. Tell me about a time you had to learn a new technology quickly.**
*What they're really testing: Learning speed and method. Can you ramp up on FactSet's stack quickly?*

> "**Situation:** At Atlas we needed a natural-sounding outbound voice survey agent, and the OpenAI Realtime API was new. The docs were thin, and turn detection and interruptions weren't obvious.
> **Task:** Get from zero to a working, reliable CRM feedback-call agent on Twilio.
> **Action:** I read the docs and examples, built a tiny prototype that just streamed audio over a WebSocket, then added one feature at a time: turn detection, interruption handling, transcription and voice settings. I kept a notes file of every config I tried and what it changed, so tuning was repeatable.
> **Result:** Within `[time]` we delivered the CRM feedback-call agent, and the same engine was then adapted as prototypes for three more industries: lead qualification, appointment reminders and candidate screening."
>
> Other options: MCP (you built MCP tools early), LangGraph checkpointing.

**Q13. How do you handle ambiguous requirements?**
*What they're really testing: Can you work without perfect specs, and do you clarify before building?*

> "I write down what I think the requirement is, turn it into 3–5 concrete example inputs and expected outputs, and confirm them with the stakeholder. For AI features that becomes the first eval set. Then I build a thin prototype end to end so people react to something real. I did this on every Bridgetown product. I'm involved from requirements gathering to go-live."

**Q14. How do you prioritise when everything is urgent?**
*What they're really testing: Judgement and communication about trade-offs and priorities.*

> "I ask what breaks if each item slips, and who is blocked. Production issues and things blocking others come first. Then I tell my manager the order I'm working in, so if they disagree they can change it early. I'd rather over-communicate the plan than silently miss something."

**Q15. Tell me about a time you improved performance or cost.**
*What they're really testing: Do you think about cost and performance, and can you measure them?*

> "**Situation:** In Anya, every message re-sent the whole conversation history to the model, so long conversations got slower and more expensive with each turn.
> **Task:** Keep answers personalised while capping cost and latency per message.
> **Action:** I added rolling conversation summarisation and a bounded-token memory: older turns are summarised into a short running summary, recent turns are kept in full, and the prompt stays under a fixed token budget. I tracked tokens, latency and cost per LLM call in CloudWatch to check the effect.
> **Result:** Cost per message stopped growing with conversation length. `[your number: avg tokens per call / cost per conversation before vs after]`."
>
> Alternative: the **~30% responsiveness improvement** on Kollect AI through load testing and optimisation (Story 6).

**Q16. Tell me about something you built that you're proud of.**
*What they're really testing: What you value in engineering quality.*

> Anya (Story 3) or the MCP ticket system (Story 2). Say why: *"Not because it's clever, but because it fails gracefully: deterministic fallback, failover, guardrails."*

**Q17. How do you make sure an LLM feature is good enough to ship?**
*What they're really testing: Do you understand LLM evaluation, beyond 'it looked good'?*

> "Four things. A gold evaluation set built with the domain expert. Separate metrics for retrieval (Recall@K) and for the answer (faithfulness to sources, correctness, format validity). Guardrails and fallbacks for when it fails. And monitoring after launch: latency, cost, error rates, user feedback. Then I add the production failures back into the eval set. For finance I'd add a check that every number in an answer can be traced to a source."

**Q18. Have you worked on regulated or high-stakes data?**
*What they're really testing: Can you be trusted with sensitive, licensed or regulated data?*

> "Yes. TPRM is risk and compliance work, so outputs had to be traceable and checked. Anya runs in a health context with clinical guardrails. The HRMS keeps strict data isolation between five business units. In each case the rule was the same: the system must know what it's not allowed to do or see."

### 10.C Teamwork, communication and the vendor setup

**Q19. Tell me about a conflict with a teammate.**
*What they're really testing: Emotional maturity and collaboration.*

> "**Situation:** `[Real example: e.g. a frontend teammate on the HRMS/ATS and I disagreed on the API contract, and it was causing rework on both sides]`.
> **Task:** Unblock the work without damaging the relationship.
> **Action:** I asked for a one-to-one call early instead of arguing in comments. We started from the shared goal (ship the feature on time), listed what each side needed, and agreed to write the contract down as a shared schema `[e.g. OpenAPI / Pydantic models]` that both sides would test against.
> **Result:** `[Outcome: e.g. rework stopped; later features used the same pattern]`. Afterwards I made sure we were fine personally."
>
> Principles to say if asked: talk early, separate the person from the problem, decide on evidence or by the decision owner.

**Q20. How do you work with offshore/onsite or distributed teams?**
*What they're really testing: Can you work across locations without creating friction or delays?*

> "I've worked in client-vendor setups across India and the US: Bridgetown is a US firm with business units in India, and Walker Sands was a US client delivered through Balihans. What works for me: written updates at the end of my day so the other side starts their morning with them, short design docs instead of long calls, clear owners for each task, and a fixed overlap window for live discussion. I also write a short summary after every call."

**Q21. FactSet is US East Coast. How do you handle time zones?**
*What they're really testing: Practical availability and willingness to overlap with US hours.*

> "I'm comfortable keeping a daily overlap with US Eastern time, `[e.g. 2–4 hours in my evening]`, for standups and design discussions, and doing focused work outside it. For production support I'm fine with a clear on-call rotation. I'd want to agree the overlap hours up front so it's sustainable." *(Adjust to the real location of the role; confirm with the recruiter.)*

**Q22. How do you explain a technical trade-off to a non-technical stakeholder?**
*What they're really testing: Communication with business users, which matters for client-facing vendor roles.*

> "I explain it in terms of their outcome: speed, cost, risk. For example: 'The bigger model is 3% more accurate on our test set but costs 5 times more per question. For the summary page, the small model is good enough. For the numbers table, we use the bigger one.' Teaching 800+ students at Masai has trained me to drop jargon and use examples."

**Q23. You'll be a vendor employee inside a client team. How do you handle being "the contractor"?**
*What they're really testing: Will you fit in as a vendor: owner mindset, but respecting client boundaries and confidentiality?*

> "I act like an owner of the work while respecting that FactSet owns the decisions and the data. In practice: follow their engineering standards and security rules strictly, raise risks early, document what I build so the team doesn't depend on me alone, and keep Precision informed at a high level without sharing anything confidential."

**Q24. What would you do if the client asked you to do something you think is wrong (for example, skip tests to hit a date)?**
*What they're really testing: Integrity and judgement when there's pressure from the client.*

> "I'd explain the risk in concrete terms, propose a smaller option, like shipping behind a feature flag or with a minimal test set, and let the owner decide with full information. If it's a security or compliance issue, I wouldn't cut that corner, and I'd escalate politely through the right channel."

**Q25. How do you take feedback? Give an example.**
*What they're really testing: Coachability.*

> "**Situation:** `[Real example: e.g. a reviewer said my PRs were too big to review properly]`.
> **Task:** Make my work easier for others to review and trust.
> **Action:** I thanked them, asked for a specific example, and changed the habit: `[e.g. smaller PRs, a short design note before coding, a checklist in the PR description]`.
> **Result:** `[e.g. review time dropped; fewer back-and-forth comments]`. I checked back with the reviewer a few weeks later to confirm it had improved."

**Q26. How do you mentor or help others?**
*What they're really testing: Leadership potential and communication.*

> "As a TA at Masai School I run tutorials and doubt sessions for an AI/ML engineering course with a community of 800+ students. The trick is finding the exact concept someone is missing, often something smaller than the topic they asked about, and explaining it from first principles with an example. In teams I do the same through code reviews and short internal write-ups."

**Q27. Do you prefer to work alone or in a team?**
*What they're really testing: Team fit and independence.*

> "Both. I like deep solo time for building, and a team for design reviews, catching blind spots and shipping. The best results come from clear ownership plus frequent small check-ins."

### 10.D HR and logistics

**Q28. What is your notice period?**
*What they're really testing: Logistics. Can you actually join when the client needs you?*

> "`[Your actual notice period, e.g. 30/60/90 days]`. `[If true: I can try to negotiate an earlier release / I can buy out part of it.]`"
>
> Check your Bridgetown contract before the first call. Never guess. Vendors often drop candidates whose notice period changes during the process.

**Q29. Are you working anywhere else at the moment? Any side engagements?**
*What they're really testing: Honesty about dual employment. Background checks will find any mismatch.*

*(Important for you, see section 13.)*
> Answer **honestly and consistently with your CV and LinkedIn**. Example shape: "My full-time role is Senior AI Engineer at Bridgetown. I'm also a part-time teaching assistant at Masai School, `[and I have consulting work with X — current or completed]`. If FactSet or Precision needs exclusivity, `[I'll wrap up / pause those before joining]`."
>
> Decide **before** the interview what you'll keep and what you'll stop. Background checks and client policies will look at this.

**Q30. Are you open to relocation / hybrid / onsite?**
*What they're really testing: Logistics and flexibility on location.*

> "`[Your real preference]`. I'm flexible on `[X]`. Could you confirm where this role is based? I saw Precision has offices in New Jersey, Dallas and Hyderabad, and FactSet has a large presence in India too."
>
> **The JD does not state the location clearly. Confirm it with the recruiter: city, onsite/hybrid days, and whether you'd sit at a FactSet office or Precision's.**

**Q31. What are your salary expectations?**
*What they're really testing: Whether you fit the budget, and whether you negotiate professionally.*

> Approach (no figures here, you set them):
> 1. **Delay if you can:** "I'd like to understand the level and scope first. Could you share the band approved for this role?"
> 2. **If pushed, give a researched range**, not a single number: "Based on the role, 4+ years of production GenAI experience and the market, I'm looking at `[your range]` `[CTC/base, currency]`. I'm flexible depending on the overall package."
> 3. **Anchor on value and level, not on your current salary.**
> 4. **Ask what's included:** fixed vs variable, benefits, bonus, notice/bond clauses, appraisal cycle (Precision's, since they're your employer).
> 5. **Know your walk-away number** before the HR call.
>
> Homework: check the market band for "AI/ML Engineer, 4–6 years" in the role's real location (Glassdoor, AmbitionBox, Levels.fyi for India; Glassdoor/Indeed/Levels.fyi for the US). `[Write your min / target / stretch here]`

**Q32. Why should we hire you over other candidates?**
*What they're really testing: Can you summarise your value clearly and with confidence?*

> "Because I've already done the full loop that this JD describes, in production: RAG over messy documents, LangGraph agents with checkpoints and failover, MCP tools, FastAPI services, AWS deployment, cost and latency tracking, and a LoRA fine-tune. I care about evaluation and failure modes, which matters a lot on financial data. And I communicate clearly, which matters in a vendor-client setup."

**Q33. What is your biggest weakness?**
*What they're really testing: Self-awareness, honesty, and whether the weakness is a deal-breaker for this JD.*

> "Large-scale distributed data processing with Spark is the area where I have the least production depth. My data work has mostly been pandas-scale and pipeline-level. I've been closing the gap by `[e.g. practising PySpark and Polars on large Parquet datasets, partitioning and skew handling]`, and I'm upfront about it so the team can pair me with the right people early."
>
> (Honest, relevant, shows a plan. Make sure the "closing the gap" part is true before you say it.)

**Q34. What is your greatest strength?**
*What they're really testing: Does your strength match what the role needs?*

> "Turning AI prototypes into reliable systems. I think about what happens when the model is slow, wrong or down, and I build the fallback, the eval set and the monitoring. Anya's deterministic fallback and multi-model failover are an example."

**Q35. Do you have any questions about the contract or employment terms?**
*What they're really testing: Are you careful and informed about your own employment terms?*

> See section 12.3. Always ask about the employment type, the bench policy, and who does your appraisal.

**Q36. Can you start on `[date]`? Any planned leave?**
*What they're really testing: Logistics and honesty.*

> Answer honestly. Mention any planned leave now, not after the offer.

**Q37. Are you interviewing elsewhere?**
*What they're really testing: How urgent your timeline is, and how serious you are about this role.*

> "Yes, I'm in a few conversations, which is normal. This one is a top priority because of FactSet's AI work. If there's a timeline you're working to, I'll keep you updated."

**Q38. What would your current manager say about you?**
*What they're really testing: Self-awareness and how others see you; they may check references.*

> "That I take ownership from requirements to go-live, that I build things that fail safely, and that I communicate clearly. Something to improve: `[real one, e.g. I sometimes go deep into a problem before sharing an early draft; I now share drafts earlier]`."

**Q39. How do you keep up with AI changes?**
*What they're really testing: Will you stay current in a fast-changing field without chasing every trend?*

> "I follow model releases and framework changelogs (LangChain/LangGraph, MCP), read papers when something matters to my work (retrieval, evals), and I try new things in small prototypes before using them in production. Teaching at Masai also forces me to keep my explanations current."

**Q40. Tell me about a time you went above and beyond for a user or client.**
*What they're really testing: Client focus. Will you represent Precision well in front of FactSet?*

> *(FactSet's careers pages talk about "going above and beyond for our clients and each other". Use that phrase naturally.)*
> "**Situation:** `[Real example: e.g. on the CRM voice agent, calls that were busy, unanswered or dropped simply disappeared]`.
> **Task:** The scope was the conversation itself, but lost calls meant lost feedback for the client.
> **Action:** I added Twilio call-status callbacks (answered, busy, no-answer, failed) and fallback URLs, so every failed or dropped call was logged for retry instead of being lost.
> **Result:** `[e.g. every call attempt now had an outcome record; the sales and support teams could re-try failed calls]`. It wasn't in the original scope, but it protected the client's data."

---

## 11. "What do you know about us?" questions

### 11.A About FactSet

**Q41. What do you know about FactSet?**
*What they're really testing: Basic preparation. Do you know the company's business and recent results?*

> "FactSet provides financial data, analytics and software to investment professionals: asset managers, banks, wealth managers and corporates. It has more than 9,200 clients and 260,000+ users, and ASV retention above 95%. FY2026, which ended in August, had about $2.48 billion in revenue, up about 6.7%, with organic ASV up 7%. Products include Workstation, data feeds and APIs, portfolio analytics, and, through LiquidityBook, trading tools. The big shift now is AI. Sanoke Viswanathan became CEO in September 2025, Kate Stepp became the first Chief AI Officer in March 2026, and AI-related ASV more than doubled last year."

**Q42. What do you know about FactSet's AI products?**
*What they're really testing: Do you understand FactSet's AI direction and where this role fits in it?*

> "It started with assistants inside Workstation: Mercury, Transcript Assistant for earnings calls, and Portfolio Commentary. In March 2026 the AI beta went to over 85,000 users with AI-enabled Document Search over transcripts, filings and news. Then FactSet moved to AI-ready data: an MCP server announced in December 2025, then an unstructured-data MCP, a vectorized data API and a Portfolio Analytics MCP. On the agent side there's AI for Banking with Finster AI, the TIFIN partnership for wealth, and the June 2026 Google Cloud partnership bringing Gemini agents into Workstation and FactSet's MCP into Gemini Enterprise. On the last earnings call the CEO said over 650 clients were engaged with MCP, and that a client-assist agent resolves more than 30% of user requests without a human."

**Q43. Who are FactSet's competitors, and what makes FactSet different?**
*What they're really testing: Market awareness, and whether you can explain FactSet's edge.*

> "Bloomberg, LSEG (Refinitiv/Workspace), S&P Global Market Intelligence (Capital IQ), Morningstar, and AI-native newcomers. FactSet's strengths are breadth of connected data with strong concordance (linking entities across datasets), deep portfolio analytics for the buy side, open delivery (APIs, cloud feeds, MCP), and being model-neutral: it works with frontier labs, open-weight models and several clouds instead of forcing one."
>
> Don't bash competitors. Note: LSEG also has an MCP offering, so FactSet isn't the only one. "First to announce MCP sans intermediary" is FactSet's own claim.

**Q44. What risks or challenges do you think FactSet faces with AI?**
*What they're really testing: Strategic thinking and honesty, without being negative.*

> "Two I'd point to. First, AI could reduce the value of a terminal seat if users get answers inside other tools. FactSet's answer is to be the trusted data layer *inside* those tools through MCP and partnerships, and to price on consumption as well as seats, which the CEO talked about on the Q4 call. Second, trust and cost: answers must be accurate and traceable, and token spend must be controlled. FactSet already reports on token governance. Those are exactly the engineering problems this role works on."

**Q45. Why do you think FactSet needs a vendor engineer for this?**
*What they're really testing: Do you understand why the client uses vendors, and how you add value?*

> "AI demand is growing faster than any team can hire for. FactSet has said AI-enabled projects grew about 40% in Q4. Vendors let FactSet add skilled people quickly on specific workstreams. My job would be to add value from week one and leave behind clean, documented work."

**Q46. Have you used FactSet?**
*What they're really testing: Honesty, and whether you've made an effort to learn the product.*

> Be honest: "I haven't used Workstation professionally. I've read the Developer Portal and seen that the Python SDKs are published on PyPI under `fds.sdk`, with OAuth client-credential auth. I've also gone through the AI announcements."
>
> **Homework:** spend 30 minutes on developer.factset.com and the FactSet Insight blog (insight.factset.com) so this answer is true and specific.

### 11.B About Precision and Arionix

**Q47. What do you know about Precision Technologies?**
*What they're really testing: Did you research your actual employer, not just the client?*

> "Precision is an IT services and staffing firm working with enterprises since 2010, headquartered in Monmouth Junction, New Jersey, with offices in Dallas and Hyderabad. It's founder-led by Deepali Khadakban, women- and minority-owned, and has 4x Inc. 5000 recognition. Practices include Agile transformation, PMO, automation, app development, BI and analytics, and Salesforce, across BFSI, healthcare, retail and manufacturing. Clients include FactSet, Bank of America, Anthem, Carelon, Oracle and 7-Eleven. Recently it's positioned itself as an AI-first transformation partner, and it has launched Arionix."

**Q48. What do you know about Arionix?**
*What they're really testing: Interest in Precision's own products and long-term fit with Precision.*

> "Arionix is an enterprise context-intelligence platform: 'one context layer for every agent in your enterprise.' The problem: companies buy copilots, agents, testing, security and observability tools, but each sees only a slice of the engineering lifecycle. Arionix uses read-only connectors and event feeds from Jira, Git, CI/CD, ITSM, monitoring and wikis to build a context graph. A story, its code, tests and release become one connected trace. For each task it assembles a small, cited, permission-scoped context bundle with PII removed. It runs inside the customer's perimeter, in their VPC, on-prem or air-gapped Kubernetes, works with any LLM or SLM, and requires human approval for write-backs. The pilots start with the Procedure and Engineering layers."

**Q49. How would you build something like Arionix? (They may ask this to test you.)**
*What they're really testing: System design ability on a problem Precision cares about.*

> Short design answer:
> 1. **Connectors**: webhooks plus polling with checkpoints per source (Jira, GitHub/GitLab, Jenkins/GitHub Actions, PagerDuty, Confluence). Idempotent upserts. Respect each source's rate limits with bounded concurrency and backoff with jitter.
> 2. **Normalise into events and entities** (ticket, commit, PR, build, deploy, incident, doc) with stable IDs.
> 3. **Link them into a graph**: ticket keys in commit messages and branch names, PR → build → deploy IDs, incident → deploy by time window and service. Store in a graph DB or Postgres with edge tables.
> 4. **Index text** (tickets, PR descriptions, docs) in a vector store plus BM25 for hybrid search.
> 5. **Context bundle builder**: given a task, filter by the user's permissions *before* retrieval, walk the graph a few hops from the seed entity, run hybrid search, rerank, deduplicate, keep within a token budget, add citations, redact PII.
> 6. **Act loop**: agent proposes an action → policy check → human approval (LangGraph `interrupt`) → write back → record the outcome on the graph.
> 7. **Ops**: everything inside the VPC, the customer's KMS keys, audit logs to their SIEM, an evaluation set of real engineering questions.

**Q50. Why is a context layer like Arionix useful? Any concerns?**
*What they're really testing: Balanced critical thinking about a product.*

> "Useful: agents get the right context instead of the whole world, so answers are better, tokens are cheaper and access control is enforced in one place. Concerns to solve: keeping the graph fresh, getting entity links right when people don't tag commits with ticket IDs, permission drift between source systems and the graph, and proving value with clear metrics, such as less rework and faster incident triage."

**Q51. Would you be interested in contributing to Arionix as well?**
*What they're really testing: Long-term interest in Precision beyond one client project.*

> "Yes. It's very close to what I've built: MCP tools over Outlook and SharePoint, permission-scoped RAG for departments at Walker Sands, strict data isolation in the HRMS. My focus would be the FactSet engagement first, but I'd be happy to share what I learn about agents in production."

---

## 12. Smart questions to ask the interviewer

Pick **3–4 per round**, matched to who you're talking to. Don't ask anything you could have read on the website.

### 12.1 For the FactSet technical interviewer / architect

1. "Which product area does this team support: Document Search, the MCP/AI-ready data services, AI for Banking, or something else?"
2. "What does the stack look like for LLM work here: which orchestration (LangGraph?), which vector store, which model providers, and how do you choose between them?"
3. "How do you evaluate RAG and agent quality today? Is there a shared eval set or harness, and does it gate releases in CI?"
4. "How do you handle entitlements, making sure an agent only retrieves data the user is licensed to see?"
5. "What's the biggest production pain right now: latency, cost, retrieval quality, or data freshness?"
6. "The CEO mentioned token governance on the last call. How does that show up for engineers, as per-team budgets, routing rules, or dashboards?"
7. "How are new filings and transcripts brought into the index: streaming, micro-batch, or nightly? What's the freshness target?"
8. "What does a typical week look like: how much new build vs support vs experiments?"

### 12.2 For the FactSet hiring manager

9. "What would a great first 90 days look like for this role?"
10. "How do vendor engineers work with FactSet employees here: same standups, same code review, same on-call?"
11. "What separates people who do well on this team from people who struggle?"
12. "How is success measured for this role: shipped features, quality metrics, or something else?"
13. "With the Google Cloud partnership and multi-cloud move, does this team build on AWS, GCP or both?"
14. "What did the team take away from the Investor Day 'FactSet Intelligence' roadmap? What changes for this team in 2027?"

### 12.3 For Precision (recruiter, HR, delivery manager)

15. "Could you confirm the level for this role? The JD says Junior in the title and Senior in the overview."
16. "Is this full-time on Precision's payroll, and what's the expected duration of the FactSet engagement?"
17. "Where exactly is the role based, and what are the onsite/hybrid expectations and working hours?"
18. "Who does my performance review and appraisal, and how does FactSet's feedback feed into it?"
19. "If the client engagement ends, what is Precision's redeployment or bench policy?"
20. "Are there any service agreements, bonds, training-cost clawbacks or non-compete clauses in the contract?"
21. "What does the interview process look like from here, and what's the expected timeline?"
22. "Is there a chance to contribute to Precision's AI practice or Arionix alongside the client work?"

### 12.4 Ending question (any round)

23. "Is there anything in my background that makes you hesitate about my fit for this role? I'd like the chance to address it."

---

## 13. Red flags and gotchas

### 13.1 About you (prepare these)

| Gotcha | Why it matters | What to do |
|---|---|---|
| **Short tenure at Bridgetown** (since May 2026) | They will ask "why leave so soon?" | Use Q4. Forward-looking, no blame. |
| **Concurrent engagements on your profile**: Masai TA, Walker Sands via Balihans, ShaktyAI | Vendors and clients often check for dual employment; background verification may flag overlaps. | Decide **before** interviews which are current, which are finished and which you'll stop. Make CV, LinkedIn and your answers match exactly. Don't hide anything that a background check will find. |
| **Background verification** | Precision/FactSet will verify employers, dates and education. | Have offer letters, relieving letters, payslips and degree certificates ready. Dates in your CV must match these documents exactly (e.g. Atlas Dec 2024 – May 2026). |
| **The "Senior" title vs "Junior" role** | Over-claiming seniority can make you look expensive. Under-claiming can lower your offer. | Use section 7: scope over title, salary tied to the band. |
| **Numbers in your portfolio** (~70%, ~40%, ~30%, 600 users, etc.) | Interviewers will ask "how did you measure that?" | Have a one-sentence method for each. |
| **Spark / Polars depth** | The JD asks for it; it's your thinnest area. | Admit it honestly (Q33), show you know the concepts, and do some real practice before the client round. |
| **CrewAI vs LangGraph** | You used CrewAI for TPRM; the JD wants LangGraph. | Explain when you'd pick each, and say you'd use LangGraph for production state, checkpoints and human-in-the-loop. |
| **Continual pretraining vs SFT** | Easy to blur in an answer. | Use the precise wording in Story 5. |
| **Confidentiality** | Talking about past clients' internals can look bad. | Describe architecture and your role, not client secrets or code. Use phrases like "a B2B client" if you're unsure what you may name. |
| **Don't mention** | Anything you've removed from your public profile. | Keep the story to the roles above. |

### 13.2 About the opportunity (check these)

| Gotcha | What to check |
|---|---|
| **Training-and-placement model** | Precision also runs paid training/placement programs. Confirm this is a **direct full-time hire for a live FactSet requirement**, with **no training fee, no bond and no clawback**. |
| **Location not clear in JD** | Get city, onsite/hybrid days and working hours in writing. |
| **Contract type** | Full-time employee vs contract (C2H/C2C). Benefits, leave, notice period. |
| **Rate vs salary** | The vendor bills FactSet more than it pays you. That's normal. Negotiate on the market value of your skills, not on the client rate. |
| **Engagement duration and bench** | What happens if FactSet ends or shrinks the project. FactSet did cut headcount in FY2026 and again in September 2026, and booked $46.2M in restructuring costs. Contractor budgets can change fast. |
| **Interviewer identity** | Make sure the "client round" really is with FactSet staff. Confirm names and email domains on invites. |
| **Recruiter asking for sensitive documents early** | Share ID or financial documents only after an offer, through official channels. |
| **Non-solicit / non-compete** | Vendor contracts often stop you from joining the client directly for 6–12 months. Read the clause. |

### 13.3 Common interview traps

- **"Explain the GIL"**: say what it is (one thread runs Python bytecode at a time in CPython), why I/O-bound work still benefits from threads and asyncio, and why CPU-bound work needs processes. Mention that Python 3.13+ has an experimental free-threaded build.
- **"Recall@K is high but answers are bad"**: the problem is ranking, context assembly or generation, not retrieval. Check precision of the top chunks, reranking, chunk boundaries and the prompt.
- **"Why not just fine-tune on all of FactSet's data?"**: facts change daily, fine-tuning doesn't give citations, entitlements can't be enforced inside model weights, and it's costly. Use RAG for facts and fine-tuning for format and narrow tasks.
- **"How do you prevent hallucinated numbers?"**: pull numbers from tools or structured data, not from model memory. Require citations. Run a post-check that every number in the answer appears in a source. Refuse when unsure.
- **Live coding**: say your plan before typing, handle edge cases, mention complexity, and write at least one test.

---

## 14. Day-before checklist

**Research (45 min)**
- [ ] Watch or skim the **FactSet Investor Day (10 Nov 2026)** replay or slides on investor.factset.com. Note 2–3 points about "FactSet Intelligence".
- [ ] Re-read sections 3 and 4 (products and AI timeline) and the Q4 FY2026 numbers: revenue $2.48B, organic ASV +7%, AI ASV more than doubled, 650+ MCP clients.
- [ ] Spend 20 min on developer.factset.com and insight.factset.com.
- [ ] Re-read Arionix's homepage (arionix.ai) once.
- [ ] Look up your interviewers on LinkedIn (team, background) if you have their names.

**Your story (60 min)**
- [ ] Say the 60-second and 2-minute intros out loud with a timer.
- [ ] Rehearse Stories 1, 2 and 3 fully, and Stories 4–6 in short form.
- [ ] Fill in every `[your number: ...]` you can defend. Delete the ones you can't.
- [ ] Prepare a real answer for: incident (Q9), failure (Q10), disagreement (Q11), conflict (Q19).
- [ ] Decide your answers on: notice period, side engagements, location, salary range (min / target).

**Technical warm-up (60–90 min)**
- [ ] Write from memory: `asyncio.Semaphore` + `gather` with retries, exponential backoff and jitter, plus a timeout.
- [ ] Write a minimal FastAPI app with a streaming endpoint and a lifespan handler.
- [ ] Explain HNSW vs IVF, hybrid search + RRF, and cross-encoder reranking in 1 minute each.
- [ ] Draw a LangGraph agent with tools, a checkpointer and a human-approval `interrupt`.
- [ ] One PySpark/Polars practice: read partitioned Parquet, group by, handle a skewed key.
- [ ] LoRA vs QLoRA in 1 minute.

**Logistics**
- [ ] Test camera, mic, internet, screen sharing, and a code editor or online IDE.
- [ ] Quiet room, charger plugged in, phone silent, water nearby.
- [ ] CV open (the same version you sent), plus a one-page architecture sketch of Anya and the enterprise RAG platform.
- [ ] Confirm the time zone of the interview slot (US Eastern vs IST).
- [ ] Have your questions from section 12 written down: 3–4 per round.
- [ ] Sleep. A clear head beats one more hour of reading.

---

## 15. Sources

All accessed 23 Nov 2026. Dates are publication dates where known.

**FactSet: financials and leadership**
- FactSet Q4 & FY2026 earnings release (SEC 8-K, 30 Sep 2026): https://www.sec.gov/Archives/edgar/data/0001013237/000162828026063888/fdsq42026earningsrelease.htm
- FactSet FY2026 10-K (period ending 31 Aug 2026): https://www.sec.gov/Archives/edgar/data/0001013237/000162828026066391/fds-20260831.htm
- Q4 FY2026 earnings call transcript (Webull, 30 Sep 2026): https://www.webull.com/news/15672802116584448
- Benzinga on Q4 FY2026 and FY2027 guidance (Sep 2026): https://www.benzinga.com/trading-ideas/movers/26/09/62089345
- Zacks on Q4 FY2026 regional growth: https://www.zacks.com/stock/news/2998335/factset-s-q4-earnings-beat-estimates-revenues-increase-6-3-y-y
- FactSet Investor Day 2026 (GlobeNewswire, 10 Nov 2026): https://www.globenewswire.com/news-release/2026/11/10/3399323/0/en/factset-hosts-investor-day-2026.html
- Chief AI Officer & CTO appointments (SEC 8-K, 4 Mar 2026): https://www.sec.gov/Archives/edgar/data/1013237/000162828026014385/factsetpressrelease.htm
- CEO bio, Sanoke Viswanathan (FactSet IR): https://investor.factset.com/board-member/Sanoke-Viswanathan
- CEO succession plan: https://seekingalpha.com/pr/20123955-factset-announces-ceo-succession-plan
- CFO transition (FactSet IR, 2026): https://investor.factset.com/news-releases/news-release-details/factset-announces-chief-financial-officer-transition
- Chief People & Workforce Transformation Officer (FactSet IR, Jul 2026): https://investor.factset.com/news-releases/news-release-details/factset-announces-appointment-chief-people-workforce
- Workforce cuts and $46.2M restructuring (Hartford Business Journal, 2026): https://hartfordbusiness.com/article/norwalk-financial-data-provider-confirms-global-workforce-cuts-reports-46-2m-in-restructuring-costs/
- Headcount summary (Stratrix, third party): https://www.stratrix.com/companies/factset-research-systems/layoffs

**FactSet: AI products and partnerships**
- MCP server announcement (GlobeNewswire, 16 Dec 2025): https://www.globenewswire.com/fr/news-release/2025/12/16/3206057/7768/en/FactSet-Meets-Demand-for-AI-Ready-Data-First-to-Announce-MCP-Sans-Intermediary.html
- Portfolio Analytics MCP (Nasdaq, 26 Jun 2026): https://www.nasdaq.com/press-release/factset-expands-model-context-protocol-suite-portfolio-analytics-2026-06-26
- AI beta to 85K users + Document Search (GlobeNewswire, 26 Mar 2026): https://www.globenewswire.com/news-release/2026/03/26/3262928/7768/en/factset-deploys-ai-beta-to-more-than-85k-users-announces-ai-enabled-document-search-functionality-to-transform-financial-productivity.html
- AI for Banking with Finster AI (Nasdaq, 30 Mar 2026): https://www.nasdaq.com/press-release/factset-accelerates-innovation-banking-launch-new-ai-native-solution-partnership
- Google Cloud partnership (30 Jun 2026): https://www.googlecloudpresscorner.com/2026-06-30-FactSet-Announces-Strategic-Partnership-with-Google-Cloud-to-Bring-Advanced-AI-to-Financial-Intelligence
- MCP live in Gemini Enterprise (25 Aug 2026): https://www.googlecloudpresscorner.com/2026-08-25-FactSets-AI-Ready-MCP-Integration-Now-Live-in-Gemini-Enterprise-for-Financial-Services
- TIFIN.AI partnership (Jun 2026): https://investor.factset.com/news-releases/news-release-details/factset-expands-wealth-management-workflow-ai-capabilities
- Amazon Quick Research (GlobeNewswire, 4 Dec 2025): https://www.globenewswire.com/news-release/2025/12/04/3200328/0/en/FactSet-Tapped-by-Amazon-for-Cloud-Ready-Market-Intelligence.html
- Vectorization service, Kate Stepp interview (WatersTechnology, 13 May 2026; paywalled): https://www.waterstechnology.com/emerging-technologies/7953080/factsets-vectorization-service-aims-to-improve-agent-accuracy
- Intelligent Platform initiative (Nasdaq, Nov 2024): https://www.nasdaq.com/press-release/factset-unveils-intelligent-platform-initiative-supercharge-client-workflows-2024-11
- Portfolio Commentary (FactSet IR, Apr 2024): https://investor.factset.com/news-releases/news-release-details/factset-introduces-ai-powered-portfolio-commentary
- Transcript Assistant (A-Team Insight, 2024): https://a-teaminsight.com/blog/factset-introduces-interactive-genai-solution-transcript-assistant
- CTO perspective on AI agents (FactSet Insight, Sep 2025): https://insight.factset.com/cto-perspective-what-to-know-about-ai-agents

**FactSet: acquisitions**
- BCC Group (Finviz, Sep 2026): https://finviz.com/news/394194/factset-marks-a-new-era-in-enterprise-real-time-market-data-as-it-acquires-bcc-group-international
- BCC Group (The TRADE): https://www.thetradenews.com/factset-to-expand-market-data-offering-through-bcc-group-acquisition/
- LiquidityBook, $246.5M (TipRanks, 2025): https://www.tipranks.com/news/the-fly/factset-acquires-liquiditybook-for-246-5m-in-cash
- LogoIntern (StreetInsider): https://www.streetinsider.com/Globe+Newswire/FactSet+Acquires+LogoIntern/24444044.html

**FactSet: tech stack, culture, interviews**
- Software Engineer III, Python/AWS/Snowflake/Databricks (foundit): https://www.foundit.in/job/software-engineer-iii-python-c-aws-snowflake-databricks-and-or-go-factset-hyderabad-secunderabad-telangana-61049810
- Software Engineer, Python/Databricks, LLM (UK, itjobswatch): https://www.itjobswatch.co.uk/jv/FactSet/Software-Engineer-Python-Cloud-Architecture-Databricks-or-similar-tech-stack-hybrid-Job-UK-UK-4wyy1v?jr=ha8-0-0
- FactSet Python SDKs (PyPI, e.g.): https://pypi.org/project/fds.sdk.FactSetFundamentals/1.0.2
- FactSet LinkedIn (60+ offices / 23 countries / 95% retention): https://linkedin.com/company/factset
- FactSet locations page: https://go.factset.com/careers/our-regions
- Glassdoor ML Engineer interviews: https://www.glassdoor.co.in/Interview/FactSet-ML-Engineer-Interview-Questions-EI_IE6066.0,7_KO8,19.htm
- Interview Query guide (aggregator): https://www.interviewquery.com/interview-guides/factset-machine-learning-engineer
- Prepfully crowd-sourced questions (aggregator): https://prepfully.com/interview-questions/factset/machine-learning-engineer
- Indeed company reviews: https://www.indeed.com/cmp/FactSet

**Precision Technologies Corp**
- Website (fetched 23 Nov 2026): https://www.precisiontechcorp.com/
- Built In profile: https://builtin.com/company/precision-technologies
- Crunchbase: https://www.crunchbase.com/organization/precision-technologies-corp
- USPAACC Fast 100: https://uspaacc.com/programs/procurement/fast-50-100-asian-american-businesses/company/precision-technologies-corp
- AI role postings (career.com): https://www.career.com/job/precision-technologies/ai-platform-engineer/j202605230336198841446

**Arionix**
- https://arionix.ai/ and https://arionix.com/ (fetched 23 Nov 2026)
- The Org profile: https://theorg.com/org/arionix

### Not verified (be careful saying these as facts)
- FactSet's official value names (values PDF unreadable).
- Exact office/country count (FactSet's own pages disagree: 60+/23 vs 35/20 vs 43).
- Detailed Investor Day (10 Nov 2026) AI roadmap: only the summary release was available.
- Whether the BCC Group deal has closed.
- Any formal FactSet partnership with Anthropic, OpenAI (beyond a plugin listing) or Microsoft (beyond Office integration in AI for Banking), or a Bedrock-specific AWS deal.
- Precision's Inc. 5000 (4x) and Deloitte Fast 500 (3x): self-reported on its website; no independent listing found.
- The Precision ↔ Arionix link: not stated on either website; based on the JD and shared HQ town.
- Which FactSet team, location and level this role actually sits in.
- FactSet's interview process for vendor roles: inferred from common patterns plus small Glassdoor samples.
