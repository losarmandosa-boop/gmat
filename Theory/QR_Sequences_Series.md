# Quantitative Reasoning: Sequences & Series

**Session:** 008–009  
**Topic:** Arithmetic progressions, geometric progressions, summation formulas  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Suma de Progresión Aritmética, resumen_series_discretas_v3.pdf

---

## I. Sequences: Definition & Notation

A **sequence** is an ordered list of numbers following a pattern. The $n$-th term is denoted $a_n$.

**Notation:** $(a_n)$ denotes the entire sequence; $a_1, a_2, a_3, \ldots$ are individual terms.

### Finite vs. Infinite Sequences

- **Finite:** $(a_n)$ for $n = 1, 2, \ldots, N$ (ends at term $N$)
- **Infinite:** $(a_n)$ for $n = 1, 2, 3, \ldots$ (never ends)

---

## II. Arithmetic Progressions (Arithmetic Sequences)

### Definition

An arithmetic progression (AP) is a sequence where consecutive terms have a **constant difference** (the common difference $d$):

$$a_n = a_1 + (n-1)d$$

**Equivalently:** $a_{n+1} - a_n = d$ for all $n$.

### Example

Sequence: $3, 7, 11, 15, 19, \ldots$

- First term: $a_1 = 3$
- Common difference: $d = 4$
- General term: $a_n = 3 + (n-1) \cdot 4 = 4n - 1$

**Verification:** $a_1 = 3$, $a_2 = 7$, $a_3 = 11$ ✓

### Sum of an Arithmetic Series

The sum of the first $n$ terms of an AP:

$$S_n = a_1 + a_2 + \cdots + a_n$$

#### Derivation (Gauss Method)

Write the sum forward and backward:

$$S_n = a_1 + (a_1 + d) + (a_1 + 2d) + \cdots + (a_1 + (n-1)d)$$
$$S_n = a_n + (a_n - d) + (a_n - 2d) + \cdots + a_1$$

Add these two expressions:

$$2S_n = (a_1 + a_n) + (a_1 + a_n) + \cdots + (a_1 + a_n)$$

There are $n$ terms on the right, each equal to $(a_1 + a_n)$:

$$2S_n = n(a_1 + a_n)$$

$$S_n = \frac{n(a_1 + a_n)}{2}$$

This is the **average times count** formula.

#### Alternative Formula (in terms of $d$)

Substitute $a_n = a_1 + (n-1)d$:

$$S_n = \frac{n[a_1 + a_1 + (n-1)d]}{2} = \frac{n[2a_1 + (n-1)d]}{2}$$

$$S_n = \frac{n}{2}[2a_1 + (n-1)d]$$

### Example

Sum the sequence $3, 7, 11, 15, 19$ (5 terms).

Using formula 1: $S_5 = \frac{5(3 + 19)}{2} = \frac{5 \cdot 22}{2} = 55$ ✓

**Verification:** $3 + 7 + 11 + 15 + 19 = 55$ ✓

---

## III. Geometric Progressions (Geometric Sequences)

### Definition

A geometric progression (GP) is a sequence where consecutive terms have a **constant ratio** (the common ratio $r$):

$$a_n = a_1 \cdot r^{n-1}$$

**Equivalently:** $\frac{a_{n+1}}{a_n} = r$ for all $n$.

### Example

Sequence: $2, 6, 18, 54, 162, \ldots$

- First term: $a_1 = 2$
- Common ratio: $r = 3$
- General term: $a_n = 2 \cdot 3^{n-1}$

**Verification:** $a_1 = 2$, $a_2 = 6$, $a_3 = 18$ ✓

### Sum of a Geometric Series (Finite)

$$S_n = a_1 + a_1 r + a_1 r^2 + \cdots + a_1 r^{n-1}$$

#### Derivation

Multiply the sum by $r$:

$$S_n = a_1 + a_1 r + a_1 r^2 + \cdots + a_1 r^{n-1}$$
$$rS_n = \quad\quad a_1 r + a_1 r^2 + \cdots + a_1 r^{n-1} + a_1 r^n$$

Subtract the second from the first:

$$S_n - rS_n = a_1 - a_1 r^n$$

$$S_n(1 - r) = a_1(1 - r^n)$$

For $r \neq 1$:

$$S_n = a_1 \cdot \frac{1 - r^n}{1 - r}$$

**Alternative form:** $S_n = \frac{a_1(r^n - 1)}{r - 1}$ (used when $r > 1$)

#### Special Case: $r = 1$

If $r = 1$, all terms are equal to $a_1$:

$$S_n = a_1 + a_1 + \cdots + a_1 = n \cdot a_1$$

### Sum of an Infinite Geometric Series

If $|r| < 1$, the series converges:

$$\sum_{n=1}^{\infty} a_1 r^{n-1} = \frac{a_1}{1 - r}$$

**Derivation:** As $n \to \infty$, $r^n \to 0$ when $|r| < 1$. Thus:

$$S_\infty = \lim_{n \to \infty} a_1 \cdot \frac{1 - r^n}{1 - r} = a_1 \cdot \frac{1 - 0}{1 - r} = \frac{a_1}{1 - r}$$

**Example:** Sum the series $1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots$

- $a_1 = 1$, $r = \frac{1}{2}$
- Since $|r| = \frac{1}{2} < 1$, the series converges.

$$S_\infty = \frac{1}{1 - \frac{1}{2}} = \frac{1}{\frac{1}{2}} = 2$$

**Interpretation:** Adding infinitely many terms that get smaller and smaller gives a finite sum.

---

## IV. Shifted/Offset Series ("Series Desfasadas")

Many GMAT problems have sequences that don't start at the expected index.

### Problem Type 1: Series Starting at $a_0$ or $a_2$

If a series is given as $2 + 4 + 8 + 16 + \cdots$ (starting at $a_0 = 2$), reindex:

Let $b_n = a_{n+1}$ (shift down the index). Then $b_0 = 2, b_1 = 4, b_2 = 8, \ldots$

This is a GP with first term $a_1 = 2$ and ratio $r = 2$.

### Problem Type 2: Partial Series or Restricted Range

**Find** $a_3 + a_4 + a_5$ where $a_n = 3n$.

$$a_3 + a_4 + a_5 = 9 + 12 + 15 = 36$$

Or use the AP formula: $S = \frac{3(a_3 + a_5)}{2} = \frac{3(9 + 15)}{2} = 36$ ✓

---

## V. Sum of Special Series

### Sum of First $n$ Positive Integers

$$\sum_{k=1}^{n} k = 1 + 2 + 3 + \cdots + n = \frac{n(n+1)}{2}$$

**Derivation:** This is an AP with $a_1 = 1$, $a_n = n$, common difference $d = 1$.

$$S_n = \frac{n(a_1 + a_n)}{2} = \frac{n(1 + n)}{2}$$

### Sum of First $n$ Squares

$$\sum_{k=1}^{n} k^2 = 1^2 + 2^2 + 3^2 + \cdots + n^2 = \frac{n(n+1)(2n+1)}{6}$$

**Derivation:** By induction or Faulhaber's formula (beyond GMAT scope). **Memorize this for exams.**

**Example:** $1 + 4 + 9 + 16 + 25 = \frac{5 \cdot 6 \cdot 11}{6} = 55$ ✓

### Sum of First $n$ Cubes

$$\sum_{k=1}^{n} k^3 = 1^3 + 2^3 + 3^3 + \cdots + n^3 = \left[\frac{n(n+1)}{2}\right]^2$$

**Remarkable identity:** The sum of cubes equals the square of the sum of integers!

$$1^3 + 2^3 + 3^3 = 1 + 8 + 27 = 36 = (1 + 2 + 3)^2 = 6^2$$ ✓

---

## VI. Key GMAT Traps

### Trap 1: Confusing AP and GP Formulas

- **AP:** Constant difference. Use $a_n = a_1 + (n-1)d$
- **GP:** Constant ratio. Use $a_n = a_1 \cdot r^{n-1}$

### Trap 2: Index Confusion

When the problem says "the series starts at position 2," carefully reindex before applying formulas.

### Trap 3: Forgetting the $r \neq 1$ Condition

For a GP sum, if $r = 1$, use $S_n = na_1$, **not** $S_n = a_1 \frac{1-r^n}{1-r}$ (which is $\frac{0}{0}$).

### Trap 4: Convergence of Infinite Series

Only when $|r| < 1$ does an infinite GP sum converge. If $|r| \geq 1$, the sum diverges.

---

## VII. Practice Questions (Concept Level)

1. **AP Sum:** The 1st term is 5 and the 10th term is 32. Find the sum of the first 10 terms.

2. **GP General Term:** A geometric sequence has $a_1 = 3$ and $a_4 = 24$. Find $a_6$.

3. **GP Sum:** Sum the series $1 + 2 + 4 + 8 + \cdots + 256$.

4. **Infinite Series:** Does the series $5 + 5 + 5 + \cdots$ converge? Does $1 + 0.1 + 0.01 + \cdots$ converge?

5. **Mixed:** A sequence has $a_n = 2n - 1$. Is it an AP or GP? Find $a_1 + a_2 + \cdots + a_{10}$.

---

*Next topic: Combinatorics*
