# Prospect Theory Parameter Elicitation Tool

An interactive web application that measures individual risk preferences using the framework of **Cumulative Prospect Theory** (Tversky & Kahneman, 1992). Students answer approximately 45 adaptive choice questions (~5–8 minutes) and receive personalized estimates of three key behavioral parameters.

**Live app:** https://craig-r-fox.github.io/prospect-theory-elicitation/

---

## What It Measures

The tool estimates three parameters that describe how a person evaluates risky choices:

| Parameter | Symbol | What it captures |
|-----------|--------|-----------------|
| Value sensitivity | **α** (alpha) | Diminishing sensitivity — how the subjective impact of gains and losses shrinks with magnitude |
| Loss aversion | **λ** (lambda) | How much more painful a loss feels compared to an equivalent gain |
| Probability weighting | **γ** (gamma) | How people perceive probabilities — tendency to overweight small chances and underweight large ones |

Typical values from the literature: α ≈ 0.88, λ ≈ 2.25, γ ≈ 0.65.

---

## How to Use

### In a web browser (recommended for class)
1. Open the live app: https://craig-r-fox.github.io/prospect-theory-elicitation/
2. Read the welcome screen and click **Begin**
3. Answer each choice question (keyboard shortcuts: **1** or **A** for the left option, **2** or **B** for the right option)
4. After ~45 questions, your estimated parameters and personalized interpretation are displayed along with two charts:
   - **Value function** v(x): shows how you subjectively value gains and losses
   - **Probability weighting function** w(p): shows how you perceive probabilities

### Running locally
Clone or download the repository, then open `index.html` in any modern browser — no server or internet connection required.

```bash
git clone https://github.com/craig-r-fox/prospect-theory-elicitation.git
cd prospect-theory-elicitation
open index.html   # macOS
# or double-click index.html in your file manager
```

---

## Background: Prospect Theory

**Prospect Theory** is a descriptive model of decision-making under risk developed by Daniel Kahneman and Amos Tversky (1979, 1992). Unlike classical expected utility theory, it accounts for well-documented biases in human judgment:

- **Loss aversion**: losses loom larger than equivalent gains (λ > 1)
- **Diminishing sensitivity**: marginal impact decreases as outcomes get larger (0 < α < 1)
- **Probability weighting**: people overweight small probabilities and underweight large ones (γ < 1)

Kahneman was awarded the Nobel Prize in Economics in 2002 for this work.

### Measurement method
The tool uses an **adaptive staircase (binary search)** procedure. For each condition, it narrows in on your **certainty equivalent** (CE) — the sure amount that makes you indifferent between taking a gamble or receiving the sure thing. Parameters are then estimated by fitting the prospect theory model to your pattern of CEs using a grid search.

---

## Technical Details

- **Pure static HTML/CSS/JavaScript** — no frameworks, no build step, no server required
- **Self-contained single file** (`index.html`) — runs in any modern browser
- **Responsive design** — works on desktop and mobile
- **Adaptive staircase algorithm** — 5 iterations per condition for efficient parameter estimation
- **Parameter fitting** — grid search minimizing sum of squared errors between observed and predicted CEs

---

## Citation

If you use this tool in research or teaching, please cite the underlying theory:

> Tversky, A., & Kahneman, D. (1992). Advances in prospect theory: Cumulative representation of uncertainty. *Journal of Risk and Uncertainty, 5*(4), 297–323.

---

## License

MIT License — free to use, modify, and distribute for educational and research purposes. See [LICENSE](LICENSE) for details.
