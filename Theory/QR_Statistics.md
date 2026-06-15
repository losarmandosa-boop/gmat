# Quantitative Reasoning: Statistics

**Session:** 012–013  
**Topic:** Central tendency, dispersion, distributions, weighted means  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Advanced Math Paper, Statistics sections

---

## I. Measures of Central Tendency

### Mean (Average)

The **arithmetic mean** is the sum of all values divided by the count:

$$\bar{x} = \frac{x_1 + x_2 + \cdots + x_n}{n} = \frac{\sum_{i=1}^{n} x_i}{n}$$

**Intuition:** The "balance point" of the data.

**Example:** Data: $2, 4, 6, 8, 10$

$$\bar{x} = \frac{2 + 4 + 6 + 8 + 10}{5} = \frac{30}{5} = 6$$

### Median

The **median** is the middle value when data is sorted.

- **Odd count:** The middle value. E.g., for $\{2, 4, 6, 8, 10\}$, median = 6.
- **Even count:** The average of the two middle values. E.g., for $\{2, 4, 6, 8\}$, median = $\frac{4+6}{2} = 5$.

**Robustness:** The median is less affected by extreme values (outliers) than the mean.

### Mode

The **mode** is the value that appears most frequently.

**Example:** Data: $1, 2, 2, 3, 3, 3, 4$. Mode = 3 (appears 3 times).

**Special cases:** 
- No mode if all values appear equally
- Bimodal if two values tie for most frequent

---

## II. Measures of Dispersion (Spread)

### Range

$$R = \max - \min$$

Simple but sensitive to outliers.

**Example:** Data: $2, 4, 6, 8, 10$. Range = $10 - 2 = 8$.

### Variance

The **variance** measures how far data points are from the mean, on average.

$$\sigma^2 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n}$$

**Derivation:** 
1. Find deviations from the mean: $(x_i - \bar{x})$
2. Square them (to avoid negatives canceling): $(x_i - \bar{x})^2$
3. Average the squared deviations

**Example:** Data: $2, 4, 6, 8, 10$ (mean = 6)

Deviations: $-4, -2, 0, 2, 4$

Squared deviations: $16, 4, 0, 4, 16$

Variance: $\sigma^2 = \frac{16 + 4 + 0 + 4 + 16}{5} = \frac{40}{5} = 8$

### Standard Deviation

The **standard deviation** is the square root of variance:

$$\sigma = \sqrt{\frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n}}$$

**Why?** Variance is in "squared units." Taking the square root returns to the original units.

**Interpretation:** About 68% of data falls within 1 standard deviation of the mean (for normal distributions).

**Example:** With variance = 8, $\sigma = \sqrt{8} = 2\sqrt{2} \approx 2.83$.

---

## III. Effects of Transformations

### Shifting Data (Adding a Constant)

If $Y = X + c$ for all data points:

$$\bar{Y} = \bar{X} + c$$
$$\sigma_Y = \sigma_X \quad \text{(unchanged)}$$

**Intuition:** Shifting moves the center but doesn't change spread.

**Example:** If all salaries increase by \$5,000:
- Mean increases by \$5,000
- Standard deviation stays the same (everyone spread out equally)

### Scaling Data (Multiplying by a Constant)

If $Y = kX$ for all data points (where $k > 0$):

$$\bar{Y} = k \bar{X}$$
$$\sigma_Y = k \sigma_X$$

**Intuition:** Scaling expands or compresses both center and spread proportionally.

**Example:** If all salaries are converted from dollars to euros (multiply by 1.1):
- Mean multiplies by 1.1
- Standard deviation multiplies by 1.1

---

## IV. Weighted Mean

When observations have different **weights** (importance or frequency):

$$\bar{x}_w = \frac{w_1 x_1 + w_2 x_2 + \cdots + w_n x_n}{w_1 + w_2 + \cdots + w_n} = \frac{\sum w_i x_i}{\sum w_i}$$

### Example: Grade Calculation

- Homework: 10%, score 90
- Midterm: 30%, score 75
- Final: 60%, score 80

$$g = \frac{0.10(90) + 0.30(75) + 0.60(80)}{0.10 + 0.30 + 0.60} = \frac{9 + 22.5 + 48}{1} = 79.5$$

---

## V. Interquartile Range (IQR)

### Quartiles

- **Q1 (1st quartile):** 25th percentile (25% of data below, 75% above)
- **Q2 (Median):** 50th percentile
- **Q3 (3rd quartile):** 75th percentile (75% of data below, 25% above)

### Definition

$$\mathrm{IQR} = Q_3 - Q_1$$

The IQR captures the middle 50% of the data and is robust to outliers.

### Identifying Outliers

A value is a potential outlier if:
- $x < Q_1 - 1.5 \cdot \mathrm{IQR}$, or
- $x > Q_3 + 1.5 \cdot \mathrm{IQR}$

---

## VI. The Pythagorean Means

For positive numbers $x_1, x_2, \ldots, x_n$:

### Arithmetic Mean

$$A = \frac{x_1 + x_2 + \cdots + x_n}{n}$$

Used for: Additive data (distances, salaries, test scores).

### Geometric Mean

$$G = \sqrt[n]{x_1 \cdot x_2 \cdots x_n}$$

Used for: Multiplicative data (growth rates, ratios, returns).

**Example:** Investment returns of 10%, 20%, 30% over 3 years.

Geometric mean: $G = \sqrt[3]{1.1 \times 1.2 \times 1.3} = \sqrt[3]{1.716} \approx 1.198$

Average annual growth rate ≈ 19.8% (better than arithmetic mean of 20%?)

### Harmonic Mean

$$H = \frac{n}{\frac{1}{x_1} + \frac{1}{x_2} + \cdots + \frac{1}{x_n}}$$

Used for: Rates, speeds, efficiencies.

**Example:** Drive to a destination at 60 mph, return at 40 mph. Average speed?

**Wrong approach:** $(60 + 40) / 2 = 50$ mph (incorrect because you spend more time at slower speed)

**Correct approach:** 
$$H = \frac{2}{\frac{1}{60} + \frac{1}{40}} = \frac{2}{\frac{2}{120} + \frac{3}{120}} = \frac{2}{\frac{5}{120}} = \frac{240}{5} = 48 \text{ mph}$$

### Inequality Among Means

For positive data: $H \leq G \leq A$

Equality holds only if all data points are identical.

---

## VII. Key GMAT Traps

### Trap 1: Mean ≠ Median

The mean is pulled toward outliers; the median is not.

**Example:** Salaries $\{30k, 35k, 40k, 45k, 200k\}$

- Mean = $(30 + 35 + 40 + 45 + 200) / 5 = 70$k
- Median = 40k (much lower, more representative)

### Trap 2: Confusing Variance and Standard Deviation

Variance is squared, so $\sigma^2 = 8$ is very different from $\sigma = 8$.

### Trap 3: Scaling Effects

Don't forget that scaling **multiplies** standard deviation, not adds to it.

If $\sigma = 5$ and you scale by 2, new $\sigma = 10$ (not 5 + 2 = 7).

### Trap 4: Harmonic Mean for Averages of Rates

For problems involving rates, speeds, or efficiencies, use harmonic mean, not arithmetic mean.

---

## VIII. Normal Distribution (Bell Curve)

For normally distributed data:
- Approximately **68%** of data within 1σ of mean
- Approximately **95%** of data within 2σ of mean
- Approximately **99.7%** of data within 3σ of mean

**Application:** If mean = 100 and σ = 10, then ~95% of data is between 80 and 120.

---

## IX. Practice Questions (Concept Level)

1. **Mean vs. Median:** Data: $\{1, 2, 3, 4, 100\}$. Find mean and median.

2. **Standard Deviation:** Data: $\{2, 4, 6\}$. Calculate variance and standard deviation.

3. **Transformations:** Original mean = 50, σ = 5. If you add 20 to all values, what are the new mean and σ?

4. **Weighted Mean:** Class A (25 students) average 75. Class B (15 students) average 85. Overall average?

5. **Harmonic Mean:** Bike uphill at 10 km/h, downhill at 20 km/h. Average speed for round trip?

---

*Next topic: Exponents & Radicals*
