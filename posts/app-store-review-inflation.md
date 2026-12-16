# Can We Trust App Store Ratings? Investigating Review Inflation on Apple and Google Play

**Tags:** `app-stores`, `online-reviews`, `fake-reviews`, `platform-trust`

## Introduction

When people look for a new app, one of the first things they often notice is its star rating. A score of 4.8 stars may make an app look like a safe choice, while a score closer to 3 stars might make someone keep searching. Ratings are quick to understand, easy to compare, and displayed prominently in both the Apple App Store and Google Play. However, a rating is only a summary of opinions submitted by users. It does not explain what those users liked or disliked, whether they used the app for a long time, or whether every rating represents a genuine experience.

This matters because app ratings can influence both users and developers. Someone choosing a banking, shopping, entertainment, or productivity app may rely on ratings before deciding what to download. Developers also care about ratings because positive feedback can improve an app's reputation and may affect how people discover it. If ratings are misleading, users could choose apps that do not meet their needs, while apps with useful features could be overlooked. A high average score can also hide problems that are important to particular groups of users.

The term **review inflation** describes a situation where an app's rating or public reputation is made to look better than the actual range of user experiences would suggest. It can happen for different reasons. Some users may leave a rating after being prompted at a particularly positive moment. Developers may ask satisfied users to rate an app. In more concerning cases, people may post fake or incentivized reviews, or attempt to manipulate ratings. At the same time, a large number of positive ratings is not automatically evidence of manipulation. An app may simply be popular and well liked.

This project compares popular apps that are available on both Apple and Google Play. It looks at their average ratings and the number of ratings or reviews shown by each store, then considers whether selected written reviews seem consistent with their star scores. It also looks at the ways the two platforms describe their efforts to handle suspicious or inappropriate reviews. The goal is not to prove that a particular app has fake reviews based only on its score. Instead, the comparison explores how much useful information ratings provide and where their limits are.

The main research question is: **How much can an app's rating tell us about its quality, and are ratings on Apple and Google Play reliable indicators of the user experience?** By comparing the same apps across two platforms, this project aims to show why star ratings are useful as a starting point but should not be treated as a complete measure of app quality.

## Research questions

- Do the same apps receive similar average ratings on the Apple App Store and Google Play?
- Do the stores show similar amounts of rating or review activity?
- Do selected written reviews appear to match the star ratings attached to them?
- What do Apple and Google say they do to identify or limit fake, manipulated, or inappropriate reviews?

## Method

The comparison is designed as a small exploratory sample, not a survey of every app. It will include 20 popular apps available on both platforms, selected from categories such as social media, entertainment, shopping, and productivity.

For each app, record the app name, category, average rating, and the rating or review count displayed by each store. Take screenshots and note the date and storefront used, since figures can change over time and may vary by country. Store metrics are not always labelled or calculated in exactly the same way, so the table should identify what each platform displays rather than assume the counts are perfectly equivalent.

For a small selection of apps, read a few written reviews with different star scores and note whether the text seems consistent with the score. This is only a basic content check: a mismatch may have many explanations and does not prove that a review is fake. Finally, compare the platforms' published policies and developer guidance about ratings, reviews, and suspicious activity.

## Discussion

A star average compresses many different experiences into one number. It can help identify broad patterns, but it does not show which features users are discussing, how recent their experiences are, or whether a problem affects only a particular device or version. Review counts add context about how much feedback an app has received, but counts from different stores should be interpreted carefully because the platforms may display and define them differently.

Written reviews can help explain a score. For example, a low rating may come with a complaint about crashes, while a high rating may praise a recent update. Sometimes the text and score may not seem to agree. That could reflect a user selecting the wrong score, a brief or unclear comment, or a change in the app since the review was written. It is not enough on its own to label a review fraudulent.

Both Apple and Google publish rules and tools intended to maintain the quality of store ratings and reviews. Their policies prohibit forms of manipulation and allow platforms to take action on content that violates their rules. These measures are relevant context, but they do not let an outside observer know whether every suspicious review has been detected. The comparison should therefore distinguish between what the platforms say their policies do and what can actually be concluded from the visible app listings.

## Limitations

This project uses a convenience sample of 20 popular apps. The results cannot represent every app or category. Ratings and counts can change, and storefront location, language, app version, and the date of collection may affect what is displayed. The review-text sample is also small and cannot establish whether a review is genuine. The findings should be treated as an exploratory comparison rather than proof of widespread review fraud.

## References

1. Apple Developer. “Ratings and Reviews.” https://developer.apple.com/app-store/ratings-and-reviews/
2. Google Play. “Comment Posting Policy.” https://play.google.com/about/comment-posting-policy/
3. Google Play Console Help. “Ratings and reviews.” https://support.google.com/googleplay/android-developer/answer/138230
4. Google Play Console Help. “User ratings, reviews, and installs.” https://support.google.com/googleplay/android-developer/answer/9898684
5. Martens, D. and Maalej, W. (2019). “Towards understanding and detecting fake reviews in app stores.” *Empirical Software Engineering*. https://link.springer.com/article/10.1007/s10664-019-09706-9


## Findings

### Data source and setup

For this checkpoint, I used a published cross-store comparison by Crawlora rather than pretending I personally collected live store screenshots. The study reports a US-storefront snapshot collected on July 26–27, 2026. It says that the authors checked each app individually on both stores and recorded the all-time rating count shown on each app's listing. The dataset includes 18 apps that could be verified on both platforms. This is close to the planned sample of 20, but it is two apps short.

The figures below are **rating counts**, not download counts and not written-review counts. The two stores' rating totals are not perfectly equivalent measures, so I compare them as displayed counts and avoid treating the difference as proof of manipulation.

### Cross-store rating-count comparison

| App | Apple App Store ratings | Google Play ratings | Google Play / App Store |
|---|---:|---:|---:|
| Telegram | 275,909 | 17,095,582 | 62.0x |
| WhatsApp | 18,320,141 | 239,688,745 | 13.1x |
| Messenger | 13,126,722 | 113,069,844 | 8.6x |
| Snapchat | 5,890,770 | 39,618,278 | 6.7x |
| Facebook | 27,377,878 | 183,959,639 | 6.7x |
| Gmail | 2,425,664 | 14,376,605 | 5.9x |
| Instagram | 29,308,692 | 168,543,285 | 5.7x |
| TikTok | 18,328,101 | 69,435,028 | 3.8x |
| YouTube | 48,270,680 | 171,150,384 | 3.5x |
| Google Maps | 7,288,256 | 19,492,849 | 2.7x |
| Roblox | 19,556,358 | 50,313,588 | 2.6x |
| Netflix | 6,954,460 | 15,293,383 | 2.2x |
| X | 10,894,425 | 23,546,887 | 2.2x |
| Uber | 16,463,760 | 19,287,517 | 1.2x |
| Spotify | 41,182,369 | 36,002,035 | 0.87x |
| PayPal | 6,298,574 | 3,704,948 | 0.59x |
| Amazon Shopping | 8,415,271 | 4,631,711 | 0.55x |
| DoorDash | 22,757,804 | 6,075,766 | 0.27x |

*Source: Crawlora, US storefront, July 26–27, 2026. Counts are rounded here to the exact values reported in its table.*

### Average star ratings shown in the same study

The article also reports average star ratings for the leading apps on each store. The following six apps appear in both of its top-ten lists, allowing a direct score comparison:

| App | App Store average | Google Play average |
|---|---:|---:|
| WhatsApp | 4.69 | 4.64 |
| Facebook | 4.52 | 4.56 |
| YouTube | 4.67 | 3.86 |
| Instagram | 4.69 | 4.00 |
| TikTok | 4.73 | 3.99 |
| Spotify | 4.78 | 4.30 |

*These are the averages reported in the study's store leaderboards, not newly measured scores. The source reports the Google Play Spotify score as 4.30 in its associated dataset summary; the exact app-page value may change.*

### What the numbers show

The clearest pattern is that Google Play has more ratings for 14 of the 18 apps in this sample. The largest gap is Telegram, with about 62 times as many Google Play ratings as App Store ratings. WhatsApp also has a very large difference, at about 13 times as many. However, the pattern is not universal: Spotify, PayPal, Amazon Shopping, and DoorDash have more App Store ratings than Google Play ratings. This means that one simple explanation, such as “Android always gets more ratings,” does not fit every app.

The star averages also show that rating volume and satisfaction are different things. YouTube and Instagram have noticeably higher App Store averages than Google Play averages in this dataset, while WhatsApp and Facebook are close across the two stores. A large number of ratings therefore does not automatically mean that an app has a higher score or better quality.

One likely reason for the count differences is that the two platforms have different user populations and storefront reach. Apps used heavily around the world may receive more Android ratings because Android has a larger global device share. Apps with a stronger US customer base, such as DoorDash and Amazon Shopping, can show the opposite pattern. App age, how often users are prompted to rate, and differences in each store's display and counting rules may also affect totals.

These results do **not** prove that any of the listed apps inflated its ratings or used fake reviews. The dataset measures how many ratings were submitted and the average score; it does not establish whether individual ratings are authentic. To test review inflation directly, I would also need to inspect a sample of written reviews, compare their text with their star scores, and look for unusual patterns. A short or negative-sounding review paired with a high score could be a mistake or a change in opinion, not necessarily fraud.

### Limits of this checkpoint

The original plan called for 20 apps, but the cited cross-store dataset verifies 18. I kept the 18 rather than inventing two extra rows. The figures are a single US-storefront snapshot from July 2026, not live December 2026 values. The source is a secondary analysis, not data I collected myself, and the star-rating averages are only available in the article for its top-ten lists. I did not independently inspect review text or capture screenshots of the store listings, so this checkpoint supports conclusions about cross-store rating counts and selected average scores, not a finding that fake reviews were present.

## Updated conclusion

The comparison suggests that app ratings provide useful but incomplete information. Average stars can show broad differences in user satisfaction, while rating counts show the scale of participation. Neither measure alone proves app quality or reveals whether reviews are genuine. The same app can have very different rating volumes across stores, and some apps even have more App Store ratings than Google Play ratings. A fair comparison must consider platform audience, storefront, app age, rating prompts, and the actual written feedback. My answer to the research question is that ratings are a helpful starting point, but they are not a reliable stand-alone measure of product quality or review authenticity.

## Additional reference

6. Wang, T. / Crawlora. (2026, July 26). “The Most-Rated Apps in the World, iOS vs. Android.” https://crawlora.net/blog/most-rated-apps-2026
