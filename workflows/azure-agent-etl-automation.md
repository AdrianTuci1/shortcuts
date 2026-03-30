# Workflow: Agenti in Azure pentru Automatizarea ETL sau a unui DAG

## 1. Context

Acest workflow descrie cum poate un agent AI sau un set de agenti sa automatizeze un proces de ETL ori o parte semnificativa dintr-un DAG in ecosistemul Azure.

Pentru terminologia actuala Microsoft, este util sa retii:

- in documentatie apar atat `Azure AI Foundry`, cat si `Microsoft Foundry`
- serviciul pentru agenti apare ca `Foundry Agent Service`
- unele capabilitati pentru agenti, evaluare si tracing sunt inca in `preview`

## 2. Cand alegi acest workflow

Foloseste acest workflow daca vrei una dintre variantele de mai jos:

- generarea si operarea de pipeline-uri ETL pe baza unor data contracts
- coordonarea mai multor etape: ingestie, transformare, validare, publicare
- suport pentru human-in-the-loop si aprobari
- o bucata din DAG automatizata de agenti, dar executata pe servicii Azure clasice

## 3. Obiectiv

Agentii trebuie sa poata:

1. intelege contractul de date si sursele
2. decide ce servicii Azure intra in flux
3. genera sau actualiza artefactele ETL
4. declansa executia in medii controlate
5. evalua rezultatul si semnala erorile
6. propune promovarea din `dev` in `test` sau `prod`

## 4. Tipuri de agenti si recomandare

Conform documentatiei Microsoft curente, ai trei clase utile:

| Tip | Cand il folosesti | Limitare practica |
|---|---|---|
| `Prompt agent` | prototip rapid sau task singular | orchestration limitata |
| `Workflow agent` | fluxuri multi-pas, aprobari, branching | capabilitati in evolutie, unele in preview |
| `Hosted agent` | control complet, tool-uri custom, orchestrare complexa | mai multa implementare si operare |

Recomandare practica:

- daca vrei automatizare repetabila de ETL cu pasi clari, incepe cu `workflow agent`
- daca agentul trebuie sa foloseasca SDK-uri, reguli proprii, branching bogat si integrare adanca cu ADF, Databricks sau API-uri interne, foloseste `hosted agent`

## 5. Arhitectura de referinta

```mermaid
flowchart LR
    A["Surse: DB, API, SaaS, files"] --> B["ADF / Synapse Pipelines"]
    B --> C["ADLS Bronze"]
    C --> D["Databricks / Synapse transform"]
    D --> E["ADLS Silver / Gold"]
    E --> F["Serving: SQL, BI, APIs"]
    G["Foundry Agent Service"] --> B
    G --> D
    G --> H["Validation and deployment logic"]
    H --> I["Azure DevOps / Git / IaC"]
    J["Key Vault + Entra ID + RBAC"] --> G
    K["Application Insights + Azure Monitor"] --> G
    K --> B
    K --> D
```

Ideea centrala este aceasta:

- agentul nu inlocuieste neaparat engine-ul ETL
- agentul orchestreaza, genereaza, valideaza, aproba si observa
- executia efectiva poate ramane in `Azure Data Factory`, `Synapse`, `Databricks` sau `Functions`

## 6. Roluri recomandate pentru un sistem multi-agent

| Agent | Responsabilitate principala |
|---|---|
| `Orchestrator Agent` | primeste cererea, alege pasii, coordoneaza ceilalti agenti |
| `Ingestion Agent` | configureaza conectarea la surse si landing zone |
| `Transformation Agent` | propune transformari SQL sau PySpark si mapping-uri de schema |
| `Quality Agent` | valideaza reguli de date, null-uri, duplicate, drift si praguri de acceptanta |
| `Release Agent` | pregateste promovarea pe medii si verifica prerechizitele de deployment |
| `Ops Agent` | urmareste runs, loguri, alerte, rerun-uri si incidente |

Daca vrei sa automatizezi doar ETL-ul, poti porni cu trei agenti:

- `Orchestrator Agent`
- `Transformation Agent`
- `Quality Agent`

## 7. Inputuri asteptate

| Input | Descriere | Exemplu |
|---|---|---|
| `source_contract` | contractul sursei, schema si frecventa | tabel SQL + refresh la 1h |
| `target_model` | modelul de iesire in silver sau gold | `sales_daily_gold` |
| `sla` | timpul maxim de procesare | `sub 20 min` |
| `execution_mode` | batch sau quasi-real-time | `batch` |
| `envs` | medii implicate | `dev`, `test`, `prod` |
| `security_rules` | reguli de acces si secret management | `Managed Identity + Key Vault` |
| `approval_policy` | cand trebuie aprobare umana | `prod deploy` |

## 8. Outputuri asteptate

- definitia workflow-ului agentic
- artefactele ETL generate sau actualizate
- reguli de validare si test data
- planul de deployment pe medii
- raportul de testare si criteriile de promovare

## 9. Flux operational recomandat

### Etapa 1: Ingestia cerintei

Agentul orchestrator trebuie sa extraga:

- sursa si metoda de acces
- schema si cheile de business
- frecventa si SLA
- clasificarea datelor sensibile
- consumatorii finali

Rezultatul acestei etape este un contract de lucru explicit, nu o descriere vaga.

### Etapa 2: Alegerea stratului de executie

Recomandare de decizie:

- `ADF` sau `Synapse Pipelines` pentru orchestrare si mutare de date
- `Databricks` sau `Synapse Spark` pentru transformari serioase
- `ADLS Gen2` pentru straturi `bronze`, `silver`, `gold`
- `Key Vault` pentru secrete
- `Application Insights` si `Azure Monitor` pentru observabilitate

Agentul trebuie sa explice de ce a ales un serviciu si ce trade-off face.

### Etapa 3: Generarea artefactelor

Agentul produce, dupa caz:

- definitii de pipeline ADF
- notebook-uri sau job-uri Databricks
- SQL pentru modele curate
- validari de schema si business rules
- fisiere de configuratie per mediu
- pipeline de deploy CI/CD

### Etapa 4: Dry run si mediu de dezvoltare

In `dev`, agentul ruleaza pe date mici sau sintetice:

- testeaza conectivitatea
- verifica maparea de coloane
- valideaza tipurile
- confirma ca outputul respecta contractul

Agentul nu promoveaza mai departe daca:

- lipsesc secretele
- sursa nu raspunde
- schema a derivat fata de contract
- apar pierderi de date neexplicate

### Etapa 5: Validarea calitatii datelor

Setul minim de verificari:

- completitudine
- unicitate pe cheile importante
- null rate sub prag
- volum in intervalul asteptat
- valori in domeniile permise
- comparatie cu run-ul anterior

### Etapa 6: Testarea agentului ca agent

Pe langa ETL, trebuie testata si logica agentului:

- a ales tool-ul corect?
- a respectat contractul?
- a facut pasi in ordinea buna?
- a cerut aprobare unde trebuia?
- a raportat corect esecul si remedierea?

### Etapa 7: Promovarea pe medii

Promovarea recomandata:

1. `dev`
2. `test` sau `uat`
3. `prod`

La fiecare promovare, agentul verifica:

- parametrii de mediu
- accesul la `Key Vault`
- integration runtime-urile necesare
- faptul ca trigger-ele sunt gestionate corect la deploy

## 10. Strategie de testare

### Teste unitare pentru transformari

Pentru codul de transformare, agentul trebuie sa ruleze:

- teste `pytest` pentru functii pure
- teste pe DataFrame-uri mici sau fixtures
- validari de mapping si de agregare

Acest nivel este obligatoriu daca folosesti:

- PySpark
- Python business rules
- SQL generat de agent si verificat cu dataset mic

### Teste de integrare pentru ETL

Minimul util:

- run complet pe un subset controlat
- verificarea outputului in `silver` sau `gold`
- verificarea lineage-ului si a metadatelor esentiale
- verificarea idempotentei la rerulare

### Teste pentru deployment si CI/CD

Pentru `Azure Data Factory`, strategia recomandata este:

- un singur factory de `development` conectat la Git
- `test` si `prod` actualizate prin CI/CD
- deployment prin template-uri ARM si pipeline-uri Azure DevOps
- scripturi pre si post deployment pentru trigger-e

### Teste pentru comportamentul agentului

Daca folosesti Foundry Agent Service, include:

- `IntentResolution`
- `ToolCallAccuracy`
- `TaskAdherence`

Aceste evaluari sunt utile pentru a prinde regresii in:

- alegerea tool-urilor
- ordinea pasilor
- respectarea instructiunilor

### Smoke tests dupa deploy

Imediat dupa deploy, agentul ruleaza:

- un run scurt in `test`
- un check pe loguri si traces
- un check pe metrica de succes
- un control de latenta si erori

## 11. Observabilitate minima

Agentul sau echipa trebuie sa poata raspunde rapid la aceste intrebari:

- unde a esuat fluxul?
- ce tool a fost apelat?
- ce date au intrat si ce date au iesit?
- care a fost decizia agentului?
- ce run a introdus regresia?

Minimul recomandat:

- tracing in Foundry conectat la `Application Insights`
- loguri operationale pentru ADF si Databricks
- alerte pe esec, latenta si volum anormal

## 12. Guardrails

- agentul nu scrie secrete in cod sau prompturi persistente
- agentul nu face deploy direct in `prod` fara regula clara de aprobare
- agentul nu rescrie contractele de date fara semnalarea schimbarii
- agentul nu trateaza validarea de date ca optionala
- agentul nu ocoleste observabilitatea doar pentru a simplifica implementarea

## 13. Prompt recomandat pentru un agent AI

```text
Construieste un workflow de agenti in Azure pentru automatizarea unui proces ETL sau a unui DAG partial.

Obiective:
- identifica serviciile Azure potrivite pentru ingestie, transformare, stocare si observabilitate
- defineste agentii implicati si responsabilitatea fiecaruia
- genereaza artefactele necesare pentru dev, test si prod
- include validari de date, deployment controlat si strategie de testare

Constrangeri:
- foloseste Managed Identity, Key Vault si RBAC
- trateaza ADF sau Synapse ca strat de orchestrare, nu doar ca simplu scheduler
- daca folosesti Foundry Agent Service, separa clar evaluarea agentului de testarea ETL-ului
- nu propune promovare in productie fara smoke tests si aprobare explicita, daca politica o cere

Livrabile:
- arhitectura propusa
- agentii si rolurile lor
- pasii operationali
- strategia de testare
- criteriile de acceptanta
```

## 14. Criterii de acceptanta

- exista o separare clara intre orchestration, transformare, validare si release
- workflow-ul poate fi rulat in `dev` fara acces manual la secrete in cod
- exista teste unitare, de integrare si smoke
- exista o cale explicita de promovare `dev -> test -> prod`
- comportamentul agentului este observabil si evaluabil
- documentatia mentioneaza clar ce ramane in preview si ce este stabil

## 15. Referinte oficiale

- Foundry Agent Service overview: <https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview>
- Foundry agent types and lifecycle: <https://learn.microsoft.com/en-us/azure/ai-foundry/agents/>
- Evaluate agents: <https://learn.microsoft.com/en-us/azure/ai-foundry/observability/how-to/evaluate-agent?view=foundry>
- Tracing setup: <https://learn.microsoft.com/en-us/azure/ai-foundry/observability/how-to/trace-agent-setup?view=foundry>
- Azure Data Factory CI/CD: <https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery>
- Azure Data Factory automated publishing: <https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-improvements>
- Azure Databricks testing with pytest: <https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/pytest>
