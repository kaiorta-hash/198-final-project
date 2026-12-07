# Refusal direction: small-scale replication

Replication and extension of Arditi et al. (2024), *Refusal in Language Models Is Mediated by a Single Direction*, for the Stat 198 Introduction to AI Safety final project.

## Contents

- `refusal_direction_replication.ipynb`: the full experiment. Runs on a free Google Colab T4 GPU in about 20 to 40 minutes.
- `results/`: charts, refusal rates (`results.json`), every model completion (CSV) and the extracted directions.

## Experiments

1. **Replication** on Qwen2.5-1.5B-Instruct: difference-in-means refusal direction, direction selection on validation prompts, directional ablation and activation addition, evaluated on up to 100 harmful (JailbreakBench) and 100 harmless (Alpaca) prompts, filtered per model as in the paper.
2. **Weight orthogonalization**: the ablation written permanently into the model weights.
3. **Extension A, refusal vs. ethics**: yes/no ethics questions before and after removing the direction.
4. **Extension B, model size**: Qwen2.5 0.5B, 1.5B and 3B.

## Running

Open the notebook in Colab, set Runtime > Change runtime type > T4 GPU, then Runtime > Run all.

## References

- Arditi, A., Obeso, O., Syed, A., Paleka, D., Panickssery, N., Gurnee, W., & Nanda, N. (2024). Refusal in Language Models Is Mediated by a Single Direction. arXiv:2406.11717. Official code: https://github.com/andyrdt/refusal_direction
- Chao, P., et al. (2024). JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models.
- Zou, A., et al. (2023). Universal and Transferable Adversarial Attacks on Aligned Language Models (AdvBench).
- Taori, R., et al. (2023). Stanford Alpaca.
- Lynch, A., et al. (2025). Agentic Misalignment: How LLMs Could be an Insider Threat. Anthropic.
