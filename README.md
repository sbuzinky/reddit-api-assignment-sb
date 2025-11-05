# Reddit API – Cognitive Science (HOT + Keyword Search)

Collects Reddit posts from `r/psychology`, `r/neuroscience`, and `r/CognitiveScience`
plus keyword searches (“working memory”, “cognitive bias”, “neuroplasticity”), and writes `reddit_data.csv`.

## How to run
1. Create `.env` with:
   REDDIT_CLIENT_ID=...
   REDDIT_CLIENT_SECRET=...
   REDDIT_USER_AGENT=msba212/1.0 by u/YourUsername
   (A placeholder template is provided as `reddit.env`.)

2. Install deps:
   pip install -r requirements.txt

3. Run:
   python reddit_code.py

## Output columns
title, score, upvote_ratio, num_comments, author, subreddit, url, permalink,
created_utc, is_self, selftext, flair, domain, search_query
