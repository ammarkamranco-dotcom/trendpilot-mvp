# TrendPilot AI MVP

TrendPilot AI is a B2B fashion trend forecaster for small/medium brands, offering WGSN-style clarity at an accessible price point, tailored for fast-moving D2C brands in the UK & South Asia.

## 🚀 Quick Start (Local Demo)

### 1. Prerequisites

You must have Python 3.8+ installed on your system.

### 2. Installation

Navigate to the root directory of this project and install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Run the App

Start the Streamlit application with a single command:

```bash
streamlit run app.py
```

The application will open automatically in your default web browser (usually at `http://localhost:8501`).

## 📁 File Structure

```
trendpilot/
  app.py                  # Main Streamlit application
  requirements.txt        # Python dependencies
  README.md               # This file
  /data/seed/             # Seed data for trend generation
    uk_wc_ss26.json
    pk_mc_fw25.json
    schemas.md            # Data ingestion schema documentation
  /static/                # Placeholder images
  /export/sample_reports/ # Generated PDF reports
  /branding/              # Brand assets
```
