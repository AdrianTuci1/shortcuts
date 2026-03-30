# Kubernetes: Deployment si Gestionare la Nivel Inalt

## 1. Imaginea mare

Kubernetes este o platforma de orchestrare pentru containere care gestioneaza:

- scheduling-ul workload-urilor pe noduri
- scalarea automata sau controlata
- networking-ul dintre servicii
- rezilienta si restart-ul aplicatiilor
- configuratia si secretele
- rollout-ul si rollback-ul versiunilor

Modelul mental corect este:

- containerul ruleaza procesul
- Pod-ul este unitatea minima de rulare
- Deployment-ul gestioneaza replici si rollout
- Service-ul expune logic Pod-urile
- Ingress-ul sau Gateway-ul gestioneaza traficul extern
- ConfigMap si Secret separa configuratia de imagine
- Namespace-ul separa logic mediile sau echipele

## 2. Componentele principale

| Componenta | Rol |
|---|---|
| `kube-apiserver` | Punctul central de control; toate operatiile trec prin API |
| `etcd` | Stocarea starii clusterului |
| `scheduler` | Decide pe ce nod ruleaza fiecare Pod |
| `controller-manager` | Corecteaza diferenta dintre starea dorita si starea reala |
| `kubelet` | Agent pe fiecare nod, porneste si monitorizeaza Pod-uri |
| `kube-proxy` | Ajuta la networking si routing intern |
| `Container Runtime` | Ruleaza containerele efectiv |

## 3. Obiecte esentiale

| Resursa | Cand o folosesti | Observatii |
|---|---|---|
| `Pod` | Proces sau grup de procese strans cuplate | Evita sa gestionezi Pod-uri direct in productie |
| `Deployment` | Aplicatii stateless | Cel mai uzual pentru web APIs si workers |
| `StatefulSet` | Baze de date, cozi, sisteme cu identitate stabila | Ofera nume stabile si storage persistent |
| `DaemonSet` | Agent pe fiecare nod | Log collectors, monitoring agents, security agents |
| `Job` | Task finit | Batch sau migrare one-shot |
| `CronJob` | Task programat | Similar cu cron, dar in cluster |
| `Service` | Descoperire si expunere interna | ClusterIP, NodePort, LoadBalancer |
| `Ingress` | Expunere HTTP/HTTPS | Ruleaza de obicei cu un Ingress Controller |
| `ConfigMap` | Configuratie non-sensibila | Flags, endpoint-uri, configurari |
| `Secret` | Date sensibile | Chei, token-uri, parole, certificate |
| `PersistentVolumeClaim` | Stocare persistenta | Aplicatii stateful sau batch cu date durabile |

## 4. Flux standard de deployment

```mermaid
flowchart LR
    A["Cod sursa"] --> B["Build imagine Docker"]
    B --> C["Push in registry"]
    C --> D["Actualizare chart Helm sau manifest"]
    D --> E["CI/CD pipeline"]
    E --> F["kubectl / Helm apply"]
    F --> G["Deployment creeaza ReplicaSet"]
    G --> H["Pod-uri noi"]
    H --> I["Readiness probe OK"]
    I --> J["Service trimite trafic"]
    J --> K["Monitorizare si alerte"]
```

### Pasii operationali

1. Aplicatia este impachetata intr-o imagine de container.
2. Imaginea este urcata intr-un registry precum ACR, ECR, GCR sau Docker Hub.
3. Manifestele Kubernetes descriu starea dorita.
4. Un pipeline CI/CD aplica manifestele in cluster.
5. Controller-ele creeaza resursele necesare si mentin starea.
6. Readiness probes decid cand Pod-ul poate primi trafic.
7. Observabilitatea confirma sanatatea rollout-ului.

## 5. Strategii de deployment

| Strategie | Cum functioneaza | Avantaj | Risc |
|---|---|---|---|
| `RollingUpdate` | Inlocuieste treptat Pod-uri vechi cu noi | Standard, fara downtime vizibil | Daca noua versiune are bug logic, impactul poate creste gradual |
| `Recreate` | Opreste vechea versiune, apoi porneste noua versiune | Simplu | Poate produce downtime |
| `Blue-Green` | Doua versiuni complete, traficul se muta dintr-una in alta | Rollback rapid | Cost mai mare |
| `Canary` | O mica parte din trafic merge initial spre noua versiune | Reduce riscul | Necesita routing si observabilitate mai bune |

### Cand alegi ce

- `RollingUpdate` pentru majoritatea aplicatiilor web.
- `Blue-Green` pentru sisteme sensibile la rollback rapid.
- `Canary` cand ai trafic mare si vrei validare progresiva.
- `Recreate` doar daca aplicatia nu suporta coexistenta versiunilor.

## 6. Configurare corecta a aplicatiei

### Probe-uri

| Probe | Ce verifica | Efect |
|---|---|---|
| `livenessProbe` | Procesul mai este viu | Kubernetes poate restarta containerul |
| `readinessProbe` | Aplicatia poate servi trafic | Pod-ul este scos sau introdus in load balancing |
| `startupProbe` | Aplicatii cu timp mare de pornire | Evita restart-uri premature la startup |

### Requests si limits

- `requests` spun scheduler-ului de cate resurse are nevoie minim workload-ul.
- `limits` impun plafonul maxim.
- Daca `requests` sunt prea mici, apare contension si performanta imprevizibila.
- Daca `limits` sunt prea agresive, containerul poate fi terminat sau throttled.

### Configuratie si secrete

- foloseste `ConfigMap` pentru valori ce se pot schimba fara rebuild
- foloseste `Secret` pentru parole, token-uri, certificate
- evita hardcodarea configurarilor in imagine
- gestioneaza secret management extern daca ai cerinte stricte: External Secrets, Vault, cloud key management

## 7. Networking la nivel inalt

```mermaid
flowchart TD
    U["Utilizator"] --> LB["Load Balancer"]
    LB --> ING["Ingress Controller / Gateway"]
    ING --> SVC["Service"]
    SVC --> POD1["Pod 1"]
    SVC --> POD2["Pod 2"]
    POD1 --> DB["Baza de date / serviciu extern"]
    POD2 --> DB
```

Elemente cheie:

- `Service` ofera un endpoint stabil pentru un set de Pod-uri.
- `Ingress` defineste reguli HTTP/HTTPS.
- `NetworkPolicy` limiteaza cine poate comunica cu cine.
- DNS intern permite apeluri intre servicii pe baza numelui.

## 8. Securitate si masuri de control

### Masuri minime obligatorii

- ruleaza containere non-root unde este posibil
- defineste `securityContext`
- foloseste imagini mici si scanate
- roteste secretele
- separa mediile cu `Namespace`
- aplica `RBAC` minim necesar
- limiteaza comunicarea prin `NetworkPolicy`
- foloseste admission policies sau policy engines

### Zone sensibile

| Zona | Ce verifici |
|---|---|
| Imagini | Provenienta, vulnerabilitati, tag-uri imutabile |
| Acces API | RBAC, service accounts, token-uri |
| Secrets | Criptare at-rest, acces minim, rotatie |
| Noduri | Patch-uri, hardening, izolare runtime |
| Pipeline | Semnare artefacte, control pe deployment |

## 9. Scalare

| Tip scalare | Descriere | Cand o folosesti |
|---|---|---|
| `Horizontal Pod Autoscaler` | Mareste sau micsoreaza numarul de Pod-uri | Aplicatii stateless bazate pe CPU, memorie sau metrici custom |
| `Vertical Pod Autoscaler` | Ajusteaza resursele Pod-urilor | Cand sizing-ul initial este greu de estimat |
| `Cluster Autoscaler` | Adauga sau elimina noduri | Cand clusterul trebuie sa raspunda la variatii de capacitate |

### Regula practica

- scalezi orizontal daca aplicatia suporta replicare
- scalezi vertical daca procesul are nevoie de resurse mai mari si nu se scaleaza usor
- autoscaling fara metrici bune produce oscilatii

## 10. Observabilitate

Trei piloni:

- logs: ce s-a intamplat
- metrics: cat de bine merge sistemul
- traces: cum a traversat cererea serviciile

### Ce urmaresti in productie

| Categorie | Metrici utile |
|---|---|
| Aplicatie | latency, throughput, error rate |
| Pod | restart count, OOMKilled, readiness failures |
| Nod | CPU, memorie, disk pressure, network saturation |
| Deployment | rollout status, unavailable replicas |
| Business | request-uri valide, conversii, job-uri reusite |

## 11. Operare zilnica

### Checklist de deployment

1. Imagine semnata sau validata.
2. Tag explicit, nu `latest`.
3. Probe-uri definite corect.
4. Requests si limits validate.
5. ConfigMap si Secret separate.
6. Namespace si RBAC corecte.
7. Rollout monitorizat.
8. Alarme active pentru error rate si latency.

### Checklist de incident

```mermaid
flowchart TD
    A["Alerta"] --> B["Identificare impact"]
    B --> C["Verifica deployment recent"]
    C --> D["Probe, logs, metrics, events"]
    D --> E{"Este regresie de versiune?"}
    E -- Da --> F["Rollback"]
    E -- Nu --> G["Scale / reconfigurare / fixare dependenta"]
    F --> H["Monitorizeaza stabilizarea"]
    G --> H
    H --> I["RCA si actiuni preventive"]
```

### Cauze frecvente de probleme

- configuratie gresita in Secret sau ConfigMap
- resurse insuficiente
- probe prea stricte
- dependenta externa indisponibila
- migrari de schema incompatibile
- trafic neanticipat
- lipsa affinity sau anti-affinity in clustere mari

## 12. GitOps si administrare moderna

GitOps inseamna ca starea dorita a clusterului este descrisa in Git, iar un controller sincronizeaza clusterul.

Avantaje:

- audit clar
- rollback mai predictibil
- separare mai buna intre build si deployment
- reconciliere automata

Instrumente frecvente:

- Argo CD
- Flux CD
- Helm
- Kustomize

## 13. Diferenta intre Helm, Kustomize si manifest simplu

| Instrument | Cand este bun | Limitari |
|---|---|---|
| Manifest YAML simplu | Configuratii mici sau invatare | Devine greu de reutilizat |
| Helm | Parametrizare si packaging | Templating-ul poate deveni greu de inteles |
| Kustomize | Overlay-uri simple intre medii | Mai slab pentru logica parametrica complexa |

## 14. Shortcuts mentale utile

- Pod = proces ambalat pentru cluster
- Deployment = manager de versiuni si replici pentru Pod-uri
- Service = nume stabil si load balancing intern
- Ingress = usa HTTP spre cluster
- Namespace = perimetru logic
- Probe = contract de sanatate
- Requests/Limits = contract de resurse
- HPA = raspuns la cerere
- GitOps = sursa de adevar in Git

## 15. Ce trebuie sa stii bine ca senior

- cum se face un rollout sigur
- cum identifici rapid daca problema este in aplicatie, infrastructura sau networking
- cum separi responsabilitatea intre cluster platform team si echipe de produs
- cum securizezi secretele, accesul si imaginile
- cum definesti metrici care reflecta sanatatea reala, nu doar uptime
- cum planifici costul si capacitatea clusterului
