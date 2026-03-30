# Workflow: Automatizare ETL/ML pentru o Banca cu Terraform, Agenti AI si Deployment Controlat

## 1. Context

Acest document descrie cum poate fi implementat un program de automatizare ETL si ML intr-o banca, in care:

- infrastructura este gestionata declarativ, in principal prin `Terraform`
- agentii AI automatizeaza orchestration, validarea, testarea si remedierea controlata
- echipa de `IT` pastreaza controlul asupra permisiunilor, retelei, securitatii si schimbarii in productie
- modelele ML sunt ulterior reantrenate in mod controlat, cu audit si observabilitate

Perspectiva documentului este cea a unui `Senior AI/ML Engineer` care trebuie:

1. sa ceara accesul corect de la IT
2. sa inteleaga infrastructura existenta fara sa o destabilizeze
3. sa propuna un plan de deployment pe medii
4. sa introduca automatizare pentru ETL, inferenta si retraining

## 2. Obiectiv

Scopul nu este sa inlocuim toata platforma existenta a bancii, ci sa construim peste ea in mod sigur, auditabil si incremental.

Rezultatul dorit este:

- o platforma de automatizare pentru ETL si ML
- agenti AI care lucreaza in limite clare
- observabilitate pe infrastructura existenta si pe cea noua
- deployment controlat pe `dev`, `test` si `prod`
- un proces repetabil pentru reantrenarea modelelor ML

## 3. Principii obligatorii intr-un context bancar

- `least privilege`: cerem doar permisiunile strict necesare
- `segregation of duties`: dezvoltarea, aprobarea si promovarea in productie trebuie separate
- `auditability`: toate schimbarile, deciziile agentilor si deployment-urile trebuie urmarite
- `data minimization`: in non-prod lucram, pe cat posibil, cu date mascate, sintetice sau subseturi controlate
- `environment isolation`: `dev`, `test`, `uat` si `prod` trebuie izolate logic si operational
- `no blind apply`: nici agentii, nici pipeline-urile nu aplica automat schimbari pe shared infra fara `plan`, teste si aprobare

## 4. Model de separare pe layere

```mermaid
flowchart TD
    A["Layer 0: Existing bank infrastructure"] --> B["Layer 1: Terraform platform baseline"]
    B --> C["Layer 2: ETL runtimes"]
    B --> D["Layer 3: ML runtimes"]
    B --> E["Layer 4: Observability and governance"]
    C --> F["Layer 5: Agent orchestration"]
    D --> F
    E --> F
    F --> G["Layer 6: BI and business consumption"]
```

Interpretare practica:

- `Layer 0`: resursele deja existente in banca
- `Layer 1`: modulele Terraform noi sau extinse
- `Layer 2`: ADF, Synapse, Databricks, storage si transformari
- `Layer 3`: Azure ML, registry, feature pipelines, endpoints
- `Layer 4`: Monitor, Activity Log, Log Analytics, Key Vault, Policy, Purview
- `Layer 5`: agenti AI pentru orchestration si control
- `Layer 6`: BI, reporting, consum operational si analitic

## 5. Ce cerem de la IT inainte sa construim

Prima etapa este una de `discover and observe`, nu de `deploy`.

### Permisiuni minime recomandate

| Zona | Permisiune ceruta | De ce este necesara |
|---|---|---|
| Subscription sau management group | `Reader` | inventar de resurse si mapare a infrastructurii existente |
| Azure Resource Graph | acces de citire | interogare cross-subscription pentru inventar si baseline |
| Azure Activity Log | acces de citire | intelegerea schimbarilor si a actorilor curenti |
| Log Analytics | query-only | observabilitate fara a modifica configuratii |
| Key Vault | `get` sau `list` doar unde este aprobat | validarea integrarii aplicatiilor si a secret management-ului |
| Storage relevant | acces limitat pe containere aprobate | intelegerea datelor de intrare si a cailor de iesire |
| ADF, Databricks, Synapse, Azure ML | `Reader` initial | descoperirea topologiei si a dependintelor |
| CI/CD service connection | acces separat pe medii | deployment controlat, nu acces uman direct excesiv |
| Network and security review | aprobare IT | private endpoints, firewall, managed identities, route-uri |

### Permisiuni suplimentare pentru constructie

Acestea nu trebuie cerute din prima peste tot. Ele se cer doar pe scope-ul nou sau aprobat:

- `Contributor` sau rol echivalent doar pe resource groups noi de `dev`
- drept de creare sau asignare pentru `Managed Identity`
- acces la workspace-uri noi de `Azure ML`, `ADF` sau `Databricks` din mediul de dezvoltare
- service principal sau workload identity pentru pipeline-urile de deploy

### Ce evitam sa cerem prea devreme

- `Owner` pe subscription
- `Contributor` pe resurse shared critice
- acces direct la `prod data` fara justificare si fara mascare
- posibilitatea de a face `terraform apply` in productie din workstation-ul unui dezvoltator

## 6. Cerere initiala catre IT

Model de cerere care poate fi trimis intern:

```text
Subiect: Solicitare acces controlat pentru initiativa de automatizare ETL/ML

Buna,

Pornim o initiativa de automatizare pentru procese ETL/ML, cu infrastructura gestionata prin Terraform si cu agenti AI folositi doar pentru orchestration, validare si asistenta de engineering.

In prima faza nu dorim modificari in infrastructura existenta. Avem nevoie de acces read-only pentru:
- subscriptions sau management groups relevante
- Azure Resource Graph
- Azure Activity Log
- Log Analytics workspaces relevante
- resursele ADF / Synapse / Databricks / Azure ML existente, in mod read-only

Obiectivul este:
- sa construim un baseline de observabilitate si dependinte
- sa identificam ce este deja gestionat de alte echipe
- sa propunem o zona noua, separata, pentru dezvoltare si testare

Ulterior vom reveni cu o cerere separata pentru:
- resource groups noi de dev
- managed identities
- service connections de CI/CD
- acces controlat la storage, key vault si runtimes noi

Vom furniza:
- inventarul resurselor observate
- planul de deployment pe medii
- controalele de securitate si audit
- politica de acces pentru agenti si pipeline-uri

Multumesc.
```

## 7. Cum observam infrastructura existenta fara sa interferam

Aceasta este etapa cea mai importanta pentru a nu calca peste sisteme deja aflate in productie.

### Pasul 1: Inventar read-only

Construim un baseline pentru:

- subscriptions
- resource groups
- storage accounts
- workspaces de date si ML
- key vault-uri
- log analytics workspaces
- identitati gestionate
- integrarea de retea

### Pasul 2: Maparea ownership-ului

Pentru fiecare resursa identificam:

- echipa owner
- mediul
- scopul
- daca este sau nu `managed by terraform`
- daca este critic operational

### Pasul 3: Baseline de schimbari

Analizam:

- cine a facut schimbari recent
- ce deployment-uri sunt deja automate
- ce diagnostic settings exista deja
- ce alerte si loguri sunt deja colectate

### Pasul 4: Clasificare pentru onboarding

Fiecare resursa existenta intra intr-una din clase:

- `observe only`
- `reference from terraform via data source`
- `candidate for future import`
- `out of scope`

Recomandare:

- nu importa in state Terraform o resursa veche pana nu exista acord clar de ownership
- pentru inceput, construieste prin `data sources` si resurse noi atasate in mod controlat

## 8. Strategia Terraform pentru o banca

### Ce administreaza Terraform

- resource groups noi
- managed identities
- key vault access policies sau RBAC, unde modelul de securitate o permite
- diagnostic settings
- log analytics linkage
- workspace-uri noi
- storage nou sau containere noi
- Azure ML resources noi
- componente noi pentru agenti si CI/CD

### Ce doar referentiem initial

- storage shared existent
- vnet-uri si subnets existente
- key vault-uri existente
- lakehouse sau workspace-uri deja administrate de alta echipa
- resurse cu owner operational separat

### Reguli de lucru

- state separat pe `network`, `shared data`, `ml platform`, `observability`, `agents`
- `plan` obligatoriu in toate mediile
- `apply` doar din CI/CD
- protectii suplimentare pentru `prod`: approval, policy checks, audit trail

## 9. Model de agenti recomandat

| Agent | Rol |
|---|---|
| `Discovery Agent` | colecteaza inventarul si depistarea dependentelor, doar read-only |
| `Platform Agent` | propune schimbari Terraform si configuratii de platforma |
| `ETL Agent` | genereaza sau actualizeaza pipeline-uri, notebook-uri, transformari |
| `Data Quality Agent` | valideaza schema, reguli, volum, duplicate, drift |
| `MLOps Agent` | gestioneaza train, evaluate, register, deploy, retraining |
| `Release Agent` | pregateste promovarea intre medii si checklist-ul de aprobare |
| `Ops Agent` | coreleaza alerte, loguri, traces si propune remediere |

### Unde folosim Codex sau Copilot

Le folosim pentru:

- generare de cod Terraform, YAML, SQL, PySpark, teste
- analiza de impact si propuneri de refactor
- draft de PR-uri, documentatie si runbooks
- automatizare controlata a pasilor repetitive

Nu le folosim pentru:

- aplicari directe in productie fara review
- schimbari de permisiuni fara aprobare IT
- acces direct la date sensibile in afara politicilor bancii

## 10. Plan de deployment recomandat

### Faza 0: Governance si acces

Livrabile:

- cererea de acces catre IT
- inventarul initial
- RACI intre AI/ML, Data Engineering, IT, Security, Risk
- decizia asupra mediilor si a scope-ului pilot

Exit criteria:

- avem acces read-only
- avem owner pe fiecare zona critica
- avem acord pe naming, tagging si logging

### Faza 1: Discovery si observabilitate

Livrabile:

- harta infrastructurii existente
- baseline de loguri, activity logs si ownership
- clasificarea resurselor: observe, reference, import, out of scope

Exit criteria:

- putem raspunde clar ce exista deja si cine administreaza
- stim unde putem construi nou fara conflict

### Faza 2: Sandbox de dezvoltare

Livrabile:

- resource groups noi de `dev`
- Terraform modules initiale
- managed identities
- logging si diagnostic settings
- un pipeline ETL pilot
- un experiment ML pilot

Exit criteria:

- avem deployment complet in `dev`
- avem teste unitare si smoke tests
- accesul este limitat si auditabil

### Faza 3: Non-prod end-to-end

Livrabile:

- pipeline ETL complet pe date mascate sau sintetice
- train si evaluate pentru un model pilot
- model registry
- batch endpoint sau online endpoint de test
- dashboard operational de observabilitate

Exit criteria:

- avem rerulare idempotenta
- avem lineage si audit
- avem testare functionala si de performanta minima

### Faza 4: Productie controlata

Livrabile:

- pipeline-uri aprobate
- runbooks de incident
- approval gates
- dashboard-uri pentru business si operare

Exit criteria:

- trecere prin change management
- aprobare security si risk
- mecanism de rollback sau disable controlat

### Faza 5: Retraining si operare continua

Livrabile:

- retraining schedule sau trigger pe drift
- evaluare champion/challenger
- monitorizare performanta model
- proces de reaprobare pentru modele noi

Exit criteria:

- ciclul de retraining este versionat si auditabil
- exista praguri de stop sau rollback

## 11. Cum automatizam procesele ML

Fluxul recomandat este:

1. ingestie date curate din `silver` sau `gold`
2. validare dataset si feature checks
3. training in mediu izolat
4. evaluare pe seturi fixe si pe criterii de risc
5. inregistrare in model registry
6. deploy in `test`
7. shadow, canary sau batch validation
8. aprobare si promovare in `prod`

Pentru retraining:

- ruleaza pe calendar sau pe drift
- pastreaza seturile de evaluare fixe pentru comparabilitate
- separa clar `training data`, `validation data` si `production scoring data`
- mentine `champion vs challenger`
- documenteaza motivele pentru promovarea unui model nou

## 12. Strategia de testare si sandboxing

### Sandboxing de infrastructura

- resource groups separate pentru experimente
- deploy doar prin CI/CD, nu manual
- permisiuni reduse pentru agenti si service identities
- tagging clar pentru `sandbox`, `dev`, `test`, `prod`

### Testare pentru Terraform

- validare de sintaxa si policy checks
- `terraform plan` obligatoriu
- teste pe module in medii efemere unde este posibil
- zero adoptare de resurse vechi fara acord de ownership

### Testare pentru ETL

- unit tests pentru transformari
- integration tests cu date controlate
- data quality tests pe volume mici
- rerun test pentru idempotenta

### Testare pentru ML

- smoke test pe training pipeline
- teste de reproducibilitate pe configuratii fixe
- evaluare offline cu set de referinta
- test in endpoint de `test`
- validare de latenta, schema de input si drift minim

### Testare pentru agenti

- agentul a ales tool-ul corect?
- agentul a respectat mediul si permisiunile?
- agentul a produs schimbari explicabile si auditate?
- agentul a cerut aprobare pentru pasii sensibili?

## 13. Observabilitate minima necesara

Trebuie sa putem raspunde rapid la urmatoarele intrebari:

- ce resurse avem deja?
- cine le administreaza?
- ce pipeline a rulat?
- ce model a fost folosit?
- ce versiune a fost deployata?
- unde s-a produs regresia?
- ce schimbare a facut agentul sau pipeline-ul?

Setul minim recomandat:

- `Azure Resource Graph` pentru inventar
- `Activity Log` pentru schimbari de control plane
- `Log Analytics` pentru centralizarea interogarilor
- `Application Insights` sau echivalent pentru tracing si telemetry
- dashboard operational pentru ETL si ML
- tagging si naming standard

## 14. Cum arata de obicei BI-ul intr-o banca, in zona de big data

In mod tipic, BI-ul bancar nu este doar un set de dashboard-uri. Este un strat de consum construit peste un model de date foarte controlat, cu reconcilieri, data marts si semantic layer.

### Surse uzuale

- core banking
- cards si payments
- CRM si customer service
- internet banking si mobile banking
- KYC, AML si fraud systems
- treasury si liquidity systems
- credit risk si collections
- surse externe: birouri de credit, cursuri, scoring extern, open banking

### Fluxul uzual de date

```mermaid
flowchart LR
    A["Operational systems"] --> B["Landing / ingestion"]
    B --> C["Bronze raw layer"]
    C --> D["Silver curated layer"]
    D --> E["Gold business layer"]
    E --> F["Data marts and semantic models"]
    F --> G["BI dashboards, reports, regulatory views"]
    E --> H["ML features and scoring outputs"]
    H --> F
```

### Domenii BI foarte frecvente

| Domeniu | Intrebari tipice |
|---|---|
| `Customer 360` | cine este clientul, ce produse are, ce comportament are |
| `Retail lending` | aplicatii, aprobari, default, collections, profitability |
| `Cards and payments` | volume, autorizari, dispute, fraude, revenue |
| `Fraud and AML` | alerte, cazuri, false positives, time to resolution |
| `Risk` | PD, LGD, EAD, provisioning, stress, concentration |
| `Finance` | P&L, cost-to-income, reconciliere, product profitability |
| `Treasury and liquidity` | cash positions, intraday liquidity, exposures |
| `Operations` | SLA, timpi de procesare, throughput, backlog |

### Cum este construit de obicei

- `bronze`: date brute, aproape nemodificate
- `silver`: date curatate, standardizate si reconciliate
- `gold`: modele de business si agregari aprobate
- `semantic layer`: KPI-uri, metrici si definitii comune
- `data marts`: structuri pentru risc, finante, retail, treasury, compliance

### Ce este special in banking

- reconcilierea cu sursele operationale conteaza enorm
- definitiile KPI trebuie aprobate si stabile
- lineage-ul pana la raport sau model este obligatoriu
- row-level security si controlul accesului sunt critice
- exista rapoarte aproape in timp real pentru fraude sau operatiuni si rapoarte batch pentru finance sau risk

### Relatia BI - ML

Intr-o banca matura:

- BI consuma si rezultate de scoring
- ML consuma date curate si feature-uri din straturile `silver` si `gold`
- dashboard-urile urmaresc nu doar business KPIs, ci si performanta modelelor

## 15. Livrabilele asteptate de la un Senior AI/ML Engineer

- documentul de cerere catre IT
- blueprint-ul de observabilitate a infrastructurii existente
- module Terraform pentru zona noua
- design-ul agentilor si al guardrails-urilor
- pipeline-ul ETL pilot
- pipeline-ul ML pilot
- strategia de retraining
- planul de rollout `dev -> test -> prod`
- dashboard-urile operationale minime

## 16. Criterii de acceptanta

- nu interferam cu infrastructura existenta inainte de etapa de discovery
- accesul este minim, justificat si auditabil
- exista medii separate si gates pentru productie
- ETL-ul si ML-ul au teste, observabilitate si runbooks
- agentii AI sunt limitati de politici clare
- exista un plan explicit pentru reantrenare si promovare de model
- BI-ul are surse curate, definire comuna de KPI si lineage

## 17. Referinte oficiale

- Terraform data sources: <https://developer.hashicorp.com/terraform/language/data-sources>
- Terraform import: <https://developer.hashicorp.com/terraform/language/import>
- Terraform tests: <https://developer.hashicorp.com/terraform/language/tests>
- Azure Resource Graph overview: <https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview>
- Azure resource changes: <https://learn.microsoft.com/en-us/azure/governance/resource-graph/changes/get-resource-changes>
- Azure Monitor Activity Log: <https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log>
- Azure Policy overview: <https://learn.microsoft.com/en-us/azure/governance/policy/overview>
- Azure resource locks: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources>
- Azure Machine Learning pipelines: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-ml-pipelines?view=azureml-api-2>
- Azure Machine Learning environments v2: <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-manage-environments-v2?view=azureml-api-2>
- Azure Machine Learning model monitoring: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-model-monitoring?view=azureml-api-2>
