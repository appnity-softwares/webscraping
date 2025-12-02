# 📘 **Appnity Softwares — Scrapy Intern Task Sheet (7–10 Days)**

**Intern Name: Jatin Kurrey**
**Tools:** Python, Scrapy, GitHub, VS Code

---

# 🟦 **Objective**

To build real-world web scraping tools using **Scrapy**, while building internal tools that benefit Appnity Softwares.

---

# 🟩 **WEEK PLAN**

---

# 🚀 **DAY 1–2: LEVEL 1 – Beginner Tasks**

### **Task 1: Scrape Quotes Website**

* Website: [https://quotes.toscrape.com](https://quotes.toscrape.com) (public training site)
* Collect:

  * Quote
  * Author
  * Tags
* Store output in: **quotes.json**
* Skills learned: Spider creation, selectors, pipelines.

### **Task 2: Scrape Static E-Commerce Page**

* Any simple e-commerce demo page (allowed pages)
* Extract:

  * Product Name
  * Price
  * Ratings
  * Image URL
* Handle pagination
* Output: **products.csv**

### **Task 3: Scrape Blog Titles**

* Source: GeeksForGeeks / CSS Tricks (only allowed index pages)
* Extract:

  * Title
  * URL
* Output: **blogs.json**

---

# 🚀 **DAY 3–5: LEVEL 2 – Intermediate Tasks**

### **Task 4: Build “Appnity Scraping Toolkit” (Reusable Framework)**

Create a Scrapy boilerplate that includes:

* Custom pipelines
* Middleware setup
* User-agent rotation
* Proxy rotation support
* Export system (CSV, JSON, Database)

Output folder:
`/appnity_scraping_toolkit/`

### **Task 5: Job Listings Scraper**

Scrape any open, allowed job listings website.
Fields:

* Job Title
* Company
* Skills
* Location
* Posted Date

Store in: **jobs.json**

### **Task 6: Competitor Monitor**

For 3 competitor websites:

* Detect tech stack (from meta tags)
* Detect pricing changes
* Detect new services added

Store in: **competitors.json**
Skill: multi-spider project, link extraction, domain-specific scraping.

---

# 🚀 **DAY 6–8: LEVEL 3 – Advanced Tasks**

### **Task 7: News Aggregator Crawler**

Scrape news from public tech feeds like:

* TechCrunch RSS
* NDTV Tech
* Times of India Tech
  Extract:
* Title
* Summary
* URL
* Published Date

Store in MySQL/Supabase.

### **Task 8: Login-Based Scraper**

Create a scraper that:

* Logs into a demo website (use any dummy login site)
* Scrapes user dashboard
* Extracts profile fields

Skills: cookies, sessions, form submission.

### **Task 9: Scheduler Setup**

Configure:

* Cron job
* Scrapy crawl command
  So the scraper runs every 6 hours.

---

# 🚀 **DAY 9–10: LEVEL 4 – Appnity Real Project**

Choose **ONE** final project from below:

---

# 🧰 **FINAL PROJECT (Choose 1)**

## **A. Appnity Website Health Checker**

Scraper checks:

* Broken links
* Missing images
* SEO headings (H1/H2/H3 count)
* Page load time

Output weekly: **health_report.json**

## **B. Appnity Price Monitoring Tool**

Monitor price changes of:

* Domain providers
* Hosting plans
* Firebase/Supabase/AWS cost pages

Output: **price_monitor.csv**

## **C. Appnity Tech News Aggregator**

Live tech news feed displayed on Appnity website.

---

# 📄 **Deliverables**

✔ GitHub repo with proper commit messages
✔ Documentation (README.md)
✔ Final demo video (5–10 minutes)
✔ All JSON/CSV outputs
✔ Intern learning summary

---

# 📌 **Evaluation Criteria**

* Code quality
* Scrapy project structure
* Ability to handle errors & selectors
* Documentation clarity
* Completion of final project
