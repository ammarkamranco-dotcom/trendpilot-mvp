# TrendPilot AI Data Ingestion Schemas

This document outlines the expected fields for data ingestion to simulate real-world signals for the TrendPilot AI engine.

## 1. Simulated Signal Data Schema (`data/seed/*.json`)

This data simulates the raw input signals (social buzz, search interest, retail hints) that would feed into the AI model to generate trends.

| Field Name | Data Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `signal_id` | String | Unique identifier for the signal. | `SIG-UK-WC-SS26-001` |
| `region` | String | Target region for the signal. | `UK` |
| `category` | String | Target product category. | `Women’s Casualwear` |
| `season` | String | Target season. | `SS26` |
| `source` | String | Source of the signal (e.g., Social, Search, Retail). | `TikTok` |
| `keyword` | String | The keyword or phrase driving the signal. | `Cottagecore Maxi Dress` |
| `volume_score` | Integer | Normalized score (0-100) for volume/buzz. | `85` |
| `growth_rate` | Float | Percentage growth rate over the last 30 days. | `0.15` (15% growth) |
| `sentiment` | String | Overall sentiment (Positive, Neutral, Negative). | `Positive` |
| `related_colors` | Array of Strings | Colors mentioned in relation to the signal. | `["Sage Green", "Cream", "Lavender"]` |
| `related_fabrics` | Array of Strings | Fabrics mentioned in relation to the signal. | `["Linen", "Cotton Gauze"]` |

## 2. Trend Output Data Schema (Internal Model Output)

This is the final structured data output by the simulated AI model, which is used to render the web app and the PDF report.

| Field Name | Data Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `trend_id` | String | Unique identifier for the trend. | `TR-UK-WC-SS26-01` |
| `title` | String | Catchy name for the trend. | `The New Utility` |
| `rationale` | String | 1-paragraph explanation of the trend's market driver. | *See example data.* |
| `why_now` | String | Short explanation of the trend's immediate relevance. | `Post-pandemic focus on durable, multi-functional clothing.` |
| `color_palette` | Array of Objects | 5-7 colors for the trend. | `[{"hex": "#B0BEC5", "name": "Cloud Gray"}]` |
| `silhouettes` | Array of Strings | 2 key silhouettes. | `["Cropped Carpenter Pant", "Oversized Boxy Shirt"]` |
| `fabric_notes` | String | Detailed notes on fabric and finishes. | `Heavy-weight organic cotton, matte finishes, enzyme washes.` |
| `moodboard_images` | Array of Strings | File paths or URLs for 3 moodboard images. | `["/static/img/trend1_1.jpg", ...]` |
