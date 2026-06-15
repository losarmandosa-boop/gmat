# Quantitative Reasoning: Combinatorics & Probability

**Session:** 010–011  
**Topic:** Counting, permutations, combinations, probability, distributions  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Combinations, Probabilidad, Advanced Paper

---

## I. The Fundamental Counting Principle

If one event can occur in $m$ ways and another event can occur in $n$ ways, and the events are independent, then both events can occur in $m \cdot n$ ways.

**Intuition:** For each choice in the first event, we have $n$ independent choices in the second.

**Example:** How many 2-digit numbers are there?

- First digit: 1–9 (9 choices, can't be 0)
- Second digit: 0–9 (10 choices)
- Total: $9 \times 10 = 90$ numbers

---

## II. Permutations: Order Matters

A **permutation** is an arrangement of distinct objects where **order matters**.

### Permutations of $n$ Distinct Objects

The number of ways to arrange all $n$ objects:

$$P(n) = n! = n \times (n-1) \times (n-2) \times \cdots \times 2 \times 1$$

**Derivation:**
- 1st position: $n$ choices
- 2nd position: $n-1$ remaining choices
- 3rd position: $n-2$ remaining choices
- ...
- $n$-th position: 1 remaining choice

By the Fundamental Counting Principle: $n \times (n-1) \times \cdots \times 1 = n!$

**Example:** Arrange 5 people in a line.

$$P(5) = 5! = 120$$

### Permutations of $r$ Objects from $n$ Distinct Objects

The number of ways to choose and arrange $r$ objects from $n$ (order matters):

$$P(n, r) = \frac{n!}{(n-r)!} = n \times (n-1) \times \cdots \times (n-r+1)$$

**Derivation:**
- 1st position: $n$ choices
- 2nd position: $n-1$ choices
- ...
- $r$-th position: $n-r+1$ choices

Total: $n(n-1) \cdots (n-r+1) = \frac{n!}{(n-r)!}$

**Example:** Arrange 3 people chosen from 5.

$$P(5, 3) = \frac{5!}{2!} = \frac{120}{2} = 60$$

Or: $5 \times 4 \times 3 = 60$ ✓

---

## III. Combinations: Order Doesn't Matter

A **combination** is a selection of distinct objects where **order doesn't matter**.

### Combinations of $r$ Objects from $n$ Distinct Objects

The number of ways to choose $r$ objects from $n$ (order irrelevant):

$$C(n, r) = \binom{n}{r} = \frac{n!}{r!(n-r)!}$$

### Derivation: From Permutations to Combinations

Starting with $P(n, r)$ arrangements, many of these are the same **set** of objects, just in different orders.

For example, selecting {A, B, C} is the same combination as {B, A, C} or {C, A, B}—there are $r!$ permutations of the same set.

Thus:
$$P(n, r) = C(n, r) \times r!$$

Solving for $C(n, r)$:

$$C(n, r) = \frac{P(n, r)}{r!} = \frac{n!/(n-r)!}{r!} = \frac{n!}{r!(n-r)!}$$

**Example:** Choose 3 people from 5 (order irrelevant).

$$C(5, 3) = \frac{5!}{3! \cdot 2!} = \frac{120}{6 \cdot 2} = 10$$

**Verification:** With $P(5, 3) = 60$ and $3! = 6$, we get $\frac{60}{6} = 10$ ✓

### Key Symmetry Property

$$C(n, r) = C(n, n-r)$$

**Intuition:** Choosing $r$ items to include is the same as choosing $n-r$ items to exclude.

**Example:** $C(5, 3) = C(5, 2) = 10$ ✓

---

## IV. Probability: Foundational Concepts

### Definition (Classical Probability)

For equally likely outcomes:

$$P(\mathrm{Event}) = \frac{\text{# favorable outcomes}}{\text{# possible outcomes}}$$

### Kolmogorov's Axioms

1. $0 \leq P(\mathrm{Event}) \leq 1$ for any event
2. $P(\mathrm{Sample Space}) = 1$ (something must happen)
3. For mutually exclusive events: $P(A \cup B) = P(A) + P(B)$

---

## V. Key Probability Rules

### Rule 1: Complement

The probability of an event NOT happening:

$$P(\text{not } A) = 1 - P(A)$$

**Example:** Probability of rolling a die and NOT getting a 6:

$$P(\text{not 6}) = 1 - \frac{1}{6} = \frac{5}{6}$$

### Rule 2: Addition (Inclusive OR)

Probability of event A OR event B (or both):

$$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$

The subtraction avoids double-counting overlap.

**Example:** Probability of drawing a card that is either a Heart OR a Face Card (King, Queen, Jack):

- $P(\text{Heart}) = \frac{13}{52}$
- $P(\text{Face Card}) = \frac{12}{52}$
- $P(\text{Heart AND Face Card}) = \frac{3}{52}$ (3 face cards are hearts)

$$P(\text{Heart OR Face}) = \frac{13}{52} + \frac{12}{52} - \frac{3}{52} = \frac{22}{52} = \frac{11}{26}$$

### Rule 3: Multiplication (Independent Events)

Probability of event A AND event B (both happen), if independent:

$$P(A \cap B) = P(A) \times P(B)$$

**Example:** Flip a coin twice. Probability of two Heads:

$$P(\text{HH}) = P(\text{H on 1st}) \times P(\text{H on 2nd}) = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$$

---

## VI. Conditional Probability

### Definition

Probability of event A **given that** event B occurred:

$$P(A | B) = \frac{P(A \cap B)}{P(B)}$$

**Intuition:** Given $B$ happened, we restrict our sample space to $B$. What fraction of $B$ overlaps with $A$?

### Bayes's Theorem

$$P(A | B) = \frac{P(B | A) \cdot P(A)}{P(B)}$$

**Example:** A test is 95% accurate (if you have the disease, 95% chance test says "yes"; if you don't, 95% chance test says "no"). You test positive. What's the probability you actually have the disease?

Let $D$ = have disease, $+$ = test positive.

- $P(+ | D) = 0.95$ (given disease, 95% positive)
- $P(- | \text{no } D) = 0.95$ (given no disease, 95% negative), so $P(+ | \text{no } D) = 0.05$
- $P(D) = 0.001$ (disease is rare, 0.1% prevalence)

$$P(D | +) = \frac{P(+ | D) \cdot P(D)}{P(+)}$$

where $P(+) = P(+ | D) \cdot P(D) + P(+ | \text{no } D) \cdot P(\text{no } D)$

$$P(+) = 0.95 \times 0.001 + 0.05 \times 0.999 = 0.00095 + 0.04995 = 0.0509$$

$$P(D | +) = \frac{0.95 \times 0.001}{0.0509} = \frac{0.00095}{0.0509} \approx 1.9\%$$

**Key insight:** Even with a positive test, the actual probability of disease is only ~1.9% because disease is rare.

---

## VII. Binomial Distribution

### Setup

Perform an experiment $n$ times. Each trial has probability $p$ of "success" and probability $1-p$ of "failure." Trials are independent.

**Question:** What's the probability of exactly $k$ successes?

### Formula

$$P(X = k) = \binom{n}{k} p^k (1-p)^{n-k}$$

**Breakdown:**
- $\binom{n}{k}$ = number of ways to arrange $k$ successes among $n$ trials
- $p^k$ = probability of $k$ successes
- $(1-p)^{n-k}$ = probability of $n-k$ failures

### Example

Flip a fair coin 5 times. Probability of exactly 3 heads:

$$P(X = 3) = \binom{5}{3} \left(\frac{1}{2}\right)^3 \left(\frac{1}{2}\right)^2 = 10 \times \frac{1}{32} = \frac{10}{32} = \frac{5}{16}$$

---

## VIII. Key GMAT Traps

### Trap 1: Confusing "At Least One" with "Exactly One"

- "At least one 6 in 3 dice rolls" = $1 - P(\text{no 6's}) = 1 - \left(\frac{5}{6}\right)^3$
- "Exactly one 6" = $\binom{3}{1} \left(\frac{1}{6}\right)^1 \left(\frac{5}{6}\right)^2$

### Trap 2: Dependence vs. Independence

Sampling **without replacement** makes events dependent. Don't use $P(A) \times P(B)$ unless events are truly independent.

**Example:** Draw 2 cards from a deck without replacement.

- $P(\text{1st is Ace}) = \frac{4}{52}$
- $P(\text{2nd is Ace | 1st was Ace}) = \frac{3}{51}$ (NOT $\frac{4}{52}$)

### Trap 3: Order in Combinations

If the problem says "choose," use combinations. If it says "arrange" or "order," use permutations.

### Trap 4: "Or" in Probability

Remember the subtraction: $P(A \cup B) = P(A) + P(B) - P(A \cap B)$.

---

## IX. Practice Questions (Concept Level)

1. **Permutations vs. Combinations:** How many ways to arrange 5 books on a shelf? How many ways to choose 3 books from 5?

2. **Conditional Probability:** A bag has 3 red balls and 2 blue. Draw without replacement. $P(\text{2nd is blue | 1st was red})$?

3. **Binomial Distribution:** A student guesses on a 10-question multiple-choice exam (4 choices each). Probability of exactly 5 correct by guessing?

4. **Complement:** Probability of at least one 6 in 3 dice rolls?

5. **Addition Rule:** Probability that a randomly chosen integer from 1–100 is divisible by 3 OR 5?

---

*Next topic: Statistics*
