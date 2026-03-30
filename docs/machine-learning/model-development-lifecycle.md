# Lifecycle-ul de Dezvoltare al unui Sistem ML

## 1. Viziune

Lifecycle-ul corect al unui sistem ML incepe cu formularea problemei si se termina doar cand feedback-ul operational este reintegrat in sistem.

## 2. Fluxul complet

```mermaid
flowchart TD
    A["Business objective"] --> B["Task framing"]
    B --> C["Data contracts and sourcing"]
    C --> D["Validation and cleaning"]
    D --> E["Feature or representation design"]
    E --> F["Baseline"]
    F --> G["Training and tuning"]
    G --> H["Evaluation and error analysis"]
    H --> I["Packaging"]
    I --> J["Deployment"]
    J --> K["Monitoring"]
    K --> L["Retraining and iteration"]
```

## 3. Etapele importante

### 3.1 Problem framing

Ce clarifici:

- decizia de business sau produs
- unitatea de predictie
- momentul exact al inferentei
- costul erorilor
- constrangerile de latenta, buget, interpretabilitate, fairness

Output:

- definirea task-ului
- metrica principala
- baseline operational asteptat

### 3.2 Data sourcing si contracte

Ce verifici:

- sursele reale de date
- drepturile de acces
- disponibilitatea datelor la training vs productie
- frecventa de refresh
- semnalele lipsa

Output:

- contracte de date
- mapping de entitati si timestamp-uri

### 3.3 Data validation si quality

Procese frecvente:

- schema checks
- null checks
- duplicate checks
- consistency checks
- outlier investigation
- split leakage investigation

### 3.4 Feature engineering sau representation design

In tabular:

- agregari
- ferestre temporale
- encodings
- interactiuni

In deep learning:

- tokenization
- embeddings
- patching
- augmentare
- masking strategies

### 3.5 Baselines

Orice proiect serios are nevoie de:

- baseline trivial
- baseline statistic
- baseline operational

Rol:

- fixeaza pragul minim
- evita over-engineering prematur

### 3.6 Training

Aici intra:

- alegerea familiei de model
- definirea hiperparametrilor
- scheduling
- regularizare
- checkpointing
- experiment tracking

### 3.7 Evaluation

Nu inseamna doar o metrica finala.

Include:

- metrici primare si secundare
- segment analysis
- calibration
- fairness slices
- robustness
- latency si cost

### 3.8 Error analysis

Intrebari utile:

- unde esueaza sistematic modelul?
- exista pattern-uri pe segmente?
- problema este de date, label, reprezentare sau model?
- modelul este prost sau task-ul este formulat gresit?

### 3.9 Packaging

Livrabile uzuale:

- artefact de model
- preprocessing versionat
- tokenizer sau feature store schema
- environment reproducibil
- manifest de inferenta

### 3.10 Deployment

Tipuri:

- batch inference
- online inference
- streaming inference
- edge deployment
- human-in-the-loop deployment

### 3.11 Monitoring

Ce urmaresti:

- availability
- latency
- throughput
- cost
- data drift
- concept drift
- performance drift
- business KPIs

### 3.12 Retraining si feedback

Trigger-e comune:

- calendar fix
- drift
- degradare de performanta
- date noi semnificative
- schimbare de produs sau regula

## 4. Artefacte pe care le produce un senior

| Etapa | Livrabile importante |
|---|---|
| Framing | task definition, metric definition, risk log |
| Data | contracts, lineage, quality rules |
| Training | experiment configs, checkpoints, baselines |
| Evaluation | benchmark reports, failure slices, ablations |
| Packaging | reproducible environment, versioned model, inference contract |
| Deployment | rollout plan, canary or shadow plan, rollback plan |
| Operations | monitoring dashboards, alert rules, retraining policy |

## 5. Capcane clasice

- target leakage ascuns in features
- nepotrivirea dintre datele de training si cele de productie
- selectie a modelului pe test set
- ignorarea costului operational
- lipsa unui baseline puternic
- lipsa unei strategii de rollback

## 6. Semne de maturitate

Un sistem ML matur are:

- date versionate sau cel putin trasabile
- experimente reproductibile
- medii separate
- rollout controlat
- observabilitate reala
- retraining guvernat, nu improvizat
