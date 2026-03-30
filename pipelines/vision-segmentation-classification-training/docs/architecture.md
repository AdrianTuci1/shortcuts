# Arhitectura Pipeline-ului Vision

## Componente

| Componenta | Responsabilitate |
|---|---|
| Data ingestion | import imagini, label-uri, masti si metadata |
| Label QA | verificare consistenta claselor si a mastilor |
| Preprocessing | resize, normalization, augmentare, tiling unde e nevoie |
| Training | loop de antrenare pentru clasificare sau segmentare |
| Evaluation | metrice, vizualizare predictii si comparatie run-uri |
| Packaging | export checkpoint si conventii pentru inferenta |

## Diferente intre cele doua task-uri

| Task | Output | Metrice uzuale |
|---|---|---|
| Clasificare | clasa per imagine | accuracy, precision, recall, F1 |
| Segmentare | masca per pixel | IoU, Dice, pixel accuracy |

## Harta logica

```mermaid
flowchart TD
    A["Annotated dataset"] --> B["Label QA"]
    B --> C["Transforms + augmentation"]
    C --> D["Training"]
    D --> E["Evaluation"]
    E --> F["Visualization + release decision"]
```

## Riscuri frecvente

- label-uri inconsistente
- dezechilibru puternic intre clase
- leakage intre train si validation
- augmentare care denatureaza semantic imaginea
- metrici bune global, dar slabe pe clase rare
