[Get Post Details](https://apify.com/bestscrapers/get-post-details?fpr=data)

# 🚀 LinkedIn Post's Details Scraper

The **Linkedin Post's Details Scraper** is a powerful tool designed to extract detailed reactions data from any profile posts — without the need for cookies or login.

## ✨ Features

- 👤 **Post Details Extraction**
- 🍪 **No Cookies Required**

The scraper works without any LinkedIn login or cookies — simplifying setup and execution.

## ✨ You may also want to check out my other powerful actors:

### For people:

- [https://apify.com/bestscrapers/fresh-linkedin-profile-data](https://apify.com/bestscrapers/fresh-linkedin-profile-data)
- [https://apify.com/bestscrapers/linkedin-open-profile-status](https://apify.com/bestscrapers/linkedin-open-profile-status)
- [https://apify.com/bestscrapers/linkedin-open-to-work-status](https://apify.com/bestscrapers/linkedin-open-to-work-status)

### For Sales Navigator searches:

- [https://apify.com/bestscrapers/linkedin-sales-navigator-scraper](https://apify.com/bestscrapers/linkedin-sales-navigator-scraper)
- [https://apify.com/bestscrapers/linkedin-sales-account-scraper](https://apify.com/bestscrapers/linkedin-sales-account-scraper)

### For companies:

- [https://apify.com/bestscrapers/linkedin-company-scraper](https://apify.com/bestscrapers/linkedin-company-scraper)
- [https://apify.com/bestscrapers/linkedin-company-insights-scraper](https://apify.com/bestscrapers/linkedin-company-insights-scraper)

### For jobs:

- [https://apify.com/bestscrapers/linkedin-job-details-scraper](https://apify.com/bestscrapers/linkedin-job-details-scraper)
- [https://apify.com/bestscrapers/linkedin-job-scraper](https://apify.com/bestscrapers/linkedin-job-scraper)

### For posts:

- [https://apify.com/bestscrapers/linkedin-post-scraper](https://apify.com/bestscrapers/linkedin-post-scraper)
- [https://apify.com/bestscrapers/get-post-details](https://apify.com/bestscrapers/get-post-details)
- [https://apify.com/bestscrapers/linkedin-company-post-scraper](https://apify.com/bestscrapers/linkedin-company-post-scraper)
- [https://apify.com/bestscrapers/linkedin-post-comments-scraper](https://apify.com/bestscrapers/linkedin-post-comments-scraper)
- [https://apify.com/bestscrapers/reaction-scraper](https://apify.com/bestscrapers/reaction-scraper)

## 🛠️ How It Works

1. 🔗 **Input**

Provide an URN
2. ▶️ **Run the Scraper**

Start the actor to extract rich profile post data in real time — results will be available in Apify's Dataset tab.

## 💰 Pricing

1. Paid users: $0.008/1 request = 1 "processing" events / 1 request ($8/1000 requests).
2. Free users: $0.8/1 request = 100 "processing" events/ 1 request ($800/1000 requests).

## 📥 Input Example

```
{
  "urn": "7267273010393358336"
}
```

## 📤 Output Example

```
{
  "data": {
    "images": [],
    "num_appreciations": 47,
    "num_comments": 310,
    "num_empathy": 405,
    "num_entertainments": 3,
    "num_interests": 26,
    "num_likes": 6813,
    "num_praises": 357,
    "num_reactions": 7651,
    "num_reposts": 97,
    "post_url": "https://www.linkedin.com/feed/update/urn:li:activity:7315779816467656705/",
    "posted": "2025-04-09 16:57:08",
    "poster": {
      "first": "Bill",
      "headline": "Chair, Gates Foundation and Founder, Breakthrough Energy",
      "last": "Gates",
      "public_id": "williamhgates",
      "urn": "ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc"
    },
    "poster_linkedin_url": "https://www.linkedin.com/in/williamhgates",
    "reshared": false,
    "shareUrl": "https://www.linkedin.com/posts/williamhgates_i-cant-celebrate-our-50th-anniversary-without-activity-7315779816467656705-FVNt?utm_source=social_share_send&utm_medium=member_desktop_web&rcm=ACoAAFIu57oBnNdFncOWMPPDIHUfZAMoqRc3dMs",
    "shareUrn": "7315779815297421316",
    "text": "I can’t celebrate our 50th anniversary without mentioning Kay Nishi, whose partnership and friendship were critical to Microsoft’s expansion internationally—in Japan and beyond. Not only is he an amazing thinker (and one of the most under-appreciated leaders in the company’s history), he’s also more like me than anybody I’ve ever met.",
    "time": "8 hours ago • Visible to anyone on or off LinkedIn",
    "urn": "7315779816467656705"
  },
  "message": "ok"
}
```