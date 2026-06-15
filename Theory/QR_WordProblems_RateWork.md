# Quantitative Reasoning: Word Problems—Rates, Work & Motion

**Session:** 020–021  
**Topic:** Rate problems, work problems, mixture problems, motion  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Advanced Math Paper, Word Problems sections

---

## I. Fundamental Rate Equation

The foundation for all rate problems:

$$W = R \times T$$

Or in rearranged forms:

$$R = \frac{W}{T}, \quad T = \frac{W}{R}$$

**Intuition:** Work done = (how fast) × (how long)

---

## II. Distance-Rate-Time Problems

### The Basic Relationship

$$D = S \times T$$

**Example:** A car travels at 60 mph for 2.5 hours. How far?

$$D = 60 \times 2.5 = 150 \text{ miles}$$

### Multiple Trips (Same Distance)

When two travelers cover the same distance but at different speeds:

$$S_1 \times T_1 = S_2 \times T_2 = D$$

**Example:** Bike travels at 20 km/h, arrives in 6 hours. Car travels the same distance in 3 hours. What's the car's speed?

$$20 \times 6 = S_c \times 3$$
$$120 = S_c \times 3$$
$$S_c = 40 \text{ km/h}$$

### Relative Speed (Two Objects Moving Toward/Away)

When two objects move toward each other, speeds **add**:

$$S_{\mathrm{combined}} = S_1 + S_2$$

When two objects move in the same direction, relative speed is the **difference**:

$$S_{\mathrm{rel}} = |S_1 - S_2|$$

**Example:** Two cars start 300 miles apart, driving toward each other at 50 mph and 70 mph.

Combined speed: $50 + 70 = 120$ mph

Time to meet: $T = \frac{300}{120} = 2.5$ hours

---

## III. Work Rate Problems

### Single Worker

If a worker completes a job in $t$ hours, their rate is:

$$R = \frac{1}{t} \quad \text{(jobs per hour)}$$

**Example:** A painter completes a room in 4 hours. Rate = $\frac{1}{4}$ room/hour.

In 3 hours, the painter completes: $\frac{1}{4} \times 3 = \frac{3}{4}$ of the room.

### Multiple Workers (Parallel Work)

When workers work independently (rates add), the combined rate is:

$$R_{\mathrm{combined}} = R_1 + R_2 + \cdots$$

The time to complete the job is:

$$T = \frac{1}{R_{\mathrm{combined}}}$$

**Example:** 
- Worker A completes a job in 6 hours → Rate$_A = \frac{1}{6}$
- Worker B completes a job in 3 hours → Rate$_B = \frac{1}{3}$

Combined rate: $\frac{1}{6} + \frac{1}{3} = \frac{1}{6} + \frac{2}{6} = \frac{3}{6} = \frac{1}{2}$

Time together: $\frac{1}{1/2} = 2$ hours

**Verification:** A does $\frac{1}{6} \times 2 = \frac{1}{3}$ of the job. B does $\frac{1}{3} \times 2 = \frac{2}{3}$ of the job. Total: $\frac{1}{3} + \frac{2}{3} = 1$ ✓

---

## IV. Mixture Problems

### Concentration and Mixing

When two solutions of different concentrations mix, use weighted averages.

**Setup:**
- Solution 1: Volume $V_1$, concentration $c_1$
- Solution 2: Volume $V_2$, concentration $c_2$
- Mixture: Volume $V_1 + V_2$, concentration $c_m$

The amount of solute is conserved:

$$V_1 \cdot c_1 + V_2 \cdot c_2 = (V_1 + V_2) \cdot c_m$$

**Example:** Mix 100 mL of 20% salt solution with 50 mL of 80% salt solution.

Amount of salt from Solution 1: $100 \times 0.20 = 20$ mL

Amount of salt from Solution 2: $50 \times 0.80 = 40$ mL

Total salt: $20 + 40 = 60$ mL

Total volume: $100 + 50 = 150$ mL

Final concentration: $\frac{60}{150} = 0.40 = 40\%$

### Weighted Average Formula

$$c_m = \frac{V_1 \cdot c_1 + V_2 \cdot c_2}{V_1 + V_2}$$

This is a weighted average, where volumes are the weights.

---

## V. Average Speed (Harmonic Mean Application)

When traveling the same distance at different speeds, the average speed is **not** the arithmetic mean of the speeds.

### Formula

For equal distances at speeds $v_1$ and $v_2$:

$$\bar{S} = \frac{2}{\frac{1}{v_1} + \frac{1}{v_2}} = \frac{2v_1 v_2}{v_1 + v_2}$$

This is the **harmonic mean** of the two speeds.

**Derivation:** Let the distance be $D$.

- Time at speed $v_1$: $t_1 = \frac{D}{v_1}$
- Time at speed $v_2$: $t_2 = \frac{D}{v_2}$
- Total time: $T_t = \frac{D}{v_1} + \frac{D}{v_2}$
- Total distance: $2D$

Average speed:

$$\bar{S} = \frac{2D}{D/v_1 + D/v_2} = \frac{2D}{D(1/v_1 + 1/v_2)} = \frac{2}{1/v_1 + 1/v_2}$$

**Example:** Drive to destination at 60 mph, return at 40 mph.

$$\bar{S} = \frac{2 \times 60 \times 40}{60 + 40} = \frac{4800}{100} = 48 \text{ mph}$$

(Not 50 mph, which is the arithmetic mean.)

---

## VI. Upstream/Downstream Problems (Current)

When a boat travels in a river with current:

$$S_{\mathrm{downstream}} = S_b + S_c$$
$$S_{\mathrm{upstream}} = S_b - S_c$$

**Example:** A boat's speed in still water is 12 km/h. Current speed is 3 km/h.

- Downstream: $12 + 3 = 15$ km/h
- Upstream: $12 - 3 = 9$ km/h

If downstream distance = 30 km:
- Downstream time: $\frac{30}{15} = 2$ hours
- Upstream time: $\frac{30}{9} = \frac{10}{3} \approx 3.33$ hours

---

## VII. Key GMAT Traps

### Trap 1: Adding Rates Incorrectly

You **add rates** only when workers act **independently**. If they interfere or depend on each other, the model is different.

**Wrong:** Two painters working on the same wall at 20% per hour each = 40% per hour (only if they don't interfere).

### Trap 2: Confusing Average Speed with Mean of Speeds

Average speed is harmonic mean, not arithmetic mean, when distances are equal.

$$\bar{S} \neq \frac{v_1 + v_2}{2} \quad \text{(for equal distances)}$$

### Trap 3: Mixture Problems (Conservation)

Remember: The **total amount of solute is conserved** in mixtures. Set up the equation carefully.

**Wrong:** Just averaging percentages ($\frac{20\% + 80\%}{2} = 50\%$) ignores the actual volumes.

### Trap 4: Relative Speed Direction

When two objects move toward each other, speeds **add**. When they move in the same direction, you take the **difference**.

---

## VIII. Multi-Step Word Problems (Integrated Strategy)

### Step 1: Identify the Unknown

What quantity does the problem ask for?

### Step 2: Set Up the Relationship

Use rate equations ($W = R \times T$) or distance equations ($D = S \times T$).

### Step 3: Handle Multiple Conditions

If multiple constraints (e.g., "A can do it in 6 hours, B in 3 hours, working together?"), set up a system.

### Step 4: Solve and Verify

Check that your answer makes intuitive sense.

---

## IX. Practice Questions (Concept Level)

1. **Distance-Rate-Time:** A train travels 300 miles in 5 hours. What's its speed?

2. **Work Rates:** Worker A finishes a task in 5 hours. Worker B finishes in 10 hours. Working together, how long?

3. **Average Speed:** Drive 100 miles at 50 mph, then 100 miles at 80 mph. What's the average speed?

4. **Mixture:** Mix 2 liters of 30% alcohol with 3 liters of 50% alcohol. Final concentration?

5. **Upstream/Downstream:** Boat speed 20 km/h, current 4 km/h. Time to travel 60 km downstream and 60 km upstream?

---

## X. Summary: When to Use Each Concept

| Problem Type | Key Equation | Rate Equation |
|---|---|---|
| Simple distance | $D = S \times T$ | $S = \frac{D}{T}$ |
| Relative speed (toward) | $D = (S_1 + S_2) \times T$ | Combined = $S_1 + S_2$ |
| Work (single worker) | $W = R \times T$ | $R = \frac{1}{T_c}$ |
| Work (parallel) | Work = $(R_1 + R_2) \times T$ | Combined = $R_1 + R_2$ |
| Average speed (equal distances) | Harmonic mean | $\bar{S} = \frac{2S_1 S_2}{S_1 + S_2}$ |
| Mixture | Solute conservation | Weighted average |

---

*End of Quantitative Reasoning Theory Library*

---

**Next Steps:**
- Review each topic's practice questions
- Attempt GMAT problems applying these concepts
- Identify weak areas and revisit derivations
- Export these notes to NotebookLM for further synthesis
