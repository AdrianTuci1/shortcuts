# Etape de Training pentru Modelul de Difuzie

## 1. Dataset readiness

Inainte de orice antrenare:

- validezi structura dataset-ului
- verifici rezolutia si distributia dimensiunilor
- verifici licentele si provenienta
- masori duplicatele aproape identice
- normalizezi caption-urile

## 2. Curatare si selectie

Scopul este sa reduci zgomotul si riscul.

Reguli frecvente:

- elimina imagini corupte
- elimina metadata invalida
- exclude continut sensibil daca produsul cere asta
- marcheaza seturi premium sau gold pentru evaluare

## 3. Preprocessing

- resize/crop controlat
- serializare metadata
- tokenizare prompt-uri
- split train/validation

## 4. Training phases

| Faza | Scop |
|---|---|
| warm-up | stabilizarea initiala a optimizarii |
| core training | invatarea reprezentarilor principale |
| mid-training eval | control de calitate si detectie de collapse |
| late training | rafinare si selectie de checkpoint-uri |
| final review | alegerea artefactului candidat pentru release |

## 5. Ce monitorizezi

- training loss
- validation loss
- sample quality la prompt-uri fixe
- diversitate
- defecte vizuale
- memorization risk

## 6. Release checklist

1. Checkpoint-ul este reproductibil.
2. Configuratia experimentului este versionata.
3. Exista sample-uri standard de comparatie.
4. Exista evaluare pe safety si policy.
5. Costul si performanta sunt documentate.
