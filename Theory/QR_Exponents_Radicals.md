# Quantitative Reasoning: Exponents & Radicals

**Session:** 014–015  
**Topic:** Exponent laws, radical operations, rational exponents  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Advanced Math Paper, Exponents & Roots sections

---

## I. Exponent Axioms (From First Principles)

Exponents are repeated multiplication. We build all rules from this definition.

### Definition: Positive Integer Exponents

$$a^n = a \times a \times a \times \cdots \times a \quad (n \text{ factors})$$

**Examples:** $2^3 = 2 \times 2 \times 2 = 8$, $5^2 = 5 \times 5 = 25$

---

## II. Laws of Exponents

### Law 1: Product Rule

$$a^m \cdot a^n = a^{m+n}$$

**Derivation:** $a^m = \underbrace{a \times a \times \cdots \times a}_{m}$ and $a^n = \underbrace{a \times a \times \cdots \times a}_{n}$

Multiplying them: $a^m \cdot a^n = \underbrace{a \times \cdots \times a}_{m+n} = a^{m+n}$ ✓

**Example:** $2^3 \cdot 2^2 = (2 \times 2 \times 2) \times (2 \times 2) = 2^5 = 32$ ✓

### Law 2: Quotient Rule

$$\frac{a^m}{a^n} = a^{m-n} \quad (a \neq 0)$$

**Derivation:** $\frac{a^m}{a^n} = \frac{\overbrace{a \times a \times \cdots \times a}^{m}}{\underbrace{a \times a \times \cdots \times a}_{n}}$

Cancel $n$ factors: $= \underbrace{a \times a \times \cdots \times a}_{m-n} = a^{m-n}$ ✓

**Example:** $\frac{2^5}{2^2} = \frac{32}{4} = 8 = 2^3$ ✓

### Law 3: Power Rule

$$(a^m)^n = a^{mn}$$

**Derivation:** $(a^m)^n = a^m \times a^m \times \cdots \times a^m$ ($n$ times)

Using the product rule repeatedly: $= a^{m+m+\cdots+m} = a^{mn}$ ✓

**Example:** $(2^3)^2 = (8)^2 = 64 = 2^6$ ✓

### Law 4: Product to Powers

$$(ab)^n = a^n b^n$$

**Derivation:** $(ab)^n = (ab) \times (ab) \times \cdots \times (ab)$ ($n$ times)

Rearrange: $= (a \times a \times \cdots \times a) \times (b \times b \times \cdots \times b) = a^n b^n$ ✓

**Example:** $(2 \times 3)^2 = 6^2 = 36 = 4 \times 9 = 2^2 \times 3^2$ ✓

### Law 5: Quotient to Powers

$$\left(\frac{a}{b}\right)^n = \frac{a^n}{b^n} \quad (b \neq 0)$$

**Derivation:** $\left(\frac{a}{b}\right)^n = \frac{a}{b} \times \frac{a}{b} \times \cdots \times \frac{a}{b}$ ($n$ times)

$$= \frac{a \times a \times \cdots \times a}{b \times b \times \cdots \times b} = \frac{a^n}{b^n}$$ ✓

**Example:** $\left(\frac{2}{3}\right)^2 = \frac{4}{9}$ ✓

---

## III. Zero and Negative Exponents

### Zero Exponent

$$a^0 = 1 \quad (a \neq 0)$$

**Derivation:** Using the quotient rule with $m = n$:

$$a^0 = a^{n-n} = \frac{a^n}{a^n} = 1$$ ✓

**Note:** $0^0$ is **undefined** (or sometimes taken as 1 in specific contexts, but avoid it).

### Negative Exponents

$$a^{-n} = \frac{1}{a^n} \quad (a \neq 0)$$

**Derivation:** Using the quotient rule with $m = 0$:

$$a^{-n} = a^{0-n} = \frac{a^0}{a^n} = \frac{1}{a^n}$$ ✓

**Example:** $2^{-3} = \frac{1}{2^3} = \frac{1}{8}$ ✓

---

## IV. Rational (Fractional) Exponents

### Definition: $a^{1/n}$ (The $n$-th Root)

$$a^{1/n} = \sqrt[n]{a}$$

This is the number that, when raised to the power $n$, gives $a$.

**Verification:** $(a^{1/n})^n = a^{(1/n) \cdot n} = a^1 = a$ ✓

**Examples:**
- $8^{1/3} = \sqrt[3]{8} = 2$ (because $2^3 = 8$)
- $16^{1/4} = \sqrt[4]{16} = 2$ (because $2^4 = 16$)
- $25^{1/2} = \sqrt{25} = 5$ (because $5^2 = 25$)

### General Rational Exponent: $a^{m/n}$

$$a^{m/n} = (a^{1/n})^m = (a^m)^{1/n} = \sqrt[n]{a^m}$$

All three forms are equivalent.

**Example:** $8^{2/3} = (8^{1/3})^2 = 2^2 = 4$

Or: $8^{2/3} = (8^2)^{1/3} = 64^{1/3} = 4$ ✓

---

## V. Radical Operations

A **radical** is the symbol $\sqrt[n]{x}$ denoting the $n$-th root. The default is $\sqrt{x} = \sqrt[2]{x}$ (square root).

### Simplifying Radicals

To simplify $\sqrt[n]{a}$, factor out perfect $n$-th powers.

**Example:** Simplify $\sqrt{72}$.

$72 = 36 \times 2 = 6^2 \times 2$

$$\sqrt{72} = \sqrt{36 \times 2} = \sqrt{36} \times \sqrt{2} = 6\sqrt{2}$$

### Adding/Subtracting Radicals

Only combine like radicals (same radicand):

$$3\sqrt{2} + 5\sqrt{2} = 8\sqrt{2}$$
$$3\sqrt{2} + 5\sqrt{3} \quad \text{(cannot be simplified further)}$$

### Multiplying Radicals

$$\sqrt[n]{a} \times \sqrt[n]{b} = \sqrt[n]{ab}$$

**Example:** $\sqrt{6} \times \sqrt{3} = \sqrt{18} = \sqrt{9 \times 2} = 3\sqrt{2}$

### Dividing Radicals

$$\frac{\sqrt[n]{a}}{\sqrt[n]{b}} = \sqrt[n]{\frac{a}{b}} \quad (b \neq 0)$$

**Example:** $\frac{\sqrt{20}}{\sqrt{5}} = \sqrt{\frac{20}{5}} = \sqrt{4} = 2$

---

## VI. Rationalizing Denominators

We eliminate radicals from denominators for cleaner forms.

### Type 1: Single Square Root

$$\frac{1}{\sqrt{2}} = \frac{1}{\sqrt{2}} \times \frac{\sqrt{2}}{\sqrt{2}} = \frac{\sqrt{2}}{2}$$

### Type 2: Binomial with Radicals (Conjugate Method)

$$\frac{1}{3 + \sqrt{2}} = \frac{1}{3 + \sqrt{2}} \times \frac{3 - \sqrt{2}}{3 - \sqrt{2}} = \frac{3 - \sqrt{2}}{9 - 2} = \frac{3 - \sqrt{2}}{7}$$

**Key:** Multiply by the conjugate. $(a + b)(a - b) = a^2 - b^2$.

---

## VII. Key GMAT Traps

### Trap 1: $\sqrt{x^2} = |x|$, NOT $x$

$$\sqrt{4} = 2 \quad \text{(not} \pm 2)$$
$$\sqrt{(-3)^2} = \sqrt{9} = 3 \quad \text{(not} -3)$$

The square root function returns the **non-negative** root.

### Trap 2: Negative Bases with Even Exponents

$$(-2)^4 = 16 \quad \text{(positive)}$$
$$-(2^4) = -16 \quad \text{(negative — minus applies after exponent)}$$

### Trap 3: Distributing Exponents to Sums (WRONG)

$$(a + b)^2 \neq a^2 + b^2$$

**Correct:** $(a + b)^2 = a^2 + 2ab + b^2$ (FOIL or perfect square)

### Trap 4: Order of Operations with Exponents

$$-2^2 = -(2^2) = -4 \quad \text{(not} (-2)^2 = 4)$$

Exponentiation has higher precedence than negation.

---

## VIII. Practice Questions (Concept Level)

1. **Exponent Laws:** Simplify $\frac{a^5 \cdot a^{-2}}{a^3}$.

2. **Rational Exponents:** Express $\sqrt[3]{x^2}$ using exponent notation. Evaluate $27^{2/3}$.

3. **Simplifying Radicals:** Simplify $\sqrt{50} + \sqrt{8}$.

4. **Rationalizing:** Rationalize $\frac{2}{\sqrt{5}}$.

5. **Nested Radicals:** Simplify $\sqrt{\sqrt{16}}$.

---

*Next topic: Geometry*
