# LLM Training From Scratch

Acest director descrie o structura pentru antrenarea unui model de limbaj de la zero, incluzand pregatirea corpusului, tokenizare, pretraining, evaluare si pregatire pentru serving sau fine-tuning ulterior.

## Obiectiv

Pipeline-ul acopera:

- colectarea si filtrarea corpusului
- deduplicarea si normalizarea textului
- antrenarea tokenizer-ului
- pretraining-ul modelului
- evaluarea pe benchmark-uri si pe seturi interne
- pregatirea artefactelor pentru utilizare controlata

## Structura

| Director | Rol |
|---|---|
| `docs/` | arhitectura, date, etape de training, evaluare |
| `configs/` | conventii pentru model size, tokenizer, schedule si run configs |
| `src/` | codul pipeline-ului, de la data prep la training si eval |
| `scripts/` | intrari de orchestration pentru job-uri sau task-uri repetitive |
| `data/` | conventii pentru corpus, shards, metadata si benchmark-uri |
| `experiments/` | istoric de run-uri si comparatii |
| `tests/` | validari functionale si smoke tests |

## Flux logic

```mermaid
flowchart LR
    A["Corpus brut"] --> B["Filtering + dedup + normalization"]
    B --> C["Tokenizer training"]
    C --> D["Sharding + packing"]
    D --> E["Pretraining"]
    E --> F["Checkpointing"]
    F --> G["Evaluation"]
    G --> H["Model card / release decision"]
```

## Documente recomandate

- incepe cu [docs/architecture.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/llm-training-from-scratch/docs/architecture.md)
- continua cu [docs/data-and-tokenization.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/llm-training-from-scratch/docs/data-and-tokenization.md)
- apoi [docs/training-evaluation-and-release.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/llm-training-from-scratch/docs/training-evaluation-and-release.md)
