# Probability for Computing — DSC-06 Revision Notes

> Quick-reference revision guide covering all 18 practical sections.
> Each topic includes: **mathematical formula**, **Excel formula**, and key viva points.

---

## 📑 Table of Contents

1. [Quick Definitions Cheat Sheet](#-quick-definitions-cheat-sheet)
2. [Excel Walkthrough — Discrete (Binomial)](#-excel-walkthrough--discrete-binomial-distribution)
3. [Excel Walkthrough — Continuous (Normal)](#-excel-walkthrough--continuous-normal-distribution)
4. [Section-by-Section Notes](#-section-by-section-notes)
5. [Distribution Comparison Summary](#-distribution-comparison-summary)
6. [Common Viva Questions](#-common-viva-questions)

---

## 🎯 Quick Definitions Cheat Sheet

| Term | One-line Definition |
|---|---|
| **Random Variable** | A variable whose value is determined by the outcome of a random experiment. |
| **PMF** | Probability Mass Function — for discrete random variables; gives `P(X = k)`. |
| **PDF** | Probability Density Function — for continuous random variables; `P(a ≤ X ≤ b) = ∫f(x)dx`. |
| **CDF** | Cumulative Distribution Function — `F(x) = P(X ≤ x)`. |
| **Expectation E(X)** | The mean / long-run average value of the random variable. |
| **Variance V(X)** | Average squared deviation from the mean; measures spread. |
| **Bernoulli Trial** | A single experiment with only two outcomes: success (p) or failure (1−p). |
| **Independent Events** | The occurrence of one does not affect the probability of the other. |
| **Skewness** | Asymmetry of a distribution; +ve = tail to right, −ve = tail to left. |
| **Covariance** | Measures direction of linear relationship between two variables; range (−∞, +∞). |
| **Correlation** | Standardized covariance; measures strength + direction; range [−1, +1]. |
| **Entropy H(X)** | Average uncertainty/information in a random variable, measured in bits (base 2). |

---

## 🔢 Excel Walkthrough — Discrete (Binomial Distribution)

> **Goal:** Plot the binomial distribution for n = 8, p = 0.5

### Step-by-step procedure

**Step 1 — Open Excel and label the parameters**
- In cell `A1`, type: `n (Number of Trials)`
- In cell `B1`, type: `8`
- In cell `A2`, type: `p (Success Probability)`
- In cell `B2`, type: `0.5`

**Step 2 — Create the data table headers**
- In cell `A4`, type: `k (Successes)`
- In cell `B4`, type: `Binomial P(k)`

**Step 3 — Enter values of k from 0 to n**
- In cell `A5` to `A13`, enter integers `0, 1, 2, 3, 4, 5, 6, 7, 8`

**Step 4 — Apply the BINOM.DIST formula**
- Click on cell `B5` and type:
  ```excel
  =BINOM.DIST(A5, $B$1, $B$2, FALSE)
  ```
  > 💡 The `$` signs lock the cell references so they don't shift when you drag the formula down.

**Step 5 — Drag the formula down**
- Click on `B5`, hover over the bottom-right corner until you see a `+` symbol
- Drag down to `B13` — the formula auto-fills for k = 1 to 8

**Step 6 — Insert the chart**
- Select the range `A4:B13` (including headers)
- Go to the **Insert** tab on the ribbon
- Click **Insert Column or Bar Chart** → choose **Clustered Column**
- A bar chart appears showing the binomial distribution

**Step 7 — Format the chart**
- Click the chart title and rename it to: `Binomial Distribution (n=8, p=0.5)`
- Click on the X-axis label and rename to: `Number of Successes (k)`
- Click on the Y-axis label and rename to: `Probability P(k)`

**Step 8 — Verify the result**
- For `n=8, p=0.5`, the distribution should be **symmetric**, with the highest bar at `k = 4` (value ≈ 0.2734)
- All probabilities should sum to 1

---

## 📈 Excel Walkthrough — Continuous (Normal Distribution)

> **Goal:** Plot the normal distribution for a dataset of employee incentives ranging from 1000 to 25000

### Step-by-step procedure

**Step 1 — Set up the dataset**
- In cell `A1`, type: `Employee` | In `B1`: `Incentive` | In `C1`: `Normal f(x)`
- In `A2:A26`, enter `EMP1` through `EMP25`
- In `B2:B26`, enter values `1000, 2000, 3000, …, 25000`

**Step 2 — Calculate the mean**
- In cell `E1`, type the label: `mean`
- In cell `F1`, type: `=AVERAGE(B2:B26)` → result: `13000`

**Step 3 — Calculate the standard deviation**
- In cell `E2`, type the label: `std`
- In cell `F2`, type: `=STDEV(B2:B26)` → result: `≈ 7359.80`

**Step 4 — Apply the NORM.DIST formula**
- Click on cell `C2` and type:
  ```excel
  =NORM.DIST(B2, $F$1, $F$2, FALSE)
  ```
  > 💡 `FALSE` returns the PDF value at that point; `TRUE` would return the CDF.

**Step 5 — Drag the formula down**
- Drag `C2` down to `C26` — Excel auto-fills the formula for every employee's incentive

**Step 6 — Insert the chart**
- Select the range `B1:C26` (Incentive + Normal f(x), with headers)
- Go to **Insert** → **Insert Line or Area Chart** → choose **Line**

**Step 7 — Format the chart**
- Title: `Normal Distribution (mean=13000, S.D.≈7359.80)`
- X-axis: `Incentive` | Y-axis: `Density f(x)`

**Step 8 — Verify the result**
- The curve should be a perfect symmetric **bell shape**, peaking at the mean (13000)
- The curve should be centred such that ~68% of the area lies within μ ± σ (i.e., between 5640 and 20360)

---

## 📚 Section-by-Section Notes

### 1️⃣ Binomial Distribution

**Definition:** Discrete distribution describing the number of successes in `n` independent Bernoulli trials, each with success probability `p`.

**Mathematical Formula (PMF):**
```
P(X = k) = C(n, k) · pᵏ · (1 − p)ⁿ⁻ᵏ
```
Where `C(n, k) = n! / (k! · (n−k)!)`

**Mean and Variance:**
```
μ = E(X) = np
σ² = V(X) = np(1 − p)
```

**Excel Formula:**
```excel
=BINOM.DIST(number_s, trials, probability_s, cumulative)
```
- `number_s` = k (number of successes)
- `trials` = n
- `probability_s` = p
- `cumulative` = `FALSE` for PMF, `TRUE` for CDF

**Skewness Behaviour:**
- `p = 0.5` → symmetric
- `p < 0.5` → right-skewed (tail on right)
- `p > 0.5` → left-skewed (tail on left)

---

### 2️⃣ Multinomial Distribution

**Definition:** Generalisation of the binomial to **more than 2 outcomes** per trial. Each trial yields one of `k` possible outcomes with probabilities `p₁, p₂, …, pₖ` (summing to 1).

**Mathematical Formula:**
```
P(X₁=x₁, …, Xₖ=xₖ) = [n! / (x₁! · x₂! · … · xₖ!)] · p₁^x₁ · p₂^x₂ · … · pₖ^xₖ
```

**Constraints:** `Σxᵢ = n` and `Σpᵢ = 1`

**Covariance:** `Cov(Xᵢ, Xⱼ) = −n · pᵢ · pⱼ` for `i ≠ j`

**Excel Formula:**
```excel
Multinomial coefficient = MULTINOMIAL(X1, X2, X3)
Probability = MULTINOMIAL(X1, X2, X3) * p1^X1 * p2^X2 * p3^X3
```

---

### 3️⃣ Poisson Distribution

**Definition:** Discrete distribution giving the probability of a specified number of events occurring in a fixed time/space window, given a known average rate `λ`.

**Mathematical Formula (PMF):**
```
P(X = k) = (e^(−λ) · λᵏ) / k!
```

**Mean and Variance (note: equal!):**
```
μ = E(X) = λ
σ² = V(X) = λ
σ = √λ
```

**Excel Formula:**
```excel
=POISSON.DIST(k, λ, FALSE)   // for PMF
=POISSON.DIST(k, λ, TRUE)    // for CDF
```

**Real-life uses:** Customer arrivals, calls per hour, defects per page, accidents per day.

---

### 4️⃣ Geometric Distribution

**Definition:** Discrete distribution giving the probability of `k` failures **before** the first success in a sequence of Bernoulli trials.

**Mathematical Formula (PMF):**
```
P(X = k) = (1 − p)ᵏ · p
```

**Mean and Variance:**
```
μ = E(X) = 1/p
σ² = V(X) = (1 − p) / p²
```

**Excel Formula:**
```excel
=(1 - p)^k * p
```

**Three Key Assumptions:**
- Trials are independent
- Each trial has only 2 outcomes (success/failure)
- Probability `p` is constant across all trials

---

### 5️⃣ Uniform Distribution

**Definition:** Continuous distribution where every value in the range `[a, b]` is equally likely. Also called **rectangular distribution**.

**Mathematical Formula (PDF):**
```
f(x) = 1 / (b − a)    for a ≤ x ≤ b
f(x) = 0              otherwise
```

**Mean and Variance:**
```
μ = (a + b) / 2
σ² = (b − a)² / 12
```

**Excel Formula (probability over sub-interval):**
```excel
P(x1 ≤ X ≤ x2) = (x2 - x1) / (b - a)
```

---

### 6️⃣ Exponential Distribution

**Definition:** Continuous distribution modelling **waiting time** until an event occurs, where events happen at a constant rate `λ`.

**Mathematical Formula (PDF):**
```
f(x) = λ · e^(−λx)    for x ≥ 0
f(x) = 0              for x < 0
```

**Mean and Variance:**
```
μ = E(X) = 1/λ
σ² = V(X) = 1/λ²
```

**Excel Formula:**
```excel
=EXPON.DIST(x, λ, FALSE)   // PDF
=EXPON.DIST(x, λ, TRUE)    // CDF
```

**Real-life uses:** Time until next customer, battery life, equipment breakdown time.

**Key property:** Memoryless — `P(X > s+t | X > s) = P(X > t)`

---

### 7️⃣ Normal Distribution

**Definition:** Continuous symmetric bell-shaped distribution defined by mean `μ` and standard deviation `σ`. Most important distribution in statistics due to the Central Limit Theorem.

**Mathematical Formula (PDF):**
```
f(x) = [1 / (σ · √(2π))] · e^(−½ · ((x − μ) / σ)²)
```

**Excel Formula:**
```excel
=NORM.DIST(x, mean, standard_deviation, FALSE)   // PDF
=NORM.DIST(x, mean, standard_deviation, TRUE)    // CDF
```

**Properties:**
- Mean = Median = Mode
- Total area under curve = 1
- Symmetric around the mean
- Unimodal (one peak)
- Empirical Rule: ~68% within μ ± σ, ~95% within μ ± 2σ, ~99.7% within μ ± 3σ

---

### 8️⃣ Cumulative Distribution Function (CDF)

**Definition:** `F(x) = P(X ≤ x)` — the total probability accumulated up to point `x`.

**Properties:**
- `F(x)` is monotonically increasing (never decreases)
- `F(−∞) = 0` and `F(+∞) = 1`
- `P(a ≤ X ≤ b) = F(b) − F(a)`
- The point where `F(x) = 0.5` is the **median**

**Excel Formulas:**
```excel
=NORM.DIST(x, mean, sd, TRUE)      // Normal CDF
=EXPON.DIST(x, λ, TRUE)            // Exponential CDF
```

**Shape:**
- Normal CDF → smooth S-shape (ogive)
- Exponential CDF → rises sharply, then flattens near 1

---

### 9️⃣ Distance Between Distributions (Euclidean)

**Definition:** Numerical measure of how different two probability distributions are when treated as vectors of values.

**Formula:**
```
Euclidean Distance = |X − Y| = √( Σᵢ₌₁ⁿ (xᵢ − yᵢ)² )
```

**Excel Formula:**
```excel
=SQRT(SUMXMY2(array_X, array_Y))
```

**Interpretation:**
- Small distance → distributions are similar
- Large distance → distributions are clearly distinct

---

### 🔟 Application — Binomial Distribution

**Setup:** Used when you have a fixed number of trials, each with two outcomes, and want to find the probability of a specific number of "successes."

**Example structure:**
- Define what counts as success
- Identify `n` (sample size) and `p` (claimed probability)
- Use `BINOM.DIST` to compute probability of observed outcome
- If observed probability is very low → strong evidence against the claim

**Common viva angle:** Hypothesis testing logic — comparing observed proportion to claimed proportion.

---

### 1️⃣1️⃣ Application — Poisson Distribution

**Setup:** Used when events arrive randomly at a known average rate, and you want the probability of a specific count in a window.

**Example structure:**
- Identify λ (mean rate per window)
- Use `POISSON.DIST(k, λ, FALSE)` for exact probability
- Use `1 - POISSON.DIST(k, λ, TRUE)` for `P(X > k)`

**Typical setting:** Customer arrivals per minute, calls per hour, items issued per interval.

---

### 1️⃣2️⃣ Application — Normal Distribution

**Setup:** Used when measuring continuous quantities that cluster around a mean (manufacturing tolerances, test scores, biological measurements).

**Example structure:**
- Collect sample data → compute `μ` and `σ`
- Fit normal distribution: check if histogram resembles bell curve
- Use `NORM.DIST` to find density or cumulative probability at any point

---

### 1️⃣3️⃣ Bivariate Data, Scatter Plot & Covariance

**Bivariate Analysis:** Statistical analysis of two variables together to study their relationship.

**Three techniques:**
1. Scatter plots
2. Correlation coefficient
3. Simple Linear Regression / Bivariate frequency distribution

**Covariance Formula:**
```
Cov(X, Y) = [ Σ (xᵢ − x̄)(yᵢ − ȳ) ] / n
```

**Excel Formulas:**
```excel
=COVARIANCE.P(array1, array2)    // Population covariance
=COVARIANCE.S(array1, array2)    // Sample covariance
=CORREL(array1, array2)          // Pearson correlation
=PEARSON(array1, array2)         // Same as CORREL
```

**Covariance vs Correlation:**

| Property | Covariance | Correlation |
|---|---|---|
| Range | (−∞, +∞) | [−1, +1] |
| Indicates | Direction only | Strength + direction |
| Scale-sensitive? | Yes | No |
| Type | Unscaled | Scaled (standardised) |

---

### 1️⃣4️⃣ Karl Pearson's Correlation Coefficient

**Definition:** Measures the **linear** association between two variables.

**Formula:**
```
r = Σ(xᵢ − x̄)(yᵢ − ȳ) / √[ Σ(xᵢ − x̄)² · Σ(yᵢ − ȳ)² ]
```

**Interpretation:**
- `r = +1` → perfect positive linear relationship
- `r = −1` → perfect negative linear relationship
- `r = 0` → no linear relationship (but could still have a non-linear relationship!)
- `|r| > 0.7` → strong correlation
- `0.3 < |r| < 0.7` → moderate
- `|r| < 0.3` → weak

**Excel Formula:**
```excel
=PEARSON(array1, array2)
=CORREL(array1, array2)    // Same result
```

---

### 1️⃣5️⃣ Correlation for a Bivariate Frequency Distribution

**Setup:** When data is presented as a **two-way frequency table** with class intervals on both axes.

**Method:**
1. Use marginal totals along rows (X-marginal) and columns (Y-marginal)
2. Treat each cell's frequency as a weight
3. Compute weighted means, variances, and covariance
4. Apply Pearson's formula

**Output:** Correlation coefficients along X-axis and Y-axis directions reveal the joint variation pattern.

---

### 1️⃣6️⃣ Random Numbers — Discrete Distributions

**Method:** Combine the **inverse-CDF** of a distribution with the uniform `RAND()` generator.

**Excel Formulas:**
```excel
=BINOM.INV(1, P, RAND())     // Bernoulli draw (0 or 1)
=BINOM.INV(n, P, RAND())     // Binomial draw
```

**Logic:** `RAND()` generates a uniform random number in [0, 1], and `BINOM.INV` returns the smallest value `k` such that the binomial CDF at `k` ≥ that random number.

---

### 1️⃣7️⃣ Random Numbers — Continuous Distributions

**Excel Formula (Normal):**
```excel
=NORMINV(RAND(), mean, standard_deviation)
```

**Logic:** `RAND()` produces a uniform probability `u` in [0, 1]. `NORMINV` finds the value `x` such that the normal CDF at `x` equals `u` — this is the inverse-CDF method.

**For Uniform:** `=a + (b - a) * RAND()`

---

### 1️⃣8️⃣ Entropy

**Definition:** Average amount of **information, surprise, or uncertainty** in a random variable's possible outcomes.

**Formula:**
```
H(X) = − Σ P(x) · log₂ P(x)
```

**Units:**
- Base 2 → **bits**
- Base e → **nats**
- Base 10 → **hartleys**

**Key Properties:**
- Maximum when all outcomes are equally likely
- Zero when one outcome is certain
- For a binary variable, H is maximised at `P = 0.5` (`H = 1 bit`)

**Excel Formula:**
```excel
=-P*LOG(P, 2) - (1-P)*LOG(1-P, 2)
```

---

## 📊 Distribution Comparison Summary

| Distribution | Type | Parameters | Mean | Variance | Excel Function | Used For |
|---|---|---|---|---|---|---|
| **Bernoulli** | Discrete | `p` | `p` | `p(1−p)` | `BINOM.DIST(k, 1, p, FALSE)` | Single yes/no trial |
| **Binomial** | Discrete | `n, p` | `np` | `np(1−p)` | `BINOM.DIST` | # successes in n trials |
| **Multinomial** | Discrete | `n, p₁…pₖ` | `npᵢ` | `npᵢ(1−pᵢ)` | `MULTINOMIAL` | # of each outcome in n trials |
| **Poisson** | Discrete | `λ` | `λ` | `λ` | `POISSON.DIST` | Events per fixed interval |
| **Geometric** | Discrete | `p` | `1/p` | `(1−p)/p²` | `(1-p)^k * p` | Failures before 1st success |
| **Uniform** | Continuous | `a, b` | `(a+b)/2` | `(b−a)²/12` | `(x2-x1)/(b-a)` | All values equally likely |
| **Exponential** | Continuous | `λ` | `1/λ` | `1/λ²` | `EXPON.DIST` | Waiting time between events |
| **Normal** | Continuous | `μ, σ` | `μ` | `σ²` | `NORM.DIST` | Bell-curve measurements |

---

## 🎓 Common Viva Questions

**Q1. What's the difference between PMF and PDF?**
- **PMF** is for discrete random variables — gives `P(X = k)` exactly.
- **PDF** is for continuous random variables — value at a single point is 0; probability comes from area under the curve over an interval.

**Q2. When does Binomial approximate to Poisson?**
- When `n` is large and `p` is small, with `λ = np` fixed (typically `n ≥ 20, p ≤ 0.05`).

**Q3. When does Binomial approximate to Normal?**
- When `np ≥ 5` and `n(1−p) ≥ 5` (de Moivre–Laplace theorem).

**Q4. What is the Central Limit Theorem (CLT)?**
- The sample mean of a large number of independent random variables tends towards a normal distribution, regardless of the original distribution's shape.

**Q5. Why is `p = 0.5` special for the Binomial?**
- It's the only value of `p` that makes the distribution perfectly symmetric, regardless of `n`.

**Q6. Why are the mean and variance of Poisson both equal to λ?**
- It's a unique property derived from the Poisson PMF; this is in fact a defining feature of the distribution.

**Q7. What does a correlation of 0 mean?**
- No **linear** relationship — but there could still be a **non-linear** relationship between the variables (e.g., quadratic).

**Q8. What is the range of probabilities?**
- Always between 0 and 1, inclusive: `0 ≤ P(X) ≤ 1`.

**Q9. Difference between FALSE and TRUE in Excel distribution functions?**
- `FALSE` → returns the PMF/PDF value at that point (probability or density).
- `TRUE` → returns the CDF value (cumulative probability up to that point).

**Q10. Why is entropy maximised for a uniform distribution?**
- Because uniformity = maximum uncertainty about which outcome will occur. Once one outcome becomes more likely than others, the uncertainty (and so entropy) decreases.

---

## 📌 Last-minute Reminders

- **All probabilities must sum to 1** — quick sanity check for any distribution.
- For Excel formulas, **use `$` for absolute references** when locking parameter cells.
- **Cumulative = TRUE** gives `P(X ≤ x)`; **Cumulative = FALSE** gives the density/probability at that exact point.
- **Charts:** Bar chart for discrete distributions; Line chart for continuous distributions.
- **Always label axes** and give the chart a clear title.
- For applications, **state the assumptions** (independence, constant probability) before applying the formula.

---

*Compiled for DSC-06: Probability for Computing — Practical Revision*
