# MLOps, Guvernanta si Retraining

## 1. Scop

Un model util este un model operabil. Documentul acesta acopera procesele care apar dupa ce modelul "merge" si trebuie sa traiasca in productie.

## 2. Domenii MLOps importante

| Domeniu | Descriere scurta |
|---|---|
| `Experiment tracking` | urmarirea configuratiilor, metricilor si artefactelor |
| `Model registry` | evidenta versiunilor aprobate si a starii lor |
| `Feature management` | consistenta dintre feature-uri de training si inferenta |
| `CI/CD for ML` | validare, build, test, package si release pentru cod si modele |
| `Serving` | batch, online, streaming sau edge |
| `Observability` | metrici, loguri, traces si alerte |
| `Drift detection` | detectia schimbarilor din date sau comportament |
| `Governance` | audit, approval flow, acces, compliance, lineage |
| `Retraining` | reantrenare periodica sau conditionata de semnale |
| `Rollback` | revenire controlata la un model sau pipeline anterior |

## 3. Tipuri de serving

### Batch inference

- potrivit pentru scoring periodic pe volume mari
- simplu operational
- bun pentru risc, segmentare, back-office, raportare

### Online inference

- necesar cand raspunsul trebuie in milisecunde sau secunde
- aduce presiune pe latenta, uptime, caching si cost

### Streaming inference

- folosit pe evenimente continue
- comun in frauda, telemetrie, recomandare, observabilitate

### Human-in-the-loop inference

- modelul propune, omul decide sau valideaza
- util in high-stakes domains

## 4. Monitoring-ul corect

```mermaid
flowchart LR
    A["Requests and data"] --> B["Model service"]
    B --> C["Predictions"]
    A --> D["Data monitoring"]
    C --> E["Performance monitoring"]
    B --> F["Latency and system monitoring"]
    D --> G["Alerts"]
    E --> G
    F --> G
    G --> H["Investigation and retraining"]
```

Ce monitorizezi:

- disponibilitate si erori
- latenta si throughput
- cost per request sau per batch
- distributii de input
- distributii de output
- calibrare
- drift
- business KPI downstream

## 5. Drift si degradare

### Data drift

- distributia input-urilor s-a schimbat
- modelul poate ramane bun sau poate incepe sa degradeze

### Concept drift

- relatia input -> target s-a schimbat
- modelul invatat devine depasit

### Label drift

- distributia claselor sau target-ului se schimba

### Operational drift

- schimbari in upstream systems, schema, cod de preprocessing sau dependinte

## 6. Retraining

### Trigger-e uzuale

- lunar, saptamanal sau trimestrial
- la depasirea unui prag de drift
- la scaderea metricilor online
- la schimbarea sursei sau a schemei
- la aparitia unui nou segment important de date

### Pattern-uri de retraining

| Pattern | Descriere |
|---|---|
| `Scheduled retraining` | ruleaza pe calendar fix |
| `Event-driven retraining` | porneste la drift, data refresh sau incident |
| `Champion / challenger` | modelul nou concureaza cu cel curent |
| `Shadow deployment` | modelul nou ruleaza fara a influenta decizia finala |
| `Canary rollout` | modelul nou primeste trafic controlat |

## 7. Guvernanta

Ce trebuie controlat:

- cine poate antrena
- cine poate promova in registry
- cine poate deploya
- cine poate accesa date sensibile
- cine poate aproba override-uri

Artefacte de guvernanta:

- change log
- audit trail
- approval record
- lineage model -> date -> cod -> pipeline
- documentatie de risc

## 8. Siguranta si compliance

Mai ales in domenii sensibile, verifici:

- PII si secret management
- explainability minima
- fairness pe segmente sensibile
- retentie si stergere controlata
- reproducibilitate
- detectia folosirii in afara domeniului valid

## 9. Checklist de productie

- exista contract de inferenta
- exista monitoring si alerte
- exista fallback sau rollback
- exista documentatie de operare
- exista owner tehnic si owner de business
- exista politica de retraining

## 10. Ce separa un sistem matur de un demo

- modelul este versionat
- mediul este reproducibil
- observabilitatea este reala
- performanta este urmarita in timp, nu doar o singura data
- incident response exista
- retraining-ul este guvernat si testat
