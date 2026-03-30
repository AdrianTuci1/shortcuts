# Azure Cloud: Fluxuri pentru Data Engineer, Data Scientist si Data Architect

## 1. Context

Intr-o platforma data moderna pe Azure, cele trei roluri colaboreaza, dar au responsabilitati distincte:

- Data Engineer construieste si opereaza pipeline-urile si modelele de date
- Data Scientist dezvolta modelele analitice si de ML
- Data Architect defineste arhitectura, guvernanta, securitatea si standardele

## 2. Harta serviciilor Azure relevante

| Zona | Servicii Azure uzuale |
|---|---|
| Ingestion batch | Azure Data Factory, Synapse Pipelines, Logic Apps |
| Ingestion streaming | Azure Event Hubs, IoT Hub, Stream Analytics |
| Storage | Azure Data Lake Storage Gen2, Azure Blob Storage |
| Procesare | Azure Databricks, Azure Synapse Analytics, Azure Functions |
| Serving | Synapse SQL, Azure SQL Database, Cosmos DB, Power BI |
| ML | Azure Machine Learning |
| Guvernanta | Microsoft Purview |
| Identitate si acces | Microsoft Entra ID, RBAC, Managed Identity |
| Secrete | Azure Key Vault |
| Observabilitate | Azure Monitor, Log Analytics, Application Insights |
| Securitate | Microsoft Defender for Cloud, Azure Policy |

## 3. Arhitectura de referinta

```mermaid
flowchart LR
    A["Surse: DB, API, SaaS, Event Streams"] --> B["Azure Data Factory / Event Hubs"]
    B --> C["ADLS Gen2 Bronze"]
    C --> D["Databricks / Synapse"]
    D --> E["ADLS Gen2 Silver"]
    E --> F["Curatare, modele, agregari"]
    F --> G["ADLS Gen2 Gold / Synapse SQL"]
    G --> H["Power BI / API / ML Serving"]
    C --> I["Azure Machine Learning"]
    E --> I
    G --> I
    J["Purview + Entra ID + Key Vault + Monitor"] --> B
    J --> D
    J --> G
    J --> I
```

Modelul medallion este foarte comun:

- Bronze: date brute, aproape neschimbate
- Silver: date curatate si standardizate
- Gold: date modelate pentru consum si business

## 4. Flux detaliat pentru Data Engineer

### Responsabilitati

- integrarea surselor
- orchestrarea pipeline-urilor
- calitatea datelor
- modelarea pentru analytics
- performanta si cost
- fiabilitatea operationala

### Workflow tipic

1. Identifica sursele si contractele de date.
2. Alege tipul de ingestie:
   - batch cu Azure Data Factory
   - streaming cu Event Hubs sau Stream Analytics
3. Stocheaza datele brute in `ADLS Gen2 Bronze`.
4. Ruleaza validari:
   - schema
   - tipuri
   - null-uri
   - duplicate
   - reguli de business
5. Proceseaza datele in Databricks sau Synapse.
6. Publica rezultatul in `Silver` si `Gold`.
7. Expune catre consum:
   - Synapse SQL
   - Power BI
   - Azure SQL
   - feature store sau AML
8. Configureaza monitorizare si re-executare controlata.

### Tooling frecvent

| Scop | Serviciu |
|---|---|
| Orchestrare | Azure Data Factory |
| Transformari Spark | Azure Databricks |
| SQL analytics | Azure Synapse Analytics |
| Streaming | Event Hubs + Stream Analytics |
| Stocare lakehouse | ADLS Gen2 |
| Secrete | Key Vault |

### Masuri importante

- partitionare corecta pe timp sau chei relevante
- formate columnare: Parquet sau Delta
- idempotenta la rerulare
- logging de pipeline
- alertare pe SLA
- data quality checks versionate

## 5. Flux detaliat pentru Data Scientist

### Responsabilitati

- definirea obiectivului predictiv
- explorare date
- feature engineering
- experiment tracking
- training, evaluare, deploy

### Workflow tipic

1. Preia date curate din `Silver` sau `Gold`.
2. Lucreaza in notebook-uri sau job-uri in:
   - Azure Machine Learning
   - Azure Databricks
3. Analizeaza distributii, target leakage, bias si drift istoric.
4. Construieste baseline.
5. Ruleaza experimente cu tracking:
   - hiperparametri
   - metrici
   - artefacte
6. Inregistreaza modelul in model registry.
7. Livreaza modelul:
   - batch scoring
   - online endpoint
8. Monitorizeaza:
   - performanta model
   - drift
   - latenta
   - cost

### Servicii Azure centrale

| Scop | Serviciu |
|---|---|
| Experimente si training | Azure Machine Learning |
| Date mari si feature engineering | Azure Databricks |
| Registry, endpoints, pipelines | Azure Machine Learning |
| Observabilitate | Azure Monitor, Application Insights |

### Ce trebuie sa colaboreze cu Data Engineer

- definirea seturilor curate si reproductibile
- pipeline de features
- disponibilitatea datelor la inferenta
- reproducibilitatea pe batch si online

## 6. Flux detaliat pentru Data Architect

### Responsabilitati

- definirea arhitecturii tinta
- alegerea serviciilor si pattern-urilor
- securitate si guvernanta
- standarde de date
- cost management
- model operational si ownership

### Workflow tipic

1. Colecteaza cerinte:
   - batch vs streaming
   - latenta acceptata
   - volum
   - retentie
   - conformitate
2. Defineste zona de landing si straturile de date.
3. Stabileste modelul de procesare:
   - ELT in lakehouse
   - transformari Spark
   - serving SQL
4. Stabileste controalele:
   - RBAC
   - network isolation
   - private endpoints
   - Key Vault
   - audit
5. Stabileste guvernanta cu Purview:
   - catalog
   - lineage
   - clasificare
6. Defineste operating model:
   - ownership pe domenii
   - standarde naming
   - SLA si SLO
   - data contracts
7. Revizuieste costul si scalarea.

### Intrebari arhitecturale importante

- este nevoie de near real-time sau batch este suficient?
- datele sunt relationale, semi-structurate sau stream?
- cine consuma datele: BI, API, data science, operational apps?
- unde trebuie aplicata masca, criptarea sau tokenizarea?
- cum se face lineage-ul de la sursa la raport?

## 7. Separarea responsabilitatilor

| Rol | Livrabile principale |
|---|---|
| Data Engineer | pipeline-uri, tabele curate, modele de date, SLA de date |
| Data Scientist | experimente, modele, metrici, inferenta |
| Data Architect | arhitectura, standarde, guvernanta, securitate |

## 8. Flux colaborativ intre roluri

```mermaid
flowchart TD
    A["Data Architect defineste blueprint"] --> B["Data Engineer construieste ingestie si modele"]
    B --> C["Date curate in Silver/Gold"]
    C --> D["Data Scientist antreneaza si valideaza"]
    D --> E["Model registry si deploy"]
    E --> F["Consumatori: BI, API, batch scoring"]
    F --> G["Feedback operational"]
    G --> A
    G --> B
    G --> D
```

## 9. Pattern-uri Azure foarte frecvente

### Lakehouse pe ADLS + Databricks

Potrivit pentru:

- date multe
- analytics si ML impreuna
- flexibilitate mare

### Synapse-centric analytics

Potrivit pentru:

- echipe puternic orientate pe SQL
- integrare stransa cu BI si warehouse

### Event-driven analytics

Potrivit pentru:

- streaming
- telemetrie
- IoT
- detectie aproape in timp real

## 10. Securitate si guvernanta

### Minimum recomandat

- `Microsoft Entra ID` pentru identitate centralizata
- `Managed Identity` in loc de secrete hardcodate
- `Key Vault` pentru secrete si chei
- `Private Endpoints` pentru izolare de retea
- `RBAC` si separare pe medii
- `Microsoft Purview` pentru catalog, lineage si clasificare
- `Azure Policy` pentru controale de conformitate

### Zone sensibile

| Zona | Masura |
|---|---|
| Date sensibile | clasificare, mascare, criptare |
| Pipeline-uri | audit si control de acces |
| Endpoints ML | autentificare, rate limits, logging |
| Data lake | ACL-uri si naming standardizat |

## 11. Observabilitate

Ce monitorizezi:

- durata pipeline-urilor
- rate de esec
- volume procesate
- consum compute
- timpi de query
- latenta inferentei
- drift si degradare model

Servicii:

- Azure Monitor
- Log Analytics
- Application Insights

## 12. Cost management

Masuri practice:

- opreste compute-ul nefolosit
- foloseste auto-scaling unde e previzibil
- partitioneaza bine datele
- evita scanari full pe tabele mari
- foloseste formate columnare
- separa workload-urile de dezvoltare, test si productie

## 13. Blueprint simplu pentru o platforma moderna

1. Sursele intra prin Data Factory sau Event Hubs.
2. Datele brute ajung in ADLS Gen2 Bronze.
3. Databricks curateaza si standardizeaza in Silver.
4. Tabelele Gold sunt servite pentru BI si ML.
5. Purview mentine catalog si lineage.
6. Azure ML consuma datele pentru training si deploy.
7. Monitor si Key Vault sustin operarea si securitatea.

## 14. Ce trebuie invatat prioritar pe roluri

### Pentru Data Engineer

- Data Factory
- ADLS Gen2
- Databricks
- Synapse
- Delta / Parquet
- monitorizare si cost

### Pentru Data Scientist

- Azure Machine Learning
- Databricks
- experiment tracking
- feature engineering
- deployment batch si online

### Pentru Data Architect

- pattern-uri de integrare si serving
- securitate Azure
- guvernanta cu Purview
- model de cost
- domenii si ownership de date
