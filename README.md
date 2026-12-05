# Social Media Engagement Analytics Dashboard

![Dashboard](Social%20Media%20Engagement%20Dashboard.jpeg)

An independent project analysing engagement across 5,000 social media posts using Python, Excel/Google Sheets and Looker Studio.

**Live dashboard:** https://datastudio.google.com/u/0/reporting/19dee44f-c48f-45e5-893d-862a377145e0/page/7PbEG

**Dataset:** https://www.kaggle.com/datasets/atharvasoundankar/viral-social-media-trends-and-engagement-analysis (appears to be synthetic: values are evenly spread, unlike real social media data; Jan 2022 to Dec 2023)

## What I wanted to find out
Which platforms, content types, regions, hashtags and posting patterns get the most engagement, and what would I change?

## Tools
Python (Pandas), Google Colab, Excel / Google Sheets (pivot tables), Looker Studio

## Method
1. **Checked the data.** 5,000 posts, 4 platforms (Instagram, YouTube, Twitter, TikTok), 6 content types, 10 hashtags, 8 regions. No missing values.
2. **Cleaned it.** 363 rows (7.3%) had engagement greater than views, which is impossible on real platforms (engagement rates reached 28,000%). I removed them, leaving 4,637 posts.
3. **Built the metrics.**
   - Engagement = likes + comments + shares
   - Engagement rate = engagement / views x 100
   - The dataset has no reach column, so I used views as a proxy for reach.
4. **Checked my work in two tools.** Average likes by content type matched between a Google Sheets pivot table and a Pandas groupby.
5. **Built the dashboard** in Looker Studio.

## Findings
- The average engagement rate was 18.2% (median 12.1%). The mean is higher than the median because a few posts with low views have high rates, so I used both.
- Day of week (median rate): Wednesday highest (12.8%), Sunday lowest (11.7%).
- Platform (average rate): Instagram 18.85%, YouTube 18.68%, Twitter 17.84%, TikTok 17.47%.
- Region: India highest (19.42%), Brazil lowest (16.72%).
- Hashtag: #Viral highest (18.95%), #Fitness lowest (16.64%).
- Content type: Live Stream highest (19.15%), Shorts lowest (17.53%).
- **The differences are small.** Groups differ by about 1 to 3 percentage points, while individual posts vary by about 17 points. These gaps could easily be random.

## What I would improve
1. **Test before changing anything.** Run A/B tests: the same post on Wednesday vs Sunday, the same creative on Instagram vs TikTok, and #Viral vs #Fitness with identical content.
2. **Track real reach.** Collect true reach, impressions, saves and link clicks instead of using views as a stand-in.
3. **Connect engagement to results.** Add conversion or sign-up data to see which content drives business outcomes, not just reactions.
4. **Repeat on real data.** This sample appears to be synthetic. I would run the same workflow on real account data and test for statistical significance before making decisions.

## Limitations
The data appears to be synthetic, so the findings describe this sample only and should not be treated as real-world benchmarks.

## Files
- `marketing_project.ipynb`: data cleaning and analysis
- `Social Media Engagement Dashboard.jpeg`: screenshot of the final dashboard
