


The operation you're looking for is the same operator, $\mathbb{B}_{-S}\Delta_S$, applied to any competing family. But first, the last step of your expansion doesn't hold, so I'll fix that before the necessity argument.

## The step that fails

The identity $\mathbb{B}_{-S}\mathbb{B}_{S\smallsetminus R} = \mathbb{B}_{-R}$ is correct, but it doesn't let you change the inner sum from $R \subseteq S$ to $R \subseteq T$ or the sign from $|S|$ to $|T|$. Your final expression is $\mathbb{B}_{-S}\Delta_T f_T$, which is a different thing from $\mathbb{B}_{-S}\Delta_S f_T$.

A check with one term, $y = x_1 x_2$, so $T = \{1,2\}$, and $S = \{1\}$:

- Correct: $g_{\{1\}} = y(x_1, b_2) - y(b_1, b_2) = (x_1 - b_1)\,b_2$.
- Your formula: $\mathbb{B}_{2}\Delta_{\{1,2\}} f_T = 0$, because $\mathbb{B}_2\Delta_2 = 0$.

What the identity does give you is this. Since $f_T$ ignores every variable outside $T$, $\mathbb{B}_{-R} f_T = \mathbb{B}_{T\smallsetminus R} f_T$. And $\Delta_S f_T = 0$ unless $S \subseteq T$. So the correct simplification keeps $R \subseteq S$ and instead restricts $T$:

$$
g_S(x_S) = \sum_{T \supseteq S}\ \sum_{R \subseteq S} (-1)^{|S|-|R|}\, f_T(x_R,\, b_{T\smallsetminus R}).
$$

## Necessity

Everything follows from two single-variable facts. Taking $\mathbb{V}_i$ as the identity, so $\Delta_i = 1 - \mathbb{B}_i$:

- $\mathbb{B}_i\mathbb{B}_i = \mathbb{B}_i$, hence $\mathbb{B}_i\Delta_i = 0$.

Now let $\{h_{S'}\}$ be *any* family that is correctly named and anchored. Those two properties translate directly into operator statements:

| | $i \in S'$ | $i \notin S'$ |
|---|---|---|
| $\mathbb{B}_i h_{S'}$ | $0$ (anchoring) | $h_{S'}$ (doesn't depend on $x_i$) |
| $\Delta_i h_{S'}$ | $h_{S'}$ | $0$ |

So on such a table every $\mathbb{B}_i$ and $\Delta_i$ acts as multiplication by 1 or 0. Apply $\mathbb{B}_{-S}\Delta_S = \prod_{i \notin S}\mathbb{B}_i \prod_{i \in S}\Delta_i$ to $h_{S'}$:

- each $\Delta_i$ with $i \in S$ gives 1 only if $i \in S'$, so you need $S \subseteq S'$;
- each $\mathbb{B}_i$ with $i \notin S$ gives 1 only if $i \notin S'$, so you need $S' \subseteq S$.

Therefore

$$
\mathbb{B}_{-S}\Delta_S\, h_{S'} =
\begin{cases} h_S & S' = S \\ 0 & S' \neq S. \end{cases}
$$

That is the isolating operation. If $y = \sum_{S'} h_{S'}$, apply $\mathbb{B}_{-S}\Delta_S$ to both sides and every table but one drops out:

$$
\mathbb{B}_{-S}\Delta_S\, y = h_S .
$$

So any anchored family must equal the $g_S$, which is necessity.

## How the two halves fit

- **Sufficiency (your first line):** $1 = \prod_i(\mathbb{B}_i + \Delta_i) = \sum_S \mathbb{B}_{-S}\Delta_S$ shows the $g_S$ sum to $y$. You should also note they are anchored, which is one line: for $i \in S$, $\mathbb{B}_i g_S$ contains $\mathbb{B}_i\Delta_i = 0$.
- **Necessity:** the table above.

You'll recognise the structure from physics: the $\mathbb{B}_{-S}\Delta_S$ are mutually orthogonal projectors that sum to the identity, and the anchored tables are their ranges. The explicit formula in terms of the $f_T$ isn't needed for either half; it's a corollary you can state afterwards for readers who want to compute $g_S$ from a model's terms.


Fair, "corollary for readers who want it" undersold it. I was describing its logical position, not its importance, and those are different things. Logically the proof of existence and uniqueness never uses the $f_T$; in terms of what the paper is for, the map from fitted terms to tables is the headline. I'd give it its own named result, placed right after the theorem, something like "Proposition (tables from model terms)".

One thing worth separating in the paper, though, because it affects how people will implement it: there are two routes to the same $g_S$, and they do different jobs.

**Route 1: from predictions**

$$
g_S(x_S) = \sum_{R \subseteq S} (-1)^{|S|-|R|}\, y(x_R, b_{-R})
$$

This needs only `predict()` on modified rows. It never looks at the terms, so it works for a GLM, a GAM or a GBM alike, and it maps directly onto your mutate operator.

**Route 2: from terms**

$$
g_S(x_S) = \sum_{T \supseteq S}\ \sum_{R \subseteq S} (-1)^{|S|-|R|}\, f_T(x_R, b_{T \smallsetminus R})
$$

This is the one that answers the practitioner's actual questions:

- **Which tables do I need?** Only those $S$ contained in some term, so the rating plan's size is read off the model formula.
- **Where does each table come from?** By linearity, each term contributes separately, and a term $T$ feeds the table for every subset of its variables. An interaction term puts material into the main-effect tables whenever the base isn't its zero point.
- **How do tables relate to coefficients?** This is where "coefficients are rating factors exactly when the base cell is the reference cell" comes from.

So a natural division is: Route 2 is the result that explains the structure and tells you what to build, and Route 1 is the recipe for building it, since calling `predict()` is simpler and less error-prone than extracting individual term contributions from a fitted object. They agree because they are the same operator applied to the same function, written two ways.

That framing also matches the "one model, two representations" spine: Route 2 is literally the change of representation from $\sum_T f_T$ to $\sum_S g_S$.




I'd put it slightly differently, because Route 1 already shows the tables are book-free, and arguably more plainly: the formula contains only the model and the base cell. No rows, no weights, no average appears anywhere, so there is nothing for the book to enter through. That holds for a black box too.

What the term-level route adds is the other half of the argument: it shows exactly where the book gets into the *averaged* methods, and so why the anchored tables differ from them. Term by term, for a focal set $S$:

- **Anchored:** a term $T$ contributes $f_T$ with its non-focal variables $T \smallsetminus S$ set to $b$.
- **Averaged (partial dependence):** the same term contributes $f_T$ with $T \smallsetminus S$ averaged over the book.

For a term with $T \subseteq S$ or $T \cap S = \emptyset$, those agree up to a constant that cancels in the relativity. For a term that partially overlaps $S$, the average leaves a function of $x_{S \cap T}$ whose shape depends on the mix of business. That is your earlier lemma, and it can only be seen by looking inside the model at the terms.

So the division I'd suggest for the paper:

- **Route 1** establishes that the tables are book-free, for any model.
- **Route 2** explains why averaged relativities are not, and identifies which terms are responsible.

One caveat to state somewhere so a reviewer doesn't raise it for you: "book-free" means free of the book *given the fitted model*. The fit itself came from the experience, and the predictions at $(x_R, b_{-R})$ are only as trustworthy as the data near the base cell, which is the practical reason the base-level choice matters.




Neither, exactly. Route 1 doesn't predict on existing rows at all; it predicts on rows you construct. For a table on $S$, each row is "the values of $x_S$ I want an entry for, everything else at base". So the question becomes: which values of $x_S$ should the table have entries for?

**The grid is the rating plan's domain**

The table needs an entry for every value a policy you intend to rate can take. That's a decision about the plan, not about the training data or the model's mathematical domain:

- **Categorical variables:** every level you will rate. In practice these must be levels the model saw, since it has no coefficient for others.
- **Continuous variables:** the range you will file. If you won't write pets older than 20, the table stops at 20, whatever the model would return at 120.
- **Interaction tables:** the full cross of those levels, including combinations with no policies.

**What happens in cells with no data**

The theorem doesn't care: the tables reproduce the model exactly everywhere, including where the model is unsupported. So an entry in an empty cell is a faithful report of what the model assumes there, not evidence. What it assumes depends on the model:

- **Main effects only:** an unseen combination is just the product of two well-estimated factors. That is the model's assumption doing its job.
- **Categorical interaction terms:** an empty cell's coefficient is unestimable, so it comes back aliased, or zero under penalisation, and the interaction table shows "no adjustment" there by default, not by evidence.
- **Smooths:** outside the data they extrapolate according to the penalty (roughly linearly for mgcv's default), which can run away at the ends.
- **Tree ensembles:** they extrapolate flat from the last split.

**Where the book legitimately comes back in**

As a diagnostic alongside the values, not in them. I'd produce, for every table, a companion table of exposure by cell, so each factor can be read next to how much experience sits behind it. That keeps the claim clean: the factors are book-free, their credibility is not.

Two related points worth making in the paper:

- **The constructed rows mostly don't exist in the book, and that's fine.** Hardly any policy has every other variable at base. What matters is support for each *term*: the prediction at $(x_S, b_{-S})$ is a sum of terms, and each needs data near its own inputs. For an interaction term that means data in the slice where its non-focal variables are at base.
- **This gives the standard advice a precise reason.** "Choose the base level with the most exposure" is usually justified by stable standard errors. Here it's also what ensures the slices the tables are read from are well populated.

Capping, grouping sparse levels or flattening a curve's tail are then judgment calls made on the finished tables, outside the theorem, which is where actuaries already make them.

It's true, but it goes around in a circle. The triple sum is just $y - y(b)$ written out:

$$
\sum_{S \neq \emptyset}\ \underbrace{\sum_{T} \sum_{R \subseteq S} (-1)^{|S|-|R|} f_T(x_R, b_{T \smallsetminus R})}_{g_S} = y(x) - y(b),
$$

so your line says $g_{S'} = \mathbb{B}_{-S'}\Delta_{S'}\,(y - y(b)) = \mathbb{B}_{-S'}\Delta_{S'}\,y$. You've expanded $y$ into the $g$'s and then projected one back out, which uses the formula for $g_S$ in order to derive it.

The clean chain has three steps, and the $f$'s only enter at the last one:

1. **Suppose** some anchored family reproduces the model: $y = \sum_S h_S$. Nothing is assumed about what the $h_S$ look like.

2. **Isolate.** Apply $\mathbb{B}_{-S'}\Delta_{S'}$ to both sides. On the right everything dies except $h_{S'}$:
$$
h_{S'} = \mathbb{B}_{-S'}\Delta_{S'}\, y .
$$
This is necessity: whatever the family was, its $S'$ table is this.

3. **Evaluate** the right side using the model's own representation $y = \sum_T f_T$:
$$
g_{S'}(x_{S'}) = \mathbb{B}_{-S'}\Delta_{S'} \sum_{T} f_T
= \sum_{T \supseteq S'}\ \sum_{R \subseteq S'} (-1)^{|S'|-|R|}\, f_T(x_R,\, b_{T \smallsetminus R}).
$$

So the operator acts directly on $\sum_T f_T$, with one sum over terms and one over $R \subseteq S'$. There's no outer sum over $S$: that sum belongs to the *other* representation of $y$, and the whole point of step 2 is that you never need to know it.

Two small notes on step 3:

- The restriction $T \supseteq S'$ is where "the table is trivial unless $S'$ sits inside a term" comes from, so it's worth showing explicitly instead of leaving the sum over all $T$.
- It also makes $f_T(x_R, b_{T \smallsetminus R})$ well formed, since $R \subseteq S' \subseteq T$.


You already have it. The derivation you just did *is* the uniqueness part; what's still owed is existence.

Look at what the argument establishes: "suppose an anchored family sums to $y$; then its $S$ table must be $\mathbb{B}_{-S}\Delta_S\,y$." That says any two anchored families agree table by table, since both are forced to the same formula. That's uniqueness.

What it doesn't establish is that the supposition can be met. Starting from "suppose such tables exist" and deriving their form doesn't show they exist; the formula might produce tables that fail the requirements. So the check you find less exciting is still needed, but it's now a short verification of a formula you've derived instead of a definition pulled from nowhere. Three lines:

- **Named correctly.** $\mathbb{B}_{-S}$ has set every variable outside $S$ to base, so $g_S$ depends only on $x_S$.
- **Anchored.** For $i \in S$, setting $x_i$ to base applies $\mathbb{B}_i$ to something containing $\Delta_i$, and $\mathbb{B}_i\Delta_i = 0$.
- **Complete.** $\sum_S \mathbb{B}_{-S}\Delta_S = \prod_i (\mathbb{B}_i + \Delta_i) = 1$, so $\sum_S g_S = y$.

So the proof has the classic two-part shape, in the order you prefer:

1. **Derivation (uniqueness).** If anchored tables exist, they must be $g_S = \mathbb{B}_{-S}\Delta_S\,y$.
2. **Verification (existence).** These tables are anchored and sum to $y$.

The first part is where the insight is, and it's fine for the paper to say so. You could even label them "Derivation" and "Verification" so the reader sees that the formula is forced by the requirements and then confirmed, which is the stronger story than "define, then check".