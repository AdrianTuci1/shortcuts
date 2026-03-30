# Vision Segmentation and Classification Training

Acest director descrie un pipeline pentru modele de computer vision supravegheate, cu accent pe clasificare si segmentare. Structura poate fi extinsa si spre detection, dar aici focusul ramane pe task-urile cerute.

## Obiectiv

Pipeline-ul acopera:

- pregatirea dataset-ului si a etichetelor
- validarea calitatii anotarii
- augmentare si split-uri corecte
- training pentru clasificare sau segmentare
- evaluare cu metrice specifice
- pregatire pentru inferenta si operare

## Structura

| Director | Rol |
|---|---|
| `docs/` | arhitectura, labeling, training si evaluare |
| `configs/` | preset-uri de date, model si experimente |
| `src/` | implementarea logica a pipeline-ului |
| `scripts/` | orchestration pentru job-uri si validari |
| `data/` | organizarea imaginilor, mastilor si metadatelor |
| `experiments/` | jurnal comparativ pentru run-uri |
| `tests/` | validari de calitate si smoke tests |

## Flux logic

```mermaid
flowchart LR
    A["Images + labels"] --> B["Validation + labeling QA"]
    B --> C["Preprocessing + augmentation"]
    C --> D["Train/val/test split"]
    D --> E["Model training"]
    E --> F["Evaluation"]
    F --> G["Checkpoint selection"]
    G --> H["Inference packaging"]
```

## Documente recomandate

- incepe cu [docs/architecture.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/vision-segmentation-classification-training/docs/architecture.md)
- continua cu [docs/dataset-and-labeling.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/vision-segmentation-classification-training/docs/dataset-and-labeling.md)
- apoi [docs/training-and-evaluation.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/vision-segmentation-classification-training/docs/training-and-evaluation.md)
