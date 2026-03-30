# Workflow: Daft pe Ray si Kubernetes pentru Data Prep si Training de LLM-uri sau Modele de Difuzie

## 1. Context

Acest workflow descrie cum putem folosi:

- `Kubernetes` ca strat de orchestrare
- `KubeRay` ca runtime pentru clusterele Ray
- `Daft` ca motor principal pentru data preparation distribuit
- `Ray Train`, `PyTorch`, `Transformers`, `Accelerate`, `DeepSpeed` sau `Diffusers` pentru antrenare

Ideea centrala este sa tratam `Daft + Ray` ca stratul comun de pregatire a datelor, iar training-ul sa consume artefactele curate si shard-uite produse de acest strat.

Acest model este potrivit pentru:

- pretraining sau continued pretraining pentru LLM-uri
- SFT sau domain adaptation pentru LLM-uri
- fine-tuning pentru text-to-image
- DreamBooth sau LoRA pentru modele de difuzie
- pipeline-uri unde CPU ETL si GPU training trebuie sa fie separate, dar coordonate unitar

## 2. Obiectiv

Workflow-ul trebuie sa livreze un flux operational complet:

1. pornim sau atasam un cluster Ray pe Kubernetes
2. rulam job-uri Daft distribuite pentru ingestie, curatare, filtrare si shard-uire
3. persistam seturile pregatite in object storage
4. lansam job-ul de training pe acelasi cluster sau pe un cluster GPU separat
5. salvam checkpoints, metrici si artefacte de evaluare
6. validam daca modelul este gata pentru serving sau pentru o iteratie noua

## 3. Recomandarea de arhitectura

Pentru demo rapid exista doua cai valide:

- `Daft quickstart Helm chart`, daca vrem doar sa testam Daft pe Kubernetes foarte repede
- `KubeRay + RayJob`, daca vrem un workflow realist pentru ETL si training distribuit

Pentru productie sau experimente serioase, recomandarea este:

- `KubeRay` pentru lifecycle-ul clusterului
- `RayJob` pentru ETL si training
- `Daft` pentru pregatirea datelor
- `object storage` pentru inputuri, shards, checkpoints si metrici

## 4. Inputuri asteptate

| Input | Descriere | Exemplu |
|---|---|---|
| `cluster_mode` | topologia dorita | `single-heterogeneous` sau `split-etl-train` |
| `container_image` | imaginea comuna pentru job-uri | `registry.local/ml/daft-ray-train:2026-03` |
| `storage_uri` | bucket sau container pentru date | `s3://ml-platform` |
| `raw_dataset_uri` | date brute | `s3://ml-platform/raw/corpus-v3/` |
| `prepared_dataset_uri` | output pentru dataset pregatit | `s3://ml-platform/prepared/llm/v3/` |
| `run_name` | nume de run | `llm-pretrain-7b-v3` |
| `task_family` | ramura workflow-ului | `llm` sau `diffusion` |
| `training_framework` | stilul de training | `ray-train`, `torchrun`, `accelerate`, `deepspeed` |
| `checkpoint_uri` | storage pentru checkpoint-uri | `s3://ml-platform/checkpoints/llm-pretrain-7b-v3/` |
| `eval_uri` | storage pentru rapoarte | `s3://ml-platform/evals/llm-pretrain-7b-v3/` |

## 5. Outputuri si livrabile

- manifest de cluster sau chart parametrizat pentru Ray pe Kubernetes
- script Daft pentru data preparation
- configuratie pentru job-ul de training
- dataset shard-uit si versionat
- checkpoints intermediare si finale
- metrici de training si evaluare
- un document operational cu costuri, limite si fallback-uri

## 6. Model operational recomandat

Exista doua variante bune.

### Varianta A: un singur cluster heterogen

Avantaje:

- mai simplu de operat
- acelasi Ray cluster pentru ETL si training
- bun pentru echipe mici sau prototipuri

Riscuri:

- GPU-urile pot sta idle in timp ce Daft pregateste datele
- autoscaling-ul este mai greu de calibrat
- mai multe sanse sa amestecam job-uri CPU-bound si GPU-bound

### Varianta B: doua clustere separate, recomandata

1. `RayCluster ETL`
   - workeri CPU, memorie mare, storage throughput bun
   - ruleaza `Daft` pentru ingestie, filtrare, packing si shard-uire
2. `RayCluster Training`
   - workeri GPU, retea buna intre noduri
   - ruleaza job-ul de training

Avantaje:

- cost mai bun
- clusterul GPU porneste doar dupa ce datasetul este gata
- separare clara intre data plane si training plane

Aceasta este recomandarea implicita a acestui workflow.

## 7. Arhitectura end-to-end

```mermaid
flowchart LR
    A["Raw data: text, imagini, metadata"] --> B["Kubernetes + KubeRay"]
    B --> C["RayCluster ETL"]
    C --> D["Job Daft pe Ray"]
    D --> E["Prepared data in object storage"]
    E --> F["RayCluster Training"]
    F --> G["Job LLM training"]
    E --> H["Job diffusion training"]
    G --> I["Checkpoints + metrics"]
    H --> I
    I --> J["Evaluation + model registry decision"]
```

## 8. Componentele cheie

| Componenta | Rol |
|---|---|
| `Kubernetes` | scheduling, izolare, secrets, autoscaling la nivel de nod |
| `KubeRay` | gestioneaza `RayCluster`, `RayJob`, `RayService` |
| `Ray head` | control plane pentru job-uri si scheduler Ray |
| `Ray workers` | executa task-uri Daft si procesele de training |
| `Daft` | citire, filtrare, transformare, repartitionare si export de dataset |
| `Object storage` | sursa de adevar pentru inputuri si artefacte |
| `Ray Train` sau `torchrun/accelerate` | antrenare distribuita |
| `MLflow/W&B/Prometheus` | tracking si observabilitate |

## 9. Pasi operationali

1. construiesti si publici imaginea comuna de executie
2. provisionezi secrets, accesul la object storage si configuratia clusterului
3. pornesti clusterul ETL sau submiti `RayJob`-ul pentru Daft
4. rulezi pipeline-ul Daft si materializezi datasetul pregatit
5. validezi schema, split-urile, shard-urile si dimensiunea finala
6. pornesti clusterul de training sau submiti job-ul GPU
7. rulezi training-ul pentru `llm` sau `diffusion`
8. salvezi checkpoint-uri, rulezi evaluarea si iei decizia de release

## 10. Container image comuna

Construieste o imagine testata si pin-uita. In practica, ea trebuie sa includa:

- `daft[ray]`
- `ray[data,train]`
- `pyarrow`, `fsspec` si clientii de storage folositi
- `torch`
- `transformers`, `tokenizers`, `datasets` pentru LLM
- `diffusers`, `accelerate`, `safetensors`, `xformers` daca ai workflow de difuzie
- optional `deepspeed` pentru LLM-uri mari

Regula importanta:

- versiunea de `Daft`, `Ray`, `Python` si librariile CUDA trebuie testate impreuna
- nu lasa `runtime_env` sa instaleze jumatate din stack la fiecare job in productie

`runtime_env` este bun pentru dependente mici sau override-uri, nu pentru intreaga platforma.

## 11. Manifest minimal pentru clusterul ETL

Exemplul de mai jos este doar un schelet conceptual, nu un manifest complet gata de productie.

```yaml
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: daft-etl-cluster
spec:
  rayVersion: "2.54.1"
  headGroupSpec:
    serviceType: ClusterIP
    rayStartParams:
      dashboard-host: "0.0.0.0"
    template:
      spec:
        containers:
          - name: ray-head
            image: registry.local/ml/daft-ray-train:2026-03
            resources:
              requests:
                cpu: "4"
                memory: "16Gi"
              limits:
                cpu: "4"
                memory: "16Gi"
  workerGroupSpecs:
    - groupName: etl-cpu
      replicas: 4
      minReplicas: 2
      maxReplicas: 16
      rayStartParams: {}
      template:
        spec:
          containers:
            - name: ray-worker
              image: registry.local/ml/daft-ray-train:2026-03
              resources:
                requests:
                  cpu: "16"
                  memory: "64Gi"
                limits:
                  cpu: "16"
                  memory: "64Gi"
```

Pentru clusterul de training, schimbi worker group-ul cu noduri GPU si requests/limits care reflecta topologia reala:

- `1 GPU / worker` pentru DDP simplu
- `8 GPU / node` pentru noduri dense
- memorie host suficienta pentru staging, cache si checkpointing

## 12. Job Daft pentru pregatirea datelor

In interiorul unui `RayJob`, codul Daft trebuie sa ruleze din cluster, nu din laptopul operatorului. Asta inseamna:

- job-ul vede direct object storage-ul
- scaling-ul este decis de Ray
- nu depinzi de reteaua locala a clientului

Exemplu minimal:

```python
import daft


def main():
    daft.set_runner_ray()

    raw = daft.read_parquet("s3://ml-platform/raw/corpus-v3/*.parquet")

    curated = (
        raw
        .where(raw["lang"] == "en")
        .where(raw["quality_score"] >= 0.8)
        .select("doc_id", "text", "source", "timestamp")
        .repartition(2048)
    )

    curated.write_parquet("s3://ml-platform/prepared/llm/v3/documents/")


if __name__ == "__main__":
    main()
```

Pentru LLM-uri, Daft trebuie sa produca in general:

- text curat
- deduplicare
- metadate de sampling
- shard-uri reproductibile
- eventual packing manifest sau token stats

Pentru difuzie, Daft trebuie sa produca in general:

- perechi `image_uri` + `caption`
- filtre de rezolutie, NSFW, corrupt files, duplicate
- split-uri train/validation
- manifest usor de consumat de `WebDataset`, `datasets` sau loader custom

## 13. Exemplu de RayJob pentru etapa Daft

```yaml
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: daft-prepare-llm-v3
spec:
  entrypoint: python jobs/prepare_llm_dataset.py
  shutdownAfterJobFinishes: false
  runtimeEnvYAML: |
    env_vars:
      STORAGE_URI: s3://ml-platform
  rayClusterSpec:
    rayVersion: "2.54.1"
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
      template:
        spec:
          containers:
            - name: ray-head
              image: registry.local/ml/daft-ray-train:2026-03
    workerGroupSpecs:
      - groupName: etl-cpu
        replicas: 4
        minReplicas: 2
        maxReplicas: 16
        template:
          spec:
            containers:
              - name: ray-worker
                image: registry.local/ml/daft-ray-train:2026-03
```

Observatie:

- daca vrei cluster efemer per job, `RayJob` este foarte bun
- daca vrei mai multe job-uri consecutive pe acelasi cluster, creezi `RayCluster` separat si trimiti job-urile catre el

## 14. Cum legam Daft de training-ul pentru LLM

### Etapa de data prep

`Daft` pregateste:

- documente curate
- sampling weights pe surse
- sharding stabil
- date pentru tokenizer training sau tokenizare ulterioara

### Etapa de tokenizare

Ai doua variante:

1. tokenizare in pipeline-ul Daft
2. tokenizare in job separat, dupa ce Daft a produs corpusul curat

In practica, recomandarea este:

- `Daft` pentru curation, filtering si partitioning
- job separat pentru tokenizare si packing, mai ales daca folosesti un tokenizer HF deja stabilit

### Etapa de training

Pentru LLM-uri poti folosi:

- `Ray Train + TorchTrainer` pentru o bucla proprie de training in PyTorch
- `Ray Train` cu integrare Hugging Face pentru fine-tuning
- `accelerate` sau `deepspeed` lansate printr-un `RayJob` daca ai deja scripturi consacrate

Recomandare practica:

- modele mici si medii: `Ray Train + PyTorch DDP/FSDP`
- modele mari: `DeepSpeed ZeRO-2/3` sau `FSDP2`, in functie de codul existent si constrangerile de memorie

### Skeleton pentru un launcher Ray Train

```python
from ray.train import CheckpointConfig, RunConfig, ScalingConfig
from ray.train.torch import TorchTrainer


def train_loop_per_worker(config):
    # In bucla reala se incarca tokenizer, modelul, optimizer-ul,
    # dataloader-ele si se raporteaza metrici/checkpoints prin ray.train.report().
    pass


trainer = TorchTrainer(
    train_loop_per_worker=train_loop_per_worker,
    scaling_config=ScalingConfig(
        num_workers=8,
        use_gpu=True,
        resources_per_worker={"CPU": 8, "GPU": 1},
    ),
    run_config=RunConfig(
        storage_path="s3://ml-platform/checkpoints/llm-pretrain-7b-v3/",
        checkpoint_config=CheckpointConfig(num_to_keep=2),
        name="llm-pretrain-7b-v3",
    ),
)

result = trainer.fit()
print(result.metrics)
```

## 15. Cum legam Daft de training-ul pentru difuzie

### Etapa de data prep

`Daft` este foarte bun pentru:

- scanarea imaginilor si a metadata-ului
- filtrare dupa rezolutie, format, licenta sau scoruri automate
- deduplicare dupa hash sau perceptual hash
- generarea manifestelor `image_uri`, `caption`, `split`, `weight`

### Artefact recomandat

Pentru diffusion training, outputul Daft ar trebui sa fie unul din:

- `Parquet manifest` cu URI-uri catre imagini
- `WebDataset` shards
- folder de sample-uri plus metadata tabelara

### Etapa de training

Pentru difuzie poti folosi:

- scripturi oficiale `Diffusers` pentru `text-to-image`
- `DreamBooth`
- `LoRA` pentru cost si iteratie rapida

Cel mai simplu model operational este:

1. Daft produce manifestele si split-urile
2. un job GPU ruleaza scriptul `Diffusers`
3. scriptul citeste manifestele si salveaza checkpoint-urile in object storage

Pentru fine-tuning rapid, `LoRA` este de obicei cea mai eficienta varianta operationala.

## 16. Ce ruleaza pe CPU si ce ruleaza pe GPU

Separarea corecta ajuta mult.

### Pe clusterul CPU

- ingestie
- validare schema
- deduplicare
- filtrare
- sampling
- repartitionare
- creare de shards si manifeste

### Pe clusterul GPU

- forward/backward
- all-reduce, FSDP sau ZeRO
- validare online pe mini-seturi
- checkpoint save si eventual sample generation pentru difuzie

Nu este ideal sa tii GPU-urile pornite in timp ce inca faci heavy ETL.

## 17. Observabilitate minima obligatorie

Workflow-ul ar trebui sa publice:

- logs din `kubectl logs`, dashboard Ray si aplicatie
- metrici per epoca sau per N steps
- throughput: exemple/secunda sau tokeni/secunda
- GPU utilization
- timpul pentru Daft ETL
- dimensiunea finala a datasetului pregatit
- numarul de fisiere corupte, duplicate sau eliminate

## 18. Guardrails si riscuri

- nu citi datasetul brut direct din job-ul de training daca mai are nevoie de curation
- nu amesteca imaginea de ETL cu imaginea de training fara versionare stricta
- nu lasa checkpoint-urile doar pe disk local din Pod
- nu porni multi-node training fara a valida ca reteaua si NCCL sunt configurate corect
- nu presupune ca aceeasi schema de shards merge la fel de bine pentru LLM si difuzie
- nu lasa `runtime_env` sa rezolve complet dependente mari la fiecare lansare

Riscuri frecvente:

- object store lent sau instabil
- OOM pe head node pentru job-uri de control prea mari
- dataset skew intre partition-uri
- GPU starvation cauzat de preprocessing insuficient
- checkpoint-uri prea dese sau prea rare

## 19. Strategie de testare

### Smoke test platforma

1. porneste un `RayCluster` mic
2. ruleaza un job Daft pe cateva fisiere
3. valideaza ca outputul apare in object storage
4. ruleaza un training job cu un dataset foarte mic

### Test pentru LLM

- 1k pana la 10k exemple
- 100 pana la 500 steps
- verifica loss descrescator
- verifica resume din checkpoint
- verifica exportul modelului si tokenizer-ului

### Test pentru difuzie

- dataset mic, curat
- checkpointing intermediar
- genereaza 4 pana la 8 imagini fixe la fiecare evaluare
- compara consistenta sample-urilor si stabilitatea training-ului

### Test de rezilienta

- simuleaza restart de worker
- reia din checkpoint
- valideaza ca datele nu trebuie regenerate daca sunt deja in storage

## 20. Criterii de acceptanta

Workflow-ul este acceptat daca:

1. job-ul Daft ruleaza distribuit pe Ray in Kubernetes
2. datasetul pregatit este versionat si reproductibil
3. job-ul de training porneste din artefactele produse de Daft
4. checkpoint-urile si metricile sunt persistate in afara clusterului
5. pipeline-ul poate fi rerulat fara sa corupa run-urile anterioare

## 21. Scurta recomandare practica

Daca ar trebui sa aleg o varianta implicita pentru o echipa care vrea rezultate bune fara prea multa complexitate, as alege asa:

1. `KubeRay` pentru orchestration
2. `RayJob` separat pentru `Daft ETL`
3. `object storage` ca interfata intre ETL si training
4. `RayJob` separat pentru training
5. `LoRA` pentru primele experimente pe difuzie
6. `FSDP` sau `DeepSpeed` doar dupa ce varianta simpla este stabila

## 22. Referinte oficiale

- Daft: Running on Kubernetes
  https://docs.daft.ai/en/stable/distributed/kubernetes/
- Daft: Running on Ray
  https://docs.daft.ai/en/stable/distributed/ray/
- Daft: Architecture
  https://docs.daft.ai/en/stable/architecture/
- Ray on Kubernetes
  https://docs.ray.io/en/latest/cluster/kubernetes/index.html
- RayJob Quickstart
  https://docs.ray.io/en/latest/cluster/kubernetes/getting-started/rayjob-quick-start.html
- Ray Train
  https://docs.ray.io/en/latest/train/train.html
- Ray Data loading and preprocessing
  https://docs.ray.io/en/latest/train/user-guides/data-loading-preprocessing.html
- PyTorch FSDP2 tutorial
  https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html
- Hugging Face Accelerate with DeepSpeed
  https://huggingface.co/docs/accelerate/main/en/usage_guides/deepspeed
- Hugging Face Diffusers text-to-image training
  https://huggingface.co/docs/diffusers/main/training/text2image
