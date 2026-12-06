# JobSeeking – Job Search & CV Automation Assistant

**Product documentation**  
Edition of 6 December 2026 • © 2026 Eslamera Limited. All rights reserved.

> *Eslamera Limited - Powered by AI, controlled by humans*

![Eslamera Limited Logo - Powered By AI, controlled by humans](https://github.com/pascuts/JobFinder/blob/main/img/eslamera_logo_transparent.png?v=20261206)

---

## Contents

1. [Introduction](#1-introduction)
2. [Copyright, licence and repository governance](#2-copyright-licence-and-repository-governance)
3. [How the application works (overview)](#3-how-the-application-works-overview)
4. [Requirements and installation](#4-requirements-and-installation)
5. [Configuration reference (config.txt)](#5-configuration-reference-configtxt)
6. [Your profile data: master CV, templates and scoring rules](#6-your-profile-data-master-cv-templates-and-scoring-rules)
7. [User guide - tab by tab](#7-user-guide---tab-by-tab)
8. [Recommended daily workflow](#8-recommended-daily-workflow)
9. [Technical reference](#9-technical-reference)
10. [Data model (SQLite)](#10-data-model-sqlite)
11. [Status and score reference](#11-status-and-score-reference)
12. [Building the executable](#12-building-the-executable)
13. [Troubleshooting and known limitations](#13-troubleshooting-and-known-limitations)
14. [Security, privacy and licence enforcement policy](#14-security-privacy-and-licence-enforcement-policy)
15. [Appendices](#15-appendices)

---

## 1. Introduction

**JobSeeking** (window title: **Job Search & CV Automation Assistant**) is a Windows desktop application that automates the most repetitive parts of a professional job search. It finds new vacancies on job portals, throws away the ones that obviously do not fit, asks an AI model to score the remainder against your own master CV, and then prepares a tailored set of CV changes for every role worth applying to. Every result is stored in a local database so you can search, review and act on it later.

The guiding principle is printed on the company logo: *powered by AI, controlled by humans*. The AI proposes; you decide. Nothing is submitted to an employer automatically, every CV change is a reviewable XML instruction, and the rules that decide what counts as a good match are yours.

### 1.1 What the application does

* Scrapes job listings from LinkedIn and the UK Government Find a job service (`jobs.service.gov.uk`), using keyword searches with filters for date posted, experience level, contract type and workplace type.
* Pre-filters locally and for free: a two-stage gate (title gate, then description pre-filter) rejects junior roles, wrong industries, jobs below your salary floor, roles requiring clearances or certifications you do not hold, and more before any AI quota is spent.
* Scores with AI: surviving jobs are sent to a Google Gemini (or Groq) model together with your master CV and LinkedIn profile. The model returns a 0-100 compatibility score, a status (`ToApply`, `Maybe`, `DoNotApply`), the best-matching CV template and a rule-by-rule score audit.
* Tailors your CV: for every `ToApply` job, a second AI step returns a list of truthful, targeted changes (profile summary, experience bullets, skills) to apply to the chosen CV template, and the application can merge them into a finished CV.
* Learns which keywords work: a keyword scheduler rotates through ~90 search keywords, allocates the daily target between them according to their measured yield, and rewards keywords that lead to interviews.
* Respects limits: daily caps on pages read and AI calls (never more than 250 Gemini requests per day) keep you inside free-tier quotas and avoid aggressive scraping.
* Keeps everything: jobs, AI responses, CV changes, cover letters, search history and keyword statistics live in a local SQLite database with one-click backup.

### 1.2 Who it is for

The application is written for an individual senior IT professional (project, programme, delivery, architecture, security and leadership roles are the built-in search domains) who wants to run a disciplined, high-volume job search. The keyword seed list, pre-filter vocabulary and prompts can be adapted to other profiles, subject to the licence in section 2.

### 1.3 Conventions used in this document

* **Bold text** names buttons, tabs and fields exactly as they appear in the application.
* `Monospace text` is a file name, configuration key, database column or status value.
* Figures are screenshots of the running application taken on 6 December 2026.

[↑ Back to Contents](#contents)

---

## 2. Copyright, licence and repository governance

Copyright © 2026 Adrian Pascut (Eslamera Limited). All rights reserved. The software, its source code, prompts, documentation, logo and screenshots are the property of Eslamera Limited. The software was authored by Adrian Pascut for Eslamera Limited.

This repository and software are governed by the **Custom Source-Available & Personal Job-Search Licence (v1.2)**. Every source file carries a copyright and licence header notice summarised below; the root `LICENSE` / `LICENSE.md` file contains the full legal terms and prevails if there is any difference.

### 2.1 Permitted use, restrictions and contractual penalties

* **Permitted use:** Granted strictly and exclusively to **Private Individuals** for free, non-commercial personal job-search activities.
* **Commercial entities & other uses strictly prohibited:** Any copying, modification, hosting, deployment, SaaS integration, recruitment agency usage, or commercial deployment requires direct prior written authorisation and an executed **Commercial Licence Agreement** from **Adrian Pascut (ESLAMERA LIMITED)**.
* **Strict anti-tampering & removal prohibition:** Removing, altering, obscuring, or stripping copyright headers, notices, or the root `LICENSE` / `LICENSE.md` file is strictly prohibited.
* **Acceptance of terms:** Cloning or forking the repository constitutes acceptance of the Custom Source-Available & Personal Job-Search Licence (v1.2) terms.

Any breach of the licence triggers mandatory contractual penalties (liquidated damages) plus legal and enforcement costs:

| Breach Type | Standard Breach Penalty | Tampering / Header Removal Penalty |
| :--- | :--- | :--- |
| **Commercial Entity** | **£100,000** per breach/deployment | **£200,000** per breach/deployment |
| **Private Individual** | **£10,000** per breach | **£20,000** per breach |

### 2.2 Repository governance files

| File / Folder | Purpose |
| :--- | :--- |
| `LICENSE.md` / `LICENSE` | Full text of the Custom Source-Available & Personal Job-Search Licence (v1.2). |
| `CONTRIBUTING.md` | Guidelines for opening pull requests, maintaining copyright headers, and contribution rules. |
| `SECURITY.md` | Policy for reporting security vulnerabilities and commercial misuse or licence violations. |
| `.github/` | Mandatory pull request and issue templates enforcing licence compliance checkboxes. |

### 2.3 Third-party compliance disclaimer & commercial licensing contact

This software interacts with external third-party platforms, APIs, and job portals (including LinkedIn, `jobs.service.gov.uk`, Adzuna, Google Gemini, and Groq). Users are solely responsible for ensuring their usage complies with all third-party Terms of Service, data protection laws (including GDPR), and rate-limiting regulations. The software is provided **"AS IS"**, without warranty of any kind.

For commercial licensing agreements, enterprise queries, or written permissions, contact:

* **Copyright Holder:** Adrian Pascut
* **Operating Entity:** ESLAMERA LIMITED
* **Email:** `pascutn_pnairda@yahoo.fr`

*Note: This section summarises repository governance and licence terms for documentation purposes and does not constitute formal legal advice.*

[↑ Back to Contents](#contents)

---

## 3. How the application works (overview)

The application is a pipeline. Each job passes through up to five stages, and its status records how far it got.

| Stage | What happens | Where in the UI | Cost |
| :--- | :--- | :--- | :--- |
| 1. Scrape | A browser (Playwright) opens search result pages and each job page and extracts title, company, location, salary, work type, hybrid/remote pattern, contact and full description. | **Search Automation** | Browser time only |
| 2. Pre-filter | Local rules reject unsuitable jobs. Rejected jobs are stored with a negative score so they are never fetched or paid for again. | Automatic during scraping | Free |
| 3. AI scoring | Step-1 model compares the job with your master CV and profile and returns a score, status and CV template number. | **AI Query** (**Do Scoring**) | 1 AI call per job |
| 4. CV changes | Step-2 model returns tailored changes for the selected CV template. | **AI Query** (**Do Changes**) | 1 AI call per `ToApply` job |
| 5. Review and apply | You read the score, the CV changes and the merged CV, edit the status, export to PDF and apply on the employer's site. | **View Job**, **DB Search** | Your time |

### 3.1 Architecture at a glance

The program is a single process with a PySide6 (Qt) user interface. Long-running work is done on a background thread so the window never freezes.

* `JobSeachPy.py` - entry point. Creates the Qt application and the main window, starts and stops the worker thread.
* `ui_panel.py` - main window and the **Search Automation** tab; hosts the other tabs.
* `automation_worker.py` - the background `QThread` that runs scraping, AI scoring and CV-change rounds.
* `linkedin_bot.py`, `govuk_jobs_bot.py`, `job_extractor.py`, `base_portal_bot.py` - portal scrapers (Playwright, BeautifulSoup) behind a common interface.
* `daily_runner.py`, `keyword_scheduler.py`, `keyword_store.py`, `keyword_seed.py` - keyword rotation, quotas and learning.
* `job_prefilter.py` - the free two-stage pre-filter.
* `gemini_assistant.py`, `groq_assistant.py`, `base_assistant.py`, `ai_assistant.py` - AI back-ends, prompt building, response validation and XML parsing.
* `db_tracker.py` - the SQLite database layer.
* `ai_query_panel.py`, `bkup_panel.py`, `db_search_panel.py`, `job_view_panel.py`, `searches_panel.py`, `keywords_panel.py` - the remaining tabs.

### 3.2 The job status life cycle

| Status | Meaning | Typical score |
| :--- | :--- | :--- |
| `Scraped` | Passed the pre-filter and is waiting for AI scoring. | 1500 (placeholder) |
| `PreFilter` | Rejected by the local pre-filter. | -3508 |
| `Blacklisted` | Company is on your blacklist. | -3500 |
| `ToApply` | AI score at or above your `ToApply` threshold - worth applying. | 68-155 in the sample data |
| `Maybe` | Borderline match. | 48-68 in the sample data |
| `DoNotApply` | AI judged it a poor match. | up to 99 |
| `HasCVCngs` | A `ToApply` job whose tailored CV changes have been generated. | as scored |
| `Submitted` | You have applied (set manually). | as scored |

The exact thresholds are defined in your private scoring-rules configuration (section 6), not in the program code. A score of `-1000` means the AI response could not be read (an error); `1500` is only a placeholder for jobs that have not yet been scored.

[↑ Back to Contents](#contents)

---

## 4. Requirements and installation

### 4.1 System requirements

* Windows 10 or 11 (the interface and build scripts are written for Windows).
* Python 3.11 or newer when running from source (not needed for the packaged executable).
* Google Chrome installed - the LinkedIn scraper drives your real Chrome profile.
* A Google Gemini API key. A Groq API key is needed only if you select a Groq model for a step.
* An internet connection.

### 4.2 Installing from source

Clone the repository, create and activate a virtual environment, install dependencies from `requirements.txt`, and optionally configure `.env` (copied from `.env.example`) alongside `config.txt`:

```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
playwright install chromium
```

The core packages used by the current build are `PySide6`, `playwright`, `openpyxl`, `playwright-stealth`, `google-genai`, `beautifulsoup4`, `groq`, and `pypdf` (`requirements.txt` also lists PyQt6 and PyQt5, which are not used by the current interface and can be omitted). If using environment variables, copy `.env.example` to `.env` and insert your API credentials. Start the program with:

```bash
python JobSeachPy.py
```

### 4.3 Folder layout

The program expects a private data folder two levels above the program folder:

```text
<root>/
 |
 +-- myprivatedata/
 |    +-- config.txt        # your settings and API keys (section 5)
 |    +-- jobseeking.db     # the SQLite database (created automatically)
 |
 <profile folder>/        # path given by my_prof_profile
 |
 +-- scoring/              # MasterCV.xml, LinkedInPublicProfile.xml,
 |                         # CommonCVTemplate.xml, scoring rules
 +-- cvtmpl/               # CVTemplate_1.xml, CVTemplate_2.xml, ...
 |
 <program folder>/        # the .py files, promptScoring.txt, promptCV.txt
```

The database is created and upgraded automatically on first start; no manual set-up is required.

### 4.4 First start

1. Create `config.txt` (section 5) with at least `my_prof_profile`, `user_data_dir`, `gemini_api_key`, `daily_success_target` and the model names.
2. Place your profile XML files in the profile folder (section 6).
3. Start the application. The default keyword list is added to the database automatically.
4. Choose LinkedIn and press **Search**. A Chrome window opens; if you are not logged in, log in once. The session is stored in `user_data_dir` and reused afterwards.

[↑ Back to Contents](#contents)

---

## 5. Configuration reference (config.txt)

Settings are read from `../../myprivatedata/config.txt`. Each line is `key = value`. Lines starting with `#` are comments, blank lines are ignored, and surrounding quotes are removed from values. Missing numeric settings fall back to the defaults below.

### 5.1 Paths, browser and credentials

| Key | Purpose |
| :--- | :--- |
| `my_prof_profile` | Folder holding your `scoring` and `cvtmpl` sub-folders. |
| `user_data_dir` | Chrome user-data directory used for the persistent LinkedIn session. |
| `channel` | Browser channel passed from the interface (the LinkedIn bot launches installed Chrome). |
| `gemini_api_key` | Google Gemini API key. |
| `groq_api_key` | Groq API key (only if a Groq model is selected). |

### 5.2 AI models

| Key | Default | Purpose |
| :--- | :--- | :--- |
| `model_name_step1` | `gemini-3.1-flash-lite` | Model for scoring (step 1). |
| `backup_model_name_step1` | a Gemini 3.5 Flash model | Fallback model for scoring. |
| `model_name_step2` | `openai/gpt-oss-120b` (Groq) | Model for CV changes (step 2). |
| `backup_model_name_step2` | a Gemini 3.5 Flash model | Fallback model for CV changes. |
| `gemini_cache_duration` | `60` | Minutes that the uploaded profile context stays cached on Google's servers. |

A model name must be in the program's list of valid names or the call is rejected. Valid Gemini names in this build: `gemini-3.1-flash-lite`, `gemini-3.5-flash-lite`, `gemini-3.6-flash`, `gemini-3.8-flash`, `gemini-3.1-pro-preview`, `gemini-4-hydrogen`, `gemini-4-carbon`, `gemini-4-argon`. Valid Groq names include `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `llama-3.3-70b-versatile` and `llama-3.1-8b-instant`.

### 5.3 Daily budget and per-keyword limits

| Key | Default | Purpose |
| :--- | :--- | :--- |
| `daily_success_target` | none set | Number of `ToApply` jobs you want per day. Has no built-in default in the configuration loader, so define it explicitly. |
| `max_jobs_read_per_day` | `250` | Job pages the scraper may open per day. |
| `max_ai_calls_per_day` | `250` | Gemini requests per day. Capped at 250 even if you set more. |
| `on_keyword_pages` | `2` | Maximum result pages per keyword. |
| `on_keyword_jobs` | `40` | Maximum jobs read per keyword. |
| `on_keyword_matches` | `10` | Maximum `ToApply` successes counted per keyword. |
| `on_page_prefilter_fail_max` | `15` | Of roughly 25 new jobs on a page, how many may fail pre-selection before the page counts as "bad". |
| `prefilter_fail_score_penalty` | `0.5` | Keyword score points lost for each bad page. |
| `interview_score_boost` | `0.15` | Extra weight (+15%) per interview recorded for a keyword. |
| `keyword_max_share_pct` | `20` | Largest share of the daily target one keyword may deliver. |

### 5.4 Pre-filter thresholds

| Key | Default | Purpose |
| :--- | :--- | :--- |
| `min_salary_gbp` | `65000` | Annual salary floor. Jobs whose top advertised salary is below it are rejected. |
| `min_day_rate_gbp` | `350` | Day-rate floor for contract roles. |
| `pass_score` | `5` | Minimum pre-filter signal score needed to be sent to AI. |
| `max_desc_chars_for_ai` | `6000` | Maximum characters of job description sent to AI after boilerplate is trimmed. |

Care with saving settings: when the program saves a setting it rewrites the whole file as `key<TAB>=<TAB>value` lines and does not preserve comments. Keep a backup copy of your annotated `config.txt`.

[↑ Back to Contents](#contents)

---

## 6. Your profile data: master CV, templates and scoring rules

The quality of the AI results depends entirely on the profile data you supply. These files are private to you and are never stored in the program folder.

### 6.1 Files in the scoring folder

* `MasterCV.xml` - your complete, truthful career record: the single source of truth for what may be claimed on any CV.
* `LinkedInPublicProfile.xml` - your LinkedIn public profile as XML, the second source of truth.
* `CommonCVTemplate.xml` - sections shared by several CV templates (for example long-standing employer entries). A template points to it with the text "Look in CommonCVTemplate.xml", and the merge step substitutes the real content.
* Scoring rules and response schema - the configuration that defines rules R2 to R15, the thresholds for `ToApply` | `Maybe` | `DoNotApply`, and the exact `JobResult` XML the model must return. All `.xml` files in this folder are uploaded to the AI as one cached context.

### 6.2 CV templates (cvtmpl folder)

Each template is a file named `CVTemplate_<n>.xml`. The number `<n>` is what the AI returns as `cvTemplateNo` when it picks the best template for a job. A template carries a title, a scope (which roles it suits), a short description and the CV body. The sample IT Project Manager CV (Hybrid Agile & Waterfall) is template 13.

The blank structure is provided in `CVXmlTemplate.xml`:

| Element | Content |
| :--- | :--- |
| `Title`, `CountNo`, `Scope`, `Description` | Identity of the template and when to use it. |
| `PersonalInformation` | Name, phone, e-mail, location, nationality, languages with proficiency. |
| `ProfileSummary` | The profile paragraph (a template may have several variants). |
| `Education`, `Certifications` | Degrees, recognitions and certificates. |
| `EmploymentHistory` | One `Job` per employer: role, period, location, projects and responsibilities, sub-positions. |
| `TechnicalSkills` | Skill categories. |
| `HobbiesAndInterests` | Optional interests. |

### 6.3 The two prompts

Two plain-text files in the program folder wrap each AI request. Both instruct the model to output raw XML only and to follow the response schema in your configuration.

* `promptScoring.txt` receives the job id, title, company, the LinkedIn match status and the (trimmed) description.
* `promptCV.txt` receives the job id, title, selected template number and description, and adds the rule that all changes must be 100% truthful facts about you.

Because the models are told to treat the master CV and profile as the only source of facts, tailoring means re-wording and re-ordering what is true - never inventing experience.

[↑ Back to Contents](#contents)

---

## 7. User guide - tab by tab

The main window has eight tabs: **Search Automation**, **AI Query**, **BkUp**, **DB Search**, **View Job**, **LnIn Searches**, **Keywords** and **Adzuna**. The data tabs refresh themselves when you select them. Only one automation run (scraping, scoring or CV changes) can be active at a time; while one is running the main button reads **Stop Search**.

### 7.1 Search Automation tab

This is where every search starts. It collects new jobs from a portal, pre-filters them and stores them with the status `Scraped`.

![Search Automation tab during a Gov.uk Jobs search for Enterprise Architect](https://github.com/pascuts/JobFinder/blob/main/img/JobSearchScreenByKeyword.png?v=20261206)  
*Figure 1 - Search Automation tab during a Gov.uk Jobs search: configuration at the top, the execution log below and the daily counters at the bottom.*

#### Search Configuration

| Field | What it does |
| :--- | :--- |
| **Keywords** | The search term. Several keywords can be typed together; each one is saved in the keyword table (domain `user_insert`) if it is new and searched in turn. Used when **Domain** is `Keyword`. |
| **Location** | Place name, for example London, United Kingdom or UK. |
| **Specific URL** | Optional. A LinkedIn or Gov.uk job page, or a search-results page. If this starts with `http`, it overrides everything else and only that URL is processed. |
| **Job Portal** | LinkedIn and Gov.uk Jobs are implemented. Indeed and TotalJobs appear in the list but are not yet implemented; selecting them runs the LinkedIn scraper. |
| **Contract** (check box) | Quick switch: tick it to search contract roles only. It sets the **Work** list to Contract. |
| **Work** | Multi-select employment type: Contract, Full-time, Part-time, Temporary, Other. (LinkedIn only.) |
| **Exp** | Multi-select experience level: Mid-Senior level, Director, Executive. All are ticked by default. (LinkedIn only.) |
| **Distance** box | Search radius, default 100. |
| **Posted** | Past 24h, Past week (default), Past month or Any time. (LinkedIn only.) |
| **Remote** | Multi-select workplace type: On-site, Remote, Hybrid. Leave empty for unfiltered. (LinkedIn only.) |
| **Sort** | Most recent (default) or Most relevant. (LinkedIn only.) |

The Gov.uk Jobs portal does not need a login and only uses keyword, location and page number; the LinkedIn-specific filters are ignored for it. Figure 2 shows what a Gov.uk job page looks like at the source.

![A job page on jobs.service.gov.uk showing a Security Architect listing](https://github.com/pascuts/JobFinder/blob/main/img/BrowserJobScraping.png?v=20261206)  
*Figure 2 - A job page on jobs.service.gov.uk. The scraper reads company, salary, hours, location, working pattern, job type and posting date from pages like this.*

#### Execution Output / Status Log

Every step is written to the log, which can be cleared with **Clear Log**. A typical line while scraping reads:

```text
Page[1] Ids[10] Job[6b029552...] Reads[1] New[1] Failed[Title[0], Blacklist[0], PreFilter[0]] MaxJobsLimit[True] - Enterprise Security Architect [Scraped] successfully
```

* `Ids` - job ids collected on the results page.
* `Reads` - job pages opened so far for this keyword.
* `New` - jobs saved as `Scraped` and waiting for AI.
* `Failed` - jobs rejected by the title gate, the blacklist or the description pre-filter.
* `MaxJobsLimit[True]` - the keyword's read limit has not been reached, so reading continues.

Jobs already in the database are skipped and reported as duplicates, so re-running a search never costs a second read.

#### Bottom bar

* `TODAY (Pages | All Jobs | TOAPPLY)` - running counters for today.
* **Domain** - how keywords are chosen: `Keyword` searches exactly what you typed; `ALL` rotates through every enabled keyword using the scheduler (section 9.5); any other entry (for example `architecture`, `management`, `agile`, `security`, `technical`, `leadership`, `consulting`) rotates through that domain only.
* **Search** / **Stop Search** - starts the run; while running the button turns red and asks the worker to stop cleanly after the job it is currently reading.
* **Target TOAPPLY** - how many `ToApply` jobs you aim for today (default 30). It drives how many keywords are scheduled and how many reads each may use.

### 7.2 AI Query tab

This tab runs the two AI steps on jobs that scraping has collected.

![AI Query tab showing 10 Scraped jobs in the Scoring Queue on the left and empty Scored Matches on the right](https://github.com/pascuts/JobFinder/blob/main/img/JobsReadyForScoring.png?v=20261206)  
*Figure 3 - AI Query tab: the scoring queue (status Scraped) on the left and the scored matches (status ToApply) on the right.*

| Control | Description |
| :--- | :--- |
| **Scraped Date Filter** | Which scrape date to process: `Today`, `Today - 1`, `Today - 2` or `Today - 4`. |
| **Do Scoring** | Step 1. Scores every `Scraped` job from the chosen date, up to the daily AI-call limit. |
| **Do Changes** | Step 2. Generates CV changes for `ToApply` jobs from the chosen date, up to the daily target. |
| **AI Query** | Starts the run with the ticked steps. No scraping happens from this tab. |

The left table (Scoring Queue) lists job id, title, company and status for jobs awaiting scoring. The right table (Scored Matches) lists `ToApply` jobs with their score and the CV Template # chosen by the AI. Both refresh automatically when a round finishes.

During scoring the log shows the job being interrogated, then `Score: 83% | Status: ToApply | Template: 13`. Keyword statistics (success rates, scores) are updated at the end of the round, even if you stop it early or the daily quota is reached. During CV generation a job moves from `ToApply` to `HasCVCngs` once its changes are saved.

### 7.3 BkUp tab

![BkUp tab displaying Backup Database and Refresh Metrics buttons, status score summaries, and the last 10 jobs stored](https://github.com/pascuts/JobFinder/blob/main/img/BackupOption.png?v=20261206)  
*Figure 4 - BkUp tab: database backup, status metrics and the last ten jobs stored.*

* **Backup Database** makes a consistent copy of the SQLite database while the application is running. The copy is saved in a `backups` folder next to the database as `jobseeking_BkUp_<yyyymmdd_hhmmss>.db`. Back up before upgrading the program or editing the database by hand.
* **Refresh Metrics** recalculates the summary line, which shows for each status the number of jobs and their lowest and highest score (for example `ToApply: 35 (min 68 | max 155)`), plus the count of jobs with score `-1000` (AI errors).
* **Last 10 jobs stored** lists the newest records with job id, title, created-at time, status, match score, company, point of contact, location, salary and hybrid pattern.

### 7.4 DB Search tab

Search everything you have ever scraped.

![DB Search tab with search criteria inputs, Search DB and Reset Filters controls, and 10 matching records sorted by Job ID](https://github.com/pascuts/JobFinder/blob/main/img/JobDataBaseSearchByMultipleCriterions.png?v=20261206)  
*Figure 5 - DB Search tab with the criteria panel and a paged result table.*

| Criterion | Behaviour |
| :--- | :--- |
| **Job ID**, **Company**, **Job Title**, **Description** | Text filters. **Description** searches the full job text. |
| **Score >=** | Minimum match score, for example `70`. |
| **Salary >=** | Minimum salary, for example `50000`. |
| **Status** | `All` or one specific status. The list is built from the statuses present in your database (`DoNotApply` is left out of the list). |
| **Days Back (0=Today)** | How many days back to search by created date (`0` to `356`). |

Press **Search DB** to run the query and **Reset Filters** to clear the form. Results are shown 50 per page with **< Previous** and **Next >**. Click a column heading to sort. The **View** button opens the job in the **View Job** tab. The **XML** button is shown in the second column of each row but is not wired to an action in the supplied source.

### 7.5 View Job tab

The review desk for a single job. It shows the title, company, score, salary and location, a link to the original advert, and a large reading area.

![View Job tab showing Enterprise Infrastructure Lead at Lloyds Banking Group in Score view displaying Saved for AI processing](https://github.com/pascuts/JobFinder/blob/main/img/AfterSCrapedTheJobHAsNoScore.png?v=20261206)  
*Figure 6 - View Job tab for a job that has been scraped but not yet scored: the Score view reads "Saved for AI processing."*

![View Job tab in Description view showing full extracted job text for Enterprise Infrastructure Lead at Lloyds Banking Group](https://github.com/pascuts/JobFinder/blob/main/img/TheJobRetainsItsDescriptionInDB.png?v=20261206)  
*Figure 7 - The Description view: the full advert text as extracted by the scraper.*

The View buttons switch the reading area:

| Button | Shows |
| :--- | :--- |
| **Description** | The job description stored at scrape time (title, salary, locations, hours, working pattern, responsibilities and so on). |
| **Score** | The AI's `JobResult` XML: LinkedIn job id, unique identifier, selected CV template number and title, `CompatibilityScore`, `TOAPPLYSTATUS`, the reason, anything not specified in the advert, and the full `scoreAudit`. |
| **CV Changes** | The step-2 XML: a numbered list of `change` elements, each with the reason, the section to change, the text it replaces and the new content. |
| **Generate CV** | The tailored CV itself: the template is loaded, shared sections are merged from `CommonCVTemplate.xml`, and the changes are applied (section 9.4). |
| **Cover Letter** | A stored cover letter (plain text or HTML) for the job, if one exists. It can be edited and saved. |
| **Copy** | Copies the reading area to the clipboard. |
| **To Pdf** | Exports the reading area to a PDF (Arial 14 pt) through a Save dialog. |

On the right, **Status Change** lets you set the job to any status in your database (for example `HasCVCngs` or `Submitted`) and **Change** saves it. This is how you record that you have applied.

![View Job tab in Score view displaying JobResult XML and rule-by-rule scoreAudit from 100 to 83 for Project Manager at Heywood](https://github.com/pascuts/JobFinder/blob/main/img/AfterSCoringItKeepTheScoreLogic.png?v=20261206)  
*Figure 8 - The Score view for a ToApply job. The audit shows the rule-by-rule arithmetic behind the 83% score.*

Reading a score audit: the model starts from a base of 100 and applies rules R2 to R15 in order. Each line shows the running total - for example `R6: 100-6=94`, `R9: 94+5=99`, `R10: 99-10=89` - and the last line gives the final result. Because every deduction or bonus is visible, you can see exactly why a job scored as it did and adjust your rules if the AI is too harsh or too generous.

![View Job tab in CV Changes view displaying structured XML change items for Project Manager at Heywood](https://github.com/pascuts/JobFinder/blob/main/img/ANumberOf10ChangesForATemplateAreSuggestedWithFocusOnTRUTH.png?v=20261206)  
*Figure 9 - The CV Changes view: seven numbered changes, each explaining why it is proposed, which section it touches, what it replaces and what it says instead.*

Typical changes re-word the profile summary to echo the job's language, add the advert's terminology to an existing experience bullet, and add skills (such as *Project Lifecycle Management* or *Project Risks & Budget Management*) to the technical-skills list. A change may only use facts already present in your master CV or LinkedIn profile.

![View Job tab in Generate CV view displaying constructed CVTemplate XML with applied changes and merged sections](https://github.com/pascuts/JobFinder/blob/main/img/TheFinalCVIsContructedAutomaticallyFrom.png?v=20261206)  
*Figure 10 - The Generate CV view: the CV template XML with shared sections merged in and the AI's changes applied, ready to be copied or exported.*

### 7.6 LnIn Searches tab

A complete audit trail of every search the application has run.

![LnIn Searches tab displaying aggregate search statistics bar and execution history rows across searches](https://github.com/pascuts/JobFinder/blob/main/img/SearchesByKeyword.png?v=20261206)  
*Figure 11 - LnIn Searches tab: aggregate statistics and the execution history.*

The **Refresh Searches** button reloads the data. The header box gives aggregate counts for the selected day in the form `Searches`, `Extracted`, `ToApply`, `Maybe`, `DoNotApply` and `AI calls`, each shown as `s/d/M/Y/T` - this search / day / month / year / total. The label at the top right shows Gemini calls today against the 250 limit.

Each row of Execution History is one search and records:

| Column | Meaning |
| :--- | :--- |
| `Search ID`, `Date`, `Keyword`, `Domain` | Which search it was and when. |
| `Score before` / `Score after` | The keyword's priority score going in and coming out. Green means it improved, red that it fell. |
| `% of daily target`, `Quota` | The share of the daily goal this search was asked to deliver. |
| `Pages`, `Jobs read` | How far the search went. |
| `Failed preselection` | Jobs rejected by the free filters. |
| `Sent to Gemini`, `AI calls` | Jobs that reached AI and how many requests that used. |
| `To Apply`, `Maybe`, `Success rate` | Outcome of the AI scoring. |
| `Stop reason` | Why it ended: `scraped` (read but not yet scored) or `scored`. |
| `KW score now`, `KW interviews`, `KW searches`, `KW success rate` | The keyword's current state. |
| `Location`, `Site`, `Contract` | The parameters used. |

Selecting a search lists the jobs it found in the lower table, with a Job status filter and a summary line (found, read, failed preselection, sent to Gemini, `ToApply`, `Maybe`, `DoNotApply`, pre-filter, success rate, AI calls, stop reason). Rows are colour-coded by status.

![LnIn Searches tab with search #910 selected, showing keyword details, job status summary, and found jobs table](https://github.com/pascuts/JobFinder/blob/main/img/KeywordsAndSearchesByKeywords.png?v=20261206)  
*Figure 12 - A single search selected: the jobs it found, with score, status, company, work type and hybrid pattern.*

### 7.7 Keywords tab

The control centre for the search keywords. About 90 are seeded; you can add more simply by searching for them.

![Keywords tab displaying 90 seeded keywords with base scores, current scores, limits, and historical totals](https://github.com/pascuts/JobFinder/blob/main/img/KeywordsTheirWeightScore.png?v=20261206)  
*Figure 13 - Keywords tab: every keyword with its scores, limits and results.*

Click a column heading to sort. Columns:

| Column | Meaning |
| :--- | :--- |
| `Keyword`, `Domain` | The search term and its group (`architecture`, `management`, `agile`, `security`, `technical`, `leadership`, `consulting`, or `user_insert` for terms you typed). |
| `Base score` | How much you want roles found by this keyword (1-10). |
| `Current score` | The live priority score (1-15), recalculated from results (section 9.5). |
| `Boost`, `Enabled` | A manual multiplier, and whether the keyword takes part in rotation. |
| `Max pages/jobs/successes/prefilter fails` | Per-keyword limits. A value in brackets, such as `(50)`, is the default from `config.txt` being used. |
| `Interviews` | Interviews obtained through this keyword. |
| `Searches`, `Pages`, `Jobs read`, `Failed preselection`, `Sent to Gemini`, `To Apply`, `Maybe` | Cumulative counters. |
| `Success rate`, `Recent success rate` | `ToApply` per job sent to AI, overall and time-weighted. |
| `Last searched` | Date and time of the latest search. |

Select a keyword to see a summary of all its searches in the panel below. Use the `-` and `+` buttons next to Interviews obtained to record an interview for the selected keyword; its score is raised immediately so successful keywords are searched more often.

### 7.8 Adzuna tab

The tab is reserved for the Adzuna job-board integration. The user-interface code for this tab (`adzuna_panel.py`) was not part of the source files used to prepare this edition, so it is not described here.

### 7.9 Companion utility: Page-Level PDF & Image Merger

A small separate tool accompanies the application for assembling application packs (for example a tailored CV PDF plus certificates or scanned documents) into one PDF.

*Figure 14 - Page-Level PDF & Image Merger.*

* **Add Files** adds PDFs and images to the list; **Move Up**, **Move Down**, **Remove Selected**, **Clear All** and **Unselect All** manage the list order.
* In **Page Selection** type the pages to keep from the selected file, such as `1-5, 8, 10-12`; the choice appears in the `Pages for Merge` column.
* **Source** and **Output** set the folders (both default to the Downloads folder). **Merge PDFs & Images** creates the combined PDF.

[↑ Back to Contents](#contents)

---

## 8. Recommended daily workflow

1. **Back up** - on the **BkUp** tab press **Backup Database** (at least weekly).
2. **Scrape** - on **Search Automation** choose a portal, set **Domain** to `ALL` (or one domain), set **Target TOAPPLY** and press **Search**. Leave the window open; a full run reads up to 250 job pages. Watch the log for failures.
3. **Score** - when scraping ends, open **AI Query**, keep **Scraped Date Filter** on `Today`, tick **Do Scoring** and press **AI Query**. Wait for the `Keyword statistics... updated` message.
4. **Generate CV changes** - tick **Do Changes** and run again. Jobs move to `HasCVCngs`.
5. **Review** - open **DB Search**, set **Status** to `HasCVCngs` and **Days Back** to `0`, press **Search DB**, then **View** each job. Read **Score**, check **CV Changes**, open **Generate CV**, then **Copy** or **To Pdf**.
6. **Apply** - apply on the employer's site, then set the job to `Submitted` with **Status Change**.
7. **Feed the learning loop** - when an application leads to an interview, go to **Keywords**, select the keyword and press `+`.

Working in two passes (scrape first, score later) is deliberate: scoring uses the limited daily AI allowance, so it is better to score only after the free filters have done their work.

[↑ Back to Contents](#contents)

---

## 9. Technical reference

This section explains how each stage works internally. It is intended for power users and for anyone maintaining or extending the program.

### 9.1 Scraping

**Common behaviour.** Both portal scrapers implement the same interface (`BaseJobPortalBot`): start the browser, check the session, build a search URL, collect the job cards on a results page, open each job and extract it, and close. Before a job page is opened, the scraper checks that the job is not already stored (duplicates on the same page or in the database are skipped). Every extracted job is handed to a callback that applies the blacklist and pre-filter and saves the result, so a stop request takes effect after the current job.

**LinkedIn.** The scraper drives your installed Google Chrome through Playwright with a persistent profile (`user_data_dir`), so your login survives between runs, and applies the `playwright-stealth` plug-in. If the session is not logged in, the log shows `ACTION REQUIRED: NOT LOGGED IN` and the scraper waits for you to log in. The search URL is built from these parameters:

| URL parameter | Source field | Default |
| :--- | :--- | :--- |
| `keywords`, `location`, `distance` | **Keywords**, **Location**, **Distance** box | distance 100 |
| `f_TPR` (time posted) | **Posted** | `r604800` (past week) |
| `f_E` (experience) | **Exp** | `4,5,6` (Mid-Senior, Director, Executive) |
| `f_JT` (job type) | **Work** / **Contract** | `F,P,C` |
| `f_WT` (workplace) | **Remote** | none |
| `sortBy` | **Sort** | `DD` (most recent) |
| `start` | page number | 25 results per page |

The results list is scrolled repeatedly to load all cards. For each job the extractor finds the text after the "About the job" heading (with fall-back strategies), then reads the title, company, location, employment type, workplace type (hybrid/remote), salary, point of contact and LinkedIn's own match status. Salary is also parsed from the description text when no salary field exists.

**Gov.uk Jobs.** The scraper uses Playwright to load `https://www.jobs.service.gov.uk/jobs/search?keywords=...&location=...&pageNumber=...` and BeautifulSoup to read the result links. Each job page is opened and its fields (company, salary, hours, location, working pattern, job type, posting date) are read by `data-testid` attributes; the description comes from the page's main content container. No login is needed. Pasting a single job URL into **Specific URL** processes just that job.

**Limits.** Per keyword: at most `on_keyword_pages` pages (default 2) and `on_keyword_jobs` job reads (default 40). Per day: at most `max_jobs_read_per_day` (default 250). A page that returns no jobs stops the keyword.

### 9.2 The free pre-filter

The pre-filter exists to protect the AI quota. It runs in two stages and costs nothing.

**Stage A - title gate** (before a job page is opened). The title is normalised (brackets and punctuation removed, lower-cased) and checked against three lists:

1. **Deny list** - junior and entry-level words (`junior`, `graduate`, `apprentice`, `intern`, `trainee`, `administrator`, `assistant`); construction, civil, mechanical, electrical, surveying and property words; health, medical, nursing and care words; HR, recruitment, accounting, marketing and sales words. A match rejects the job.
2. **Allow list** - titles that are clear target roles: programme / project / delivery / release / transformation / portfolio / change managers, leads, directors and PMO; any "manager"; architects (technical, solution, security, cloud, enterprise...); cloud, DevOps, software and security engineers; business and data analysts; SMEs; team and tech leads; engineering managers; CTO; information-security, GRC and audit roles; IT operations and service-delivery heads. A match passes the job.
3. **Ambiguous list** - broad words such as `principal`, `lead`, `head`, `director`, `chief`, `VP`, `consultant`, `strategist` and `advisor` pass through to Stage B.

A title matching none of the lists is rejected as *not in allow-list*.

**Stage B - description pre-filter** (after the job is extracted).

**Hard rejections** - any one of these rejects the job at once:

* description missing or shorter than 150 characters;
* employment type part-time, internship, volunteer or apprenticeship;
* advertised pay below your floor (`min_salary_gbp` for annual pay, `min_day_rate_gbp` for day rates, and the equivalent for hourly rates; US dollars are converted at 0.77);
* a security clearance you do not hold - DV always rejects; SC or other active/must hold clearance rejects; "eligible" or "ability to obtain" only costs 3 points; "desirable" is ignored;
* a required foreign language (for example German, Dutch, Spanish, Mandarin);
* an essential certification you do not hold (CISSP, CISM, CISA, CRISC) unless the text softens it (desirable, preferred) or shows an equivalent you hold (PRINCE2, PSM, TOGAF, AgilePM, Six Sigma);
* six or more words from non-IT industries (construction, clinical, manufacturing and so on);
* no IT or technology context words at all.

**Signal score** - the remaining jobs earn points for matching vocabulary, with a cap per category:

| Category | Points per hit | Limit | Example terms |
| :--- | :--- | :--- | :--- |
| Delivery | +3 | +15 | programme delivery, cutover, stakeholder management, PRINCE2, benefits realisation |
| Agile | +2 | +8 | scrum, kanban, sprint, Jira, backlog, SDLC |
| Security | +3 | +12 | ISO 27001, PCI DSS, GRC, vulnerability management, audit |
| Architecture | +3 | +15 | TOGAF, enterprise architecture, AWS, Azure, banking, public sector |
| Seniority | +1 | +3 | senior, lead, head of, director, principal |
| Legacy stack you know | +1 | +2 | Java, Spring, J2EE, C++, SAP |
| Stack mismatch | -1 | -5 | Kubernetes, Terraform, React, Angular, Go, Rust, Scala, Snowflake |
| Hands-on coding | -3 | -9 | "write code", "code review", "pull request" |
| Junior wording | -4 | -8 | entry level, graduate scheme, 0-2 years |

The job is sent to AI only if the total is at least `pass_score` (default 5). The log shows the reason, for example `score 3 < 5`. Before a job is sent to AI its text is trimmed: lines about equal opportunities, benefits, "about us", how to apply and similar boilerplate are removed and the result is cut to `max_desc_chars_for_ai` characters (75% from the start, 25% from the end).

The personal lists in `job_prefilter.py` (`CLEARANCE_HELD`, `HELD_CERTS`, `LACKING_CERTS`, `YEARS_HELD`, the signal vocabulary and the title lists) are the place to tune the filter to your own profile. The helper script `run_prefilter_all.py` re-runs the pre-filter over every stored job, which is useful after changing these lists.

### 9.3 AI scoring and the AI back-ends

**Two steps, two models.** Step 1 (scoring) and step 2 (CV changes) can use different models, each with a backup, set in `config.txt`. By default scoring uses a small, fast Gemini model and CV changes use Groq's `openai/gpt-oss-120b`.

**Gemini.** The application uses the official Google GenAI client. At the start of a round it reads every `.xml` file in the profile's `scoring` folder, combines them into one context and uploads it as a Gemini context cache with a time-to-live of `gemini_cache_duration` minutes. Separate caches exist for `score` and `cv`. The cache is recorded in the database (`profile_cache`) and reused if still valid, so the large profile is paid for once per period rather than per job. For CV changes the matching `CVTemplate_<n>.xml` is attached to the request.

**Daily quota.** Every scoring request first reserves one call in the `ai_usage` table. The ceiling is 250 per day and cannot be raised by configuration. When the allowance is used up the round stops cleanly with `Daily AI allowance reached`. Temporary errors (HTTP 503/429) are retried up to five times with exponential back-off (2, 4, 8 and 16 seconds). CV-change calls are not counted against the scoring allowance.

**Groq.** The Groq client sends the same context and prompt to the selected Groq model.

**Reading the answer.** The model's reply is searched for a `<JobResult>` element; `CompatibilityScore`, `cvTemplateNo` and `TOAPPLYSTATUS` are extracted. If no valid element is found, or a value cannot be read, the job is stored with score `-1000`, template `-1000` and status `Error`, and the raw reply is kept so you can read it in **View Job**. The AI-error count appears on the **BkUp** tab as `Score -1000`.

**Scoring round.** For each `Scraped` job of the chosen date the worker builds the prompt (`promptScoring.txt`), calls the step-1 model, parses the result and writes score, status, template number, scoring date and the full XML to the database. At the end it updates the statistics of every keyword that contributed jobs.

**Choosing what to do on an error.** The worker is designed to pause on an AI error and offer three choices: stop, continue (retry the job in scoring, or skip it in CV changes) or switch to the backup model, after which the round restarts with the backup model and a fresh cache. See section 13 for a note on how this dialog is connected in the supplied source.

### 9.4 CV changes and CV generation

**Change format.** Step 2 returns a `JobResult` containing a `changes` list. Each `change` has:

| Element | Meaning |
| :--- | :--- |
| `cngNo` | Sequence number. |
| `reason` | Why this change helps for this job. |
| `changeSectionName` | Section of the CV the change belongs to. |
| `replaces` | The exact existing text to replace (may be empty when something is only added). |
| `insertAfter` | Where to insert new text when nothing is replaced. |
| `changeContent` | The new text. |

**Generate CV.** The **Generate CV** button merges everything into a finished XML CV:

1. Read `cvTemplateNo` from the stored changes and load `cvtmpl/CVTemplate_<n>.xml`.
2. Wherever the template contains the marker text `CommonCVTemplate.xml` (for a whole section, or for a `Job` identified by its `employer` attribute), replace it with the real section from `scoring/CommonCVTemplate.xml`.
3. Apply each change: for `ProfileSummary`, replace the matched text in the summary; for `EmploymentHistory`, replace the `Detail` that contains the `replaces` text; for `TechnicalSkills`, split the new content at commas and add any skill not already listed.
4. Pretty-print the result in the reading area, ready to copy or export.

The merge recognises the section names `ProfileSummary`, `EmploymentHistory` and `TechnicalSkills`. Changes tagged with another name (for example `Experience`, which the AI used in the sample in Figure 9) are shown in **CV Changes** but are not applied automatically in **Generate CV**; apply them by hand, or align the section names in your prompt and rules with these three.

### 9.5 The keyword scheduler

The scheduler decides which keywords to search each day and how much each may deliver. Its aims are to spend effort on keywords that really produce `ToApply` jobs, never starve any keyword completely, and reward keywords that led to interviews.

**Keyword score.** `current_score = clamp(base_score × yield_multiplier × boost × interview_factor - prefilter_penalty, 1, 15)`.

* `yield_multiplier` - the keyword's measured successes per job read (a `Maybe` counts a quarter of a success), compared with the global average, raised to the power 0.75 and limited to 0.5-2.0. Results are time-decayed with a 10-day half-life over the last 60 days, and small samples are blended with the domain and global averages so a keyword is not judged on a handful of jobs.
* `boost` - your manual multiplier.
* `interview_factor` - `1 + 0.15 × interviews`, capped at 2.0.
* `prefilter_penalty` - 0.5 points for every page on which more than the allowed number of jobs failed pre-selection (a sign the keyword attracts the wrong jobs); the penalty fades with a 14-day half-life.

**Daily plan.**

1. `weight = score^1.5` and `priority = weight × days_since_last_searched`, so heavier keywords come round more often but every keyword eventually rises to the top.
2. Any keyword not searched for about 10 days is forced into the plan (at most 3 per day).
3. The number of keywords is chosen so that the expected successes, with a 1.4 over-booking factor, cover the remaining target.
4. The day's target is split by weight, but each keyword is held between 5% and 20% of the target and never above `on_keyword_matches`. Quotas are calculated by water-filling so any share freed by the limits is redistributed.
5. `Reads per keyword = quota / estimated_yield × 1.5`, kept between 8 and `on_keyword_jobs`.
6. The search window is the past 7 days for a forced keyword, otherwise the days since it was last searched plus one (at most 30).

Scraping runs up to three rounds through the plan, stopping when the daily read limit is reached. The script `simulate_rotation.py` simulates 40 days of rotation with synthetic yields to test changes to these parameters without using any real searches.

### 9.6 Threading and responsiveness

The interface runs on the main Qt thread. Scraping, scoring and CV generation run on an `AutomationWorker` thread that talks to the interface only through Qt signals (log text, progress counters, table refresh). **Stop Search** sets an interruption flag that every loop checks, so a run ends after the current job and the browser is always closed in a clean-up step.

[↑ Back to Contents](#contents)

---

## 10. Data model (SQLite)

All data is in one SQLite file, `jobseeking.db`. Tables are created and extended automatically at start-up.

| Table | Purpose | Key columns |
| :--- | :--- | :--- |
| `jobs` | One row per job found. | `job_id`, `title`, `company`, `location`, `salary_range`, `work_type`, `is_hybrid_remote`, `job_url`, `contact`, `created_at`, `match_score`, `job_status`, `cvtmpl_no`, `date_scoring`, `date_cv_change`, `search_id` |
| `job_evaluations` | The text and AI output for each job. | `job_id`, `description`, `evaluation_xml_response`, `cv_xml_response`, `cover_letter`, `evaluated_at`, `changes_at` |
| `searches` | One row per search run. | `search_id`, `keywords`, `location`, `site`, `work_type`, `target_url`, `total_found`, `to_apply_count`, `maybe_count`, `do_not_apply_count`, `no_ai_calls`, `search_date` |
| `search_keywords` | The keyword table with scores, limits and totals. | `keyword`, `domain`, `query`, `base_score`, `current_score`, `boost`, `enabled`, `max_*` overrides, `interviews`, `total_*` counters, `success_rate`, `recent_success_rate`, `last_searched_at` |
| `keyword_searches` | History of every keyword search, used to learn yields. | `search_id`, `keyword`, `run_at`, `score_before`, `score_after`, `quota`, `pages`, `reads`, `title_rejected`, `prefilter_failed`, `ai_jobs`, `ai_calls`, `successes`, `maybes`, `bad_pages`, `interviews`, `stop_reason` |
| `prefilter_jobs` | Pre-filter verdict per job. | `job_id`, `passed (Y/N)`, `score`, `reason` |
| `ai_usage` | Daily AI request counter. | `day`, `calls` |
| `profile_cache` | Gemini context caches in use. | `cache_id`, `cache_for (score/cv)`, `model`, `token_count`, `expires_at` |
| `blacklisted` | Companies you never want to see. | `company`, `reason`, `date` |

To blacklist a company, add a row to `blacklisted`; matching jobs are then stored with status `Blacklisted` and score `-3500` without being sent to AI.

[↑ Back to Contents](#contents)

---

## 11. Status and score reference

### 11.1 Special score values

| Score | Used for |
| :--- | :--- |
| `1500` | Placeholder for a `Scraped` job that has passed the pre-filter and waits for AI. It is not a real score; in screenshots every freshly scraped job shows 1500. |
| `-3508` | `PreFilter` - rejected by the free filters. |
| `-3500` | Blacklisted company. |
| `-1000` | AI answer missing or unreadable (status `Error`). Re-score these jobs or inspect the raw reply in **View Job**. |
| `0 to 100 and above` | Real AI compatibility scores. The score audit can add bonuses, so values above 100 occur (the sample data has `ToApply` scores up to 155). |

### 11.2 Meaning of the AI statuses

* `ToApply` - the job is worth an application. A CV template number is attached and CV changes can be generated.
* `Maybe` - borderline. Read the reason and the *not specified* notes before deciding.
* `DoNotApply` - the AI judges it a poor match. These are kept so the job is never fetched again and so keyword yields are measured honestly.

The thresholds between these statuses are part of your private scoring rules. In the sample database on the **BkUp** tab, `ToApply` starts at score 68, `Maybe` ranges from 48 to 68 and `DoNotApply` ends at 99, because the audit rules and the final status decision do not depend on the score alone.

[↑ Back to Contents](#contents)

---

## 12. Building the executable

The application is distributed as a single Windows executable. The build has two steps, described in `CreateExeCmd.txt`.

1. Obfuscate the code with PyArmor into a `dist_obf` folder: `pyarmor gen -O dist_obf --include "*.py" .`
2. Package with PyInstaller as a one-file, no-console program (`--onefile --noconsole`), adding the PyArmor runtime folder (`--add-data "dist_obf/pyarmor_runtime_000000;pyarmor_runtime_000000"`), collecting the packages that load resources dynamically (`--collect-all` for `playwright`, `playwright_stealth`, `google` and `openpyxl`, and `--collect-submodules` for the PySide6 widgets, core and GUI modules), and declaring the application's own modules as hidden imports (`ui_panel`, `automation_worker`, `base_assistant`, `config_manager`, `linkedin_bot`, `job_extractor`, `ai_assistant`, `gemini_assistant`, `excel_tracker`). Unused Qt modules, `numpy`, `pandas`, `matplotlib` and similar are excluded and the result is compressed with UPX to keep the file small.

The build dependencies are `PySide6-Essentials`, `openpyxl`, `playwright`, `playwright-stealth`, `pypdf`, `google-genai`, `python-dotenv`, `pyinstaller` and `pyarmor`. Two details to keep in mind:

* Modules that are imported only inside other modules (for example `groq_assistant`, `keyword_scheduler`, `job_prefilter`, `db_tracker` and the panel modules) are found by PyInstaller automatically; if a future build reports a missing module, add it as another `--hidden-import`.
* `config.txt`, the profile folder and the database stay outside the executable in the `myprivatedata` folder, so the same executable can be updated without touching your data.

[↑ Back to Contents](#contents)

---

## 13. Troubleshooting and known limitations

### 13.1 Common messages and what to do

| What you see | Likely cause | What to do |
| :--- | :--- | :--- |
| `ACTION REQUIRED: NOT LOGGED IN` | The LinkedIn session in `user_data_dir` has expired. | Log in in the Chrome window that opened; the run continues. |
| `Daily read limit reached (n jobs) - scraping stopped` | `max_jobs_read_per_day` has been used up. | Wait until tomorrow or raise the limit carefully. |
| `Daily AI allowance reached - stopping the scoring round` | 250 Gemini requests have been used today. | Resume tomorrow; remaining `Scraped` jobs stay in the queue. |
| `Invalid Gemini model name` \| `Invalid Groq model name` | A model name in `config.txt` is not in the program's list. | Use one of the valid names in section 5.2. |
| `Profile folder path invalid` or `No XML profile files found` | `my_prof_profile` is wrong or the `scoring` folder has no `.xml` files. | Correct the path and check section 6. |
| `Gemini API Throttled (503/429)` | Temporary overload or rate limit. | The program retries automatically; if it keeps failing, wait and run again. |
| Jobs with score `-1000` | The model's answer was not valid XML. | Open **View Job** → **Score** to read the reply; re-run scoring or switch model. |
| `Missing Job description` | The page layout changed or the page did not finish loading. | Re-run later; if it persists the scraper's selectors need updating. |
| `extracted 0 jobs on page` | No results, or the portal blocked the page. | Check the search in a normal browser; reduce the frequency of runs. |

Figure 15 shows an error from an earlier build. After the log line `Searching LinkedIn for...` the run stopped with `scraping error: name 'f_wt' is not defined`, and the counters stayed at zero. A message of this kind (a Python *name is not defined* error) is a program bug rather than a data problem; update to the current build, which scrapes normally as shown in Figure 1. Note also that the log text `Searching LinkedIn` and `Checking LinkedIn session` is generic wording that appears even when Gov.uk Jobs is the selected portal.

*Figure 15 - An earlier run that ended with a scraping error; the Execution Output shows the daily-limit line, the error and the completion message.*

### 13.2 Known limitations

* **Portals.** Only LinkedIn and Gov.uk Jobs are implemented. Indeed and TotalJobs are listed but fall back to the LinkedIn scraper, and the Adzuna tab source was not available for this edition.
* **Error dialog wiring.** The worker emits `error_prompt_signal` and waits for a choice, and the main program contains a `handle_ai_error_prompt` method. In the supplied source the signal is not connected to that method and the dialog function `show_error_dialog` is not defined. Until this is connected, an AI failure during a round may leave the worker waiting. Wire the signal to a real dialog before relying on the stop / continue / backup-model choice.
* **Generate CV coverage.** Only changes for `ProfileSummary`, `EmploymentHistory` and `TechnicalSkills` are applied automatically (section 9.4).
* **DB Search XML button.** The button is displayed but has no action yet.
* **Configuration defaults.** `daily_success_target` has no default in the loader and must be set in `config.txt`. Saving any setting rewrites `config.txt` without comments.
* **Legacy code.** `batch_processor.py` and `excel_tracker.py` belong to an earlier workflow that evaluated jobs through Microsoft Copilot in the browser and logged them to an Excel workbook; the Copilot assistant is still present but the current pipeline uses Gemini and Groq with the SQLite database.
* `requirements.txt`. Lists both PyQt5/PyQt6 and PySide6; the application uses PySide6.
* **Dependence on third-party pages.** Scrapers read the public structure of LinkedIn and Gov.uk pages. If a site changes its layout, extraction can fail until the scraper is updated.
* **Windows only.** Paths, the login-name lookup in the LinkedIn bot and the build scripts assume Windows.

[↑ Back to Contents](#contents)

---

## 14. Security, privacy and licence enforcement policy

### 14.1 Operational data security & privacy

* **Credential storage:** API keys are stored in clear text in `config.txt` (and optionally `.env`). Keep these files out of backups you share, out of version control, and out of screenshots, and restrict access to the `myprivatedata` folder.
* **AI context uploads:** Your CV and profile are uploaded to the AI providers you select (Google for Gemini, Groq for Groq models) as context. Do not put anything in your master CV that you would not be comfortable sending to those providers, and review their data-handling terms. Gemini context caches expire automatically after `gemini_cache_duration` minutes.
* **Browser session protection:** The LinkedIn session lives in the Chrome profile folder (`user_data_dir`). Treat that folder like a password.
* **Local database protection:** `jobseeking.db` is not encrypted and holds job descriptions, AI answers, cover letters, and contact names. Use full-disk encryption and protect the backup folder.
* **Responsible automation:** The daily caps, small page counts, and delays exist to keep activity modest. Respect each portal's terms of use and robots rules, and do not raise limits to levels that look abusive. Automation can lead to account restrictions on some portals; this risk is yours.
* **Truthfulness:** The prompts require every CV change to be a true fact about you. Always review proposed changes before sending a CV to an employer — you remain responsible for what you submit. AI scores are advisory, not guarantees.
* **Code protection:** Released executables are obfuscated with PyArmor. This deters casual copying but is not a cryptographic security boundary.

### 14.2 Supported versions for security updates

| Branch / Version | Support Status |
| :--- | :--- |
| `main` (Latest commit) | Supported |
| Development / Feature Branches | Not Supported |
| Community Forks | Not Supported |

### 14.3 Reporting security vulnerabilities

If you discover a security vulnerability (such as credential exposure risks, data leakage, injection vulnerabilities, or third-party API token risks), please report it responsibly:

* **Private disclosure only:** Do **not** open a public GitHub issue or disclose vulnerabilities publicly until they have been reviewed and addressed.
* **Submission channel:** Send your report privately via email to **Adrian Pascut (ESLAMERA LIMITED)** at `pascutn_pnairda@yahoo.fr`.
* **Required report details:**
  * A summary of the vulnerability and its potential impact.
  * Clear, step-by-step instructions or a proof-of-concept (PoC) to reproduce the issue.
  * Affected file paths, functions, or API interactions.
  * Relevant logs (ensuring no real user credentials or candidate personal data are included).
* **Response & resolution timeline:**
  * **Initial Acknowledgment:** Within **48 hours** of receipt.
  * **Status Update & Assessment:** Within **5 business days**.
  * **Remediation:** Patches are developed and deployed to the `main` branch as quickly as possible.

### 14.4 Reporting licence misuse & unauthorised commercial usage

Under the **Custom Source-Available & Personal Job-Search Licence (v1.2)**, permission is granted exclusively to Private Individuals for non-commercial personal job-search activities. Unauthorised commercial use or header tampering carries mandatory liquidated damages (£100,000 baseline / £200,000 for header tampering or licence removal for commercial entities; £10,000 / £20,000 for private individuals).

* **Reportable infringements:**
  * **Unauthorised Commercial Deployment:** A business, recruitment agency, SaaS product, or enterprise using, hosting, or bundling this software without an executed Commercial Licence Agreement.
  * **Licence & Header Tampering / Stripping:** Removing, altering, or omitting the root `LICENSE` file or copyright header blocks referencing **Adrian Pascut (ESLAMERA LIMITED)** in any copy, fork, or derivative work.
  * **Re-Licensing Attempts:** Attempting to distribute or publish forks under open-source licences (e.g. MIT, Apache, GPL).
* **How to submit a misuse report:** Submit reports confidentially via email to **ESLAMERA LIMITED** at `pascutn_pnairda@yahoo.fr`, including:
  1. **Violating Entity Details:** Company name, domain, SaaS platform URL, or GitHub profile/repository link.
  2. **Nature of Infringement:** Description of the unauthorised commercial service, recruitment workflow, code resale, or header removal.
  3. **Evidence:** Screenshots, repository links, direct URLs, or archived web pages showing the violation.
* **Confidentiality commitment:** All reports of commercial misuse or licence infringement are treated with strict confidentiality. Reporter identities remain confidential unless explicit consent is granted or disclosure is mandated by law.

[↑ Back to Contents](#contents)

---

## 15. Appendices

### Appendix A - Search domains and keyword seed

The first start loads about 90 keywords, each with a domain and a base score from 1 to 10 (how much you want roles found with that keyword). Spelling variants share one search through a boolean query, for example `Programme Manager OR Program Manager`.

| Domain | Examples of seeded keywords |
| :--- | :--- |
| `management` | Programme Manager, Senior Project Manager, Technical Project Manager, Delivery Manager, IT Project Manager, Cloud Migration Project Manager, Transformation Manager, PMO Lead |
| `architecture` | Solution Architect, Enterprise Architect, TOGAF Architect, Security Architect, Technical Architect, Java Technical Architect, Principal Architect, Cloud Architect |
| `security` | Information Security Manager, Security Governance Manager, Security Risk and Compliance Manager, ISO 27001, Vulnerability Management, PCI-DSS, CISO |
| `agile` | Agile Project Manager, Agile Delivery Manager, Scrum Master, Agile Coach, Kanban Practitioner |
| `leadership` | Digitalisation Strategy Lead, Digital Transformation Lead, Head of Delivery, Head of PMO, Delivery Director, Programme Director, Director of IT, CTO, VP of Engineering |
| `technical` | Technical Program Manager, Technical Transformation Lead, Engineering Delivery Lead, Software Delivery Manager, DevOps Delivery Lead |
| `consulting` | agile consultant, Architect Consultant, cloud consultant, Cybersecurity Advisory, Consulting Director |
| `user_insert` | Any keyword you type into the **Keywords** box that is not already in the table. |

The top base score (10) is given to the programme, project, delivery and transformation manager keywords. Boosts can be applied to selected keywords at seeding time to reflect past success.

### Appendix B - Source file inventory

| File | Role |
| :--- | :--- |
| `JobSeachPy.py` | Program entry point; starts and stops the worker. |
| `ui_panel.py` | Main window and **Search Automation** tab. |
| `multi_select_combobox.py` | Multi-select drop-down used for **Work**, **Exp** and **Remote**. |
| `ai_query_panel.py`, `bkup_panel.py`, `db_search_panel.py`, `job_view_panel.py`, `searches_panel.py`, `keywords_panel.py` | The other interface tabs. |
| `automation_worker.py` | Background thread: scraping, scoring and CV-change rounds. |
| `daily_runner.py` | Keyword search engine, per-job callback, daily read limits. |
| `keyword_scheduler.py`, `keyword_store.py`, `keyword_seed.py` | Keyword rotation, persistence and seed list. |
| `base_portal_bot.py`, `linkedin_bot.py`, `govuk_jobs_bot.py`, `job_extractor.py` | Portal scrapers and extraction. |
| `job_prefilter.py`, `run_prefilter_all.py` | Free pre-filter and a batch re-run script. |
| `base_assistant.py`, `gemini_assistant.py`, `groq_assistant.py`, `ai_assistant.py` | AI back-ends, prompts and XML parsing. |
| `db_tracker.py` | SQLite layer, quotas, backups, metrics. |
| `config_manager.py` | Reads and saves `config.txt`; defaults. |
| `log_search.py` | Log viewer with highlighted search. |
| `simulate_rotation.py` | Offline simulation of keyword rotation. |
| `excel_tracker.py`, `batch_processor.py` | Legacy Excel and Copilot workflow. |
| `promptScoring.txt`, `promptCV.txt` | Prompt templates for steps 1 and 2. |
| `CVXmlTemplate.xml` | Blank CV template structure. |
| `keywords_list.txt`, `excelfunctions.txt` | Keyword export and helper spreadsheet formulas. |
| `requirements.txt`, `CreateExeCmd.txt` | Dependencies and build commands. |

### Appendix C - Glossary

| Term | Meaning |
| :--- | :--- |
| ATS | Applicant tracking system software employers use to screen CVs. |
| Context cache | A copy of your profile files held on the AI provider's servers for a limited time so it need not be re-sent with every request. |
| Domain | A group of related keywords (for example `architecture`). |
| Pre-filter | The free, local rules that decide whether a job is worth an AI call. |
| Quota | The number of `ToApply` jobs one keyword is expected to deliver in a day. |
| Score audit | The rule-by-rule arithmetic the AI shows for a job score. |
| Template | One of your numbered CV variants (`CVTemplate_<n>.xml`). |
| Yield | `ToApply` jobs found per job read or per job sent to AI. |

### Appendix D - Document and copyright notice

This documentation, the JobSeeking application, its source code, prompts, logo and screenshots are © 2026 Eslamera Limited. All rights reserved. The screenshots were taken from the running application on 6 December 2026 and show real operating data.

Use of the software is governed by the licence summarised in section 2 and by the `LICENSE` file; nothing in this document grants any additional right.

[↑ Back to Contents](#contents)