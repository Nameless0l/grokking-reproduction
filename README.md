# Grokking reproduction (Power et al., 2022)

Reproduction of the key results of [Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets](https://arxiv.org/abs/2201.02177) (Power, Burda, Edwards, Babuschkin, Misra, 2022), done in June 2025 as part of my research work with Mila (remote).

Grokking is the moment a network that has already memorized its training set suddenly starts to generalize, long after training accuracy has saturated. The paper shows it on small algorithmic tasks such as modular division.

## Setup

- Task: modular division `x / y mod 97`, every pair `(x, y)` with `y != 0`, split into train and validation sets
- Model: a small MLP with one embedding per operand (the paper uses a 2-layer Transformer)
- Optimizers compared: Adam, Adam with dropout, full-batch Adam, AdamW with weight decay 1.0, AdamW decaying towards the initialization
- Framework: PyTorch

## Results

### Without weight decay, the model never generalizes

![Adam, weight decay 0](image/README/1750400162927.png)

Adam with `weight_decay = 0`, as in Figure 1 of the paper. Training accuracy reaches 100% after about 1,300 steps; validation accuracy stays at chance level up to one million steps (final 1.2%, best 1.5%).

### With AdamW and weight decay 1.0, it groks

![AdamW, weight decay 1.0](image/README/1750400285059.png)

Same task with AdamW and `weight_decay = 1.0`. Validation accuracy jumps from about 1% to 100% between steps 2,000 and 3,300 and crosses 95% at step 2,950, shortly after training accuracy saturates.

### Weight decay matters more than the optimizer

![Optimizer comparison](image/README/1750400312261.png)

Best validation accuracy as a function of the training fraction, as in Figure 2 (left) of the paper. AdamW with weight decay 1.0 generalizes from 30% of the data, Adam with dropout from about 50%. Plain Adam only reaches 83% with 85% of the data; full-batch Adam and AdamW towards initialization stay near chance level.

## What I learned

- Weight decay is the decisive ingredient: without it, the model stays in the memorization regime.
- Decoupled weight decay (AdamW) and an L2 penalty added to Adam behave differently; the grokking runs above use AdamW.
- A short warmup (10 steps in the paper) helps early stability but is not what triggers grokking.
- A small MLP groks on this task just like the Transformer used in the paper.

## Limitations

- The learning-time curves of section 3.1.1 were still running when these results were written down and are not reported.
- Each curve comes from a single seed.
- The dropout setting of the "Adam + Dropout" run may have carried over to later runs of the comparison figure; the AdamW curve should be confirmed with a clean rerun.

## Code

The training code is being cleaned up before publication and will be added to this repository.
