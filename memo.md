# Night delivery at Zippto: keep it, fix it, or close it?

**To:** CFO · **From:** Akshita Nayak · **Period:** 28 Sep - 22 Nov 2026 (8 weeks since launch)
**Basis:** 316,981 cleaned delivered orders, of which 173,726 since launch. Night = 00:00-04:00 IST.

## Recommendation
Close night service at the eight night-enabled stores in Hyderabad and Gurugram, keep it running in Bengaluru and Mumbai, and revisit the night fee in the two cities we keep.

## What the data says
1. Night loses Rs 21.52 per order while the rest of the day makes Rs 97.17. 29,343 night orders, 16.89% of orders since launch, produced -Rs 6,31,513 of contribution margin.
2. It is not only the free-delivery subsidy. Customers who paid the Rs 25 night fee still lost Rs 8.31 per order; the free-delivery group lost Rs 32.91. Free delivery bought 14.92% more night orders per user and made each of them worse.
3. The loss is concentrated: Hyderabad -Rs 52.14 and Gurugram -Rs 50.65 per night order, against Mumbai -Rs 9.41 and Bengaluru -Rs 1.77. Those two cities hold 10,300 night orders and -Rs 5,29,276, which is 84% of the total night loss.
4. It is not a novelty problem. Night margin per order has sat between -Rs 19 and -Rs 24 in every week since launch.

## What acting costs
Closing night service at the 8 night-enabled stores in Hyderabad and Gurugram removes 448 store-nights at Rs 2,300, which is Rs 10.30 lakh of night store cost over 8 weeks. Those orders would have contributed Rs 5.01 lakh before the store cost. Net effect: about Rs 5.29 lakh saved over eight weeks, roughly Rs 66,000 a week, with no change to the day business.

## Risk
The real risk is night customers churning. The data shows no halo effect: night customers place 3.98 day orders each against 3.97 for everyone else, so the day business should not move. Eight weeks is a short window, so the risk is small but not zero.

## What would change the recommendation
If Hyderabad and Gurugram night margin turned positive after a higher night fee or a shorter night window, keep them open.

## How the numbers were built
Night = 00:00-04:00 IST; app rows are already IST, legacy_pos rows are UTC shifted +5:30. Contribution margin = 22% of (GMV - discount) + delivery fee - Rs 7 packaging - rider cost for that hour (Rs 58 at 00:00-04:00) - share of Rs 2,300 per store-night (16 stores x 56 nights = 896 store-nights, all with at least one order). Cleaning: 13 city spellings to 4, 3,702 duplicate rows removed, 917 test orders removed, refunds kept as separate negative rows.
