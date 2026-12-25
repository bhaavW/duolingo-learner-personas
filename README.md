# Duolingo Learner Personas with Clustering

Grouping 6,000 learners by how they used the app over 90 days, so each group can get a more relevant nudge.

**Author:** Bhargav Wariyal ([bhargav17](https://github.com/bhargav17))

## Data preparation

- **Bot-like accounts (56):** more than 30 lessons a day, with under 60 seconds per lesson (or no session length). Set aside as cluster 5.
- **Implausible session lengths (67):** over 180 minutes per session or 8 hours a day. Treated as missing.
- **Missing session lengths:** filled with the median.
- **Skewed columns:** `log1p` applied to sessions per week, session length, longest streak, lessons completed and days since last active.
- **Scaling:** all features standardised, so no column dominates the distance.
- **Left out:** XP (overlaps with lessons completed), and country, platform, subscription and notifications (not used to form groups).
- **Dropped after testing:** `courses_active`. Removing it raised the k-means silhouette from 0.203 to 0.230.

The cut-offs are judgement calls.

## Choosing k

I tested k from 2 to 10 (with `courses_active` still included). k = 5 had a clear slowing in the inertia curve and a local silhouette peak (0.203). k = 2 scored higher but was too broad to act on.

## Comparing methods (5 groups, final features)

| Method | Agreement with k-means (ARI) | Silhouette |
|---|---|---|
| k-means | n/a | 0.230 |
| Ward hierarchical | 0.847 | 0.220 |
| Gaussian mixture, tied covariance | 0.914 | 0.231 |
| Gaussian mixture, diagonal covariance | 0.501 | 0.145 |

A full-covariance Gaussian mixture, tested with `courses_active` included, did not work (ARI 0.052, silhouette -0.017).

## Personas

Values are medians.

| Cluster | Persona | Learners | Typical behaviour |
|---|---|---|---|
| 0 | Lapsed Crammers | 872 | 30 days since last active, 87% new content, 33-minute sessions |
| 1 | Morning Streak Keepers | 1,649 | 200-day longest streak, 26 of 30 days active, 63% morning sessions |
| 2 | Casual Dabblers | 1,615 | 5 active days a month, 5-minute sessions, 18 lessons in 90 days |
| 3 | League Competitors | 861 | 10 of 13 leaderboard weeks, 13.9 sessions a week, 659 lessons |
| 4 | Weekend Bingers | 947 | 82% weekend sessions, 41-minute sessions |
| 5 | Bot-like (set aside) | 56 | Implausibly fast lesson completion |

![How each cluster differs from average](cluster_heatmap.png)

## Recommendations

Each action should be A/B tested against a control group.

| Persona | Product action | Metric |
|---|---|---|
| Lapsed Crammers | Win-back message with a short review lesson | Return within 7 days |
| Morning Streak Keepers | Morning reminder and streak freeze offer | Streak retention after 30 days |
| Casual Dabblers | One-tap 3-minute lesson reminder | Active days in 30 |
| League Competitors | Alert when about to drop in rank | Sessions per week |
| Weekend Bingers | Friday evening reminder with a weekend goal | Share active at the weekend |

## Limitations

- Silhouette is about 0.23, so the groups overlap.
- Persona names are interpretations. The data shows what learners did, not why.

## Files

- Notebook (`.ipynb`): full analysis
- `clusters.csv`: `learner_id` and `cluster` for all 6,000 learners
- `cluster_heatmap.png`: cluster profile chart
