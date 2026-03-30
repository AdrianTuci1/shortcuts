# Pipelines de Training

Acest folder contine structuri de lucru pentru trei familii de pipeline-uri de training, fara dependente instalate si fara implementari hardcodate. Scopul este sa ofere o baza clara pentru dezvoltare ulterioara, documentatie si aliniere intre echipe.

## Continut

| Director | Scop |
|---|---|
| `image-diffusion-training/` | Pipeline pentru antrenarea unui model de difuzie pentru imagini |
| `llm-training-from-scratch/` | Pipeline pentru antrenarea unui LLM de la zero |
| `vision-segmentation-classification-training/` | Pipeline pentru antrenarea modelelor de clasificare si segmentare |

## Principii comune

- structura separa clar datele, configuratia, codul, experimentele si testele
- fiecare pipeline are documente de arhitectura si operare
- directoarele sunt gandite pentru colaborare intre research, engineering si MLOps
- nu exista dependente instalate sau fisiere executabile care presupun mediu configurat

## Layout comun

```mermaid
flowchart TD
    A["Pipeline root"] --> B["docs"]
    A --> C["configs"]
    A --> D["src"]
    A --> E["scripts"]
    A --> F["data"]
    A --> G["experiments"]
    A --> H["tests"]
```

## Cum folosesti structura

1. Pornesti din README-ul pipeline-ului relevant.
2. Citesti documentele din `docs/` pentru arhitectura si etapele de training.
3. Configurezi conventiile in `configs/`.
4. Implementezi modular in `src/`.
5. Pastrezi experimentele si artefactele separate de codul de baza.

## Observatii

- Pentru pipeline-ul LLM exista accent pe tokenizare, curriculum si evaluare de pretraining.
- Pentru pipeline-ul de difuzie exista accent pe dataset curation, latenti, sampling si safety.
- Pentru pipeline-ul de vision exista accent pe labeling, augmentare, metrice si serving pentru inferenta.
