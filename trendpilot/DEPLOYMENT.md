# TrendPilot AI MVP - Deployment Guide

## Overview

TrendPilot AI is a B2B fashion trend forecaster for D2C brands. This guide covers local development, deployment options, and sales/marketing setup.

---

## Part 1: Local Development & Testing

### Prerequisites

- **Python 3.8+** (tested on 3.11)
- **pip** (Python package manager)
- **Git** (optional, for version control)

### Installation

1. **Clone or extract the project:**
   ```bash
   cd trendpilot
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

4. **Access the app:**
   - Open your browser to `http://localhost:8501`
   - The app will display the TrendPilot AI interface
   - Select region, category, and season to generate trends
   - Click "Download PDF Report" to export

### Testing the App

**Test Scenario 1: UK Women's Casualwear SS26**
- Region: UK
- Category: Women's Casualwear
- Season: SS26
- Expected: 5 trends with color palettes, silhouettes, and fabric notes

**Test Scenario 2: Pakistan Men's Casualwear FW25**
- Region: Pakistan
- Category: Men's Casualwear
- Season: FW25
- Expected: 5 trends specific to Pakistani market

**Test Scenario 3: UK Men's Casualwear FW25**
- Region: UK
- Category: Men's Casualwear
- Season: FW25
- Expected: 5 trends for UK men's market

---

## Part 2: Production Deployment

### Option A: Deploy to Streamlit Cloud (Recommended for MVP)

1. **Push code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial TrendPilot AI MVP"
   git push origin main
   ```

2. **Create Streamlit Cloud account:**
   - Go to https://streamlit.io/cloud
   - Sign up with GitHub
   - Connect your repository

3. **Deploy:**
   - Click "Deploy an app"
   - Select your repository and branch
   - Streamlit will automatically deploy
   - Your app will be live at `https://[your-username]-trendpilot.streamlit.app`

### Option B: Deploy to Heroku

1. **Create Heroku account:**
   - Sign up at https://www.heroku.com

2. **Install Heroku CLI:**
   ```bash
   # macOS
   brew tap heroku/brew && brew install heroku
   
   # Linux/Windows
   # Download from https://devcenter.heroku.com/articles/heroku-cli
   ```

3. **Create Procfile:**
   ```
   web: streamlit run --server.port $PORT --server.address 0.0.0.0 app.py
   ```

4. **Deploy:**
   ```bash
   heroku login
   heroku create trendpilot-ai
   git push heroku main
   ```

### Option C: Deploy to AWS/DigitalOcean (Advanced)

1. **Set up a Linux server (Ubuntu 22.04)**
2. **Install Python and dependencies:**
   ```bash
   sudo apt update
   sudo apt install python3.11 python3-pip
   pip install -r requirements.txt
   ```

3. **Run with Gunicorn + Nginx:**
   ```bash
   pip install gunicorn
   gunicorn -w 4 -b 0.0.0.0:8000 app:app
   ```

4. **Set up SSL with Let's Encrypt:**
   ```bash
   sudo apt install certbot python3-certbot-nginx
   sudo certbot certonly --nginx -d yourdomain.com
   ```

---

## Part 3: Landing Page Deployment

### Deploy Landing Page to GitHub Pages (Free)

1. **Create GitHub repository:**
   ```bash
   git init
   git add landing/index.html
   git commit -m "Add TrendPilot AI landing page"
   git push origin main
   ```

2. **Enable GitHub Pages:**
   - Go to repository Settings → Pages
   - Select "Deploy from branch"
   - Choose "main" branch and "/root" folder
   - Your landing page will be live at `https://[username].github.io/trendpilot`

### Deploy Landing Page to Netlify (Recommended)

1. **Sign up at https://www.netlify.com**
2. **Drag and drop `landing/` folder**
3. **Your site will be live instantly** at a Netlify URL
4. **Connect custom domain** (optional)

### Deploy Landing Page to Vercel

1. **Sign up at https://vercel.com**
2. **Import your GitHub repository**
3. **Deploy with one click**
4. **Your site will be live** at `https://trendpilot.vercel.app`

---

## Part 4: Sales & Marketing Setup

### Email Outreach

1. **Use the cold email template:**
   - File: `sales/email_cold_outreach.txt`
   - Customize with your name and brand details
   - Use tools like Mailchimp or HubSpot for mass outreach

2. **Email sequence:**
   - Day 0: Initial outreach
   - Day 3: First follow-up
   - Day 7: Second follow-up with free trial offer

### LinkedIn Marketing

1. **Post the LinkedIn posts:**
   - File: `sales/linkedin_posts.txt`
   - Post 1-2 times per week
   - Engage with comments and DMs

2. **LinkedIn targeting:**
   - Target: Fashion brand founders, marketing managers, trend forecasters
   - Keywords: #D2C, #FashionTech, #TrendForecasting
   - Regions: UK, Pakistan, South Asia

### Create Sales Deck

1. **Use the mini deck outline:**
   - File: `sales/mini_deck_outline.txt`
   - Create a 10-slide PowerPoint/Google Slides presentation
   - Use brand colors: Primary Blue (#1A237E), Accent Coral (#FF6F61)

2. **Add to landing page:**
   - Embed the deck on the landing page
   - Use it in sales calls and demos

### Sample Reports

1. **Use the generated PDFs:**
   - `export/sample_reports/trendpilot_uk_wc_ss26.pdf`
   - `export/sample_reports/trendpilot_pk_mc_fw25.pdf`
   - `export/sample_reports/trendpilot_uk_mc_fw25.pdf`

2. **Share with prospects:**
   - Include in email outreach
   - Upload to landing page
   - Use in sales demos

---

## Part 5: Environment Variables (For Production)

Create a `.env` file for sensitive data:

```
# .env
STREAMLIT_SERVER_PORT=8501
STREAMLIT_SERVER_HEADLESS=true
STREAMLIT_SERVER_ENABLE_XSRF_PROTECTION=false
```

---

## Part 6: Monitoring & Analytics

### Add Google Analytics to Landing Page

1. **Get Google Analytics ID:**
   - Sign up at https://analytics.google.com
   - Create a property for your landing page
   - Copy your Measurement ID

2. **Add to landing page:**
   ```html
   <!-- Google Analytics -->
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_MEASUREMENT_ID');
   </script>
   ```

### Monitor Streamlit App

- Streamlit Cloud provides built-in analytics
- Track app usage, user sessions, and errors
- Monitor from Streamlit Cloud dashboard

---

## Part 7: Scaling & Next Steps

### Phase 2 Roadmap

1. **Add more regions:** EU, US, Southeast Asia
2. **Add more categories:** Footwear, Accessories, Activewear
3. **Integrate real data sources:** Social media APIs, retail databases
4. **Add user authentication:** Allow users to save reports and preferences
5. **Build API:** Allow programmatic access to trend data
6. **Create mobile app:** React Native or Flutter

### Cost Estimates

| Service | Cost | Notes |
|---------|------|-------|
| Streamlit Cloud | Free | Unlimited apps |
| Netlify/Vercel | Free | Landing page hosting |
| GitHub | Free | Code repository |
| Google Analytics | Free | Website analytics |
| Email service (Mailchimp) | $0-300/mo | Depends on list size |
| LinkedIn Sales Navigator | $99/mo | For B2B outreach |

---

## Part 8: Troubleshooting

### Issue: "streamlit: command not found"
**Solution:**
```bash
pip install streamlit --upgrade
python -m streamlit run app.py
```

### Issue: Port 8501 already in use
**Solution:**
```bash
streamlit run app.py --server.port 8502
```

### Issue: PDF generation fails
**Solution:**
- Ensure `fpdf2` is installed: `pip install fpdf2 --upgrade`
- Check that seed data files exist in `data/seed/`
- Verify JSON files are valid

### Issue: Landing page not loading
**Solution:**
- Check that `landing/index.html` is in the correct directory
- Ensure all CSS is inline (no external stylesheets)
- Test in multiple browsers

---

## Part 9: Support & Contact

For questions or issues:
- Email: support@trendpilot.ai
- GitHub Issues: https://github.com/yourusername/trendpilot/issues
- LinkedIn: https://linkedin.com/company/trendpilot-ai

---

## Summary

**To launch TrendPilot AI this week:**

1. ✅ Run locally: `streamlit run app.py`
2. ✅ Deploy app: Use Streamlit Cloud (5 min setup)
3. ✅ Deploy landing page: Use Netlify (drag & drop)
4. ✅ Start outreach: Use email template + LinkedIn posts
5. ✅ Share sample reports: Send to prospects

**Estimated time to full launch: 2-3 hours**

Good luck! 🚀

