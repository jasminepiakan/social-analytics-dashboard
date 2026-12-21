# Social Analytics Dashboard

A dashboard concept for turning social media results into clear, useful decisions. It brings reach, engagement, audience growth, content performance and conversions into one weekly view.

> Part of the Piakan portfolio. This repository documents the concept, metric definitions and reporting workflow. The brand, posts and figures below are fictional sample data.

## Purpose

Social reports often contain plenty of numbers but very little explanation. This dashboard is designed to answer:

- Which content earned attention, saves, shares and clicks?
- Which platform is growing, and which needs a different approach?
- Did social activity lead to website visits, sign-ups or sales?
- What should be repeated, improved or stopped next week?

## Dashboard sections

### 1. Overview

Headline cards for the selected period, each compared with the previous equivalent period:

- Reach
- Impressions
- Engagement rate
- Follower growth
- Link clicks
- Conversions

### 2. Platform comparison

A table comparing each platform using the same definitions, so performance is not judged by follower count alone.

### 3. Content performance

Top and bottom posts ranked by a chosen outcome — for example saves for educational content, shares for community content, or clicks for campaign content.

### 4. Audience and timing

Follower change, audience location where available, and the posting times associated with stronger results. Timing should be treated as a pattern to test, not proof of cause.

### 5. Campaign tracking

Campaign name, posts, spend where applicable, link clicks, conversions and cost per result. Tracking links should use consistent UTM parameters.

### 6. Insights and next actions

A short written summary with no more than three findings and three actions. Every action should have an owner and a review date.

## Metric definitions

| Metric | Definition used in this concept |
| --- | --- |
| Reach | Unique accounts that saw the content |
| Impressions | Total times content was displayed, including repeat views |
| Engagement | Likes, comments, shares and saves combined |
| Engagement rate | Engagement divided by reach, shown as a percentage |
| Click-through rate | Link clicks divided by impressions, shown as a percentage |
| Conversion rate | Conversions divided by link clicks, shown as a percentage |
| Follower growth rate | Net new followers divided by followers at the start of the period |

Platform definitions can differ. Record the source and definition whenever a platform changes how it reports a metric.

## Fictional sample week

**Fictional brand:** Northwind Ceramics  
**Period:** One sample week  
**Goal:** Increase workshop bookings

| Platform | Reach | Engagement rate | Link clicks | Bookings |
| --- | ---: | ---: | ---: | ---: |
| Instagram | 48,200 | 6.4% | 1,180 | 74 |
| TikTok | 96,500 | 4.1% | 640 | 31 |
| Pinterest | 21,700 | 3.8% | 890 | 52 |

### Example interpretation

- TikTok produced the widest reach, but Pinterest generated more bookings per click.
- A fictional “three glazing mistakes” carousel earned the most saves, suggesting demand for practical education.
- Workshop availability posts performed best when published with a clear date, location and booking deadline.

### Example next actions

1. Turn the fictional glazing carousel into a short demonstration video.
2. Create two Pinterest boards around beginner workshop projects.
3. Test one TikTok post that shows the finished piece in the first three seconds.

These are illustrative findings from fictional data, not results for a real brand.

## Suggested data structure

Each post can be stored as one row with fields such as:

```text
date, platform, post_id, campaign, format, topic, reach, impressions,
likes, comments, shares, saves, link_clicks, conversions, spend
```

Keeping one row per post makes it easier to compare formats and topics over time.

## Weekly reporting workflow

1. Export or record the previous week's platform data.
2. Check for missing posts, duplicated rows and unusual spikes.
3. Compare results with the previous week and with a four-week average.
4. Identify the strongest and weakest posts by the campaign goal.
5. Write three findings in plain language.
6. Agree three next actions, owners and review dates.
7. Save the report so definitions and decisions remain traceable.

## Design principles

- Put the decision-making metrics first.
- Show the comparison period beside every change.
- Use plain labels instead of platform jargon.
- Avoid ranking posts by likes alone.
- Make charts readable without relying only on colour.
- Keep fictional or sample data clearly labelled.

## Possible future development

- CSV import with validation
- Filters by platform, campaign, format and topic
- Four-week and year-on-year comparisons
- Exportable one-page weekly summary
- Alerts for missing data or unusually large changes
