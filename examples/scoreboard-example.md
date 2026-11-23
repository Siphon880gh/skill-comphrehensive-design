# Example scoreboard (fictional, not a real audit)

Scenario: checkout redesign with no animation or 3D in scope. Baseline and final visuals reviewed; accessibility partly checked after redesign. Other applicable areas lack evidence. Scores below are illustrative.

| Metric | Before | After |
|---|---:|---:|
| Observed overall (provisional) | 48.3/100 | 71.6/100 |
| Coverage | 46.8% | 54.3% |
| Comparable score (same dimensions only) | 48.3/100 | 75.0/100 |

Comparable improvement: +26.7 percentage points, common coverage 46.8%. Accessibility newly scored after keyboard review; excluded from delta. Release status: blocked (P1 focus issue; other required checks unavailable). The final observed score may use a different denominator; do not subtract it directly from the baseline.

| Dimension | Weight | Before | After | Illustrative evidence / improvement |
|---|---:|---|---|---|
| Product and audience fit | 6 | U | U | Insufficient evidence |
| Information architecture | 7 | 2 | 3 | Order summary precedes payment |
| UI patterns and components | 5 | U | U | Insufficient evidence |
| Layout and composition | 8 | 1 | 3 | Aligned fields and grouped totals |
| Aesthetics and creative direction | 7 | 2 | 3 | Consistent visual style |
| Typography | 5 | 2 | 3 | Readable type hierarchy |
| Color and visual contrast | 5 | 2 | 3 | Restrained action colors; visual review only |
| UX writing and content | 5 | 3 | 3 | Clear action labels retained |
| Usability and cognitive load | 7 | 2 | 3 | Reduced competing actions |
| Interaction and state feedback | 5 | U | U | Insufficient evidence |
| Flow and recovery | 5 | U | U | Insufficient evidence |
| Motion and easing | 3 | N/A | N/A | No animation requested |
| 3D and immersive experience | 3 | N/A | N/A | No 3D requested |
| Accessibility | 7 | U | 2 | Keyboard review reveals remaining focus issue (P1) |
| Responsive and adaptive design | 5 | U | U | Insufficient evidence |
| Performance | 5 | U | U | Insufficient evidence |
| Design system and theming | 4 | U | U | Insufficient evidence |
| Implementation integrity | 3 | U | U | Insufficient evidence |
| Trust, ethics and inclusivity | 3 | U | U | Insufficient evidence |
| Detail and finish | 2 | U | U | Insufficient evidence |

Illustrative open issue: P1 focus indication insufficient on payment control. Fix and retest before release; report blocked rather than relying on the average. No claim about live checkout, user testing or performance.
