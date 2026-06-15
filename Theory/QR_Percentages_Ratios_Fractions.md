# Quantitative Reasoning: Percentages, Ratios & Fractions

**Session:** 018–019  
**Topic:** Percent operations, ratio relationships, fraction arithmetic  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Advanced Math Paper, Ratios & Percentages sections

---

## I. Fractions: Foundational Operations

### Equality and Simplification

Two fractions are equal if:

$$\frac{a}{b} = \frac{c}{d} \iff ad = bc$$

**Cross-multiplication:** To verify equality, cross-multiply.

**Simplification:** Reduce $\frac{a}{b}$ by dividing numerator and denominator by their GCD.

**Example:** $\frac{12}{18} = \frac{12 \div 6}{18 \div 6} = \frac{2}{3}$

### Addition and Subtraction

$$\frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}$$

$$\frac{a}{b} - \frac{c}{d} = \frac{ad - bc}{bd}$$

**Optimized:** Find the least common denominator (LCD) instead of using $bd$.

**Example:** $\frac{1}{3} + \frac{1}{4} = \frac{4}{12} + \frac{3}{12} = \frac{7}{12}$ (LCD = 12)

### Multiplication

$$\frac{a}{b} \times \frac{c}{d} = \frac{ac}{bd}$$

Simply multiply numerators and denominators.

**Example:** $\frac{2}{3} \times \frac{3}{5} = \frac{6}{15} = \frac{2}{5}$

### Division

$$\frac{a}{b} \div \frac{c}{d} = \frac{a}{b} \times \frac{d}{c} = \frac{ad}{bc}$$

**Rule:** Invert the divisor and multiply.

**Example:** $\frac{2}{3} \div \frac{4}{5} = \frac{2}{3} \times \frac{5}{4} = \frac{10}{12} = \frac{5}{6}$

---

## II. Ratios

A **ratio** compares two quantities. The ratio $a : b$ means $\frac{a}{b}$ in fractional form.

### Equivalent Ratios

$$a : b = ka : kb \quad (k > 0)$$

Ratios are proportional if they scale by the same factor.

**Example:** $2 : 3 = 4 : 6 = 6 : 9$ (all represent $\frac{2}{3}$)

### Ratio in a Whole

If a quantity is divided in the ratio $a : b$, the two parts are:

$$P_1 = \frac{a}{a+b} \times T$$
$$P_2 = \frac{b}{a+b} \times T$$

**Example:** $50 is divided in ratio $2 : 3$.

$$P_1 = \frac{2}{5} \times 50 = 20$$
$$P_2 = \frac{3}{5} \times 50 = 30$$

Verify: $20 : 30 = 2 : 3$ ✓

### Compound Ratios

Ratios can be combined multiplicatively:

If $a : b$ and $b : c$, then $a : c = (a : b) \times (b : c)$ (in terms of $b$ canceling).

**Example:** If $A : B = 2 : 3$ and $B : C = 4 : 5$, find $A : C$.

Rewrite so the $B$ values match:
- $A : B = 2 : 3 = 8 : 12$
- $B : C = 4 : 5 = 12 : 15$

Thus: $A : C = 8 : 15$

---

## III. Percentages: Definition & Conversions

### Definition

A **percent** (%) means "per hundred" or "out of 100."

$$p\% = \frac{p}{100}$$

**Examples:**
- $50\% = \frac{50}{100} = \frac{1}{2}$
- $25\% = \frac{25}{100} = \frac{1}{4}$
- $33\frac{1}{3}\% = \frac{100/3}{100} = \frac{1}{3}$

### Percent of a Quantity

$$p\% \text{ of } Q = \frac{p}{100} \times Q$$

**Example:** $20\%$ of 80 = $\frac{20}{100} \times 80 = 0.2 \times 80 = 16$

### Percent Change

When a quantity changes from an initial value $I$ to a final value $F$:

$$\Delta\% = \frac{F - I}{I} \times 100\%$$

**Example:** Price increases from \$50 to \$60.

$$\Delta\% = \frac{60 - 50}{50} \times 100\% = \frac{10}{50} \times 100\% = 20\%$$

### Successive Percent Changes

When multiple percent changes occur, **multiply**, don't add.

**Example:** A price increases 10%, then decreases 10%.

**Wrong approach:** $10\% - 10\% = 0\%$ (unchanged)

**Correct approach:** 
- After 1st change: $P \times 1.10 = 1.10P$
- After 2nd change: $1.10P \times 0.90 = 0.99P$

The price is $99\%$ of the original, a **1% decrease** overall.

### Percent of a Percent

To find $p_1\%$ of $p_2\%$ of a quantity $Q$:

$$\frac{p_1}{100} \times \frac{p_2}{100} \times Q = \frac{p_1 p_2}{10000} \times Q$$

**Example:** $50\%$ of $40\%$ of 100.

$$\frac{50}{100} \times \frac{40}{100} \times 100 = 0.5 \times 0.4 \times 100 = 20$$

---

## IV. Comparing Quantities

### Percent Difference

Compare two values $A$ and $B$:

$$\text{Percent Difference} = \frac{|A - B|}{(A + B)/2} \times 100\%$$

Or, relative to one baseline:

$$A \text{ exceeds } B \text{ by } \frac{A - B}{B} \times 100\%$$

**Example:** Is 60 more or less than 50, by what percent?

$$\frac{60 - 50}{50} \times 100\% = \frac{10}{50} \times 100\% = 20\%$$

So 60 is 20% more than 50.

### Ratio to Percent Conversion

A ratio $a : b$ corresponds to percent parts:

$$P_A = \frac{a}{a+b} \times 100\%$$

**Example:** A mixture has sugar : flour = $3 : 5$. What percent is sugar?

$$\frac{3}{3+5} \times 100\% = \frac{3}{8} \times 100\% = 37.5\%$$

---

## V. Compound Growth (Exponential)

When a quantity grows by a fixed percentage rate $r\%$ per period, over $n$ periods:

$$A = P(1 + r/100)^n$$

where $P$ is the principal (initial amount) and $A$ is the final amount.

**Derivation:** Each period multiplies the amount by $(1 + r/100)$. Over $n$ periods, multiply $n$ times.

### Example: Compound Interest

Initial investment: \$1,000  
Annual interest rate: 5%  
Time: 3 years

$$A = 1000(1 + 0.05)^3 = 1000 \times 1.05^3 = 1000 \times 1.157625 = 1157.625$$

Final amount: \$1,157.63

### Continuous Compounding (Advanced)

With continuous compounding:

$$A = Pe^{rn}$$

where $e \approx 2.71828$.

(Rarely tested on GMAT; mention for completeness.)

---

## VI. Key GMAT Traps

### Trap 1: Percent Addition Error

$20\% + 30\% = 50\%$ only if they apply to the **same base**. If one percent is applied, then the second is applied to the changed amount, use multiplication.

**Example (Trap):** Price up 20%, then up 30%. Is it up 50%?

**Wrong:** $1.20 \times 1.30 = 1.56$ → **56% increase** (not 50%)

### Trap 2: Percent of Percent Is Multiplicative, Not Additive

$50\%$ of $50\%$ is $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4} = 25\%$ **(not 100%)**

### Trap 3: Percentage Points vs. Percent

If inflation rises from 2% to 5%, it rose by:
- **3 percentage points** (5% - 2%)
- **150% relatively** ($\frac{5-2}{2} = \frac{3}{2} = 150\%$)

These are different!

### Trap 4: Changing Base in Ratios

If $A : B = 2 : 3$ and later you learn more info, the ratio might change. Never assume a ratio stays constant unless explicitly stated.

---

## VII. Practice Questions (Concept Level)

1. **Fractions:** Simplify $\frac{3}{4} + \frac{2}{5}$.

2. **Ratios:** Divide 100 in the ratio $3 : 7$.

3. **Percent Change:** A quantity grows from 200 to 250. What's the percent increase?

4. **Successive Changes:** A price increases 10% then decreases 5%. What's the net change?

5. **Compound Growth:** An investment of \$2,000 grows at 8% per year. After 2 years, how much?

---

*Next topic: Word Problems—Rates, Work, Mixtures*
