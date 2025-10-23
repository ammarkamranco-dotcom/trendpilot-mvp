# TrendPilot AI - Launch Guide for Week 1

## 🎯 Goal: Start Selling This Week

This guide walks you through launching TrendPilot AI as a sellable product in 7 days.

---

## Day 1: Setup & Testing (2 hours)

### Morning: Local Setup
```bash
cd trendpilot
pip install -r requirements.txt
streamlit run app.py
```

### Afternoon: Test All Features
- [ ] Test UK Women's Casualwear SS26
- [ ] Test Pakistan Men's Casualwear FW25
- [ ] Test UK Men's Casualwear FW25
- [ ] Download PDF for each scenario
- [ ] Verify PDF quality and branding

### Evening: Prepare Assets
- [ ] Review `landing/index.html`
- [ ] Review sample PDFs
- [ ] Review brand assets in `branding/`

---

## Day 2: Deploy App (1 hour)

### Option 1: Streamlit Cloud (Recommended, 10 min)
1. Push code to GitHub
2. Go to https://streamlit.io/cloud
3. Click "Deploy an app"
4. Select your repository
5. **Your app is live!**

### Option 2: Heroku (20 min)
1. Create Heroku account
2. Create `Procfile` with: `web: streamlit run --server.port $PORT --server.address 0.0.0.0 app.py`
3. Run: `heroku create trendpilot-ai && git push heroku main`
4. **Your app is live!**

### Verify Deployment
- [ ] App loads in browser
- [ ] Can select region/category/season
- [ ] PDF download works
- [ ] Share link with a friend to test

---

## Day 3: Deploy Landing Page (1 hour)

### Option 1: Netlify (Recommended, 5 min)
1. Go to https://www.netlify.com
2. Drag and drop `landing/` folder
3. **Your landing page is live!**

### Option 2: GitHub Pages (10 min)
1. Push to GitHub
2. Go to Settings → Pages
3. Select "main" branch
4. **Your landing page is live!**

### Add Links
- [ ] Update landing page with live app URL
- [ ] Update app with landing page link
- [ ] Test all links work

---

## Day 4: Create Sales Deck (2 hours)

### Build 10-Slide Deck
Use `sales/mini_deck_outline.txt` as template:

1. **Title Slide** - TrendPilot AI logo + tagline
2. **The Problem** - Pain points for D2C brands
3. **Market Opportunity** - £1B+ market
4. **The Solution** - How TrendPilot AI works
5. **How It Works** - 3-step process
6. **Data & Signals** - What powers the AI
7. **Sample Reports** - Show real PDF output
8. **Pricing & Tiers** - Starter/Pro/Agency
9. **Traction & Next Steps** - Roadmap
10. **Call to Action** - Early access link

### Tools
- Google Slides (free, collaborative)
- PowerPoint (desktop)
- Figma (design-focused)

### Design Tips
- Use brand colors: #1A237E (blue), #FF6F61 (coral)
- Include app screenshots
- Show sample PDF pages
- Keep text minimal (5 points per slide max)

---

## Day 5: Start Outreach (3 hours)

### Email Outreach
1. **Get target list:**
   - UK fashion brands (search: "UK D2C fashion brands")
   - Pakistan fashion brands (search: "Pakistan fashion brands")
   - Buying houses and wholesalers
   - Use LinkedIn, Google, industry directories

2. **Send cold emails:**
   - Use template from `sales/email_cold_outreach.txt`
   - Personalize each email (name, brand name)
   - Send 10-20 emails today
   - Track opens/clicks (use Mailchimp or HubSpot free tier)

3. **Follow up:**
   - Set reminders for 3-day and 7-day follow-ups
   - Use the follow-up templates provided

### LinkedIn Outreach
1. **Connect with prospects:**
   - Search: "fashion brand founder UK"
   - Search: "D2C brand manager"
   - Send personalized connection requests

2. **Post content:**
   - Use posts from `sales/linkedin_posts.txt`
   - Post 1-2 times this week
   - Engage with comments

### Track Results
- [ ] Emails sent: ___
- [ ] Responses received: ___
- [ ] Demo requests: ___
- [ ] Conversions: ___

---

## Day 6: Sales Calls & Demos (4 hours)

### Prepare Demo Flow
1. **Show the problem:** Share pain points
2. **Show the solution:** Demo the app live
3. **Show the value:** Display sample PDF
4. **Show the pricing:** Explain tiers
5. **Ask for commitment:** Offer free trial

### Demo Script (5 min)
```
"Hi [Name], thanks for taking the call. Let me show you TrendPilot AI.

[Share screen]

In TrendPilot AI, you select your market—let's say UK Women's Casualwear for Spring/Summer 2026.

[Click generate]

In seconds, you get 5 actionable trends with color palettes, silhouettes, and fabric notes.

[Show PDF]

This report usually costs £500-1000 from agencies. With TrendPilot AI, it's included in your £99/month subscription.

Want to try it free for 14 days?"
```

### Call Targets
- [ ] 5 demo calls scheduled
- [ ] 3 demo calls completed
- [ ] 1+ free trial signup

---

## Day 7: Optimize & Scale (2 hours)

### Analyze Results
- [ ] How many emails sent? Response rate?
- [ ] How many LinkedIn connections? Engagement?
- [ ] How many demo calls? Conversion rate?
- [ ] What worked best? What didn't?

### Optimize for Week 2
- [ ] Refine email subject lines
- [ ] Adjust target audience
- [ ] Improve demo script based on feedback
- [ ] Plan next batch of outreach

### Quick Wins
- [ ] Add testimonial placeholder to landing page
- [ ] Create FAQ based on prospect questions
- [ ] Add case study template
- [ ] Prepare "Why TrendPilot AI?" one-pager

---

## Week 1 Success Metrics

| Metric | Target | Actual |
|--------|--------|--------|
| App deployed | ✓ | |
| Landing page live | ✓ | |
| Sales deck created | ✓ | |
| Emails sent | 50+ | |
| LinkedIn posts | 2+ | |
| Demo calls | 5+ | |
| Free trial signups | 1+ | |

---

## Week 2 & Beyond

### Continue Outreach
- [ ] Send 50+ more emails
- [ ] Post 3-4 LinkedIn posts
- [ ] Schedule 10+ demo calls
- [ ] Convert 3-5 free trials to paid

### Gather Feedback
- [ ] Ask prospects: "What would make you buy?"
- [ ] Ask users: "What features do you need?"
- [ ] Track: Which pricing tier is most popular?

### Iterate
- [ ] Add features based on feedback
- [ ] Improve sample reports
- [ ] Refine pricing
- [ ] Expand to new regions/categories

---

## Sales Messaging Framework

### Headline
"Fashion trend forecasting for D2C brands. WGSN-style clarity at 1/10th the price."

### Problem Statement
"Most D2C brands either guess on trends (risky), pay agencies £5k+/month (expensive), or spend weeks analyzing social media (time-consuming)."

### Solution
"TrendPilot AI gives you professional trend forecasts in 3 minutes for £29-£99/month."

### Proof
"See for yourself. Try free for 14 days. No credit card required."

### Call to Action
"Get early access now."

---

## Resources

### Files You'll Need
- `landing/index.html` - Landing page
- `app.py` - Streamlit app
- `sales/email_cold_outreach.txt` - Email template
- `sales/linkedin_posts.txt` - Social posts
- `sales/mini_deck_outline.txt` - Deck outline
- `export/sample_reports/*.pdf` - Sample reports

### Tools to Use
- **Email:** Mailchimp (free), Gmail
- **LinkedIn:** LinkedIn Sales Navigator (paid)
- **CRM:** HubSpot (free), Pipedrive (paid)
- **Slides:** Google Slides (free)
- **Hosting:** Streamlit Cloud (free), Netlify (free)

### Target Audiences
- D2C fashion brands (UK & Pakistan)
- Buying houses and wholesalers
- Fashion consultants and agencies
- Trend forecasters
- Fashion retailers

---

## Checklist: Ready to Launch?

- [ ] App deployed and tested
- [ ] Landing page live
- [ ] Sales deck created
- [ ] Email template ready
- [ ] LinkedIn posts scheduled
- [ ] Sample reports prepared
- [ ] Prospect list created
- [ ] First 10 emails sent
- [ ] Demo call scheduled
- [ ] Free trial offer ready

---

## Final Thoughts

**You're not selling a product. You're solving a problem.**

Every prospect has the same pain: they need trend forecasts but can't afford agencies and don't have time for manual analysis.

TrendPilot AI is the solution.

Focus on:
1. **Speed:** Get in front of prospects fast
2. **Clarity:** Explain the problem and solution clearly
3. **Proof:** Show sample reports and results
4. **Value:** £29-£99/month vs. £5k+/month from agencies
5. **Urgency:** "Early access limited to 50 brands"

Now go launch! 🚀

---

## Questions?

If you get stuck:
1. Check `DEPLOYMENT.md` for technical issues
2. Check `README.md` for app setup
3. Review sample emails and posts for messaging ideas
4. Test the app locally to understand the flow

Good luck! You've got this. 💪

