# Practice cases

Synthetic inputs. Use only material cleared for the intended audience.

## [growth-autopsy](skills/growth-autopsy/SKILL.md)

> Segment rates stay at 20% and 5%. The first segment falls from 80% to 40% of traffic. Diagnose the drop.

Overall conversion moves from 17% to 11%, a six-point mix effect with zero within effect.

**Change one condition** — The second segment was not measured before. Flag the missing baseline and withhold the full attribution.

## [budget-surgeon](skills/budget-surgeon/SKILL.md)

> Cap 100, mandatory spend 60, optional blocks cost 20 each with net gains 8 and minus 3. Allocate.

Spend 80 and leave 20 unused where underspending is allowed.

**Change one condition** — The contractual floor is 110. Report infeasibility and a gap of 10.

## [retention-lab](skills/retention-lab/SKILL.md)

> 80 of 100 customers have completed day 30 and 24 of those returned on that day. Calculate D30.

24/80 gives 30% among mature users, with 20 pending.

**Change one condition** — Return counts include immature customers. Request mature-only counts before reporting the rate.

## [offer-or-noise](skills/offer-or-noise/SKILL.md)

> Random arms of 100 each yield 15 versus 10 sales. Margin £8 before rewards, all 15 treated sales get £4. Is it profitable?

Estimated incremental margin £40 less £60 incentives gives a £20 loss before other costs. Avoid scaling on this estimate.

**Change one condition** — Control conversions are zero. Report absolute lift and leave relative lift undefined.

## [launch-commander](skills/launch-commander/SKILL.md)

> Two independent three-hour tasks share one operator with four hours left. Can both ship?

No, six operator-hours are needed and the shortfall is two hours.

**Change one condition** — A second trained operator is approved. Parallel work fits if no other gates or handoffs exceed the remaining hour.

## [vendor-negotiator](skills/vendor-negotiator/SKILL.md)

> Quote A is £900 plus £150 delivery. B is £1,000 delivered. Compare identical scopes.

B is £50 cheaper on delivered cost. This is a quote comparison only.

**Change one condition** — B excludes required installation. Obtain the installation price before ranking.

> [!TIP]
> **Need to repeat this with your own data?**  
> Separate traffic mix from conversion changes by segment  
> **[View Growth Autopsy Pro · $19.99](https://www.agensi.io/skills/growth-autopsy-pro?utm_source=gh_growthautopsy_example_end)**
