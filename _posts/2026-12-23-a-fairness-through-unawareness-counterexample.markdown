---
layout: post
title:  "A Fairness Through Unawareness Counterexample"
subtitle: "The case for training on sensitive attributes"
date:   2026-12-23 00:00:00 -0500
categories: jekyll update
---

<a href="https://www.youtube.com/shorts/Qi9zMpovu6Y">In this town</a>, I am the dean of Arnav University. *HUSS! HUSS! HUSS!* I personally do not care for contrived personal statements, so I consider just two factors for admission:

1. An applicant's score on a special standardized test
2. Whether an applicant took advanced coursework

Suppose that in this town, there are two groups of people who apply to my college: Reds and Blues. Reds typically do better on the standardized test; across the population, their scores are normally distributed with a mean of $$20$$ and a standard deviation of $$5$$, while Blues' scores are normally distributed with a mean of $$15$$ and a standard deviation of $$5$$. Here are the test score distributions of 500 Red and 500 Blue applicants in this year's batch:

<details>
<summary><b>View Code</b></summary>
{% highlight python %}
# Generated with assistance of Claude

import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="white")
np.random.seed(0)
COLORS = {"Reds": "#e34948", "Blues": "#2a78d6"}

n_red, n_blue = 500, 500

red_scores = np.random.normal(loc=20, scale=5, size=n_red)
blue_scores = np.random.normal(loc=15, scale=5, size=n_blue)

red_courses = np.random.binomial(1, 0.8, size=n_red)
blue_courses = np.random.binomial(1, 0.2, size=n_blue)

scores = {"Reds": red_scores, "Blues": blue_scores}
courses = {"Reds": red_courses, "Blues": blue_courses}

bins = np.linspace(min(s.min() for s in scores.values()),
                   max(s.max() for s in scores.values()), 35)

fig, ax = plt.subplots(figsize=(8, 4.5))
for group, s in scores.items():
    sns.histplot(s, bins=bins, color=COLORS[group], alpha=0.45, label=group, ax=ax)
    ax.axvline(s.mean(), color=COLORS[group], linestyle="--", linewidth=1.5)

ax.set(title="Test scores by group", xlabel="Test score", ylabel="Number of students")
ax.legend(frameon=False)
sns.despine()
plt.tight_layout()
plt.show()
{% endhighlight %}
</details>

<img src="/assets/article_images/2026-12-23-images/reds_blues_test_scores.png" alt="Fictional standardized test score distribution of Reds and Blues">

On the other hand, due to Blues being historically marginalized and denied educational opportunities, they are underrepresented in advanced coursework. Across the population, 80% of Reds take advanced coursework, compared to just 20% of Blues; we see similar numbers in our applicant pool of 1,000 students:



<details>
<summary><b>View Code</b></summary>
{% highlight python %}

# ...continuing from previous code block

x = np.arange(2)
width = 0.38
fig, ax = plt.subplots(figsize=(7, 4))
for offset, (group, c) in zip((-width/2, width/2), courses.items()):
    pct = [100 * (c == 1).mean(), 100 * (c == 0).mean()]
    bars = ax.bar(x + offset, pct, width - 0.02, color=COLORS[group], label=group)
    ax.bar_label(bars, fmt="%.0f%%", padding=2)
ax.set_xticks(x, ["Took advanced coursework", "Did not"])
ax.set(ylabel="% of group", ylim=(0, 100), title="Advanced coursework by group")
ax.legend(frameon=False)
sns.despine()
plt.tight_layout()
plt.show()
{% endhighlight %}
</details>

<img src="/assets/article_images/2026-12-23-images/reds_blues_advanced_coursework.png" alt="Fictional distribution of Reds and Blues in advanced coursework">

To decide whether I admit a prospective applicant, I estimate their chances of succeeding at my hallowed institution with the following (clipped) linear probability model, which I have trained on years of historical applicant data:

$$ P(\text{success}) = \min \left(1, \max \left( 0.02 \times \text{Test Score} + 0.05 \times \mathbf{1}\{\text{Advanced Coursework}\} + 0.20 \times \mathbf{1}\{\text{Red}\} \right) \right)$$

According to my model, every extra point you score on the standardized test confers an additional 2 percentage-points in probability of success; taking advanced coursework confers an extra 5 percentage-points of probability; and simply just being Red confers a whopping 20 percentage-point increase in probability of success (back when schools were segregated in this town, a lot of their rich Red parents went to Arnav University, and they've donated several buildings to ensure their Red kids get into my school).

Due to budget constraints and my desire to maintain a facade of exclusivity, I rank every applicant by their success probability and admit the top 10% of applicants. Unsurprisingly, the overwhelming majority of my admitted student body will be Red; they score better on tests, take more advanced coursework, and get a boost simply just for being Red. In my admissions model, the average Red student will score $$0.64$$, while the average Blue student will score just $$0.31$$. In fact, if a Red applicant and a Blue applicant have the exact same test score and advanced coursework, the Red applicant will still score $$0.20$$ higher than the Blue applicant.

Under this decision rule, this year, we would have accepted 100 Red students (a 20% acceptance rate), but ZERO Blue students.

<details>
<summary><b>View Code</b></summary>
{% highlight python %}

# ...continuing from previous code block

probs = {}
for group in scores:
  probs[group] = np.clip(0.02 * scores[group] + 0.05 * courses[group] + 0.20 * (group == "Reds"), 0, 1)

# Admit the top 10% of all 1,000 applicants
all_probs = np.concatenate(list(probs.values()))
n_admit = int(0.10 * all_probs.size)
cutoff = np.sort(all_probs)[-n_admit]

print(f"Cutoff: {cutoff:.3f}")
for group, p in probs.items():
    admitted = (p >= cutoff).sum()
    print(f"{group}: {admitted} of {p.size} admitted ({admitted / p.size:.1%})")

# Generated with assistance of Claude

from matplotlib.colors import LinearSegmentedColormap
from matplotlib.lines import Line2D

# One gradient per group: pale = low score, dark = high score
cmaps = {"Reds": LinearSegmentedColormap.from_list("r", ["#f6b5b5", "#e34948", "#6e0f0f"]),
         "Blues": LinearSegmentedColormap.from_list("b", ["#b3d0f5", "#2a78d6", "#0b2f5e"])}
markers = {0: "o", 1: "^"}            # circle = no coursework, triangle = took it
rows = {"Reds": 1, "Blues": 0}
jitter = np.random.default_rng(1)     # separate generator, leaves your data untouched

all_probs = np.concatenate(list(probs.values()))
cutoff = np.sort(all_probs)[-int(0.10 * all_probs.size)]
norm = (all_probs.min(), all_probs.max())

fig, ax = plt.subplots(figsize=(12, 5.5))
for group, p in probs.items():
    y = rows[group] + jitter.uniform(-0.32, 0.32, size=p.size)
    sns.scatterplot(x=p, y=y, hue=p, palette=cmaps[group], hue_norm=norm,
                    style=courses[group], markers=markers, s=26,
                    edgecolor="white", linewidth=0.3, legend=False, ax=ax)

ax.axvline(cutoff, color="black", linestyle="--", linewidth=1.5)
ax.text(cutoff + 0.008, 1.43, f"Top 10% cutoff: {cutoff:.2f}", va="center")

handles = [Line2D([], [], marker=m, linestyle="", color="gray", markersize=8, label=label)
           for m, label in [("o", "No advanced coursework"), ("^", "Took advanced coursework")]]
ax.legend(handles=handles, frameon=False, loc="upper center",
          bbox_to_anchor=(0.5, -0.13), ncol=2)

ax.set_yticks(list(rows.values()), list(rows.keys()))
ax.set(title="Where every applicant ranks", xlabel="Estimated probability of success",
       ylim=(-0.5, 1.55))
sns.despine(left=True)
ax.tick_params(axis="y", length=0)
plt.tight_layout()
plt.show()
{% endhighlight %}
</details>

<img src="/assets/article_images/2026-12-23-images/applicant_rankings.png" alt="Success Probability and Acceptance Distribution, Reds vs Blues">

Now, Blues protest that this is supremely *unfair*. No matter how well they do, they will always have a structural disadvantage in this admissions system compared to Red applicants, largely due to past discrimination that created systemic barriers in education.

So in the interest of rectifying historical injustices and in pursuit of a broader ethos that my campus should "look like" the town, I compromise: I'll still have a 10% overall acceptance rate to maintain my institution's prestige, but I'll pledge to make sure that Red students and Blue students have an equal acceptance rate of 10% per group.

Unfortunately, now Reds are mad at me because I've introduced a new type of unfairness; they see Blues with worse test scores and no advanced coursework gaining admission to my university. In fact, there is such a huge uproar over this that the legal battle makes it all the way to the Supreme Court, who affirm the unconstitutionality of my "equitable" admissions policy. They argue that I am discriminating on the basis of color and that my admissions model must be color-blind. And it's not just the Supreme Court that says this; legislators who are concerned about "algorithmic bias" question why I even had a sensitive feature like color as an input into my success probability model, and pass a law mandating that I need to take it out.

This leads to a "fairness through unawareness" admissions model, ignoring clipping:

$$\text{Success}_i \approx -0.05 + 0.026 \times \text{Test Score}_i + 0.15 \times \text{Advanced Coursework}_i + \epsilon_i$$

<details style="margin-bottom: 1em;">
<summary><b>View Derivation</b></summary>
We know the coefficients of the FtU model from the <a href="https://en.wikipedia.org/wiki/Omitted-variable_bias">omitted variable bias (OVB) formula</a>. I'm going to take the proof for granted here since it's a famous result, but if you're interested, OVB can be formulated in a lot of different ways. Nobel Prize winner Esther Duflo's <a href="https://openlearninglibrary.mit.edu/assets/courseware/v1/dbcda49448cf5453bfe40b3181f77699/asset-v1:MITx+14.310x+2T2021+type@asset+block/14310x_Lecture_Slides_20__2_.pdf">slides</a> on it are quite good.

Anyways, our original regression specification takes the form:

$$y = \beta_0 + \beta_1 s + \beta_2 c + \gamma r + \epsilon, \qquad \beta = \begin{bmatrix} \beta_0 \\ \beta_1 \\ \beta_2 \end{bmatrix}$$

...where s, c, and r represent test score, advanced coursework taken, and red color, respectively. Invoking the OVB formula for the short regression where we remove red color, our new coefficients would be:

$$\tilde{\beta} = \beta + \gamma \cdot \left(X^TX\right)^{-1}\left(X^T r\right) $$

This is essentially saying that our modified coefficients equal the old coefficients plus whatever the "effect" of the removed variable is on our outcome multiplied by how the removed variable and our other variables move or vary together.

Suppose we center the variables in our design matrix such that the intercept column disappears. Then we are left with the variance-covariance matrix:

$$\frac{1}{n} \left(X^TX\right) = \begin{bmatrix}Var(s) & Cov(s, c) \\ Cov(c, s) & Var(c)\end{bmatrix}$$

As well as:

$$\frac{1}{n} \left(X^Tr\right) = \begin{bmatrix}Cov(s, r) \\ Cov(c, r) \end{bmatrix}$$

Since test scores are a 50-50 mixture of two normal distributions, we can invoke the <a href="https://statproofbook.github.io/P/var-tot.html">law of total variance</a> to recover:

$$Var(s) = \mathbb{E}\left[Var(s \mid r)\right] + Var(\mathbb{E}\left[s \mid r\right])$$

The first term is just the equally-weighted convex sum of the variance of each normal score distribution:

$$\mathbb{E}\left[Var(s \mid r)\right] = 0.5 \sigma^2_R + 0.5 \sigma^2_B = 25$$

The second term is the variance of a conditional expectation which takes a value of 20 with probability 0.5, and a value of 15 with probability 0.5. In other words:

$$\mathbb{E}\left[s \mid r\right] = 15 + 5r, r \sim \text{Ber}(0.5) \implies Var(\mathbb{E}\left[s \mid r\right]) = 5^2(0.25) = 6.25$$

$$\therefore Var(s) = 25 + 6.25 = 31.25$$

In a similar vein we can solve for the variance of the coursework distribution among applicants:

$$Var(c) = \mathbb{E}\left[Var(c \mid r)\right] + Var(\mathbb{E}\left[c \mid r\right])$$

For the first term, within each color, taking advanced coursework is a Bernoulli random variable, giving us a convex sum of Bernoulli variances:

$$\mathbb{E}\left[Var(c \mid r)\right] = 0.5(0.8(0.2)) + 0.5(0.2(0.8)) = 0.16$$

For the second term, we once again have a conditional expectation which takes a value of 0.8 with probability 0.5, and a value of 0.2 with probability 0.5, giving us:

$$\mathbb{E}\left[c \mid r\right] = 0.2 + 0.6r, r \sim \text{Ber}(0.5) \implies Var(\mathbb{E}\left[c \mid r\right]) = 0.6^2(0.25) = 0.09$$

$$\therefore Var(c) = 0.16 + 0.09 = 0.25$$

Now for the covariance terms, we can invoke the <a href="https://statproofbook.github.io/P/cov-tot.html">law of total covariance</a>. Starting with the covariance between the applicants' score and coursework distributions:

$$Cov(s, c) = \mathbb{E}\left[Cov(s, c \mid r)\right] + Cov\left(\mathbb{E}[s \mid r], \mathbb{E}[c \mid r]\right)$$

Luckily for us, within each color, test scores and taking advanced coursework are uncorrelated, so the first term is just zero. For the second term, both conditional expectations are linear in *r*, which is a Bernoulli(0.5) random variable:

$$Cov(s, c) = 0 + Cov(15 + 5r, 0.2 + 0.6r) = (5)(0.6)(0.25) = 0.75$$

Now for the other two:

$$Cov(s, r) = \mathbb{E}\left[Cov(s, r \mid r)\right] + Cov\left(\mathbb{E}[s \mid r], \mathbb{E}[r \mid r]\right)$$

Once we condition on color, *r* is a constant, so the first term is zero. Also, 

$$\mathbb{E}[r \mid r] = r$$

$$\implies Cov(s, r) = 0 + Cov(15 + 5r, r) = 5, \qquad Var(r) = 5(0.25) = 1.25$$

By the same argument:

$$Cov(c, r) = 0 + Cov(0.2 + 0.6r, r) = 0.6, , \qquad Var(r) = 0.6(0.25) = 0.15$$

We now have all the ingredients to just plug and chug into our original OVB formula:

$$\begin{bmatrix} \tilde{\beta}_1 \\ \tilde{\beta}_2 \end{bmatrix} = \begin{bmatrix} 0.02 \\ 0.05 \end{bmatrix} + 0.2 \begin{bmatrix} 31.25 & 0.75 \\ 0.75 & 0.25 \end{bmatrix}^{-1} \begin{bmatrix} 1.25 \\ 0.15 \end{bmatrix} = \begin{bmatrix} 37/1450 \\ 89/580 \end{bmatrix} \approx \begin{bmatrix} 0.026 \\ 0.153 \end{bmatrix}$$

To recover the intercept, note that a regression with an intercept passes through the means. The average success probability is

$$\mathbb{E}[y] = 0.02(17.5) + 0.05(0.5) + 0.2(0.5) = 0.475$$

so

$$\tilde{\beta}_0 = 0.475 - \tfrac{37}{1450}(17.5) - \tfrac{89}{580}(0.5) = -\tfrac{7}{145} \approx -0.05$$

</details>

<br>

Now, in this newly estimated model, simply taking advanced coursework adds an extra 15 percentage-points of success probability, whereas before it was just 5 percentage-points. That's because even though the model does not explicitly use color as input, an applicant's color is highly correlated with both their test score and their advanced coursework. If I told you an applicant scored a 30 *and* took advanced coursework, you can fairly reasonably infer their color, and the model is no different in this respect. In other words, taking advanced coursework "soaks up" much of the credit that used to go to being Red.

This is the core issue with "fairness through unawareness" in machine learning. We simply cannot delete sensitive features from the inputs, because if those sensitive features are *correlated* with the other features present, the model will essentially just infer information about the sensitive feature from the other features present.

We can compare our blatantly biased model and our "10% equity" model with our FtU model on various fairness dimensions[^1]:

$$
\begin{array}{lcccccc}
\hline
 & \text{Model with color} &  & \text{10\% equity} &  & \text{FtU model} &  \\
\text{Measure} & \text{Red} & \text{Blue} & \text{Red} & \text{Blue} & \text{Red} & \text{Blue} \\
\hline
\textbf{Demographic parity} & & & & & & \\
\quad \text{Admission rate} & 20.0\% & 0.0\% & 10.0\% & 10.0\% & 18.6\% & 1.4\% \\
\textbf{Equalized odds} & & & & & & \\
\quad \text{True positive rate} & 24.5\% & 0.0\% & 12.8\% & 16.0\% & 22.8\% & 2.6\% \\
\quad \text{False positive rate} & 12.2\% & 0.0\% & 5.1\% & 7.4\% & 11.3\% & 0.9\% \\
\textbf{Predictive parity} & & & & & & \\
\quad \text{Success rate among admits} & 77.8\% & \text{n/a} & 81.6\% & 48.6\% & 78.0\% & 57.2\% \\
\hline
\end{array}
$$

As you can see, our FtU model has *slightly* better demographic parity than a model that explicitly gives Red applicants a boost – Blue students are now admitted under the FtU model – but the differences are quite small considering the goal is to *remove* bias introduced by color. And this result is mainly driven by our choice of toy coefficients; had the coefficients been even more drastic, it's possible the FtU model wouldn't have changed the base disparity at all.

In some situations, it might be a worthwhile argument to say that if base rates really are this radically different between groups, then a model reflecting this underlying base rate is itself justified. This is a fairly common argument among opponents of affirmative action, who also argue that universities do a disservice to minority students who have lower academic merit and thus are more likely to struggle once they matriculate. Even in our toy example, the success rate for admitted Blue students is actually *higher* when we use the FtU model than if we explicitly try to admit 10% of Blue students.

But this is also fairly unsatisfying. Is it really just impossible to make a model "blind" to sensitive attributes if they are correlated with other features?

This has sparked some interest in debiasing methods among ML fairness researchers. One very simple idea is that we don't actually have to omit the sensitive attribute from the feature space at all. We can train the model including this sensitive attribute, and then when we make downstream predictions, we can *marginalize*, or take a weighted average, over the sensitive attribute.

In our Reds and Blues admissions example, we can retain our original model that explicitly takes color into consideration. However, when we evaluate an applicant under this model, rather than imputing either $$1$$ if they are Red or $$0$$ if they are blue, we impute a value of $$0.5$$ for everyone. Since we explicitly included color during the model training stage, the other coefficients *do not* "soak up" information contained by an applicant's color, as they did in the FtU model. Because of this setup, we allow the model to *learn* from color, but do not let color affect how applicants are ranked.

<details>
<summary><b>View Code</b></summary>
{% highlight python %}

# ...continuing from previous code block

# Generated with assistance of Claude

from matplotlib.colors import LinearSegmentedColormap
from matplotlib.lines import Line2D

# Train with color, then mask it: everyone gets red = 0.5
masked_probs = {g: np.clip(0.02 * scores[g] + 0.05 * courses[g] + 0.20 * 0.5, 0, 1)
                for g in scores}

# One gradient per group: pale = low score, dark = high score
cmaps = {"Reds": LinearSegmentedColormap.from_list("r", ["#f6b5b5", "#e34948", "#6e0f0f"]),
         "Blues": LinearSegmentedColormap.from_list("b", ["#b3d0f5", "#2a78d6", "#0b2f5e"])}
markers = {0: "o", 1: "^"}            # circle = no coursework, triangle = took it
rows = {"Reds": 1, "Blues": 0}
jitter = np.random.default_rng(1)     # separate generator, leaves your data untouched

all_probs = np.concatenate(list(masked_probs.values()))
cutoff = np.sort(all_probs)[-int(0.10 * all_probs.size)]
norm = (all_probs.min(), all_probs.max())

fig, ax = plt.subplots(figsize=(12, 5.5))
for group, p in masked_probs.items():
    y = rows[group] + jitter.uniform(-0.32, 0.32, size=p.size)
    sns.scatterplot(x=p, y=y, hue=p, palette=cmaps[group], hue_norm=norm,
                    style=courses[group], markers=markers, s=26,
                    edgecolor="white", linewidth=0.3, legend=False, ax=ax)

ax.axvline(cutoff, color="black", linestyle="--", linewidth=1.5)
ax.text(cutoff + 0.008, 1.58, f"Top 10% cutoff: {cutoff:.2f}", va="center")
for group, p in masked_probs.items():
    ax.text(cutoff + 0.008, rows[group] + 0.40, f"{(p >= cutoff).sum()} admitted", va="center")

handles = [Line2D([], [], marker=m, linestyle="", color="gray", markersize=8, label=label)
           for m, label in [("o", "No advanced coursework"), ("^", "Took advanced coursework")]]
ax.legend(handles=handles, frameon=False, loc="upper center",
          bbox_to_anchor=(0.5, -0.13), ncol=2)

ax.set_yticks(list(rows.values()), list(rows.keys()))
ax.set(title="Where every applicant ranks: train-and-mask approach",
       xlabel="Estimated probability of success", ylim=(-0.5, 1.68))
sns.despine(left=True)
ax.tick_params(axis="y", length=0)
plt.tight_layout()
plt.show()
{% endhighlight %}
</details>

<img src="/assets/article_images/2026-12-23-images/applicant_rankings_train_then_mask.png" alt="Train Then Mask: Success Probability and Acceptance Distribution, Reds vs Blues">



$$
\begin{array}{lcccccc}
\hline
 & \text{Model with color} &  & \text{FtU model} &  & \text{Marginalized} &  \\
\text{Measure} & \text{Red} & \text{Blue} & \text{Red} & \text{Blue} & \text{Red} & \text{Blue} \\
\hline
\textbf{Demographic parity} & & & & & & \\
\quad \text{Admission rate} & 20.0\% & 0.0\% & 18.6\% & 1.4\% & 18.2\% & 1.8\% \\
\textbf{Equalized odds} & & & & & & \\
\quad \text{True positive rate} & 24.5\% & 0.0\% & 22.8\% & 2.6\% & 22.4\% & 3.4\% \\
\quad \text{False positive rate} & 12.2\% & 0.0\% & 11.3\% & 0.9\% & 10.8\% & 1.1\% \\
\textbf{Predictive parity} & & & & & & \\
\quad \text{Success rate among admits} & 77.8\% & \text{n/a} & 78.0\% & 57.2\% & 78.4\% & 56.7\% \\
\hline
\end{array}
$$

Again, even here, you'll notice that we haven't improved upon the model with color or the FtU model by *that* much. But it's still noteworthy that explicitly training with color included still does improve demographic parity over a model we attempt to "blind" to color altogether; we admit two more blue students with this approach! And importantly, unlike with the FtU model, the weights on test score and coursework no longer carry any information borrowed from color, while still allowing us to claim that two applicants with the same score and coursework are treated identically, regardless of color. (Note that "de-biasing" the model weights doesn't change gaps in the inputs; differences in ranking/admission rates still reflect the fact that the distributions of test scores and coursework look very different by color.)

I think it's useful to push back against the idea that just deleting sensitive features from the feature space means that the model does not use biases learned from those features when it makes predictions. Believe it or not, including sensitive features during training can, in fact, be de-biasing! This post's counterexample to fairness through unawareness uses a very simple <a href="https://arxiv.org/pdf/1811.04973">train-then-mask</a> de-biasing technique, but more complex ones exist as well (see: <a href="https://arxiv.org/pdf/1801.07593">adversarial learning</a>, <a href="https://proceedings.mlr.press/v54/zafar17a/zafar17a.pdf">fairness constrained classification</a>, <a href="https://proceedings.mlr.press/v28/zemel13.pdf">fairness in representation learning</a>, and <a href="https://arxiv.org/pdf/1703.06856">counterfactual fairness</a>).

---

#### Footnotes
[^1]: <small>A very important result, though slightly out of scope for this blogpost, is that when outcome base rates differ and predictions are imperfect, having a model <a href="https://www.marcellodibello.com/algorithmicfairness/handout/impossibility.html">satisfy all of these fairness outcomes is impossible.</a></small>
