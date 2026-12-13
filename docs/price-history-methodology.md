# Price history methodology

This example illustrates how to interpret observations, using fictional data.

| Date (UTC) | Price | Availability |
| --- | --- | --- |
| 2026-01-01 | 100 RON | In stock |
| 2026-01-02 | Unknown | Not observed |
| 2026-01-03 | 90 RON | In stock |
| 2026-01-04 | Unknown | Out of stock |

The observed decrease between the first and third rows is `(100 - 90) / 100 = 10%`. The second row does not establish a price; the fourth does not establish a zero-price offer. A legally defined promotional discount may require a different reference price. A shopper should also consider delivery charges and the exact product variant.

Recommended checks: keep currency explicit, label the observation period, use consistent product identity, distinguish unavailable from unobserved, and avoid interpolation presented as fact.

Explore public comparison pages at [PlinGO](https://plingo.ro/). No production data is included in this document.