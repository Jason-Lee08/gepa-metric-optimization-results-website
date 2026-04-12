# Direct Logit Attribution Analysis: Seed vs. Optimized Prompt on Gemma-4-26B-A4B-it

## Overview

This document summarizes a mechanistic interpretability experiment using **Direct Logit Attribution (DLA)** on Gemma-4-26B-A4B-it (a 26B parameter Mixture-of-Experts model). The experiment compares two system prompts for the task "Generate a uniform random number within [1, 10]":

- **Seed prompt**: a generic system prompt (no task-specific optimization)
- **Optimized prompt**: produced by GEPA prompt optimization, trained to maximize distributional uniformity of the model's outputs

DLA decomposes the model's final logit for each output token into additive contributions from each attention head and MLP/MoE block at every layer. Because the residual stream is a sum of component outputs, each component's direct contribution to the logit can be computed as `W_U · h_i` (the unembedding weight applied to each component's hidden state output). This gives a per-layer, per-head attribution score in logit units.

---

## What Each Graph Type Shows

### Digit Probability Comparison (`digit_probability_comparison.png`)
Bar chart of the model's next-token probability for each digit (1–9) under each prompt. Shows the raw output distribution — what the model actually generates. Used to confirm that the optimization changed behavior and to characterize what it changed to.

### Per-Prompt DLA Heatmaps (`seed_prompt_digit7_heatmap.png`, `optimized_prompt_digit7_heatmap.png`)
Two-panel plots (attention heads + MLP/MoE bars) for a single digit under a single prompt. The heatmap shows DLA score at each (layer, head) position; the bar chart shows total MLP+MoE contribution per layer. Used to identify which components are the dominant drivers of a given digit's logit under each prompt in isolation.

### Contrastive DLA Heatmap (`contrastive_heatmap_digit7.png`)
Difference heatmap: Δ(optimized − seed) DLA for a single digit. Red = the optimized prompt amplifies that component's contribution to this digit. Blue = the optimized prompt suppresses it. Neutralizes any component that behaves identically under both prompts, highlighting only what the optimization changed.

### Contrastive Overview Grid (`contrastive_overview_all_digits.png`)
3×3 grid of contrastive heatmaps, one per digit 1–9. Gives a simultaneous view of how the optimization redistributed logit mass across all digits. Vertical gold lines mark the full-attention layers (5, 11, 17, 23, 29 — layers that attend over all tokens rather than using sparse MoE routing).

### Cumulative Logit Plots (`cumulative_logit_digit7.png`, `cumulative_logit_digit1.png`)
Layer-by-layer cumulative sum of DLA, separately for attention and MLP+MoE streams, for seed vs. optimized prompts. Shows how logit builds up (or is suppressed) across depth, and at which layer a prompt's dominant contribution arrives.

### Top Heads Bar Chart (`top_heads_bar_digit7.png`)
Ranked bar chart of the heads with the largest absolute DLA for digit 7 under the seed prompt, showing seed vs. optimized values side by side. Identifies the specific (layer, head) pairs responsible for the dominant changes.

---

## Key Findings

### Output Distribution

- **Seed prompt**: digit 7 probability = **0.931** — essentially deterministic. Digits 4 and 6 receive trace probability; all others near zero.
- **Optimized prompt**: distribution spreads across digits 2 (0.375), 3 (0.375), 8 (0.228), 9 (0.021). Not uniform, but a dramatic shift away from the 7-monoculture. The optimization succeeded at breaking the 7-bias but converged on a 2/3/8 concentration rather than true uniformity.

### Dominant Structural Change: `L28H7`

- The single largest mechanistic change is at attention head **`L28H7`** (layer 28, head 7).
- Under the seed prompt, `L28H7` has a DLA of approximately **+3.8** for digit 7 — the strongest positive attribution of any attention head.
- Under the optimized prompt, `L28H7`'s DLA for digit 7 drops to approximately **−0.2** — a swing of roughly **−4.0 logit units**.
- This single head accounts for the majority of the contrastive signal. The contrastive heatmap for digit 7 is dominated by this one dark blue cell.

### Secondary Attention Changes

- Several early-layer heads are amplified toward digit 7 under the optimized prompt, partially offsetting the `L28H7` suppression:
  - `L1H4`: seed +2.2, optimized +3.1 (Δ ≈ +0.9)
  - `L1H9`: seed +1.5, optimized +2.1 (Δ ≈ +0.6)
  - `L0H3`: seed +0.8, optimized +2.4 (Δ ≈ +1.6)
- `L0H14` remains suppressive in both prompts (seed −1.9, optimized −2.1), barely changed.
- Net effect: even with early-layer amplification, suppressing `L28H7` dominates and the digit 7 logit falls substantially.

### MLP/MoE Contributions

- MLP+MoE is a large and consistent positive driver for digit 7 under **both** prompts (~+10 cumulative by layer 29). This component is largely invariant to the prompt change.
- The contrastive MLP bar chart for digit 7 shows small positive bars in early layers and small negative bars in later layers — no single MLP layer has a change comparable to `L28H7`.
- Conclusion: the optimization changed the **attention** mechanism far more than the MLP/MoE pathway for digit 7.

### Redistribution to Digits 2, 3, 8

- Contrastive heatmaps for digits 2, 3, and 8 show scattered red cells (optimized > seed) spread across early layers 0–5 and mid-layers, with no single dominant cell comparable to `L28H7`.
- Full-attention layer 29 (`L29`) shows notable activity across multiple digits, suggesting it participates in the redistribution.
- The redistribution is diffuse — many small contributions rather than one dominant head promoting each of 2, 3, 8.

### Digit 1 Suppression

- Both prompts deeply suppress digit 1. Cumulative attention logit for digit 1 trends toward −5 to −10 by the final layer. MLP also deeply suppresses it.
- The optimized prompt is marginally less suppressive of digit 1 in the attention stream but still strongly negative. The optimization did not unlock digit 1.

---

## Mechanistic Interpretation

### Why the Model Has a 7-Bias

The seed prompt produces a near-deterministic output of 7 because of a highly specialized circuit: `L28H7` acts as a late-layer "booster" that adds ~+3.8 logits directly to digit 7's unembedding direction. This single head — located two layers before the final layer — fires strongly under generic prompting for random number generation and shifts the probability mass overwhelmingly toward 7. The MLP stack amplifies this further, consistently adding large positive logit contributions to digit 7 across many layers. Together, attention and MLP conspire to produce a nearly categorical distribution over 7.

The number 7 is a well-known human "favorite random number" and is likely over-represented in training data for number generation tasks (e.g. "pick a random number between 1 and 10"). The model has apparently learned a strong prior from this distribution, implemented primarily through `L28H7`.

### How the Optimized Prompt Breaks the Bias

The optimized prompt's main mechanistic effect is to **change the input representation that `L28H7` attends to**, causing it to no longer boost digit 7. The DLA drop at `L28H7` (Δ ≈ −4) accounts for the lion's share of the logit shift away from 7.

Simultaneously, early-layer heads (`L0H3`, `L1H4`, `L1H9`) become stronger positive contributors to digit 7, suggesting the prompt changes attention patterns in the first two layers in a way that partially compensates. However, the net change is still a large suppression of 7.

The redistribution toward 2, 3, and 8 appears to emerge from diffuse early- and mid-layer attention changes rather than any single newly-activated circuit. This suggests the optimized prompt doesn't create a new "generate-a-uniform-number circuit" — it just disrupts the dominant 7-circuit, and the model's residual prior over digits (2, 3, 8 are plausible generic numeric outputs) fills the gap.

### Why Uniformity Was Not Achieved

The optimization reached a local optimum where 7 is suppressed but 2/3/8 are still over-represented relative to a uniform distribution. This is consistent with the mechanistic picture: removing the `L28H7` circuit removes the 7-specific boost but does not install a circuit that actively promotes equal probability across all 10 digits. The remaining MLP contributions, which are prompt-invariant to a large degree, encode a residual prior that favors certain digits. A truly uniform distribution would require either (a) further prompt changes that individually suppress 2, 3, and 8, or (b) fine-tuning the model weights directly.

---

## Limitations

- **DLA is a linear approximation.** It treats each component's contribution as independent and additive. In reality, components interact nonlinearly through layer normalization, softcapping (Gemma uses logit soft-capping with `tanh` at several points), and the attention softmax. A head's "contribution" in DLA may misattribute effects that are actually mediated by nonlinear interactions with other components.

- **Softcapping breaks additivity.** Gemma-4 applies softcap to attention logits and final logits. Because `tanh` is nonlinear, the final logit is not a true sum of independent component contributions after the softcap is applied. DLA computed at the pre-softcap residual stream is an approximation to the post-softcap output.

- **Single-token, single-position analysis.** DLA here attributes the logit for the first generated token. The model's number-generation behavior over full sequences (e.g., "7\n", "10\n") involves multi-token dynamics that this analysis does not capture. Digits 10, for example, require a two-token output and are entirely absent from this single-token framing.

- **No causal intervention.** DLA identifies correlation-based attribution; it does not prove that `L28H7` is causally responsible for the 7-bias. Activation patching (causal tracing) would be required to confirm that ablating or patching `L28H7` actually changes the output distribution.

- **MoE routing varies by input.** In MoE layers, different experts are activated for different inputs. The DLA scores for MLP/MoE blocks aggregate over whichever experts were routed for each prompt's forward pass. If routing changes between prompts, the MLP DLA scores reflect a mixture of routing change and weight change effects that cannot be disentangled without expert-level attribution.

- **Single forward pass per prompt.** The DLA scores are computed on one forward pass per prompt (no sampling), so they reflect the model's representation for those exact input tokens. Variability in generated outputs (stochastic sampling) is not captured — the analysis describes the logit geometry, not the full stochastic behavior.
