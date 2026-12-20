# Indian EdTech Market Investigation (2021–2026)
**Real-Time Multi-Platform Analysis of Trends, Scams, Pricing Traps & Opportunities**

Instead of working off a pre-cleaned Kaggle file, I built this project end-to-end from messy, live public data to answer a practical market question: *What is genuinely working in Indian EdTech, where are learners getting burned, and does higher course pricing actually deliver higher satisfaction?*

---

## 1. How I Collected the Data
To avoid single-platform bias, I wrote Python collectors (`01_data_collection.ipynb`) targeting four distinct public ecosystems—retaining original URLs and engagement counts so every single row stays verifiable:

- **Google Play Store (India) — 302 rows:** Pulled organic *Most Relevant* and *Newest* reviews across 8 major EdTech apps using `google-play-scraper` (giving verified 1–5★ ratings without star-rating bias).
- **Reddit — 134 raw rows:** Queried `r/developersIndia`, `r/Indian_Academia`, `r/Btechtards`, and `r/india`. After hitting HTTP `403 Forbidden` blocks on Reddit's deprecated `.json` endpoints, I engineered a resilient fallback using the **Arctic Shift** archive API (with PullPush backup).
- **YouTube Comments — 82 raw rows:** Extracted top public reactions across 5 Indian EdTech review and exposé videos using `youtube-comment-downloader`.
- **Google News RSS — 82 raw rows:** Parsed Indian regulatory, insolvency, funding, and IPO headlines (`2021–2026`) using `requests` and `xml.etree.ElementTree`.

---

## 2. How I Cleaned & Audited the Dataset (600 → 544 Verified Rows)
In `02_data_cleaning_and_classification.ipynb`, I ran standard `pandas` preprocessing (deduplication, regex text cleaning, brand alias normalization, time-feature engineering) and blended VADER polarity (`40%`) with Play Store star ratings (`60%`) so calm 1-star refund complaints weren't scored as neutral.

Running a **GenAI-assisted quality audit** on the 600 baseline rows uncovered real-world NLP failure modes that I fixed transparently before building Power BI visuals:
1. **Removed 56 off-topic/duplicate rows:** Purged false substring news matches on `"upgrad"`/`"update"` (e.g., smartphone OS updates, biogas upgrading, security upgrades), 37 non-EdTech/resale Reddit posts, and 7 unrelated political YouTube comments.
2. **Corrected 129 misclassified labels:** Fixed YouTube exposé-video sentiment inversion (praising creators who exposed scams had inflated Positive scores—flipping YouTube from `37.8%` to `85.3%` Negative) and isolated 58 polite Reddit advice threads into a neutral `Learner Inquiry / Discussion` category.
3. **Cleaned pain-point keywords & verified pricing:** Stripped broken contractions (`don't` → `don`) and Hinglish fillers from negative posts, and attached a verified 2026 Indian flagship fee lookup table across 14 brands (`Company_Pricing_Lookup`).

---

## 3. Conclusion & Key Findings (`n = 544` Audited Records)
Using a 2-page interactive **Power BI dashboard** and a proprietary DAX **EdTech Red-Flag Risk Index** (`35% EMI/Refund + 25% Placement Fraud + 20% Sales/Ads + 20% Negative Sentiment`), the analysis points to four core conclusions:

- **Systemic Trust Deficit:** **49.1%** of public discourse is Negative (267) vs. **32.4%** Positive (176), with **27.8%** (151 records) explicitly flagging scams or unethical practices.
- **Financial Lock-In Drives Backlash:** Across 273 issue-tagged rows, **Overpriced / Low Value (62)**, **EMI / Refund & Auto-Pay Traps (46)**, **Misleading Ads (30)**, and **Post-Payment Support Blackouts (27)** dominate. Top complaint keywords are `money` (36), `support` (36), `worst` (32), `scam` (25), and `refund` (22).
- **The Pricing Paradox:** High fees do not protect learner satisfaction—`upGrad` (₹2.80L, `-0.28` sentiment, `19.8` Risk Index) and `Scaler` (₹3.99L, `-0.17` sentiment) fall in the *Overpriced Trap* quadrant, while low-ticket ₹9 AI webinar funnels (`Be10x` at `36.0` Risk; `GrowthSchool / Outskill` at `22.9`) generate the highest scam concentration.
- **Model-Led Transparency Wins:** Low-CAC, fairly priced platforms like `PhysicsWallah` (₹5K fee, `+0.23` sentiment, `5.6` Risk Index) and structured upskillers like `Great Learning` (`+0.44` sentiment, `5.4` Risk Index) outperform peers—demonstrating that India's EdTech future belongs to transparent subscriptions, audited placement denominators, and proof-of-work learning.

---

## Tech Stack & Repository Structure
- **Collection & Cleaning:** Python, `pandas`, `requests`, `google-play-scraper`, `youtube-comment-downloader`, `vaderSentiment`, `openpyxl`
- **BI & Visualization:** Power BI Desktop (Custom JSON Theme + Star Schema + DAX Risk Index), Matplotlib
- **Deliverables Included:**
  - `notebooks/` — `01_data_collection.ipynb` & `02_data_cleaning_and_classification.ipynb`
  - `data/processed/Indian_EdTech_Final_Dataset_Audited.xlsx` — 4-sheet Power BI-ready workbook
  - `dashboard/` — `.pbix` file, custom theme JSON, and dashboard snapshots
  - `reports/` — Full Executive Report (`.docx`) & 6-slide Executive Summary (`.pptx`)
