# Arhitectura Pipeline-ului de Difuzie

## Componente principale

| Componenta | Responsabilitate |
|---|---|
| Dataset ingestion | preia imagini, caption-uri, etichete si metadata |
| Curation | curata datele, elimina duplicate, filtreaza NSFW sau date toxice |
| Preprocessing | resize, crop, normalizare, tokenizare prompt |
| Training orchestration | gestioneaza config-ul, lansarea job-urilor, resume si checkpoint |
| Evaluation | genereaza sample-uri si compara calitate, diversitate, siguranta |
| Registry / release | marcheaza versiuni aprobate pentru serving sau fine-tuning |

## Arhitectura logica

```mermaid
flowchart TD
    A["Data sources"] --> B["Ingestion"]
    B --> C["Curation"]
    C --> D["Preprocessing"]
    D --> E["Training"]
    E --> F["Checkpoint store"]
    E --> G["Evaluation"]
    G --> H["Model registry / release notes"]
```

## Ce trebuie documentat clar

- sursa dataset-ului si licentele
- politica de filtrare si excludere
- schema metadata
- formatul checkpoint-urilor
- strategia de sampling pentru evaluare
- gating rules pentru release

## Decizii de arhitectura importante

- latent diffusion vs pixel-space training
- text encoder fix sau antrenabil
- mixed precision sau nu
- strategie de checkpointing
- separare intre antrenare generala si fine-tuning de domeniu

## Riscuri operationale

- dataset murdar sau duplicat excesiv
- caption-uri slabe sau inconsistente
- memorization si probleme de IP
- cost GPU foarte mare
- evaluare subiectiva fara rubrici clare
