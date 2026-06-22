# 📊 Probability and Statistics — Complete Notes

### Playlist: Statistics and Probability by Dr. Gajendra Purohit (GP Sir)
### Covers: GATE, IIT-JAM, CSIR NET, B.Sc., M.Sc.

---

## Table of Contents

1. [Basics of Probability (Lectures 1–5)](#part-1-basics-of-probability)
2. [Random Variables & Expectations (Lectures 6–11)](#part-2-random-variables--expectations)
3. [Discrete Distributions (Lectures 12–17)](#part-3-discrete-distributions)
4. [Continuous Distributions (Lectures 18–23)](#part-4-continuous-distributions)
5. [Bivariate Distributions & Correlation (Lectures 24–34)](#part-5-bivariate-distributions--correlation)
6. [Special Continuous Distributions (Lectures 35–42)](#part-6-special-continuous-distributions)
7. [Chi-Square Distribution & Tests (Lectures 43–49)](#part-7-chi-square-distribution--tests)
8. [T-Distribution & t-Tests (Lectures 50–55)](#part-8-t-distribution--t-tests)
9. [F-Distribution & Fisher's Z (Lectures 56–61)](#part-9-f-distribution--fishers-z)
10. [Large Sample Tests & ANOVA (Lectures 62–67)](#part-10-large-sample-tests--anova)

---

# Part 1: Basics of Probability

## Lecture 1 — Overview, Sample Space & Types of Events
[🎥 Video](https://www.youtube.com/watch?v=qNGDD_Rh8ps)

### 1.1 Random Experiment
A **random experiment** is an experiment whose outcome cannot be predicted with certainty beforehand.

**Examples:**
- Tossing a coin → outcome is Head (H) or Tail (T)
- Rolling a die → outcome is 1, 2, 3, 4, 5, or 6
- Drawing a card from a deck

**Properties of a Random Experiment:**
1. All possible outcomes are known in advance
2. The exact outcome cannot be predicted before the experiment
3. The experiment can be repeated under identical conditions

### 1.2 Sample Space (S)
The **sample space** is the set of all possible outcomes of a random experiment.

| Experiment | Sample Space |
|---|---|
| Tossing a coin | S = {H, T} |
| Tossing two coins | S = {HH, HT, TH, TT} |
| Rolling a die | S = {1, 2, 3, 4, 5, 6} |
| Rolling two dice | S = {(1,1), (1,2), ..., (6,6)}, \|S\| = 36 |
| Tossing a coin 3 times | S = {HHH, HHT, HTH, THH, HTT, THT, TTH, TTT}, \|S\| = 8 |

**Formula:** For n coins tossed, |S| = 2ⁿ. For n dice rolled, |S| = 6ⁿ.

### 1.3 Event
An **event** is a subset of the sample space.

### 1.4 Types of Events

| Type | Definition | Example (Die Roll) |
|---|---|---|
| **Simple/Elementary Event** | An event containing exactly one outcome | {3} |
| **Compound Event** | An event containing more than one outcome | {2, 4, 6} (even numbers) |
| **Sure/Certain Event** | The entire sample space S | {1, 2, 3, 4, 5, 6} |
| **Impossible Event** | The empty set ∅ | Getting 7 on a die |
| **Equally Likely Events** | Events with equal probability of occurrence | Getting any face on a fair die |
| **Mutually Exclusive Events** | Events that cannot occur simultaneously: A ∩ B = ∅ | Getting odd {1,3,5} and even {2,4,6} |
| **Exhaustive Events** | Events whose union is S: A₁ ∪ A₂ ∪ ... ∪ Aₙ = S | {1,2,3} and {4,5,6} |
| **Complementary Event** | A' = S - A, such that A ∪ A' = S and A ∩ A' = ∅ | If A = {1,2}, then A' = {3,4,5,6} |
| **Independent Events** | Occurrence of one does not affect the other: P(A ∩ B) = P(A)·P(B) | Two separate coin tosses |

### 1.5 Classical Definition of Probability

$$P(A) = \frac{\text{Number of favorable outcomes}}{\text{Total number of outcomes}} = \frac{n(A)}{n(S)}$$

**Properties:**
- 0 ≤ P(A) ≤ 1
- P(S) = 1 (sure event)
- P(∅) = 0 (impossible event)
- P(A') = 1 - P(A)

### 1.6 Important Counting Formulas

| Formula | Expression |
|---|---|
| **Permutation** | ⁿPᵣ = n! / (n-r)! |
| **Combination** | ⁿCᵣ = n! / [r!(n-r)!] |
| **With Repetition** | n^r (for r selections from n items with replacement) |

---

## Lecture 2 — Probability & Addition Theorem
[🎥 Video](https://www.youtube.com/watch?v=WafJR8zuIQw)

### 2.1 Axiomatic Definition of Probability (Kolmogorov's Axioms)
For a sample space S, a probability function P satisfies:
1. **Non-negativity:** P(A) ≥ 0 for every event A
2. **Normalization:** P(S) = 1
3. **Countable Additivity:** For mutually exclusive events A₁, A₂, ...:
   P(A₁ ∪ A₂ ∪ ...) = P(A₁) + P(A₂) + ...

### 2.2 Addition Theorem (Inclusion-Exclusion Principle)

**For two events:**
$$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$

**Special case — Mutually Exclusive Events (A ∩ B = ∅):**
$$P(A \cup B) = P(A) + P(B)$$

**For three events:**
$$P(A \cup B \cup C) = P(A) + P(B) + P(C) - P(A \cap B) - P(B \cap C) - P(A \cap C) + P(A \cap B \cap C)$$

### 2.3 Important Deductions
- P(A ∩ B') = P(A) - P(A ∩ B) → "A occurs but B does not"
- P(A' ∩ B) = P(B) - P(A ∩ B) → "B occurs but A does not"
- P(exactly one of A, B) = P(A) + P(B) - 2P(A ∩ B)
- P(neither A nor B) = P(A' ∩ B') = 1 - P(A ∪ B)

### 2.4 De Morgan's Laws
- (A ∪ B)' = A' ∩ B'
- (A ∩ B)' = A' ∪ B'

### 2.5 Boole's Inequality
$$P(A \cup B) \leq P(A) + P(B)$$

### 2.6 Solved Example Types
**Example 1:** Two dice are thrown. Find P(sum = 7).
- Favorable outcomes: {(1,6), (2,5), (3,4), (4,3), (5,2), (6,1)} = 6
- P(sum = 7) = 6/36 = **1/6**

**Example 2:** From a deck of 52 cards, find P(King or Heart).
- P(King) = 4/52, P(Heart) = 13/52, P(King ∩ Heart) = 1/52
- P(King ∪ Heart) = 4/52 + 13/52 - 1/52 = **16/52 = 4/13**

---

## Lecture 3 — Probability of Independent Events & Deductions
[🎥 Video](https://www.youtube.com/watch?v=-3qpc7P1Nwk)

### 3.1 Independent Events
Two events A and B are **independent** if:
$$P(A \cap B) = P(A) \cdot P(B)$$

### 3.2 Important Deductions for Independent Events

If A and B are independent, then the following pairs are also independent:
1. **A and B'** → P(A ∩ B') = P(A) · P(B')
2. **A' and B** → P(A' ∩ B) = P(A') · P(B)
3. **A' and B'** → P(A' ∩ B') = P(A') · P(B')

**Proof of (1):**
P(A ∩ B') = P(A) - P(A ∩ B) = P(A) - P(A)·P(B) = P(A)[1 - P(B)] = P(A)·P(B') ✓

### 3.3 Mutual Independence (Three Events)
Events A, B, C are **mutually independent** if ALL of:
1. P(A ∩ B) = P(A) · P(B)
2. P(B ∩ C) = P(B) · P(C)
3. P(A ∩ C) = P(A) · P(C)
4. P(A ∩ B ∩ C) = P(A) · P(B) · P(C)

> ⚠️ **Note:** Pairwise independence (conditions 1-3) does NOT imply mutual independence. All four conditions must hold.

### 3.4 Solved Examples
**Example:** A can solve 60% of problems, B can solve 80%. Find P(at least one solves it).
- P(A) = 0.6, P(B) = 0.8 (independent)
- P(at least one) = 1 - P(none) = 1 - P(A')·P(B') = 1 - 0.4 × 0.2 = 1 - 0.08 = **0.92**

---

## Lecture 4 — Conditional Probability
[🎥 Video](https://www.youtube.com/watch?v=w4B_S_DFqfg)

### 4.1 Definition
The **conditional probability** of A given B has occurred:
$$P(A|B) = \frac{P(A \cap B)}{P(B)}, \quad P(B) > 0$$

Similarly:
$$P(B|A) = \frac{P(A \cap B)}{P(A)}, \quad P(A) > 0$$

### 4.2 Multiplication Theorem
From the definition:
$$P(A \cap B) = P(B) \cdot P(A|B) = P(A) \cdot P(B|A)$$

**Extension to three events:**
$$P(A \cap B \cap C) = P(A) \cdot P(B|A) \cdot P(C|A \cap B)$$

### 4.3 Properties of Conditional Probability
1. P(S|B) = 1
2. P(A|B) ≥ 0
3. P(A'|B) = 1 - P(A|B)
4. P(A ∪ B|C) = P(A|C) + P(B|C) - P(A ∩ B|C)

### 4.4 Independent Events via Conditional Probability
If A and B are independent:
- P(A|B) = P(A)
- P(B|A) = P(B)

### 4.5 Solved Example
**Example:** A bag contains 3 red and 5 blue balls. Two balls are drawn without replacement. Find P(2nd is red | 1st is red).
- P(R₂|R₁) = 2/7 (after removing 1 red, 2 red remain out of 7)

---

## Lecture 5 — Bayes' Theorem
[🎥 Video](https://www.youtube.com/watch?v=mXXYtKsWYtg)

### 5.1 Total Probability Theorem (Law of Total Probability)
If B₁, B₂, ..., Bₙ are mutually exclusive and exhaustive events (partition of S), then for any event A:

$$P(A) = \sum_{i=1}^{n} P(B_i) \cdot P(A|B_i)$$

### 5.2 Bayes' Theorem
Given a partition {B₁, B₂, ..., Bₙ} of S and an event A with P(A) > 0:

$$P(B_k|A) = \frac{P(B_k) \cdot P(A|B_k)}{\sum_{i=1}^{n} P(B_i) \cdot P(A|B_i)}$$

**Terminology:**
- P(Bₖ) = **Prior probability** (before observing A)
- P(Bₖ|A) = **Posterior probability** (after observing A)
- P(A|Bₖ) = **Likelihood**

### 5.3 Solved Example
**Example:** Three machines M₁, M₂, M₃ produce 30%, 45%, 25% of total output. Defective rates are 2%, 3%, 2% respectively. A randomly selected item is defective. Find P(it came from M₂).

**Solution:**
- P(M₁) = 0.30, P(M₂) = 0.45, P(M₃) = 0.25
- P(D|M₁) = 0.02, P(D|M₂) = 0.03, P(D|M₃) = 0.02
- P(D) = 0.30(0.02) + 0.45(0.03) + 0.25(0.02) = 0.006 + 0.0135 + 0.005 = 0.0245
- P(M₂|D) = (0.45 × 0.03) / 0.0245 = 0.0135/0.0245 = **27/49 ≈ 0.551**

---

# Part 2: Random Variables & Expectations

## Lecture 6 — Discrete Random Variable & PMF
[🎥 Video](https://www.youtube.com/watch?v=Vydwz53i--c)

### 6.1 Random Variable (RV)
A **random variable** X is a real-valued function defined on the sample space S:
$$X: S \rightarrow \mathbb{R}$$

### 6.2 Discrete Random Variable
A random variable X is **discrete** if it takes a finite or countably infinite number of values.

### 6.3 Probability Mass Function (PMF)
For a discrete RV X, the PMF is:
$$p(x) = P(X = x), \quad \text{for each value } x$$

**Properties of PMF:**
1. p(x) ≥ 0 for all x
2. ∑ p(x) = 1 (sum over all possible values)

### 6.4 Cumulative Distribution Function (CDF)
$$F(x) = P(X \leq x) = \sum_{x_i \leq x} p(x_i)$$

**Properties of CDF:**
1. 0 ≤ F(x) ≤ 1
2. F(-∞) = 0, F(∞) = 1
3. F is non-decreasing: if a < b then F(a) ≤ F(b)
4. F is right-continuous
5. P(a < X ≤ b) = F(b) - F(a)

### 6.5 Example
**Tossing 2 coins:** X = number of heads

| x | 0 | 1 | 2 |
|---|---|---|---|
| P(X=x) | 1/4 | 2/4 | 1/4 |

CDF: F(0) = 1/4, F(1) = 3/4, F(2) = 1

---

## Lecture 7 — Continuous Random Variable & PDF
[🎥 Video](https://www.youtube.com/watch?v=Pso9zEKF5_Q)

### 7.1 Continuous Random Variable
A random variable X is **continuous** if it can take any value in an interval.

### 7.2 Probability Density Function (PDF)
f(x) is a PDF if:
1. f(x) ≥ 0 for all x
2. ∫₋∞^∞ f(x) dx = 1
3. P(a ≤ X ≤ b) = ∫ₐ^b f(x) dx

> ⚠️ **Important:** For continuous RV, P(X = a) = 0 for any specific value a.
> Therefore: P(a ≤ X ≤ b) = P(a < X ≤ b) = P(a ≤ X < b) = P(a < X < b)

### 7.3 CDF for Continuous RV
$$F(x) = P(X \leq x) = \int_{-\infty}^{x} f(t) \, dt$$

**Relationship:**
$$f(x) = \frac{d}{dx} F(x) = F'(x)$$

### 7.4 Example
Given f(x) = kx² for 0 ≤ x ≤ 3, find k.

∫₀³ kx² dx = 1 → k[x³/3]₀³ = 1 → k(9) = 1 → **k = 1/9**

---

## Lecture 8 — Mathematical Expectation
[🎥 Video](https://www.youtube.com/watch?v=EZVCWAPHJJg)

### 8.1 Expected Value (Mean)

**Discrete:** $E(X) = \sum x \cdot p(x)$

**Continuous:** $E(X) = \int_{-\infty}^{\infty} x \cdot f(x) \, dx$

### 8.2 Properties of Expectation
1. E(c) = c (constant)
2. E(cX) = c · E(X)
3. E(X + Y) = E(X) + E(Y) (always holds)
4. E(X · Y) = E(X) · E(Y) **only if X, Y are independent**
5. E(aX + b) = a · E(X) + b

### 8.3 Expectation of Functions
$$E[g(X)] = \sum g(x) \cdot p(x) \quad \text{(discrete)}$$
$$E[g(X)] = \int_{-\infty}^{\infty} g(x) \cdot f(x) \, dx \quad \text{(continuous)}$$

### 8.4 Example
**Die roll:** E(X) = 1(1/6) + 2(1/6) + 3(1/6) + 4(1/6) + 5(1/6) + 6(1/6) = **21/6 = 3.5**

---

## Lecture 9 — Variance of Random Variable
[🎥 Video](https://www.youtube.com/watch?v=LTc5AkXfeZg)

### 9.1 Variance
$$\text{Var}(X) = E[(X - \mu)^2] = E(X^2) - [E(X)]^2$$

where μ = E(X)

### 9.2 Standard Deviation
$$\sigma = \sqrt{\text{Var}(X)}$$

### 9.3 Properties of Variance
1. Var(c) = 0
2. Var(cX) = c² · Var(X)
3. Var(aX + b) = a² · Var(X)
4. Var(X + Y) = Var(X) + Var(Y) **if X, Y are independent**
5. Var(X - Y) = Var(X) + Var(Y) **if X, Y are independent**
6. Var(X) ≥ 0 always

### 9.4 Computation Formula
$$\text{Var}(X) = E(X^2) - \mu^2$$

This is the most useful computational form.

### 9.5 Example
**Die roll:** E(X) = 3.5, E(X²) = 1²(1/6) + 2²(1/6) + ... + 6²(1/6) = 91/6
Var(X) = 91/6 - (3.5)² = 91/6 - 49/4 = (182 - 147)/12 = **35/12 ≈ 2.917**

---

## Lecture 10 — Moments about a Point, Mean & Origin
[🎥 Video](https://www.youtube.com/watch?v=RUdqHXst7lA)

### 10.1 Raw Moments (Moments about Origin)
The r-th moment about the origin:
$$\mu_r' = E(X^r)$$

| Moment | Formula | Meaning |
|---|---|---|
| μ₁' | E(X) | Mean |
| μ₂' | E(X²) | Used in variance calculation |
| μ₃' | E(X³) | Used in skewness |
| μ₄' | E(X⁴) | Used in kurtosis |

### 10.2 Central Moments (Moments about Mean)
The r-th moment about the mean:
$$\mu_r = E[(X - \mu)^r]$$

| Moment | Formula | Meaning |
|---|---|---|
| μ₁ | 0 | Always zero |
| μ₂ | Var(X) = σ² | Variance |
| μ₃ | E[(X-μ)³] | Measure of skewness |
| μ₄ | E[(X-μ)⁴] | Measure of kurtosis |

### 10.3 Relation between Central and Raw Moments
- μ₁ = 0
- μ₂ = μ₂' - (μ₁')²
- μ₃ = μ₃' - 3μ₂'μ₁' + 2(μ₁')³
- μ₄ = μ₄' - 4μ₃'μ₁' + 6μ₂'(μ₁')² - 3(μ₁')⁴

---

## Lecture 11 — Pearson's Coefficient, Skewness & Kurtosis
[🎥 Video](https://www.youtube.com/watch?v=u8WQkT8RKYI)

### 11.1 Skewness
Measures the **asymmetry** of a distribution.

**Pearson's Coefficient of Skewness:**
$$\gamma_1 = \frac{\mu_3}{\sigma^3} = \frac{\mu_3}{\mu_2^{3/2}}$$

**Karl Pearson's Measure:**
$$\beta_1 = \gamma_1^2 = \frac{\mu_3^2}{\mu_2^3}$$

| Value | Interpretation |
|---|---|
| γ₁ = 0 | Symmetric distribution |
| γ₁ > 0 | Positively skewed (right-tailed) |
| γ₁ < 0 | Negatively skewed (left-tailed) |

### 11.2 Kurtosis
Measures the **peakedness** of a distribution.

**Coefficient of Kurtosis:**
$$\beta_2 = \frac{\mu_4}{\mu_2^2}$$

**Excess Kurtosis:**
$$\gamma_2 = \beta_2 - 3$$

| Value | Type | Description |
|---|---|---|
| β₂ = 3 (γ₂ = 0) | Mesokurtic | Normal distribution |
| β₂ > 3 (γ₂ > 0) | Leptokurtic | Sharper peak, heavier tails |
| β₂ < 3 (γ₂ < 0) | Platykurtic | Flatter peak, lighter tails |

### 11.3 Pearson's First Coefficient of Skewness
$$Sk_1 = \frac{\text{Mean} - \text{Mode}}{\text{Standard Deviation}}$$

### 11.4 Pearson's Second Coefficient of Skewness
$$Sk_2 = \frac{3(\text{Mean} - \text{Median})}{\text{Standard Deviation}}$$

---

# Part 3: Discrete Distributions

## Lecture 12 — Binomial Distribution | Mean and Variance
[🎥 Video](https://www.youtube.com/watch?v=iQkHE77Jizs)

### 12.1 Bernoulli Trial
A trial with exactly two outcomes: **Success** (p) and **Failure** (q = 1-p)

### 12.2 Binomial Distribution
X ~ B(n, p) if X represents the number of successes in n independent Bernoulli trials.

**PMF:**
$$P(X = r) = \binom{n}{r} p^r q^{n-r}, \quad r = 0, 1, 2, ..., n$$

where q = 1 - p

### 12.3 Mean and Variance

| Property | Value |
|---|---|
| **Mean** | E(X) = np |
| **Variance** | Var(X) = npq |
| **Standard Deviation** | σ = √(npq) |

> **Note:** For Binomial Distribution, **Variance < Mean** since Var = npq = np(1-p) < np = Mean (when 0 < p < 1)

### 12.4 Mode
- If (n+1)p is an integer → two modes: (n+1)p and (n+1)p - 1
- If (n+1)p is not an integer → mode = floor[(n+1)p]

### 12.5 Properties
1. Sum of two independent Binomial RVs: X₁ ~ B(n₁, p), X₂ ~ B(n₂, p) → X₁ + X₂ ~ B(n₁ + n₂, p) (same p required)
2. Mean > Variance (always for binomial)

### 12.6 Example
**10 coins tossed, find P(exactly 3 heads):**
- n = 10, p = 1/2, r = 3
- P(X=3) = ¹⁰C₃ (1/2)³(1/2)⁷ = 120/1024 = **15/128**

---

## Lecture 13 — MGF, Characteristic Function & Recurrence Relation
[🎥 Video](https://www.youtube.com/watch?v=qsBYClHwCeE)

### 13.1 Moment Generating Function (MGF)
$$M_X(t) = E(e^{tX})$$

**For Binomial Distribution:**
$$M_X(t) = (q + pe^t)^n$$

### 13.2 Finding Moments from MGF
$$\mu_r' = E(X^r) = \frac{d^r}{dt^r} M_X(t) \bigg|_{t=0}$$

- μ₁' = np ✓ (matches E(X))
- μ₂' = np(q + np) → Var = μ₂' - (μ₁')² = npq ✓

### 13.3 Characteristic Function (CF)
$$\phi_X(t) = E(e^{itX}) = (q + pe^{it})^n$$

### 13.4 Recurrence Relation for Binomial Distribution
$$(r+1) P(r+1) = \frac{(n-r)p}{q} P(r)$$

This allows computing probabilities iteratively.

### 13.5 Probability Generating Function (PGF)
$$G_X(s) = E(s^X) = (q + ps)^n$$

---

## Lecture 14 — Fitting of Binomial Distribution
[🎥 Video](https://www.youtube.com/watch?v=-bXsgfuJ-uU)

### 14.1 Fitting Procedure
Given observed frequency data, fit a binomial distribution:

**Step 1:** Calculate Mean = x̄ = Σfx / Σf = np

**Step 2:** Calculate Variance = σ² = npq

**Step 3:** Find p and n:
- q = 1 - (Variance/Mean) = 1 - σ²/x̄
- p = 1 - q
- n = Mean/p = x̄/p

**Step 4:** Calculate expected frequencies:
- Expected frequency for r = N · P(X = r) where N = total frequency

### 14.2 Example Pattern
Given frequency distribution of defective items per lot, compute mean and variance, solve for n and p, then calculate expected frequencies using P(X=r) = ⁿCᵣ pʳ qⁿ⁻ʳ.

---

## Lecture 15 — Poisson Distribution
[🎥 Video](https://www.youtube.com/watch?v=O0W_EtXQMhQ)

### 15.1 Definition
X ~ Poisson(λ) if:

$$P(X = r) = \frac{e^{-\lambda} \lambda^r}{r!}, \quad r = 0, 1, 2, ...$$

where λ > 0 is the parameter (average rate of occurrence)

### 15.2 Conditions for Poisson Distribution
1. Events occur independently
2. Two events cannot occur simultaneously
3. Average rate of occurrence is constant
4. Probability of occurrence in a small interval is proportional to interval length

### 15.3 Poisson as Limit of Binomial
When n → ∞, p → 0 such that np = λ (constant):
$$\binom{n}{r} p^r q^{n-r} \rightarrow \frac{e^{-\lambda} \lambda^r}{r!}$$

### 15.4 Applications
- Number of phone calls at a switchboard per hour
- Number of defective items in a batch
- Number of accidents per day
- Number of printing errors per page

---

## Lecture 16 — Poisson Distribution | Mean and Variance
[🎥 Video](https://www.youtube.com/watch?v=yh8ZLXQJA6o)

### 16.1 Mean and Variance

| Property | Value |
|---|---|
| **Mean** | E(X) = λ |
| **Variance** | Var(X) = λ |
| **Standard Deviation** | σ = √λ |

> 🔑 **Key Property: Mean = Variance = λ** (unique to Poisson distribution)

### 16.2 Mode
- If λ is an integer → two modes: λ and λ - 1
- If λ is not an integer → mode = floor(λ)

### 16.3 Moments
- μ₁' = λ
- μ₂' = λ² + λ
- μ₃' = λ³ + 3λ² + λ
- μ₂ = λ
- μ₃ = λ
- μ₄ = 3λ² + λ

### 16.4 Additive Property
If X₁ ~ Poisson(λ₁) and X₂ ~ Poisson(λ₂) are independent, then:
$$X_1 + X_2 \sim \text{Poisson}(\lambda_1 + \lambda_2)$$

---

## Lecture 17 — MGF, Recurrence Relation & Fit of Poisson Distribution
[🎥 Video](https://www.youtube.com/watch?v=sl5kFhpSGvY)

### 17.1 MGF of Poisson Distribution
$$M_X(t) = e^{\lambda(e^t - 1)}$$

### 17.2 Characteristic Function
$$\phi_X(t) = e^{\lambda(e^{it} - 1)}$$

### 17.3 Recurrence Relation
$$P(r+1) = \frac{\lambda}{r+1} P(r)$$

Starting from P(0) = e^(-λ), we can compute all probabilities iteratively.

### 17.4 Fitting of Poisson Distribution
**Step 1:** Compute Mean: x̄ = Σfx / N = λ

**Step 2:** Compute expected frequencies:
- f(0) = N · e^(-λ)
- f(r+1) = (λ/(r+1)) · f(r)

**Step 3:** Compare observed and expected frequencies.

### 17.5 Skewness and Kurtosis
- Skewness: γ₁ = 1/√λ (positively skewed, approaches 0 as λ → ∞)
- Kurtosis: β₂ = 3 + 1/λ (leptokurtic, approaches mesokurtic as λ → ∞)

---

# Part 4: Continuous Distributions

## Lecture 18 — Normal Distribution | Mean and Variance
[🎥 Video](https://www.youtube.com/watch?v=5nalI6_fw3M)

### 18.1 Definition
X ~ N(μ, σ²) with PDF:

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}, \quad -\infty < x < \infty$$

### 18.2 Properties
1. Bell-shaped, symmetric about x = μ
2. Mean = Median = Mode = μ
3. E(X) = μ
4. Var(X) = σ²
5. Total area under curve = 1
6. Inflection points at x = μ ± σ
7. As σ increases, curve flattens; as σ decreases, curve becomes taller

### 18.3 Empirical Rule (68-95-99.7 Rule)

| Range | Probability |
|---|---|
| μ ± 1σ | 68.27% |
| μ ± 2σ | 95.45% |
| μ ± 3σ | 99.73% |

### 18.4 Moments
- All odd central moments = 0 (due to symmetry)
- μ₂ = σ²
- μ₃ = 0
- μ₄ = 3σ⁴
- β₁ = 0 (symmetric → no skewness)
- β₂ = 3 (mesokurtic)

---

## Lecture 19 — Normal Distribution | MGF & Standard Normal Distribution
[🎥 Video](https://www.youtube.com/watch?v=elQvtmS0-90)

### 19.1 MGF of Normal Distribution
$$M_X(t) = e^{\mu t + \frac{\sigma^2 t^2}{2}}$$

### 19.2 Characteristic Function
$$\phi_X(t) = e^{i\mu t - \frac{\sigma^2 t^2}{2}}$$

### 19.3 Standard Normal Distribution
If X ~ N(μ, σ²), then:
$$Z = \frac{X - \mu}{\sigma} \sim N(0, 1)$$

**Standard Normal PDF:**
$$\phi(z) = \frac{1}{\sqrt{2\pi}} e^{-z^2/2}$$

**Standard Normal CDF:**
$$\Phi(z) = \int_{-\infty}^{z} \phi(t) \, dt$$

### 19.4 Properties of Standard Normal
- E(Z) = 0
- Var(Z) = 1
- Symmetric about z = 0: Φ(-z) = 1 - Φ(z)
- φ(-z) = φ(z)

### 19.5 Linear Combination
If X₁ ~ N(μ₁, σ₁²) and X₂ ~ N(μ₂, σ₂²) are independent:
$$aX_1 + bX_2 \sim N(a\mu_1 + b\mu_2, \; a^2\sigma_1^2 + b^2\sigma_2^2)$$

---

## Lectures 20–21 — Normal Distribution | Area Problems
[🎥 Video 20](https://www.youtube.com/watch?v=Vt7oDXIydVI) | [🎥 Video 21](https://www.youtube.com/watch?v=PFU5PvQFxg0)

### 20.1 Computing Probabilities
To find P(a < X < b) where X ~ N(μ, σ²):

**Step 1:** Standardize: Z₁ = (a - μ)/σ, Z₂ = (b - μ)/σ

**Step 2:** P(a < X < b) = P(Z₁ < Z < Z₂) = Φ(Z₂) - Φ(Z₁)

### 20.2 Key Z-Table Values

| Z | Φ(Z) | Area 0 to Z |
|---|---|---|
| 1.0 | 0.8413 | 0.3413 |
| 1.5 | 0.9332 | 0.4332 |
| 1.96 | 0.9750 | 0.4750 |
| 2.0 | 0.9772 | 0.4772 |
| 2.5 | 0.9938 | 0.4938 |
| 3.0 | 0.9987 | 0.4987 |

### 20.3 Useful Formulas
- P(X > a) = 1 - Φ((a-μ)/σ)
- P(X < a) = Φ((a-μ)/σ)
- P(|X - μ| < kσ) = 2Φ(k) - 1

### 20.4 Example
X ~ N(50, 100). Find P(45 < X < 62).
- Z₁ = (45-50)/10 = -0.5, Z₂ = (62-50)/10 = 1.2
- P = Φ(1.2) - Φ(-0.5) = Φ(1.2) - [1 - Φ(0.5)]
- P = 0.8849 - 0.3085 = **0.5764**

---

## Lecture 22 — Uniform Distribution
[🎥 Video](https://www.youtube.com/watch?v=D7arN5Je6WA)

### 22.1 Continuous Uniform Distribution
X ~ U(a, b) with PDF:

$$f(x) = \begin{cases} \frac{1}{b-a} & \text{if } a \leq x \leq b \\ 0 & \text{otherwise} \end{cases}$$

### 22.2 Properties

| Property | Value |
|---|---|
| **Mean** | E(X) = (a+b)/2 |
| **Variance** | Var(X) = (b-a)²/12 |
| **MGF** | M(t) = (e^(bt) - e^(at)) / [t(b-a)] |
| **CDF** | F(x) = (x-a)/(b-a) for a ≤ x ≤ b |
| **Median** | (a+b)/2 |
| **Mode** | Any value in [a,b] |

### 22.3 Standard Uniform
U ~ U(0, 1): f(u) = 1 for 0 ≤ u ≤ 1
- E(U) = 1/2, Var(U) = 1/12

### 22.4 Discrete Uniform Distribution
X takes values x₁, x₂, ..., xₙ each with probability 1/n.
- E(X) = (1/n)Σxᵢ
- Fair die: X ~ DU(1, 6), E(X) = 3.5

---

## Lecture 23 — Exponential Distribution
[🎥 Video](https://www.youtube.com/watch?v=QrcbgIMiVBg)

### 23.1 Definition
X ~ Exp(λ) with PDF:

$$f(x) = \lambda e^{-\lambda x}, \quad x \geq 0, \; \lambda > 0$$

### 23.2 Properties

| Property | Value |
|---|---|
| **Mean** | E(X) = 1/λ |
| **Variance** | Var(X) = 1/λ² |
| **MGF** | M(t) = λ/(λ-t), t < λ |
| **CDF** | F(x) = 1 - e^(-λx), x ≥ 0 |
| **Median** | (ln 2)/λ |
| **Mode** | 0 |

### 23.3 Memoryless Property
$$P(X > s + t \;|\; X > s) = P(X > t)$$

> The exponential distribution is the **only continuous** distribution with the memoryless property.

### 23.4 Relationship with Poisson
If events occur according to a Poisson process with rate λ, then the time between consecutive events follows Exp(λ).

### 23.5 Skewness and Kurtosis
- Skewness: γ₁ = 2 (positively skewed)
- Kurtosis: β₂ = 9

---

# Part 5: Bivariate Distributions & Correlation

## Lecture 24 — Bivariate Discrete Random Variable
[🎥 Video](https://www.youtube.com/watch?v=EwKNl22uE14)

### 24.1 Joint PMF
For two discrete RVs X and Y:
$$p(x, y) = P(X = x, Y = y)$$

**Properties:**
1. p(x, y) ≥ 0
2. ΣΣ p(x, y) = 1

### 24.2 Marginal PMFs
$$p_X(x) = \sum_y p(x, y) \quad \text{(sum over all y)}$$
$$p_Y(y) = \sum_x p(x, y) \quad \text{(sum over all x)}$$

### 24.3 Conditional PMF
$$p(x|y) = \frac{p(x, y)}{p_Y(y)}, \quad p_Y(y) > 0$$

### 24.4 Independence
X and Y are independent if:
$$p(x, y) = p_X(x) \cdot p_Y(y) \quad \text{for all } x, y$$

### 24.5 Expected Values
- E(X) = ΣΣ x · p(x, y) = Σ x · pₓ(x)
- E(XY) = ΣΣ xy · p(x, y)

---

## Lecture 25 — Bivariate Continuous Random Variable
[🎥 Video](https://www.youtube.com/watch?v=i3_zoP6BPLM)

### 25.1 Joint PDF
f(x, y) is a joint PDF if:
1. f(x, y) ≥ 0
2. ∫∫ f(x, y) dx dy = 1

### 25.2 Marginal PDFs
$$f_X(x) = \int_{-\infty}^{\infty} f(x, y) \, dy$$
$$f_Y(y) = \int_{-\infty}^{\infty} f(x, y) \, dx$$

### 25.3 Conditional PDF
$$f(x|y) = \frac{f(x, y)}{f_Y(y)}$$

### 25.4 Independence for Continuous RVs
X and Y are independent if:
$$f(x, y) = f_X(x) \cdot f_Y(y) \quad \text{for all } x, y$$

### 25.5 Covariance
$$\text{Cov}(X, Y) = E(XY) - E(X) \cdot E(Y)$$

**Properties:**
- Cov(X, X) = Var(X)
- Cov(X, Y) = 0 if X, Y are independent (converse not always true)
- Cov(aX + b, cY + d) = ac · Cov(X, Y)
- Var(X ± Y) = Var(X) + Var(Y) ± 2Cov(X, Y)

---

## Lecture 26 — Correlation Coefficient
[🎥 Video](https://www.youtube.com/watch?v=G-jeLZoWdXc)

### 26.1 Karl Pearson's Correlation Coefficient
$$r = \frac{\text{Cov}(X, Y)}{\sigma_X \cdot \sigma_Y} = \frac{\sum(x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum(x_i - \bar{x})^2 \cdot \sum(y_i - \bar{y})^2}}$$

### 26.2 Computation Formula
$$r = \frac{n\sum x_i y_i - \sum x_i \sum y_i}{\sqrt{[n\sum x_i^2 - (\sum x_i)^2][n\sum y_i^2 - (\sum y_i)^2]}}$$

### 26.3 Properties
1. **Range:** -1 ≤ r ≤ 1
2. r = +1 → perfect positive linear correlation
3. r = -1 → perfect negative linear correlation
4. r = 0 → no linear correlation (not necessarily independent!)
5. r is dimensionless (unit-free)
6. r is symmetric: r(X, Y) = r(Y, X)
7. r is unaffected by change of origin and scale
8. |r| ≤ 1 always

### 26.4 Interpretation

| |r| Range | Strength |
|---|---|
| 0.00 - 0.25 | Very weak |
| 0.25 - 0.50 | Weak |
| 0.50 - 0.75 | Moderate |
| 0.75 - 1.00 | Strong |

---

## Lectures 27–28 — Rank Correlation (Spearman)
[🎥 Video 27](https://www.youtube.com/watch?v=4GngL9GSzCk) | [🎥 Video 28](https://www.youtube.com/watch?v=wIxhw_jBju8)

### 27.1 Spearman's Rank Correlation Coefficient
$$\rho = 1 - \frac{6\sum d_i^2}{n(n^2 - 1)}$$

where dᵢ = Rank of xᵢ - Rank of yᵢ, n = number of pairs

### 27.2 When to Use
- When data is given in ranks (ordinal data)
- When the distribution is not normal
- Quick estimation of correlation

### 27.3 Handling Tied Ranks
If m values are tied, assign average rank. The correction factor is:
$$\text{Add } \frac{m^3 - m}{12} \text{ for each group of ties}$$

**Modified formula:**
$$\rho = 1 - \frac{6[\sum d_i^2 + CF_x + CF_y]}{n(n^2 - 1)}$$

where CF = Σ(m³ - m)/12 for each tied group

### 27.4 Properties
- Range: -1 ≤ ρ ≤ 1
- If ranks are identical: ρ = 1
- If ranks are exactly reversed: ρ = -1

---

## Lectures 29–30 — Regression
[🎥 Video 29](https://www.youtube.com/watch?v=BJuDv-31RhM) | [🎥 Video 30](https://www.youtube.com/watch?v=i67fmLKlbWo)

### 29.1 Regression Coefficients

**Regression of Y on X:**
$$y - \bar{y} = b_{yx}(x - \bar{x})$$
$$b_{yx} = r \cdot \frac{\sigma_y}{\sigma_x} = \frac{\text{Cov}(X,Y)}{\text{Var}(X)}$$

**Regression of X on Y:**
$$x - \bar{x} = b_{xy}(y - \bar{y})$$
$$b_{xy} = r \cdot \frac{\sigma_x}{\sigma_y} = \frac{\text{Cov}(X,Y)}{\text{Var}(Y)}$$

### 29.2 Properties of Regression Coefficients
1. **r² = byx · bxy** → r = ±√(byx · bxy)
2. Both coefficients have the same sign
3. If one > 1, the other must be < 1
4. The geometric mean of byx and bxy equals |r|
5. The two regression lines intersect at (x̄, ȳ)

### 29.3 Angle Between Two Lines of Regression
$$\tan\theta = \frac{1 - r^2}{r} \cdot \frac{\sigma_x \sigma_y}{\sigma_x^2 + \sigma_y^2}$$

**Special Cases:**
- r = ±1 → θ = 0 (lines coincide, perfect correlation)
- r = 0 → lines are perpendicular
- If σₓ = σᵧ → tan θ = (1 - r²)/(2r)

---

## Lectures 31–32 — Curve Fitting
[🎥 Video 31](https://www.youtube.com/watch?v=KpNKDaMcPz0) | [🎥 Video 32](https://www.youtube.com/watch?v=hVW_go9rf04)

### 31.1 Method of Least Squares
Minimizes the sum of squares of residuals: S = Σ(yᵢ - ŷᵢ)²

### 31.2 Fitting a Straight Line: y = a + bx
**Normal Equations:**
1. Σy = na + bΣx
2. Σxy = aΣx + bΣx²

**Solution:**
$$b = \frac{n\sum xy - \sum x \sum y}{n\sum x^2 - (\sum x)^2}$$
$$a = \bar{y} - b\bar{x}$$

### 31.3 Fitting a Parabola: y = a + bx + cx²
**Normal Equations:**
1. Σy = na + bΣx + cΣx²
2. Σxy = aΣx + bΣx² + cΣx³
3. Σx²y = aΣx² + bΣx³ + cΣx⁴

### 31.4 Fitting an Exponential Curve: y = ae^(bx)
Take log: ln y = ln a + bx → Y = A + bx (linear form)

### 31.5 Fitting a Power Curve: y = ax^b
Take log: log y = log a + b log x → Y = A + bX (linear form)

---

## Lectures 33–34 — Partial & Multiple Correlation
[🎥 Video 33](https://www.youtube.com/watch?v=rX8tpwbsdgM) | [🎥 Video 34](https://www.youtube.com/watch?v=k-sdpDCJxpM)

### 33.1 Partial Correlation Coefficient
Measures correlation between two variables while **eliminating the effect** of a third variable.

$$r_{12.3} = \frac{r_{12} - r_{13} \cdot r_{23}}{\sqrt{(1 - r_{13}^2)(1 - r_{23}^2)}}$$

**Notation:** r₁₂.₃ = partial correlation between X₁ and X₂, eliminating the effect of X₃

### 33.2 Properties
- -1 ≤ r₁₂.₃ ≤ 1
- If r₁₃ = 0 or r₂₃ = 0, then r₁₂.₃ simplifies

### 33.3 Multiple Correlation Coefficient
Measures the correlation between one variable and the **best linear combination** of other variables.

$$R_{1.23} = \sqrt{\frac{r_{12}^2 + r_{13}^2 - 2r_{12}r_{13}r_{23}}{1 - r_{23}^2}}$$

### 33.4 Properties of Multiple Correlation
1. 0 ≤ R ≤ 1 (always non-negative)
2. R ≥ |r₁₂| and R ≥ |r₁₃| (always ≥ any simple correlation)
3. R = 1 → perfect linear relationship
4. R² is the coefficient of determination

### 33.5 Relationship
$$R_{1.23}^2 = 1 - (1 - r_{12}^2)(1 - r_{13.2}^2)$$

---

# Part 6: Special Continuous Distributions

## Lecture 35 — Gamma Distribution
[🎥 Video](https://www.youtube.com/watch?v=1DbHxZN-Mwk)

### 35.1 Gamma Function
$$\Gamma(n) = \int_0^{\infty} x^{n-1} e^{-x} \, dx, \quad n > 0$$

**Properties:**
- Γ(n+1) = n · Γ(n)
- Γ(n) = (n-1)! for positive integers
- Γ(1) = 1
- Γ(1/2) = √π

### 35.2 Gamma Distribution
X ~ Gamma(α, β) with PDF:

$$f(x) = \frac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha-1} e^{-\beta x}, \quad x > 0$$

| Property | Value |
|---|---|
| **Mean** | E(X) = α/β |
| **Variance** | Var(X) = α/β² |
| **MGF** | M(t) = (β/(β-t))^α, t < β |
| **Mode** | (α-1)/β for α ≥ 1 |

### 35.3 Special Cases
- α = 1 → Exponential distribution with rate β
- α = n/2, β = 1/2 → Chi-square distribution with n degrees of freedom

### 35.4 Additive Property
If X₁ ~ Gamma(α₁, β) and X₂ ~ Gamma(α₂, β) are independent (same β):
$$X_1 + X_2 \sim \text{Gamma}(\alpha_1 + \alpha_2, \beta)$$

---

## Lecture 36 — Beta Distribution of First Kind
[🎥 Video](https://www.youtube.com/watch?v=F89KDH1iCyE)

### 36.1 Beta Function
$$B(\alpha, \beta) = \int_0^1 x^{\alpha-1}(1-x)^{\beta-1} \, dx = \frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}$$

### 36.2 Beta Distribution (First Kind)
X ~ Beta(α, β) with PDF:

$$f(x) = \frac{1}{B(\alpha, \beta)} x^{\alpha-1}(1-x)^{\beta-1}, \quad 0 < x < 1$$

### 36.3 Properties

| Property | Value |
|---|---|
| **Mean** | E(X) = α/(α+β) |
| **Variance** | Var(X) = αβ/[(α+β)²(α+β+1)] |
| **Mode** | (α-1)/(α+β-2) for α,β > 1 |
| **Harmonic Mean** | (α-1)/(α+β-1) for α > 1 |

### 36.4 Moments
$$E(X^r) = \frac{B(\alpha+r, \beta)}{B(\alpha, \beta)} = \frac{\alpha(\alpha+1)...(\alpha+r-1)}{(\alpha+\beta)(\alpha+\beta+1)...(\alpha+\beta+r-1)}$$

### 36.5 Special Cases
- α = β = 1 → Uniform(0, 1)
- α = 1 → Power distribution

---

## Lecture 37 — Beta Distribution of Second Kind
[🎥 Video](https://www.youtube.com/watch?v=5N5P4OHV368)

### 37.1 Definition
X ~ Beta₂(α, β) with PDF:

$$f(x) = \frac{1}{B(\alpha, \beta)} \cdot \frac{x^{\alpha-1}}{(1+x)^{\alpha+\beta}}, \quad x > 0$$

### 37.2 Properties

| Property | Value |
|---|---|
| **Mean** | E(X) = α/(β-1), β > 1 |
| **Variance** | Var(X) = α(α+β-1)/[(β-1)²(β-2)], β > 2 |
| **Mode** | (α-1)/(β+1), α ≥ 1 |

### 37.3 Relationship
If X ~ Beta₁(α, β), then Y = X/(1-X) ~ Beta₂(α, β)

---

## Lecture 38 — Gamma & Beta Distribution Examples
[🎥 Video](https://www.youtube.com/watch?v=vf1dHbB6iac)

### 38.1 Important Relationships
1. If X ~ Gamma(α, 1) and Y ~ Gamma(β, 1) are independent:
   - X/(X+Y) ~ Beta₁(α, β)
   - X/Y ~ Beta₂(α, β)

2. If X ~ Beta₁(α, β), then:
   - 1-X ~ Beta₁(β, α)

3. B(α, β) = B(β, α) (symmetry of beta function)

### 38.2 Solved Problem Types
- Finding constants, verifying PDFs
- Computing mean, variance using moment formulas
- Establishing relationships between gamma and beta distributions

---

## Lecture 39 — Cauchy Distribution
[🎥 Video](https://www.youtube.com/watch?v=MFHgjKX3wXQ)

### 39.1 Definition
X ~ Cauchy(x₀, γ) with PDF:

$$f(x) = \frac{1}{\pi\gamma\left[1 + \left(\frac{x-x_0}{\gamma}\right)^2\right]}, \quad -\infty < x < \infty$$

**Standard Cauchy (x₀ = 0, γ = 1):**
$$f(x) = \frac{1}{\pi(1 + x^2)}$$

### 39.2 Properties
| Property | Value |
|---|---|
| **Mean** | Does NOT exist |
| **Variance** | Does NOT exist |
| **Median** | x₀ |
| **Mode** | x₀ |
| **MGF** | Does NOT exist |
| **Characteristic Function** | e^(ix₀t - γ\|t\|) |

> ⚠️ **Key Point:** Cauchy distribution has NO finite moments (mean, variance undefined). This is because the integral ∫x·f(x)dx diverges.

### 39.3 Properties
1. Cauchy distribution is symmetric about x₀
2. If X₁, X₂ ~ Cauchy (i.i.d.), then (X₁ + X₂)/2 is also Cauchy (not normal!)
3. The ratio of two independent standard normal RVs follows Cauchy distribution: If Z₁, Z₂ ~ N(0,1), then Z₁/Z₂ ~ Cauchy(0,1)

---

## Lecture 40 — Laplace Distribution (Double Exponential)
[🎥 Video](https://www.youtube.com/watch?v=h137TA_VbQ0)

### 40.1 Definition
X ~ Laplace(μ, b) with PDF:

$$f(x) = \frac{1}{2b} e^{-|x-\mu|/b}, \quad -\infty < x < \infty$$

### 40.2 Properties

| Property | Value |
|---|---|
| **Mean** | μ |
| **Variance** | 2b² |
| **MGF** | e^(μt)/(1 - b²t²), \|t\| < 1/b |
| **Median** | μ |
| **Mode** | μ |
| **Skewness** | 0 (symmetric) |
| **Kurtosis** | β₂ = 6 (leptokurtic) |

### 40.3 Relationship
- The Laplace distribution is a symmetric version of the exponential distribution
- Also called the "double exponential" because it looks like two exponential distributions back-to-back

---

## Lecture 41 — Weibull Distribution
[🎥 Video](https://www.youtube.com/watch?v=ON71b0vk51g)

### 41.1 Definition
X ~ Weibull(α, β) with PDF:

$$f(x) = \frac{\beta}{\alpha}\left(\frac{x}{\alpha}\right)^{\beta-1} e^{-(x/\alpha)^\beta}, \quad x \geq 0$$

where α > 0 (scale parameter), β > 0 (shape parameter)

### 41.2 Properties

| Property | Value |
|---|---|
| **Mean** | α · Γ(1 + 1/β) |
| **Variance** | α²[Γ(1 + 2/β) - Γ²(1 + 1/β)] |
| **CDF** | F(x) = 1 - e^(-(x/α)^β) |
| **Reliability** | R(x) = e^(-(x/α)^β) |

### 41.3 Special Cases
- β = 1 → Exponential distribution with rate 1/α
- β = 2 → Rayleigh distribution
- β = 3.6 → Approximately normal

### 41.4 Applications
- Reliability and survival analysis
- Failure time modeling
- Wind speed distribution

---

## Lecture 42 — Log-Normal Distribution
[🎥 Video](https://www.youtube.com/watch?v=l-0NRN6JsvY)

### 42.1 Definition
X follows a **log-normal distribution** if Y = ln(X) ~ N(μ, σ²)

PDF:
$$f(x) = \frac{1}{x\sigma\sqrt{2\pi}} e^{-\frac{(\ln x - \mu)^2}{2\sigma^2}}, \quad x > 0$$

### 42.2 Properties

| Property | Value |
|---|---|
| **Mean** | E(X) = e^(μ + σ²/2) |
| **Variance** | Var(X) = e^(2μ+σ²)(e^(σ²) - 1) |
| **Median** | e^μ |
| **Mode** | e^(μ - σ²) |
| **MGF** | Does not exist in closed form |

### 42.3 Properties
1. If X ~ LogNormal, then ln(X) ~ Normal
2. Product of log-normal RVs is log-normal
3. Positively skewed (right-skewed)
4. Used for: stock prices, income distribution, particle sizes

---

# Part 7: Chi-Square Distribution & Tests

## Lectures 43–45 — Chi-Square Distribution Theory
[🎥 Video 43](https://www.youtube.com/watch?v=OCLvVvnFeTY) | [🎥 Video 44](https://www.youtube.com/watch?v=EdssTYjcQvs) | [🎥 Video 45](https://www.youtube.com/watch?v=DXZfE-b5JNo)

### 43.1 Definition
If Z₁, Z₂, ..., Zₙ are independent standard normal RVs, then:
$$\chi^2 = Z_1^2 + Z_2^2 + ... + Z_n^2 \sim \chi^2(n)$$

### 43.2 PDF
$$f(x) = \frac{1}{2^{n/2}\Gamma(n/2)} x^{n/2-1} e^{-x/2}, \quad x > 0$$

### 43.3 Properties

| Property | Value |
|---|---|
| **Mean** | n |
| **Variance** | 2n |
| **Mode** | n - 2 (for n ≥ 2) |
| **MGF** | (1 - 2t)^(-n/2), t < 1/2 |
| **Skewness** | √(8/n) |
| **Kurtosis** | 3 + 12/n |

### 43.4 Important Theorems
1. **Additive Property:** If χ₁² ~ χ²(n₁) and χ₂² ~ χ²(n₂) are independent:
   $$\chi_1^2 + \chi_2^2 \sim \chi^2(n_1 + n_2)$$

2. **Chi-square is a special case of Gamma:** χ²(n) = Gamma(n/2, 1/2)

3. **Limiting Form:** As n → ∞, χ²(n) approaches N(n, 2n)
   More precisely: √(2χ²) - √(2n-1) → N(0, 1)

4. **Sample Variance:** If X₁, ..., Xₙ ~ N(μ, σ²), then:
   $$\frac{(n-1)S^2}{\sigma^2} \sim \chi^2(n-1)$$

---

## Lectures 46–49 — Chi-Square Tests
[🎥 Video 46](https://www.youtube.com/watch?v=BdQVjQAxgjs) | [🎥 Video 47](https://www.youtube.com/watch?v=-yyw-FT2iPM) | [🎥 Video 48](https://www.youtube.com/watch?v=s_cPvnU72g4) | [🎥 Video 49](https://www.youtube.com/watch?v=IPoa9a0dMQY)

### 46.1 Chi-Square Test for Population Variance

**Hypotheses:**
- H₀: σ² = σ₀²
- H₁: σ² ≠ σ₀² (two-tailed)

**Test Statistic:**
$$\chi^2 = \frac{(n-1)S^2}{\sigma_0^2}$$

**Degrees of freedom:** n - 1

**Decision:** Reject H₀ if χ² > χ²_{α/2, n-1} or χ² < χ²_{1-α/2, n-1}

### 47.1 Chi-Square Test for Independence of Attributes

**Test Statistic:**
$$\chi^2 = \sum \frac{(O_i - E_i)^2}{E_i}$$

where Oᵢ = observed frequency, Eᵢ = expected frequency

**Expected Frequency:**
$$E_{ij} = \frac{R_i \times C_j}{N}$$

where Rᵢ = row total, Cⱼ = column total, N = grand total

**Degrees of freedom:** (r - 1)(c - 1) for r×c contingency table

### 48.1 Chi-Square Goodness of Fit Test

Tests whether observed frequency distribution fits a theoretical distribution.

**Test Statistic:**
$$\chi^2 = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i}$$

**Degrees of freedom:** k - 1 - (number of estimated parameters)

### 49.1 Yates' Correction (Continuity Correction)
For 2×2 contingency tables with small expected frequencies:

$$\chi^2 = \sum \frac{(|O_i - E_i| - 0.5)^2}{E_i}$$

**When to use:** When any expected frequency < 5 in a 2×2 table.

**For 2×2 table directly:**
$$\chi^2 = \frac{N(|ad - bc| - N/2)^2}{(a+b)(c+d)(a+c)(b+d)}$$

---

# Part 8: T-Distribution & t-Tests

## Lectures 50–51 — T-Distribution Theory
[🎥 Video 50](https://www.youtube.com/watch?v=ZZiW9rxH7S4) | [🎥 Video 51](https://www.youtube.com/watch?v=hevo6dfRXDo)

### 50.1 Definition
If Z ~ N(0,1) and V ~ χ²(n) are independent, then:
$$t = \frac{Z}{\sqrt{V/n}} \sim t(n)$$

has Student's t-distribution with n degrees of freedom.

### 50.2 PDF
$$f(t) = \frac{\Gamma\left(\frac{n+1}{2}\right)}{\sqrt{n\pi}\,\Gamma\left(\frac{n}{2}\right)} \left(1 + \frac{t^2}{n}\right)^{-\frac{n+1}{2}}, \quad -\infty < t < \infty$$

### 50.3 Properties

| Property | Value |
|---|---|
| **Mean** | 0 (for n > 1) |
| **Variance** | n/(n-2) (for n > 2) |
| **Mode** | 0 |
| **Symmetry** | Symmetric about 0 |
| **Skewness** | 0 |
| **Kurtosis** | 3(n-2)/(n-4) for n > 4 |

### 50.4 Limiting Case
As n → ∞, t(n) → N(0, 1)
- For n ≥ 30, t-distribution ≈ standard normal

### 50.5 Comparison with Normal
- t-distribution has **heavier tails** than normal
- t-distribution is flatter (platykurtic compared to its own limit)
- As degrees of freedom increase, t → Z

---

## Lectures 52–55 — t-Tests (Hypothesis Testing)
[🎥 Video 52](https://www.youtube.com/watch?v=D8l8lmbPQt4) | [🎥 Video 53](https://www.youtube.com/watch?v=jbndvJ5Bvmk) | [🎥 Video 54](https://www.youtube.com/watch?v=Dtp_LB-ui4M) | [🎥 Video 55](https://www.youtube.com/watch?v=7uNmisYNj34)

### 52.1 One-Sample t-Test (Population Mean)

**When to use:** Testing population mean when σ is unknown and n is small (n < 30)

**Hypotheses:** H₀: μ = μ₀ vs H₁: μ ≠ μ₀

**Test Statistic:**
$$t = \frac{\bar{x} - \mu_0}{S/\sqrt{n}} \sim t(n-1)$$

where S = √[Σ(xᵢ - x̄)²/(n-1)]

### 53.1 Two-Sample t-Test (Difference of Means)

**When to use:** Comparing means of two independent populations (σ₁ = σ₂ unknown)

**Test Statistic:**
$$t = \frac{\bar{x}_1 - \bar{x}_2}{S_p\sqrt{\frac{1}{n_1} + \frac{1}{n_2}}}$$

**Pooled Standard Deviation:**
$$S_p = \sqrt{\frac{(n_1-1)S_1^2 + (n_2-1)S_2^2}{n_1 + n_2 - 2}}$$

**Degrees of freedom:** n₁ + n₂ - 2

### 54.1 Paired t-Test

**When to use:** Comparing two related/matched samples (before-after, paired observations)

**Test Statistic:**
$$t = \frac{\bar{d}}{S_d/\sqrt{n}}$$

where d = difference of paired observations, d̄ = mean of differences, Sₐ = SD of differences

**Degrees of freedom:** n - 1

### 55.1 t-Test for Correlation Coefficient

**Hypotheses:** H₀: ρ = 0 (no linear correlation)

**Test Statistic:**
$$t = \frac{r\sqrt{n-2}}{\sqrt{1 - r^2}}$$

**Degrees of freedom:** n - 2

**Decision:** Reject H₀ if |t| > t_{α/2, n-2}

---

# Part 9: F-Distribution & Fisher's Z

## Lectures 56–58 — F-Distribution & F-Test
[🎥 Video 56](https://www.youtube.com/watch?v=RlCYTIU23qA) | [🎥 Video 57](https://www.youtube.com/watch?v=3ogzI0FliMY) | [🎥 Video 58](https://www.youtube.com/watch?v=t-P-Jc4mQSY)

### 56.1 Definition
If U ~ χ²(n₁) and V ~ χ²(n₂) are independent, then:
$$F = \frac{U/n_1}{V/n_2} \sim F(n_1, n_2)$$

### 56.2 PDF
$$f(x) = \frac{1}{B(n_1/2, n_2/2)} \cdot \left(\frac{n_1}{n_2}\right)^{n_1/2} \cdot \frac{x^{n_1/2 - 1}}{(1 + n_1 x/n_2)^{(n_1+n_2)/2}}, \quad x > 0$$

### 56.3 Properties

| Property | Value |
|---|---|
| **Mean** | n₂/(n₂-2), n₂ > 2 |
| **Variance** | 2n₂²(n₁+n₂-2)/[n₁(n₂-2)²(n₂-4)], n₂ > 4 |
| **Mode** | [(n₁-2)/n₁]·[n₂/(n₂+2)], n₁ > 2 |
| **Range** | (0, ∞) |

### 56.4 Important Properties
1. If F ~ F(n₁, n₂), then 1/F ~ F(n₂, n₁)
2. F_{α}(n₁, n₂) = 1/F_{1-α}(n₂, n₁)
3. If t ~ t(n), then t² ~ F(1, n)
4. F is always positive (ratio of positive quantities)

### 58.1 F-Test (Variance Ratio Test)

**Purpose:** Test equality of two population variances

**Hypotheses:** H₀: σ₁² = σ₂² vs H₁: σ₁² ≠ σ₂²

**Test Statistic:**
$$F = \frac{S_1^2}{S_2^2} \quad \text{(larger variance in numerator)}$$

**Degrees of freedom:** (n₁-1, n₂-1)

**Decision:** Reject H₀ if F > F_{α/2}(n₁-1, n₂-1)

---

## Lectures 59–61 — Fisher's Z Distribution & Tests
[🎥 Video 59](https://www.youtube.com/watch?v=s6l8riDtLqo) | [🎥 Video 60](https://www.youtube.com/watch?v=IUtNsw8C1ak) | [🎥 Video 61](https://www.youtube.com/watch?v=WzrOZKqoXKY)

### 59.1 Fisher's Z Transformation
For a sample correlation coefficient r:
$$Z = \frac{1}{2} \ln\left(\frac{1+r}{1-r}\right) = \tanh^{-1}(r)$$

### 59.2 Distribution of Z
For large n, Z is approximately normal:
$$Z \sim N\left(\frac{1}{2}\ln\frac{1+\rho}{1-\rho}, \; \frac{1}{n-3}\right)$$

### 59.3 Fisher's Z Distribution (from F)
If F ~ F(n₁, n₂), define:
$$z = \frac{1}{2}\ln F$$

This z follows Fisher's Z distribution.

### 60.1 Testing H₀: ρ = ρ₀ (specific value)

**Test Statistic:**
$$Z_{test} = \frac{Z_r - Z_{\rho_0}}{\sqrt{1/(n-3)}}$$

where Z_r = (1/2)ln[(1+r)/(1-r)] and Z_{ρ₀} = (1/2)ln[(1+ρ₀)/(1-ρ₀)]

Compare with standard normal critical values.

### 61.1 Testing Equality of Two Correlation Coefficients

**H₀: ρ₁ = ρ₂**

**Test Statistic:**
$$Z_{test} = \frac{Z_{r_1} - Z_{r_2}}{\sqrt{\frac{1}{n_1-3} + \frac{1}{n_2-3}}}$$

Compare with standard normal critical values.

---

# Part 10: Large Sample Tests & ANOVA

## Lectures 62–65 — Large Sample Tests (Z-Tests)
[🎥 Video 62](https://www.youtube.com/watch?v=oX0YXojQwEc) | [🎥 Video 63](https://www.youtube.com/watch?v=4pYYO6oa5lc) | [🎥 Video 64](https://www.youtube.com/watch?v=IgY7xGADWSo) | [🎥 Video 65](https://www.youtube.com/watch?v=aA581refl5Y)

### 62.1 Z-Test for Population Mean

**When to use:** n ≥ 30 (large sample), or σ known

**Test Statistic:**
$$Z = \frac{\bar{x} - \mu_0}{\sigma/\sqrt{n}}$$

If σ unknown, use S (sample SD) for large samples.

### 63.1 Z-Test for Difference of Two Means

**Test Statistic:**
$$Z = \frac{(\bar{x}_1 - \bar{x}_2) - (\mu_1 - \mu_2)_0}{\sqrt{\frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}}}$$

Under H₀: μ₁ = μ₂:
$$Z = \frac{\bar{x}_1 - \bar{x}_2}{\sqrt{\frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}}}$$

### 64.1 Z-Test for Population Proportion

**Test Statistic:**
$$Z = \frac{\hat{p} - p_0}{\sqrt{\frac{p_0(1-p_0)}{n}}}$$

where p̂ = x/n (sample proportion), p₀ = hypothesized proportion

### 65.1 Z-Test for Difference of Two Proportions

**Test Statistic:**
$$Z = \frac{\hat{p}_1 - \hat{p}_2}{\sqrt{\hat{p}(1-\hat{p})\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}}$$

where p̂ = (x₁ + x₂)/(n₁ + n₂) (pooled proportion)

### Common Critical Values for Z-Tests

| Significance Level (α) | One-tailed | Two-tailed |
|---|---|---|
| 0.10 | ±1.28 | ±1.645 |
| 0.05 | ±1.645 | ±1.96 |
| 0.01 | ±2.33 | ±2.576 |

---

## Lecture 66 — Hypothesis Testing | Type 1 & Type 2 Errors
[🎥 Video](https://www.youtube.com/watch?v=Dn0sx0aRQ_E)

### 66.1 Hypothesis Testing Framework

| Term | Definition |
|---|---|
| **Null Hypothesis (H₀)** | The hypothesis being tested (status quo) |
| **Alternative Hypothesis (H₁)** | The claim we want to establish |
| **Test Statistic** | A value calculated from sample data |
| **Critical Region** | Set of values leading to rejection of H₀ |
| **Significance Level (α)** | P(reject H₀ \| H₀ is true) |

### 66.2 Types of Errors

| | H₀ True | H₀ False |
|---|---|---|
| **Reject H₀** | Type I Error (α) | Correct Decision (Power) |
| **Fail to Reject H₀** | Correct Decision (1-α) | Type II Error (β) |

### 66.3 Key Definitions

| Term | Symbol | Definition |
|---|---|---|
| **Type I Error** | α | Rejecting H₀ when it is true (false positive) |
| **Type II Error** | β | Failing to reject H₀ when it is false (false negative) |
| **Power of Test** | 1 - β | Probability of correctly rejecting a false H₀ |
| **Level of Significance** | α | Maximum P(Type I error) we are willing to accept |

### 66.4 Relationship Between α and β
- Decreasing α → increases β (and vice versa)
- Increasing sample size n → decreases both α and β
- The only way to reduce both simultaneously is to increase n

### 66.5 P-Value
The **p-value** is the probability of obtaining a test statistic at least as extreme as the one observed, assuming H₀ is true.

**Decision Rule:** Reject H₀ if p-value < α

### 66.6 Types of Tests

| Type | H₁ | Rejection Region |
|---|---|---|
| **Right-tailed** | μ > μ₀ | Test stat > critical value |
| **Left-tailed** | μ < μ₀ | Test stat < -critical value |
| **Two-tailed** | μ ≠ μ₀ | \|Test stat\| > critical value |

---

## Lecture 67 — ANOVA (Analysis of Variance)
[🎥 Video](https://www.youtube.com/watch?v=foDm8FeT2hg)

### 67.1 Purpose
ANOVA tests whether the means of **three or more** groups are equal.

**H₀:** μ₁ = μ₂ = ... = μₖ (all group means are equal)
**H₁:** At least one mean is different

### 67.2 One-Way ANOVA (Completely Randomized Design - CRD)

**Model:** Xᵢⱼ = μ + αᵢ + eᵢⱼ

where:
- μ = overall mean
- αᵢ = effect of i-th treatment
- eᵢⱼ ~ N(0, σ²) = random error

### 67.3 ANOVA Table

| Source | SS | df | MS | F |
|---|---|---|---|---|
| **Between Groups (Treatment)** | SSB = Σnᵢ(x̄ᵢ - x̄)² | k - 1 | MSB = SSB/(k-1) | F = MSB/MSW |
| **Within Groups (Error)** | SSW = ΣΣ(xᵢⱼ - x̄ᵢ)² | N - k | MSW = SSW/(N-k) | |
| **Total** | SST = ΣΣ(xᵢⱼ - x̄)² | N - 1 | | |

where k = number of groups, N = total observations, nᵢ = observations in group i

### 67.4 Key Relationship
$$SST = SSB + SSW$$
(Total variation = Between-group + Within-group)

### 67.5 Computation Formulas

**Correction Factor:** CF = T²/N where T = grand total

**SST** = Σx²ᵢⱼ - CF

**SSB** = Σ(Tᵢ²/nᵢ) - CF where Tᵢ = total of i-th group

**SSW** = SST - SSB

### 67.6 Decision
Compare F = MSB/MSW with F_{α}(k-1, N-k)
- If F > F_critical → Reject H₀ (means are significantly different)
- If F ≤ F_critical → Do not reject H₀

### 67.7 Assumptions of ANOVA
1. **Independence:** Observations are independent
2. **Normality:** Each group follows a normal distribution
3. **Homogeneity of Variance:** σ₁² = σ₂² = ... = σₖ² (equal variances)

### 67.8 Types of ANOVA

| Type | Design | Factors |
|---|---|---|
| **One-Way ANOVA** | CRD | 1 factor |
| **Two-Way ANOVA** | RBD | 2 factors |
| **Two-Way with Interaction** | Factorial | 2+ factors with interaction |

### 67.9 Example
Three fertilizers tested on crop yield (4 plots each):

| Fertilizer A | Fertilizer B | Fertilizer C |
|---|---|---|
| 45 | 50 | 55 |
| 40 | 48 | 58 |
| 42 | 52 | 52 |
| 43 | 50 | 55 |

**Step 1:** T_A = 170, T_B = 200, T_C = 220, T = 590, N = 12
**Step 2:** CF = 590²/12 = 29008.33
**Step 3:** SSB = (170²/4 + 200²/4 + 220²/4) - CF = 29325 - 29008.33 = **316.67**
**Step 4:** SST = Σx² - CF = (all values squared and summed) - CF
**Step 5:** SSW = SST - SSB
**Step 6:** Compute MSB, MSW, and F ratio
**Step 7:** Compare with F_{0.05}(2, 9)

---

# 📋 Quick Reference: Distribution Summary Table

| Distribution | PMF/PDF | Mean | Variance | MGF |
|---|---|---|---|---|
| **Binomial** B(n,p) | ⁿCᵣ pʳqⁿ⁻ʳ | np | npq | (q + pe^t)ⁿ |
| **Poisson** P(λ) | e⁻λ λʳ/r! | λ | λ | e^(λ(e^t-1)) |
| **Normal** N(μ,σ²) | (1/σ√2π)e^(-(x-μ)²/2σ²) | μ | σ² | e^(μt+σ²t²/2) |
| **Uniform** U(a,b) | 1/(b-a) | (a+b)/2 | (b-a)²/12 | (e^bt-e^at)/[t(b-a)] |
| **Exponential** Exp(λ) | λe^(-λx) | 1/λ | 1/λ² | λ/(λ-t) |
| **Gamma** Γ(α,β) | (β^α/Γ(α))x^(α-1)e^(-βx) | α/β | α/β² | (β/(β-t))^α |
| **Beta₁** Beta(α,β) | x^(α-1)(1-x)^(β-1)/B(α,β) | α/(α+β) | αβ/[(α+β)²(α+β+1)] | — |
| **Chi-Square** χ²(n) | Special Gamma | n | 2n | (1-2t)^(-n/2) |
| **t** t(n) | See §50.2 | 0 | n/(n-2) | — |
| **F** F(n₁,n₂) | See §56.2 | n₂/(n₂-2) | Complex | — |
| **Cauchy** | 1/[π(1+x²)] | DNE | DNE | DNE |
| **Laplace** | (1/2b)e^(-\|x-μ\|/b) | μ | 2b² | e^(μt)/(1-b²t²) |
| **Weibull** | (β/α)(x/α)^(β-1)e^(-(x/α)^β) | αΓ(1+1/β) | Complex | — |
| **Log-Normal** | See §42.1 | e^(μ+σ²/2) | Complex | DNE |

---

# 📋 Quick Reference: Hypothesis Tests Summary

| Test | Statistic | Distribution | When to Use |
|---|---|---|---|
| **Z-test (mean)** | (x̄-μ₀)/(σ/√n) | N(0,1) | Large sample, σ known |
| **t-test (mean)** | (x̄-μ₀)/(S/√n) | t(n-1) | Small sample, σ unknown |
| **Paired t-test** | d̄/(Sₐ/√n) | t(n-1) | Paired/matched samples |
| **Two-sample t** | (x̄₁-x̄₂)/(Sₚ√(1/n₁+1/n₂)) | t(n₁+n₂-2) | Two independent means |
| **F-test** | S₁²/S₂² | F(n₁-1, n₂-1) | Two variances |
| **χ² (variance)** | (n-1)S²/σ₀² | χ²(n-1) | Population variance |
| **χ² (GoF)** | Σ(O-E)²/E | χ²(k-1-p) | Goodness of fit |
| **χ² (independence)** | Σ(O-E)²/E | χ²((r-1)(c-1)) | Contingency table |
| **Z (proportion)** | (p̂-p₀)/√(p₀q₀/n) | N(0,1) | Large sample proportion |
| **ANOVA (F)** | MSB/MSW | F(k-1, N-k) | Compare k means |

---

> **Notes compiled from:** [Statistics and Probability Playlist by GP Sir](https://www.youtube.com/playlist?list=PLU6SqdYcYsfJPF-4HphQQ8OceDtqhlSW8)  
> **Total Lectures:** 67  
> **Topics:** Probability, Random Variables, Discrete & Continuous Distributions, Correlation, Regression, Curve Fitting, Hypothesis Testing, Chi-Square, t-test, F-test, ANOVA
