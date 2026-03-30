# Training si Evaluare

## Faze recomandate

| Faza | Scop |
|---|---|
| baseline | model simplu si configuratie minima |
| augmentation tuning | cresti robustetea fara a strica semantica |
| architecture comparison | compari familii de modele |
| error analysis | cauti clase, zone si contexte slabe |
| release gating | alegi checkpoint-ul final |

## Ce monitorizezi

- loss total
- loss pe clase sau pe componente
- accuracy sau F1 pentru clasificare
- IoU si Dice pentru segmentare
- latenta de inferenta
- memorie consumata

## Evaluare practica

- confusion matrix pentru clasificare
- overlay vizual predictie vs ground truth pentru segmentare
- analiza pe clase rare
- analiza pe calitatea imaginilor si pe conditii dificile

## Release checklist

1. Split-urile sunt curate si fara leakage.
2. Augmentarea este documentata.
3. Exista benchmark baseline.
4. Predictiile au fost revizuite vizual.
5. Constrangerile de latenta sunt cunoscute.
