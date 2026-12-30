---
name: growth-autopsy
description: "Use when a team wants to explain a shift in signups, purchases or another conversion metric from two periods of grouped totals, or locate a leak between funnel steps."
---

# Growth Autopsy

Start with the business question. Which event counts as success, who could complete it, and how long did each cohort have to do so? Work from anonymous totals supplied in the conversation. Do not request customer records or change a live system.

## Check whether the comparison is fair

Ask for one row per group with eligible users and successful users for each period. Verify that every user belongs to exactly one group per period. Check that the tracking rule, cohort age and inclusion criteria agree. Reject negative counts, successes above the eligible count and duplicate rows. Distinguish an observed zero from an unknown value.

## Explain a rate change

For each period divide total successes by total eligible users. Never average group rates equally unless the groups have equal size. If the user supplies shares and rates instead, require the shares to sum to 100% in each period, allowing only for stated rounding.

Build a three-column comparison using fractions throughout.

| Column | Calculation |
| --- | --- |
| A · Earlier result | Sum of earlier shares times earlier rates |
| B · Earlier audience at today's rates | Sum of earlier shares times current rates |
| C · Current result | Sum of current shares times current rates |

Report 100 × (B − A) as the rate contribution and 100 × (C − B) as the audience contribution, both in percentage points. Check their sum against 100 × (C − A) before rounding. This order assigns the interaction to the audience contribution. If a group is missing or has no eligible users in either period, give only supported totals and identify what would be needed for a full split.

For example, suppose a store receives 100 visits in each week. The two groups go from 60 and 40 visits to 30 and 70. Their purchase rates change from 10% and 5% to 20% and 10%. A is 8%, B is 16% and C is 13%. Higher group rates add 8 points. The shift in visitors costs 3 points. The net gain is 5 points.

## Locate a funnel leak

If step counts are available, first verify that the same people move through successive steps in order. For each transition give the number who left and the fraction who advanced. Mark a rate undefined when nobody entered. Flag increases for investigation before treating them as negative losses.

Finish with one supported observation, one alternative explanation and one check that would distinguish them. Keep causal claims out of a descriptive comparison.

<!-- SPDX-License-Identifier: MPL-2.0
This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, You can obtain one at https://mozilla.org/MPL/2.0/.
-->
