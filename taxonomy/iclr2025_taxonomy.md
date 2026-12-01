# ICLR 2025 Full Analysis Taxonomy

This taxonomy promotes the v1.4 milestone beyond the single v1.2 proof topic
while preserving the historical boundary around `01_iclr_2025_proof`.

The topic files added for v1.4 are source-gap-aware planning reports, not final
live findings. Live analysis remains `needs live proof` until acquisition,
transcription/OCR, and analysis receipts prove conference-local execution.

## Topic Families

| Topic | Scope | Evidence posture |
|-------|-------|------------------|
| `02_model_architectures` | Architecture trends and model families | source-gap-aware planned |
| `03_training_optimization` | Training recipes, optimization, and scaling behavior | source-gap-aware planned |
| `04_representation_learning` | Embeddings, latent spaces, and representation quality | source-gap-aware planned |
| `05_agents_reasoning` | Agents, planning, tool use, and reasoning | source-gap-aware planned |
| `06_multimodal_systems` | Vision-language, audio-language, and multimodal systems | source-gap-aware planned |
| `07_evaluation_benchmarks` | Metrics, benchmarks, and evaluation methodology | source-gap-aware planned |
| `08_efficiency_scaling` | Systems, efficiency, compression, and scaling tradeoffs | source-gap-aware planned |
| `09_safety_alignment` | Alignment, robustness, privacy, and safety | source-gap-aware planned |
| `10_scientific_applications` | Scientific discovery and domain applications | source-gap-aware planned |
| `11_datasets_tooling` | Datasets, libraries, infrastructure, and tooling | source-gap-aware planned |

## Manifest Rule

`analysis/analysis_manifest.json` is the machine-readable topic contract. Phase
5 refreshes it after topic files are added so downstream QA, podcast, deck, and
validation stages consume declared paths rather than filesystem guesses.
