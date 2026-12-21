# The 12 business questions

Basis: cleaned delivered orders, night = 00:00-04:00 IST, since launch = 28 Sep 2026. See zippto_night_owl.ipynb for the code behind every number.

| # | Question | Answer | Why |
|---|---|---|---|
| 1 | Delivered orders after cleaning | 316,981 | Cleaning removed duplicates, test orders and city spellings first, so every later number sits on the same base. |
| 2 | Net GMV by city since launch | Bengaluru 3,21,19,889 > Mumbai 2,91,61,025 > Gurugram 1,70,13,914 > Hyderabad 1,68,12,981 | Bengaluru carries the most value and Hyderabad the least, on similar order counts, so city mix drives revenue. |
| 3 | Night share since launch | 16.89% | Night is a small slice of volume, which is why the loss hides inside a healthy overall margin. |
| 4 | AOV night vs day | Night 475.08, Day 575.30 | Night baskets are about Rs 100 smaller, so they carry less gross margin to pay the same fixed costs. |
| 5 | On-time % night vs day | Night 80.31%, Day 66.58% | Night delivery is more reliable, so the loss is a cost problem, not a service failure. |
| 6 | Contribution margin per order | Night -21.52, Day 97.17 | Rider cost is Rs 58 at night against Rs 34 in the day, and Rs 2,300 per store-night spreads over far fewer orders. |
| 7 | Most negative city at night | Hyderabad -52.14 (Gurugram -50.65, Mumbai -9.41, Bengaluru -1.77) | The loss is concentrated in two cities, so the fix can be surgical instead of shutting night down. |
| 8 | Night repeat rate | 85.72% of 8,968 night customers | Night customers do come back, so this is a unit economics problem rather than a demand problem. |
| 9 | Refund rate night vs day | Night 3.71%, Day 1.66% | Night refunds run at more than twice the day rate, which adds cost on top of the margin loss. |
| 10 | Duplicate rows removed | 3,702 | 1,133 rows were identical in every column; the rest were the same order written once by each source system. |
| 11 | Raw rows stamped UTC | 102,224 | Only legacy_pos rows are UTC and need +5:30; app rows are already IST, and getting this wrong flips the night numbers. |
| 12 | Night orders per assigned user | Control 0.650, Free delivery 0.747, lift 14.92% | Free delivery bought 14.92% more night orders per user and made each of those orders lose more money. |
