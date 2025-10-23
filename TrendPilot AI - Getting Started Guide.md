# TrendPilot AI - Getting Started Guide

Welcome to TrendPilot AI! This guide will help you get up and running in minutes.

## What is TrendPilot AI?

TrendPilot AI is a fashion trend forecasting tool for D2C brands. In 3 minutes, you get professional trend reports with color palettes, silhouettes, and fabric notes—at a fraction of the cost of traditional agencies.

## Quick Start (5 minutes)

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Run the App
```bash
streamlit run app.py
```

### 3. Open in Browser
Your browser will automatically open to `http://localhost:8501`

### 4. Generate Your First Trend Report
- Select a region (UK or Pakistan)
- Select a category (Women's or Men's Casualwear)
- Select a season (SS26 or FW25)
- Click "Generate Trends"
- Click "Download PDF Report"

That's it! You now have a professional trend report.

## File Structure

```
trendpilot/
├── app.py                    # Main application
├── requirements.txt          # Python dependencies
├── README.md                 # Quick start
├── GETTING_STARTED.md        # This file
├── DEPLOYMENT.md             # How to deploy
├── LAUNCH_GUIDE.md           # Week 1 launch plan
├── PROJECT_SUMMARY.md        # Business overview
├── /data/seed/               # Trend data
├── /export/sample_reports/   # Generated PDFs
├── /landing/index.html       # Landing page
├── /sales/                   # Sales materials
└── /branding/                # Brand assets
```

## What's Included

### MVP Application
- Streamlit web app with 3 demo datasets
- PDF report generation
- Brand-consistent UI

### Sample Reports
- UK Women's Casualwear SS26
- Pakistan Men's Casualwear FW25
- UK Men's Casualwear FW25

### Landing Page
- Responsive HTML page
- Hero section, features, pricing, FAQ
- Early access form

### Sales Materials
- Cold email template
- LinkedIn post templates
- 10-slide deck outline

## Next Steps

### To Deploy
See `DEPLOYMENT.md` for:
- Streamlit Cloud deployment (5 min)
- Netlify landing page hosting (5 min)
- Heroku deployment (20 min)

### To Launch
See `LAUNCH_GUIDE.md` for:
- Day-by-day launch plan
- Email outreach templates
- Demo script
- Success metrics

### To Understand the Business
See `PROJECT_SUMMARY.md` for:
- Market opportunity
- Competitive analysis
- Pricing strategy
- 12-month roadmap

## Troubleshooting

### "streamlit: command not found"
```bash
python -m streamlit run app.py
```

### "Port 8501 already in use"
```bash
streamlit run app.py --server.port 8502
```

### "PDF generation fails"
```bash
pip install fpdf2 --upgrade
```

## Key Features

✅ **Fast:** Generate trends in 3 minutes
✅ **Affordable:** £29-£249/month (vs. £5k+/month for agencies)
✅ **Regional:** Hyper-focused on UK & South Asia
✅ **Professional:** Beautiful PDF reports
✅ **Easy:** No technical skills required

## Support

- **Email:** support@trendpilot.ai
- **GitHub Issues:** Report bugs and request features
- **LinkedIn:** Follow for updates and tips

## License

TrendPilot AI is proprietary software. All rights reserved.

---

**Ready to launch? Start with `LAUNCH_GUIDE.md` for your Week 1 plan.** 🚀
