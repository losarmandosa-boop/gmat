# Quantitative Reasoning: Number Theory & Divisibility

**Session:** 002–003  
**Topic:** Number Theory fundamentals  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** GMAT_Advanced_Math_Comprehensive_Paper.pdf, Systems Analysis document

---

## I. The Fundamental Theorem of Arithmetic

### Theorem Statement

Every integer $N > 1$ can be expressed uniquely as a product of prime numbers:

$$N = p_1^{\alpha_1} \cdot p_2^{\alpha_2} \cdot p_3^{\alpha_3} \cdots p_k^{\alpha_k}$$

where $p_1 < p_2 < \cdots < p_k$ are distinct primes and $\alpha_i > 0$ for all $i$.

### Why This Matters

This theorem is the **atomic decomposition** of the integer system. Just as a chemical compound's properties are determined by its atomic structure, an integer's divisibility properties are entirely determined by its prime factorization.

### Informal Proof Sketch

1. **Existence:** By induction. Base case: $N = 2$ is prime. Inductive step: if $N > 2$ is composite, it has a prime divisor $p$. Then $N = p \cdot M$ where $M < N$. By the inductive hypothesis, $M$ factors into primes. Thus $N$ does.

2. **Uniqueness:** Suppose $N = p_1 \cdots p_r = q_1 \cdots q_s$ for two different prime factorizations. Then $p_1 | (q_1 \cdots q_s)$. Since $p_1$ is prime, by Euclid's Lemma, $p_1$ divides one of the $q_j$. Since both $p_1$ and $q_j$ are prime and $p_1 | q_j$, we have $p_1 = q_j$. Cancel this prime from both sides and repeat. The factorizations must be identical.

### GMAT Application

**Example:** Find all divisors of 72.

First, factor: $72 = 8 \cdot 9 = 2^3 \cdot 3^2$.

Any divisor of 72 must be of the form $2^a \cdot 3^b$ where $0 \leq a \leq 3$ and $0 \leq b \leq 2$.

Divisors: $1, 2, 3, 4, 6, 8, 9, 12, 18, 24, 36, 72$ (12 total).

---

## II. Divisor Counting: The $\tau(N)$ Function

### Formula

For $N = p_1^{\alpha_1} \cdot p_2^{\alpha_2} \cdots p_k^{\alpha_k}$, the total number of positive divisors is:

$$\tau(N) = (\alpha_1 + 1)(\alpha_2 + 1) \cdots (\alpha_k + 1)$$

### Derivation from First Principles

A divisor $d$ of $N$ must have the form:

$$d = p_1^{b_1} \cdot p_2^{b_2} \cdots p_k^{b_k}$$

where $0 \leq b_i \leq \alpha_i$ for each $i$.

**Why?** If any $b_i > \alpha_i$, then $d$ would contain a higher power of $p_i$ than $N$ does, making $d \nmid N$.

**Counting choices:**
- For prime $p_1$: choose exponent from $\{0, 1, 2, \ldots, \alpha_1\}$ → $(\alpha_1 + 1)$ choices
- For prime $p_2$: choose exponent from $\{0, 1, 2, \ldots, \alpha_2\}$ → $(\alpha_2 + 1)$ choices
- And so on...

By the **Fundamental Counting Principle** (multiplication rule), the total number of ways to form a divisor is:

$$\tau(N) = (\alpha_1 + 1)(\alpha_2 + 1) \cdots (\alpha_k + 1)$$

### Example

$N = 2^3 \cdot 3^2 \cdot 5^1 = 360$

$$\tau(360) = (3+1)(2+1)(1+1) = 4 \cdot 3 \cdot 2 = 24$$

We can list them systematically:
- Powers of 2: $2^0, 2^1, 2^2, 2^3$ (4 options)
- Powers of 3: $3^0, 3^1, 3^2$ (3 options)
- Powers of 5: $5^0, 5^1$ (2 options)

Total combinations: $4 \cdot 3 \cdot 2 = 24$ divisors.

### GMAT Trap

**Question Type:** "How many divisors does $N$ have?"

**Trap:** Students try to list divisors manually or use incorrect formulas. **Solution:** Always prime-factor first, then apply $\tau(N)$.

---

## III. Greatest Common Divisor (GCD) and Least Common Multiple (LCM)

### Definitions via Prime Factorization

For $A = p_1^{a_1} \cdots p_k^{a_k}$ and $B = p_1^{b_1} \cdots p_k^{b_k}$ (using the same primes, allowing zero exponents):

$$\gcd(A, B) = p_1^{\min(a_1, b_1)} \cdots p_k^{\min(a_k, b_k)}$$

$$\mathrm{lcm}(A, B) = p_1^{\max(a_1, b_1)} \cdots p_k^{\max(a_k, b_k)}$$

### The GCD–LCM Product Identity

$$\gcd(A, B) \cdot \mathrm{lcm}(A, B) = A \cdot B$$

### Proof

Using the min–max property:

$$\gcd(A, B) \cdot \mathrm{lcm}(A, B) = \prod_{i} p_i^{\min(a_i, b_i)} \cdot \prod_{i} p_i^{\max(a_i, b_i)}$$

For each prime $p_i$, the exponent on the left is:

$$\min(a_i, b_i) + \max(a_i, b_i)$$

**Key Observation:** For any two numbers $x$ and $y$, one is the minimum and one is the maximum. Their sum is always $x + y$. Therefore:

$$\min(a_i, b_i) + \max(a_i, b_i) = a_i + b_i$$

Thus:

$$\gcd(A, B) \cdot \mathrm{lcm}(A, B) = \prod_i p_i^{a_i + b_i} = \prod_i p_i^{a_i} \cdot \prod_i p_i^{b_i} = A \cdot B$$

### Example

$A = 12 = 2^2 \cdot 3$, $B = 18 = 2 \cdot 3^2$

$$\gcd(12, 18) = 2^{\min(2,1)} \cdot 3^{\min(1,2)} = 2^1 \cdot 3^1 = 6$$

$$\mathrm{lcm}(12, 18) = 2^{\max(2,1)} \cdot 3^{\max(1,2)} = 2^2 \cdot 3^2 = 36$$

**Check:** $\gcd(12, 18) \cdot \mathrm{lcm}(12, 18) = 6 \cdot 36 = 216 = 12 \cdot 18$ ✓

### GMAT Application

**Question:** Two runners lap a track every 12 and 18 seconds. When do they meet at the starting line again?

**Answer:** $\mathrm{lcm}(12, 18) = 36$ seconds.

---

## IV. Modular Arithmetic & Divisibility Rules

### Core Definition

$a \equiv b \pmod{m}$ means $m | (a - b)$, i.e., $a$ and $b$ leave the same remainder when divided by $m$.

### Why Divisibility Rules Work

Every integer can be written in base 10:

$$N = d_k \cdot 10^k + d_{k-1} \cdot 10^{k-1} + \cdots + d_1 \cdot 10 + d_0$$

where $d_i$ are the digits.

To check if $m | N$, we evaluate this polynomial modulo $m$:

$$N \equiv d_k \cdot 10^k + d_{k-1} \cdot 10^{k-1} + \cdots + d_1 \cdot 10 + d_0 \pmod{m}$$

### Divisibility by 3

**Rule:** 3 divides N iff 3 divides (sum of digits).

**Derivation:** Note that 10 ≡ 1 (mod 3) (since 10 = 9 + 1 = 3·3 + 1).

Thus 10^k ≡ 1^k ≡ 1 (mod 3) for all k ≥ 0.

$$N \equiv d_k \cdot 1 + d_{k-1} \cdot 1 + \cdots + d_0 \cdot 1 \equiv d_k + d_{k-1} + \cdots + d_0 \pmod{3}$$

Therefore, 3 divides N iff 3 divides (d_k + d_{k-1} + ... + d_0).

**Example:** Is $12345$ divisible by 3?

Sum of digits: $1 + 2 + 3 + 4 + 5 = 15$. Since $3 | 15$, we have $3 | 12345$.

Check: $12345 / 3 = 4115$ ✓

### Divisibility by 9

**Rule:** $9 | N$ iff 9 divides the sum of digits.

**Reason:** $10 \equiv 1 \pmod{9}$, so the same logic applies.

### Divisibility by 4

**Rule:** $4 | N$ iff 4 divides the last two digits.

**Derivation:** $100 = 4 \cdot 25 \equiv 0 \pmod{4}$, so:

$$N = 100q + r \equiv 0 + r \equiv r \pmod{4}$$

where $r$ is the last two digits. Thus $4 | N$ iff $4 | r$.

**Example:** Is $2748$ divisible by 4?

Last two digits: $48$. Is $4 | 48$? Yes, $48 / 4 = 12$. So $4 | 2748$.

Check: $2748 / 4 = 687$ ✓

### Divisibility by 11

**Rule:** $11 | N$ iff $11 | (d_0 - d_1 + d_2 - d_3 + \cdots)$ (alternating sum of digits).

**Derivation:** $10 \equiv -1 \pmod{11}$, so:

$$10^k \equiv (-1)^k \pmod{11}$$

Thus:

$$N \equiv d_k \cdot (-1)^k + d_{k-1} \cdot (-1)^{k-1} + \cdots + d_0 \pmod{11}$$

---

## V. Parity (Even/Odd) and Zero

### Parity Rules

- Even × Any = Even
- Odd × Odd = Odd
- Even ± Even = Even
- Odd ± Odd = Even
- Even ± Odd = Odd

### Zero's Special Status

Zero is defined as:
- **Additive identity:** $0 + x = x$ for all $x$
- **Multiplicative annihilator:** $0 \cdot x = 0$ for all $x$
- **Divisibility:** $0 \equiv 0 \pmod{n}$ for all $n > 0$, so $n | 0$ for every positive integer $n$

**Is zero even?** Yes. Since $0 = 2 \cdot 0$, zero is even. Formally, $0 \equiv 0 \pmod{2}$.

**Is zero positive or negative?** Neither. Zero is the unique integer that is both non-positive and non-negative.

### GMAT Trap

**Question:** If $x \cdot y = 0$, what can we conclude?

**Correct answer:** Either $x = 0$ or $y = 0$ (or both). This is the **Zero Product Property**.

**Common mistake:** Trying to divide by zero or assuming one of them must be zero without checking.

---

## VI. Prime Numbers and Properties

### Definition

A prime number $p > 1$ has exactly two positive divisors: $1$ and $p$.

Equivalently, if $p | (ab)$, then $p | a$ or $p | b$ (Euclid's Lemma).

### First 15 Primes

$$2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47$$

### Why 1 is Not Prime

By definition, 1 has only one positive divisor (itself), not two. Treating 1 as composite would break the unique factorization theorem.

### Sieve of Eratosthenes (Finding Primes)

To find all primes up to $n$:

1. Write all integers from 2 to $n$
2. Start with 2 (prime). Cross out all multiples of 2 (except 2)
3. Find the next uncrossed number (3). It's prime. Cross out all its multiples
4. Repeat until you've processed all numbers up to $\sqrt{n}$
5. Remaining uncrossed numbers are prime

**Why stop at $\sqrt{n}$?** If $N = a \cdot b$ with $a, b > 1$, then one of them is $\leq \sqrt{N}$.

---

## VII. Key GMAT Traps & Patterns

### Trap 1: Confusing "Divisor" with "Multiple"

- **Divisor of $N$:** A number $d$ such that $d | N$ (i.e., $N / d$ is an integer). Divisors are $\leq N$.
- **Multiple of $N$:** A number $M$ such that $N | M$ (i.e., $M = kN$). Multiples are $\geq N$.

**Example:** Divisors of 12 are $\{1, 2, 3, 4, 6, 12\}$. Multiples of 12 are $\{12, 24, 36, \ldots\}$.

### Trap 2: Assuming GCD/LCM for Three Numbers

For three numbers, use the factorization method, not shortcuts.

**Example:** $\gcd(12, 18, 24)$
- $12 = 2^2 \cdot 3$
- $18 = 2 \cdot 3^2$
- $24 = 2^3 \cdot 3$

$$\gcd = 2^{\min(2,1,3)} \cdot 3^{\min(1,2,1)} = 2^1 \cdot 3^1 = 6$$

### Trap 3: Prime Factorization of 1

$1$ has the empty prime factorization (no primes). So $\tau(1) = 1$ (only divisor is 1 itself).

---

## VIII. Practice Questions (Concept Level)

1. **Prime Factorization:** Express $360$ as a product of primes. How many divisors does it have?

2. **Divisibility Rules:** Is $987654$ divisible by 9? What about 11?

3. **GCD/LCM:** Find $\gcd(120, 150)$ and $\mathrm{lcm}(120, 150)$. Verify the product identity.

4. **Modular Arithmetic:** Show that $10^n \equiv 1 \pmod{9}$ for all $n \geq 0$. What does this imply about divisibility by 9?

5. **Parity:** If $a + b$ is even and $a$ is odd, what can you say about $b$?

---

*Next topic: Algebra — Quadratic Functions and Transformations*
