Project: youtube-trading-credibility. Source: internal result, 2027-01-01.
Evidence type: measured on stored bars, all 201 done specs rerun. Not a creator claim.

# Profitability guard on random-control percentiles

A random-entry percentile answers one question: did the entry timing beat random
dates? It says nothing about whether the rule made money. A rule can lose money
after costs and still sit in the 90th percentile, because the random runs lose
more than the rule does.

Before the guard, on the stored spec set:

- At 5 bp per side, 117 of 201 done specs lost money after costs (total return
  at or below 0). Of those, 57 scored at or above the 50th percentile, 27 at or
  above the 80th, and 18 at or above the 90th. The legacy control gave the same
  pattern: 54 / 21 / 11.
- At 2 bp per side, 101 specs lost money. Losing specs at those thresholds were
  43 / 19 / 13 on the matched control and 42 / 16 / 9 on the legacy control.

So 9 percent of all done specs at 5 bp were both unprofitable and in the top
decile of a random control.

## The rule added

When the real total return after costs is at or below 0, cap the percentile at
0. Keep the old number in `raw_percentile`, and record
`profitability_guard = {rule, triggered, applied}`. Apply it to every
total-return control distribution and run it separately at each cost level. The
guard uses only the realised result and the random returns already computed, so
it adds no look-ahead. No seed, draw count, trade, cost, threshold, cap or
sizing input changed.

## Effect

Every losing spec dropped to a 0th percentile in both controls. The count of
specs above each threshold among all 201 done specs fell:

- 5 bp, matched control: 136 / 92 / 76 became 79 / 70 / 56 at 50 / 80 / 90.
- 2 bp, matched control: 137 / 94 / 77 became 95 / 80 / 62.

Profitable specs kept their percentile. Channel bands did not move in this run,
but the tail of the distribution changed, and the top decile no longer holds
rules that lose money.

Lesson: a percentile of a return distribution ranks whatever it is given,
including losses. A scoring system needs a separate test for "did it make
money", and the cheapest honest one is to zero the rank when the answer is no.
