# Image Diffusion Training Pipeline

Acest director descrie un pipeline de training pentru modele de difuzie a imaginilor, gandit pentru scenarii de text-to-image, image-to-image sau fine-tuning pe stiluri si domenii vizuale.

## Obiectiv

Pipeline-ul acopera:

- ingestia si curatarea dataset-ului
- pregatirea caption-urilor si metadatelor
- pregatirea datelor pentru antrenare in spatiul latent sau pixel space
- configurarea antrenarii, checkpoint-urilor si evaluarii
- siguranta, filtrarea datelor si controlul calitatii

## Structura

| Director | Rol |
|---|---|
| `docs/` | arhitectura, etape de training, evaluare si operare |
| `configs/` | conventii pentru configuratii de dataset, model si experimente |
| `src/` | locul in care se implementeaza componentele pipeline-ului |
| `scripts/` | orchestrare de task-uri locale sau CI fara logica de business in shell |
| `data/` | conventii pentru raw, curated, processed, metadata si samples |
| `experiments/` | jurnal de experimente si rezultate |
| `tests/` | teste pentru validarea pipeline-ului |

## Flux logic

```mermaid
flowchart LR
    A["Raw image dataset"] --> B["Filtering + dedup + safety checks"]
    B --> C["Captions + metadata normalization"]
    C --> D["Train/val split"]
    D --> E["Training loop"]
    E --> F["Checkpointing"]
    F --> G["Sampling + evaluation"]
    G --> H["Selection for release"]
```

## Cand este potrivita aceasta structura

- cand construiesti un model nou sau faci fine-tuning pe un model existent
- cand ai nevoie de separare clara intre curation, training si evaluare
- cand mai multe echipe contribuie la date, research si serving

## Documente recomandate

- incepe cu [docs/architecture.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/image-diffusion-training/docs/architecture.md)
- continua cu [docs/training-stages.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/image-diffusion-training/docs/training-stages.md)
- foloseste [docs/evaluation-and-operations.md](/Users/adriantucicovenco/Proiecte/shortcuts/pipelines/image-diffusion-training/docs/evaluation-and-operations.md) pentru lansare si operare
