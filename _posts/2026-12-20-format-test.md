---
title: "Blog format test"
description: "A test page for the blog's formatting, math and comments. It will be removed before the blog is announced."
noindex: true
---

This page checks the blog's formatting before the first real post goes up. It will be removed.

## Math

Inline math is written between double dollar signs inside a sentence: the empirical risk is $$L(\theta) = \frac{1}{n}\sum_{i=1}^n \ell(f_\theta(x_i), y_i)$$, and gradient descent uses a step size $$\eta > 0$$.

A display equation sits on its own lines:

$$
\begin{aligned}
\theta_{t+1} &= \theta_t - \eta \nabla L(\theta_t) \\
&= \theta_t - \frac{\eta}{n}\sum_{i=1}^n \nabla \ell_i(\theta_t).
\end{aligned}
$$

A numbered equation can be referenced later:

$$
\begin{equation}
\min_{0 \le t < T} \mathbb{E}\big[\|\nabla L(\theta_t)\|_2^2\big] \le \frac{2\,(L(\theta_0) - L^\star)}{\eta T} + \eta \sigma^2 .
\label{eq:rate}
\end{equation}
$$

Equation $$\eqref{eq:rate}$$ shows the usual trade-off in the step size $$\eta$$.

## Text

中文段落测试：这一段用来检查中文字体、行距，以及中英文混排的效果，例如 NorMuon 和 $$\mathcal{O}(1/\sqrt{T})$$。

- A bulleted list item with **bold** and *italic* text.
- A second item with a [link to the homepage](/).

> A block quote, styled like the quotes on the homepage.

| Optimizer | Step size | Notes |
|-----------|-----------|-------|
| SGD       | $$\eta$$  | baseline |
| NorMuon   | $$\eta_t$$ | per-neuron normalization |

## Code

```python
import torch

def sgd_step(params, lr):
    with torch.no_grad():
        for p in params:
            p -= lr * p.grad
```
