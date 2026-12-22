> SOl ta3 AI !

## Part 1: Multiple Choice Questions (Complexity & Reductions)

### Q1. Optimisation problems such as "find the shortest tour" (TSP) are:

* **Correct answer:** **c) NP-hard.**

* **Explanation:**

  * TSP optimisation asks us to find the shortest possible tour, which is **NP-hard** (not in NP because a proposed tour cannot be verified as *optimal* in polynomial time).

  * Its decision version, *"Is there a tour with cost at most $K$?"*, is **NP-complete**.

### Q2. A polynomial-time reduction $f$ from $A$ to $B$ satisfies:

* **Correct answer:** **a)**

$$
x \in A \iff f(x) \in B
$$

* **Explanation:** A reduction must preserve the answer in both directions: a yes-instance of $A$ must map to a yes-instance of $B$, and a no-instance of $A$ must map to a no-instance of $B$.

### Q3. "NP-complete" means "need exponential time". This is:

* **Correct answer:** **b) False.**

* **Explanation:**

  * No polynomial-time algorithm is currently known for NP-complete problems.

  * However, it has **not been proved** that polynomial time is impossible.

  * Whether $P = NP$ remains an open problem, and NP-complete does not mean unsolvable.

### Q4. For SUBSET-SUM (set $S$, target $t$), a certificate is:

* **Correct answer:** **a) A subset of $S$.**

* **Explanation:** A certificate is a proposed solution $S' \subseteq S$ that can be verified in polynomial time by checking that the selected elements sum to the target:

$$
\sum_{x \in S'} x = t
$$

---

## Part 2: Multiple Choice Questions (Verification & Correctness)

### Q5. A good specification has:

* **Correct answer:** **a) A strong precondition and a weak postcondition.**

* **Explanation:**

  * A **strong precondition** restricts the inputs to valid cases where the algorithm is expected to work.

  * A **weak postcondition** makes the required output easier to satisfy without unnecessary restrictions.

### Q6. In the inductive step of a recursive algorithm, recursive calls must be made on inputs that are:

* **Correct answer:** **c) Smaller and satisfying the precondition.**

* **Explanation:** Recursive correctness proofs rely on induction. Each recursive call must:

  1. Operate on a **smaller input** (ensuring progress toward termination).
  2. **Satisfy the precondition** so the induction hypothesis applies.
  3. Eventually reach a base case.

### Q7. For loops, the loop invariant plays the same role as which tool for recursion?

* **Correct answer:** **a) Induction (base case + inductive step).**

| Loop Correctness | Recursive Correctness |
| :--- | :--- |
| **Initialization** | Base case |
| **Maintenance** | Inductive step |
| **Termination** | Reaching the base case |

### Q8. Which loop does NOT terminate?

* **Correct answer:** **b)**

```text
i ← 0
while i ≥ 0 do
    i ← i + 1
```

* **Explanation:** Initially $i = 0$, and every iteration increments $i$. Thus $i \geq 0$ always holds, and the loop condition **never becomes false**.

---

## Exercises

### Exercise 01: Mathematical Induction

> [!info] Goal
> Prove that `POW(x, n)` returns $x^n$ for every integer $n \geq 0$.

```text
POW(x, n)
    if n = 0 then
        return 1
    else
        return x * POW(x, n - 1)
```

#### a. Base case ($n = 0$)

For $n = 0$, the algorithm returns $1$:

$$
\text{POW}(x, 0) = 1
$$

Since $x^0 = 1$, we have:

$$
\boxed{\text{POW}(x, 0) = x^0}
$$

The base case holds.

#### b. Induction hypothesis

Assume the property holds for an arbitrary integer $k \geq 0$:

$$
\boxed{\text{POW}(x, k) = x^k}
$$

#### c. Inductive step ($k \rightarrow k + 1$)

We prove the property for $k + 1$. From the algorithm definition ($k + 1 > 0$):

$$
\begin{aligned}
\text{POW}(x, k + 1) &= x \times \text{POW}(x, (k + 1) - 1) \\
&= x \times \text{POW}(x, k) \\
&= x \times x^k \qquad \text{(by the induction hypothesis)} \\
&= x^{k+1}
\end{aligned}
$$

Therefore:

$$
\boxed{\text{POW}(x, k + 1) = x^{k+1}}
$$

#### d. Conclusion

Having proved both the base case and the inductive step, by mathematical induction:

$$
\boxed{\forall n \geq 0,\quad \text{POW}(x, n) = x^n}
$$

The algorithm is correct.

---

### Exercise 02: Proof by Contradiction

> [!info] Goal
> Prove that for any integers $a$ and $b$, if $a + b \geq 101$, then $a \geq 51$ or $b \geq 51$.

#### a. Assume the conclusion is false

The negation of "$a \geq 51 \text{ or } b \geq 51$" is:

$$
a < 51 \text{ and } b < 51
$$

Since $a$ and $b$ are integers, this is equivalent to:

$$
\boxed{a \leq 50 \text{ and } b \leq 50}
$$

#### b. Find an upper bound for $a + b$

Adding the two inequalities $a \leq 50$ and $b \leq 50$:

$$
a + b \leq 50 + 50 \implies \boxed{a + b \leq 100}
$$

#### c. Explain the contradiction

From the hypothesis, we have $a + b \geq 101$, whereas our assumption yields $a + b \leq 100$. These two inequalities cannot hold simultaneously, which is a **contradiction**.

#### d. Conclusion

Our assumption that the conclusion was false is incorrect. Therefore:

$$
\boxed{a + b \geq 101 \implies a \geq 51 \text{ or } b \geq 51}
$$

---

## Final Answer Sheet

### MCQ Answer Key

| Question | Answer | Key Concept |
| :--- | :--- | :--- |
| **Q1** | **C** | NP-hard |
| **Q2** | **A** | If and only if ($x \in A \iff f(x) \in B$) |
| **Q3** | **B** | Not proved exponential ($P \stackrel{?}{=} NP$) |
| **Q4** | **A** | A subset of $S$ |
| **Q5** | **A** | Strong precondition (and weak postcondition) |
| **Q6** | **C** | Smaller inputs satisfying the precondition |
| **Q7** | **A** | Mathematical induction |
| **Q8** | **B** | Does not terminate |

### Proof Exercises Summary

* **Exercise 01:** Mathematical induction
* **Exercise 02:** Proof by contradiction

---

## Important Rules to Memorize

> [!tip] Exam Cheat Sheet
> 1. **Mathematical induction:** Base case, induction hypothesis, inductive step, conclusion.
> 2. **Proof by contradiction:** Assume the opposite, derive a contradiction, conclude the original statement.
> 3. **Reduction ($A \leq_p B$):** Transform $A$ into $B$ in polynomial time while preserving yes/no answers.
> 4. **NP certificate:** A proposed solution that can be verified in polynomial time.
> 5. **NP-hard:** At least as hard as every problem in NP.
> 6. **NP-complete:** Both NP-hard and in NP.
> 7. **Total correctness:** Partial correctness + termination.
> 8. **Loop invariant:** Initialization, maintenance, termination/use.