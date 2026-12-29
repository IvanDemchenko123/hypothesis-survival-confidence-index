Hypothesis Survival & Confidence Index (HSCI): A Formula to Estimate the Credence of Open Mathematical Conjectures
In mathematics, unproven conjectures are usually treated as strictly binary: either proven or unproven. In reality, mathematicians have vastly different levels of confidence in them—ranging from near-certainty for the Riemann Hypothesis to cautious skepticism for the Collatz Conjecture, or historical conjectures that eventually collapsed.
I developed a heuristic Bayesian-style formula—the Hypothesis Survival & Confidence Index (HSCI)—that calculates the probability that a conjecture is true based on its analytical foundation, historical survival (the Lindy effect), intellectual scrutiny, computational verification depth, and the modern acceleration from supercomputers and AI theorem provers.
Here is what the formula outputs for famous conjectures (evaluated up to 2026) compared to the actual consensus among mathematicians, without manual tuning:
• Dickson's Conjecture (1904): 99.998% (vs. ~99.99% mathematician consensus — widely accepted)
• Twin Prime Conjecture (1849): 99.97% (vs. ~99.99% expert consensus — bounded gaps already proven)
• Binary Goldbach Conjecture (1742): 99.97% (vs. ~99.99% expert consensus)
• Riemann Hypothesis (1859): 99.96% (vs. ~99.99% expert consensus)
• abc Conjecture (1985): 95.47% (vs. ~85–95% expert consensus)
• Collatz Conjecture (1937): 94.59% (vs. ~90–95% expert consensus — cautiously optimistic after Terence Tao's 2019 result)
• Fermat's Last Theorem (evaluated right before its 1994 proof): 93.51% (vs. ~95–99% consensus right before Wiles' proof)
• P vs NP (1971): 86.76% (vs. ~95% expert consensus)
• Brocard's Problem (1876): 85.39% (vs. ~80–90% expert consensus)
• Mertens Conjecture (evaluated in 1985 right before it was disproven): 57.42% (vs. ~75–85% before collapse — disproven in 1985)
• Pólya Conjecture (evaluated in 1958 right before it was disproven): 52.09% (vs. ~70–80% before collapse — disproven in 1958)
Notice how the formula closely tracks real-world mathematical intuition, while naturally flagging fragile conjectures like Mertens and Pólya (giving them roughly coin-flip odds right before counterexamples were found).
The Formula:
P = 100% * (1 - (1 - P0) * exp(-alpha * C * SUM( (T(y) * K(y) * I(y)) / H(y) )))
(where SUM runs across every year y from the conjecture's creation year to the evaluation year)
Parameters and Definitions:
P0 (from 0 to 1) — Prior Analytical Weight: The baseline probability before historical testing. Use 0.10 for a pure guess with no theoretical backing; 0.50 for an empirical pattern observed on small numbers without a known density law (like Collatz or Mertens); 0.85 for strong analytic backing from established distribution laws (like Twin Primes, Riemann, or Dickson).
alpha = 0.00018 — Calibration Constant: Scales the cumulative historical weight.
C — Computational Verification Multiplier: C = 1 + 0.2 * log10(N), where N is the upper bound verified by computers (if brute-force checking is not applicable, C = 1).
T(y) = 1.025^(y - 1900) — Epoch Weight: Reflects the exponential growth of global mathematical and computing power over time.
K(y) (from 1 to 10) — Scrutiny / Popularity Index: How actively the mathematical community attacked the problem in year y (1 = niche problem, 10 = top-tier global problem).
I(y) — AI & Automated Reasoning Boost: Accounts for modern AI-assisted proof search and formal verification (1.0 before 2023; 1.2 in 2023; 1.5 in 2024; 2.0 in 2025; 3.5 in 2026; 6.0 in 2027; 10.0 in 2028).
H(y) (1, 2, or 3) — Unpredictability / Chaos Factor:
H = 1 when governed by well-understood asymptotic distribution laws (such as prime density).
H = 2 for partially tamed chaos (e.g., major "almost all" theorems proven, like Tao's 2019 result on Collatz, or mixed additive/multiplicative structures like the abc conjecture).
H = 3 for wild iterative or oscillating chaos where a single hidden counterexample at astronomical height could break the conjecture (e.g., Collatz before 2019, or the Mertens Conjecture).
I would love to hear your thoughts: how would you refine the balance between analytical priors (P0), computational depth (C), and the chaos factor H(y)?
Author: Ivan Demchenko
Note: The model, formula, and parameters are my own work; I used AI to help translate the text into English.