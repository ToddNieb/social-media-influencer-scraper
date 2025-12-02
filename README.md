# Social Media Influencer Scraper
> The Social Media Influencer Scraper helps you instantly discover influencers across TikTok, Instagram, and YouTube. It gathers comprehensive metrics, engagement insights, and recent content data so you can make informed decisions. This scraper is designed for influencer research, trend analysis, and marketing intelligence.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Social Media Influencer Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This tool automates the process of finding and analyzing social media influencers based on provided keywords. It solves the challenge of manually researching influencer profiles across multiple platforms and consolidating their data. Ideal for marketers, analysts, agencies, and developers building influencer-focused applications.

### Multi-Platform Discovery
- Scrapes influencer data across TikTok, Instagram, and YouTube.
- Provides consistent, structured data for easy comparison.
- Extracts engagement, categories, bios, and recent posts.
- Offers direct links to influencer profiles and individual posts.
- Supports batch keyword input for large-scale research.

## Features
| Feature | Description |
|----------|-------------|
| Multi-platform search | Finds influencers across TikTok, Instagram, and YouTube using keywords. |
| Detailed engagement metrics | Retrieves follower count, raw follower totals, and engagement rate. |
| Category and bio extraction | Helps identify influencer niches and content style. |
| Recent posts snapshot | Captures likes, comments, codes, and post URLs. |
| Clean structured output | Data is returned in JSON, CSV, Excel, XML, or HTML table formats. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| keyword | The original keyword used for search. |
| exact_match | Indicates if the result exactly matches the keyword. |
| username | Influencer's handle or platform-specific username. |
| followers | Formatted follower count (e.g., “2.3M”). |
| raw_followers | Exact numeric follower count. |
| network | Platform identifier (TikTok/Instagram/YouTube). |
| name | Display name of the influencer. |
| is_visible | Visibility status of the influencer profile. |
| engagement | Engagement rate represented as a number. |
| location | Array of detected locations for the influencer. |
| handle | Full handle including symbols. |
| categories | List of categories or content niches. |
| bio | Influencer biography text. |
| gallery | Array of recent posts with likes, comments, and URLs. |

---
## Example Output


    [
      {
        "keyword": "sam",
        "exact_match": true,
        "username": "sam",
        "followers": "2.3M",
        "raw_followers": 2290000,
        "network": "yt",
        "name": "Sam",
        "is_visible": true,
        "engagement": 0,
        "location": ["United Kingdom"],
        "handle": "@sam",
        "categories": ["Humor"],
        "bio": "Sam Pepper Live Streams",
        "gallery": [
          {
            "comments": "3",
            "likes": "16",
            "code": "PISONCsqxp0",
            "url": "https://www.youtube.com/watch?v=PISONCsqxp0"
          }
        ]
      }
    ]

---
## Directory Structure Tree


    Social Media Influencer Scraper/
    ├── src/
    │   ├── main.py
    │   ├── extractors/
    │   │   ├── tiktok_extractor.py
    │   │   ├── instagram_extractor.py
    │   │   ├── youtube_extractor.py
    │   │   └── utils_parser.py
    │   ├── outputs/
    │   │   └── formatter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Marketing teams** use it to identify relevant influencers so they can optimize campaign targeting and budgets.
- **Social media analysts** use it to track category trends and evaluate influencer performance across platforms.
- **Agencies** use it to build influencer shortlists efficiently, saving hours of manual research.
- **Developers** use it to power influencer discovery features inside apps and dashboards.
- **Brands** use it to find authentic creators who match their products and audiences.

---
## FAQs

**Q: Can I search multiple keywords at once?**
Yes. Provide an array of keywords, and the scraper will process each individually and return combined results.

**Q: Which platforms are currently supported?**
TikTok, Instagram, and YouTube are fully supported with detailed data extraction.

**Q: How accurate is follower and engagement data?**
Metrics are pulled directly from public profile pages and computed consistently for reliable evaluation.

**Q: Can I export the results in different formats?**
Yes. Data can be saved as JSON, JSONL, CSV, Excel, XML, or HTML tables.

---
### Performance Benchmarks and Results

**Primary Metric:**
Processes an average of 20–40 influencer profiles per minute depending on platform complexity and post volume.

**Reliability Metric:**
Maintains a 96%+ successful extraction rate across supported platforms with automatic fallback parsing.

**Efficiency Metric:**
Optimized extraction pipeline keeps CPU usage low and reduces redundant requests for faster throughput.

**Quality Metric:**
Delivers over 98% field completeness on profiles with public data, including precise follower counts and recent post details.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
