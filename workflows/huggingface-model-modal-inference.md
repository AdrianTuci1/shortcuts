# Workflow: Descarcare Model din Hugging Face si Testare Inference in Modal

## 1. Context

Acest workflow este destinat unui agent AI care trebuie sa preia un model din Hugging Face Hub, sa il stocheze persistent in Modal si sa verifice ca poate rula inferenta intr-un mod reproductibil.

Este potrivit pentru:

- prototipuri rapide de inference
- validare tehnica pentru un model nou
- pregatirea unui endpoint de test sau staging
- compararea a doua versiuni de model pe acelasi runtime

## 2. Obiectiv

Agentul trebuie sa livreze un flux complet:

1. identifica modelul si dependentele lui
2. valideaza accesul si licenta
3. descarca weights in storage persistent pe Modal
4. construieste un runtime de inference
5. ruleaza smoke tests si un test minim de regresie
6. documenteaza pasii de rulare si limitele cunoscute

## 3. Inputuri asteptate

| Input | Descriere | Exemplu |
|---|---|---|
| `model_id` | ID-ul modelului din Hugging Face | `distilbert/distilgpt2` |
| `task_type` | Tipul de inference | `text-generation`, `embeddings`, `classification` |
| `modal_app_name` | Numele aplicatiei Modal | `hf-inference-demo` |
| `modal_volume_name` | Volumul persistent pentru model sau cache | `hf-model-store` |
| `hf_secret_name` | Secretul Modal care contine token-ul Hugging Face | `huggingface-secret` |
| `revision` | Commit, tag sau branch pentru reproducibilitate | `main` sau un SHA |
| `gpu_profile` | GPU-ul cerut de inferenta, daca este cazul | `A10G`, `L4`, `H100` |
| `smoke_prompt` | Prompt sau payload minim pentru test | `Write one sentence about MLOps.` |
| `acceptance_rule` | Regula minima de acceptanta | `non-empty answer in < 15s` |

## 4. Outputuri asteptate

- un fisier sau modul de inference pentru Modal
- o functie separata pentru descarcarea modelului
- o strategie clara de persistare in `modal.Volume`
- un smoke test executabil
- o nota operationala cu limitari, cost si tipul de compute necesar

## 5. Arhitectura recomandata

```mermaid
flowchart LR
    A["Hugging Face Hub"] --> B["Functie Modal de download"]
    B --> C["Modal Volume"]
    C --> D["Container de inference"]
    D --> E["Smoke tests"]
    D --> F["Endpoint sau method call"]
    G["Modal Secret cu HF token"] --> B
    G --> D
```

## 6. Pasi operationali

### Pasul 1: Clarifica modelul si constrangerile

Agentul verifica:

- daca modelul este public sau gated
- ce librarie il incarca: `transformers`, `sentence-transformers`, `diffusers`, `vllm`
- daca exista restrictii de licenta
- ce dimensiune au weights si daca incap pe runtime-ul ales
- daca trebuie pin-uit un `revision` pentru reproductibilitate

Rezultat dorit:

- un set clar de presupuneri: memorie, tip de GPU, task, dependente

### Pasul 2: Provisioneaza resursele Modal

Agentul trebuie sa separe clar:

- `modal.Image` pentru dependente
- `modal.Volume` pentru weights sau cache
- `modal.Secret` pentru `HF_TOKEN`
- functia de download de functia sau clasa de inference

Recomandari:

- foloseste `modal.Volume` pentru weights persistente
- nu te baza pe filesystem-ul efemer al containerului
- tine numele volumului stabil pentru a evita descarcari repetate
- seteaza variabile de mediu pentru cache, de exemplu `HF_HOME`

### Pasul 3: Descarca modelul din Hugging Face

Agentul poate folosi una dintre cele doua abordari:

- `huggingface_hub.snapshot_download(...)` pentru control explicit din Python
- `hf download <repo>` daca fluxul este mai simplu din CLI

Recomandari:

- descarca in `/<mount>/models/<model_id>` sau o cale echivalenta
- pin-uieste `revision` in productie
- pentru modele gated, foloseste secretul Modal in loc de token hardcodat
- separa download-ul initial de calea de inference, ca sa nu faci re-download la fiecare pornire

### Pasul 4: Incarca modelul o singura data pe container

Pentru a reduce cold start-ul si latenta:

- initializeaza modelul la pornirea containerului
- foloseste un hook de lifecycle precum `@modal.enter` pentru a incarca tokenizer-ul si weights o singura data
- pastreaza calea de model stabila in volum

Aceasta separare este importanta mai ales pentru:

- LLM-uri
- modele de embedding
- pipelines de imagine

### Pasul 5: Expune inferenta

Agentul alege una dintre variante:

- functie simpla pentru batch sau test
- `@app.cls` cu `@modal.method()` pentru containere warm
- endpoint web daca workflow-ul vrea expunere HTTP

Interfata minima ar trebui sa normalizeze:

- inputul
- hiperparametrii impliciti
- outputul
- erorile usor de diagnosticat

### Pasul 6: Ruleaza testele minime

Setul minim recomandat:

1. test de download:
   - modelul exista pe volum
   - fisierele critice au fost descarcate
2. smoke test:
   - inferenta returneaza raspuns valid pentru un payload mic
3. test de regresie mica:
   - 3 pana la 5 exemple fixe
   - verifica forma raspunsului, nu doar ca "merge"
4. test negativ:
   - lipsa token pentru model gated
   - model inexistent
   - setari GPU insuficiente sau OOM controlat

### Pasul 7: Pregateste operationalizarea

Inainte de deploy complet, agentul noteaza:

- timpul de download initial
- timpul de load in memorie
- latenta medie pentru smoke test
- configuratia minima de compute
- unde apar costurile dominante: download, cold start, GPU idle, prompt length

## 7. Skeleton recomandat pentru implementare

```python
import modal
from pathlib import Path

app = modal.App("hf-inference-demo")
volume = modal.Volume.from_name("hf-model-store", create_if_missing=True)
MODEL_DIR = Path("/models")

image = (
    modal.Image.debian_slim(python_version="3.11")
    .pip_install(
        "huggingface_hub[hf_transfer]",
        "transformers",
        "torch",
        "accelerate",
    )
    .env(
        {
            "HF_HOME": str(MODEL_DIR / ".cache"),
            "HF_HUB_ENABLE_HF_TRANSFER": "1",
        }
    )
)

@app.function(
    image=image,
    volumes={str(MODEL_DIR): volume},
    secrets=[modal.Secret.from_name("huggingface-secret")],
    timeout=60 * 30,
)
def download_model(model_id: str, revision: str = "main"):
    from huggingface_hub import snapshot_download

    snapshot_download(
        repo_id=model_id,
        revision=revision,
        local_dir=MODEL_DIR / model_id,
    )

@app.cls(
    image=image,
    volumes={str(MODEL_DIR): volume},
    gpu="A10G",
)
class InferenceService:
    model_id: str = modal.parameter()

    @modal.enter()
    def load(self):
        from transformers import AutoModelForCausalLM, AutoTokenizer

        model_path = MODEL_DIR / self.model_id
        self.tokenizer = AutoTokenizer.from_pretrained(model_path)
        self.model = AutoModelForCausalLM.from_pretrained(model_path)

    @modal.method()
    def infer(self, prompt: str, max_new_tokens: int = 64) -> str:
        inputs = self.tokenizer(prompt, return_tensors="pt")
        outputs = self.model.generate(**inputs, max_new_tokens=max_new_tokens)
        return self.tokenizer.decode(outputs[0], skip_special_tokens=True)
```

Nota:

- exemplul este orientat pe `text-generation`
- pentru embeddings, clasificare sau imagini, loader-ul si runtime-ul trebuie adaptate

## 8. Guardrails pentru agent

- nu hardcoda `HF_TOKEN` in cod, scripturi sau notebook-uri
- nu descarca modelul la fiecare request
- nu livra in productie fara `revision` pin-uit
- nu presupune ca toate modelele Hugging Face merg cu aceeasi librarie
- nu ignora model card-ul, licenta si limitarile de utilizare
- nu amesteca testul functional cu testul de performanta

## 9. Strategie de testare

### Smoke test

Agentul ruleaza un exemplu minim si verifica:

- raspunsul nu este gol
- nu apar exceptii la load
- modelul este incarcat din volum, nu redescarcat

### Regression mini-suite

Agentul pregateste un fisier mic cu exemple fixe:

- prompt scurt
- prompt mai lung
- input invalid sau limita

Validarile pot fi:

- tipul raspunsului
- lungimea minima
- prezenta unui camp cheie
- prag minim de latenta

### Testare de performanta de baza

Minimul util pentru staging:

- cold start time
- load time
- inference latency pe 1, 5 si 10 request-uri
- consum de memorie aproximativ

## 10. Prompt recomandat pentru un agent AI

```text
Construieste un workflow complet pentru rularea modelului <model_id> din Hugging Face pe Modal.

Obiective:
- descarca modelul in storage persistent pe Modal
- separa clar pasul de download de pasul de inference
- foloseste secrete pentru autentificare
- expune un smoke test reproductibil
- documenteaza dependentele, compute-ul si limitarile

Constrangeri:
- nu hardcoda token-uri
- foloseste un volum persistent pentru weights
- pin-uieste revision pentru medii stabile
- daca modelul este gated, opreste-te cu o eroare explicita si cere secretul necesar

Livrabile:
- codul Modal
- instructiuni de rulare
- smoke test
- checklist de acceptanta
```

## 11. Criterii de acceptanta

- modelul este descarcat o singura data si ramas pe storage persistent
- inferenta ruleaza fara a redownload-a weights la fiecare executie
- exista cel putin un smoke test si un test negativ
- configuratia foloseste secrete, nu valori hardcodate
- documentatia mentioneaza explicit task-ul, modelul, revision-ul si compute-ul

## 12. Referinte oficiale

- Hugging Face Hub model download: <https://huggingface.co/docs/hub/models-downloading>
- Modal Volumes: <https://modal.com/docs/guide/volumes>
- Modal model weights: <https://modal.com/docs/guide/model-weights>
- Exemplu Modal pentru cache de model si inference: <https://modal.com/docs/examples/gpt_oss_inference>
