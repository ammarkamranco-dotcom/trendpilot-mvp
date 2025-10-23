# TrendPilot AI: Minimum Viable Product (MVP) Specification

**Project Goal:** To deliver a sellable MVP of a B2B fashion trend forecasting tool, **TrendPilot AI**, offering WGSN-style clarity at 1/10th the price, specifically tailored for fast-moving Direct-to-Consumer (D2C) brands in the UK and South Asia (Pakistan).

## 1. Target Audience & Positioning

| Attribute | Detail |
| :--- | :--- |
| **Primary Target** | Small to Medium-sized D2C Fashion Brands and Buying Houses. |
| **Geographic Focus** | UK and Pakistan. |
| **Core Value Proposition** | Affordable, actionable, and hyper-focused trend intelligence to enable faster, more confident product development cycles. |
| **Positioning Statement** | "WGSN-style clarity at 1/10th the price, tailored for fast-moving D2C brands in the UK & South Asia." |

## 2. MVP Scope & Limits

The MVP is strictly limited to the following parameters to ensure rapid deployment and credit control.

| Parameter | Scope |
| :--- | :--- |
| **Regions** | UK, Pakistan |
| **Categories** | Women’s Casualwear, Men’s Casualwear |
| **Seasons** | Spring/Summer 2026 (SS26), Fall/Winter 2025 (FW25) |
| **Data Simulation** | Seeded JSON/CSV data to simulate social buzz, search interest, and retail hints. **No live scraping or heavy research crawls.** |
| **Technology** | Streamlit (or Next.js), Python backend for logic and PDF generation. |

## 3. Inputs and Outputs

### 3.1. User Inputs (Web App)

The user will select the following parameters to generate a report:

1.  **Region:** (UK, Pakistan)
2.  **Category:** (Women’s Casualwear, Men’s Casualwear)
3.  **Season:** (SS26, FW25)

### 3.2. System Outputs (Web App & PDF Report)

For each query, the system will generate a report containing **5 distinct trends**.

| Output Component | Detail | Format/Limit |
| :--- | :--- | :--- |
| **Trend Count** | 5 unique trends per report. | Fixed |
| **Trend Page Content** | Title, 1-paragraph rationale, color palette, 2 silhouettes, fabric/finish notes, 3 moodboard images, short "why now" rationale. | One page per trend in PDF. |
| **Color Palette** | 5-7 colors with HEX codes. | HEX codes (e.g., `#FFFFFF`) and inferred Pantone-style names. |
| **Moodboard Images** | 3 images per trend. | AI-generated or royalty-free placeholders. |
| **Web App Output** | Interactive display of the 5 trends, each with a title, rationale, color palette, and "Download PDF" button. | Streamlit UI. |
| **PDF Report** | A4 format, including a cover page, a summary page, and one dedicated page for each of the 5 trends. | Clean, consistent fonts, margins, and page numbers. |

## 4. Technical Requirements

| Requirement | Detail |
| :--- | :--- |
| **App Tech Stack** | Streamlit (preferred for speed) or Next.js. Python backend. |
| **Local Run** | Must run with a single command after dependency installation (e.g., `pip install -r requirements.txt` then `streamlit run app.py`). |
| **Data Structure** | `data/seed/` folder with small JSON/CSV examples. `schemas.md` for future data ingestion. |
| **Deliverables** | Hostable App (ZIP/repo), 3 Example PDF Reports, Landing Page (HTML/CSS), Sales Kit (Email, Deck, Social). |
