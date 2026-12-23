
# InternVL Hindi Vision LoRA Experiment

## Objective
Evaluate vision-encoder LoRA adaptation for Hindi visual question
answering using InternVL3.5-8B-Instruct.

## Model and training setup
- Base model: OpenGVLab/InternVL3_5-8B-Instruct
- Language: Hindi
- Training examples: 100
- Validation examples during training: 5
- Vision LoRA target modules: qkv, proj
- LoRA rank: 8
- LoRA alpha: 16
- Learning rate: 1e-4
- Epochs: 5
- Batch size: 1
- Gradient accumulation: 16
- Image resolution: 224x224
- Image tiles: 1
- Quantization: 4-bit NF4
- Vision encoder: LoRA trainable
- Language model and projector: frozen

## Training history
See `results/training_history.csv`.

## Full Hindi dev evaluation
Evaluation split: 850 examples.

| Metric | Score |
|---|---:|
| BERTScore-F1 | 0.505006 |
| BERTScore-P | 0.478366 |
| BERTScore-R | 0.537798 |
| BLEU | 0.4486 |
| ROUGE-L | 0.090888 |
| Coverage | 1.000 |

## Interpretation
This experiment evaluates vision-only LoRA adaptation.
The result must be compared against the original InternVL baseline
and language-only LoRA on the same 850-example dev split.

## Reproducibility
The base model weights, dataset, and trained adapter weights are
not included in this repository.
