# 📊 Social Media Analytics - MYSQL

Analyzing an Instagram-style relational database to uncover user behavior, engagement patterns, and influencer opportunities : using MySQL.

Built as part of the Data Analytics, Engineering & Science program at Newton School.

---

# 🧩 Problem Statement :-

> How can we analyze user activity, engagement, and content data from a social media platform to derive actionable business insights?

- Answers 23 business questions (13 objective + 10 subjective)
- Covers activity distribution, engagement ranking, hashtag performance, influencer identification, and campaign strategy
- Uses only SQL queries against a 7-table relational schema

---

# 🗄️ Dataset :-

- Normalized, Instagram-style schema with 7 tables: `users`, `photos`, `likes`, `comments`, `follows`, `tags`, `photo_tags`

| Metric | Value |
|---|---|
| Users | 100 |
| Photos posted | 257 |
| Likes | 8,782 |
| Comments | 7,488 |
| Follow relationships | 7,623 |
| Avg. tags per post | 1.95 |
| Duplicate / NULL records found | 0 |

- Every table was checked for duplicates and missing values before analysis
- None were found, confirming a clean, referentially consistent dataset

---

# 🛠️ Tools & Techniques :-

**Tool**
- MySQL

**Techniques**
- CTEs (Common Table Expressions)
- Window Functions (RANK() OVER())
- Multi-table Joins
- Self-Joins
- Aggregations
- Subqueries
- COALESCE for null handling

---

# 🔍 Analysis Covered :-

- **Data Quality Checks** - duplicate and NULL validation across all 7 tables
- **User Activity Distribution** - posts, likes, and comments per user, including fully inactive users
- **Engagement Ranking** - total and average engagement score per user via CTEs + RANK() OVER()
- **Follower/Following Analysis** - top users by followers, plus a follow-back check via self-join
- **Tag & Hashtag Analytics** - average tags per post, highest-engagement hashtags
- **User Segmentation** - Power Users, Influencer Tier, Casual Users, Inactive Users
- **Strategic Recommendations** - influencer outreach, re-engagement campaigns, hashtag-led ad strategy

---

# 💡 Key Insights :-

| # | Insight |
|---|---|
| 1 | **26 of 100 users (26%) have never posted, and 13 are fully inactive** (no posts, likes or comments) - the single largest opportunity for re-engagement campaigns |
| 2 | **Average engagement per post beats raw totals as an influencer signal** - Eveline95 has the highest total score (749), but Donald.Fritsch leads the top 7 influencers per post (65.33 avg) |
| 3 | **Follower count alone cannot pick influencers** - all 100 users have 76 or 77 followers, so the top 7 were ranked by followers and then average engagement per post |
| 4 | **#delicious is the top-performing hashtag** - 65.27 engagement rate across 15 posts; food/lifestyle content drives the most interaction |
| 5 | **Engagement is heavily skewed** - 13 users made 257 comments each (about 3.4× the average), while 23 users gave zero likes at all |

---

# 📈 Business Recommendations :-

| Strategy | Action |
|---|---|
| **Influencer Campaign** | Target the top 7 users (77 followers each, avg engagement/post of 62 or more) for sponsored posts and ambassador deals |
| **Re-engagement** | Push personalized incentives to the 26 zero-post users to drive their first post |
| **Hashtag-led Ads** | Anchor food/lifestyle campaigns on #delicious (65.27 engagement rate) and A/B test creatives per hashtag |

---

## 📎 Project Files :-

| File | Description |
|---|---|
| [SQL project1](https://github.com/saikvss003/Social-Media-Analysis/blob/main/SQL%20project1.sql) | All SQL queries (data quality, engagement, ranking, segmentation) |
| [SQL Project](https://github.com/saikvss003/Social-Media-Analysis/blob/main/SQL_Project_Final.pptx) | Presentation deck with charts and findings |
| [word sql final](https://github.com/saikvss003/Social-Media-Analysis/blob/main/word_sql_final.docx) | Full written report - question, query, and answer for all 23 questions |

---

# 🙌 Reflection :-

This project pushed me beyond basic querying into multi-step CTEs, window functions, and self-joins and, more importantly, into translating raw engagement numbers into a usable business strategy (influencer targeting, segmentation, re-engagement).
