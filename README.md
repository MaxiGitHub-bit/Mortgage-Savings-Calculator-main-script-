```markdown
# Mortgage Savings Simulator

A deterministic Python simulator for modelling how long it takes to accumulate a house deposit under different savings and salary scenarios, and for solving the inverse problem: given a fixed  deadline, what savings rate is required?

Built as a numeric-methods exercise. The interesting part is Part C, which uses bisection search rather than brute-force iteration to find the optimal rate.

## What is does

The notebook implements three scenarios over a shared set of financial constants.

**Part A: fixed salary.** Simulates month by month savings accumulation against a percentage deposit target, with monthly investment return applied to the running balance. Returns the number of months to reach the target.

**Part B: semi-annual raise.** Extends Part A so that salary increases by a set percentage every six months, which changes the monthly contribution over time and materially shortens the horizon.

## Methods notes

Part C is the substantive piece. A linear scan over savings rates is 0(n) in the resolution you want; bisection coverages in 0(log n) because the relationship between savings rate and months-to-target is monotonic. The feasibility check matters because bisection is undefined when the target is unreachable even at a 100% savings rate and without it the search does not terminate usefully.

All monetary logic is deterministic. There is no stochastic return modelling, no inflation adjustment and no tax treatment, so the outputs are scenarios projections rather than financial forecasts.

## Running it

Requires Python 3 and Jupyter. No third-party dependencies.

```
jupyter notebook mortgage_saver.ipynb
```

Run all cells and use the menu at the bottom to select Part A, B or C. Each part prompts for its own inputs: annual salary, portion of salary saved, total property cost and for Part B the semi-annual raise rate.

## Notes

An earlier development version of this project lives in a separate archived repository. This repo holds the complete implementation.

## Licence

MIT
```

