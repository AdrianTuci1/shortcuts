# Paradigme de Invatare si Familii de Modele

## 1. Scop

Acest document ordoneaza paradigmele principale din ML si familiile de modele asociate lor. Nu orice problema are nevoie de deep learning, si nu orice deep learning inseamna acelasi lucru.

## 2. Paradigme de invatare

| Paradigma | Ideea centrala | Exemple de task-uri | Familii de modele |
|---|---|---|---|
| `Supervised learning` | invatare din perechi input-target | clasificare, regresie, ranking | linear models, trees, boosting, neural nets |
| `Unsupervised learning` | cautare de structura fara etichete | clustering, reduction, anomaly detection | k-means, DBSCAN, PCA, autoencoders |
| `Semi-supervised learning` | combinare de date etichetate si neetichetate | vision, NLP, medical imaging | pseudo-labeling, consistency training |
| `Self-supervised learning` | invatare din task-uri fabricate din date | pretraining pentru text, audio, imagini | Transformers, contrastive models, masked modeling |
| `Reinforcement learning` | invatare din reward secvential | control, recommendation loops, alignment | policy gradients, Q-learning, actor-critic |
| `Bandits` | balans explorare-exploatare pe termen scurt | recomandare, online experiments | epsilon-greedy, UCB, Thompson sampling |
| `Online learning` | actualizare continua pe flux | scoring in medii volatile | perceptron online, FTRL, adaptive trees |
| `Continual learning` | invatare treptata fara uitare catastrofica | sisteme care evolueaza in timp | replay, regularization-based methods |
| `Transfer learning` | re-folosire de reprezentari preantrenate | aproape toate domeniile moderne | fine-tuning, adapters, LoRA |
| `Meta-learning` | invatare rapida a unor task-uri noi | few-shot adaptation | MAML, metric learning |
| `Multitask learning` | mai multe obiective intr-un model comun | sisteme multi-head | shared encoders, task heads |
| `Federated learning` | training distribuit fara centralizarea datelor brute | mobile, healthcare, finance | FedAvg si variantele sale |
| `Causal learning` | accent pe interventie si efect cauzal | policy, risk, experimentation | DAGs, uplift, structural models |
| `Probabilistic learning` | modelare explicita a incertitudinii | forecasting, risk, simulation | Bayesian models, Gaussian Processes |
| `Generative learning` | invatarea distributiei datelor | text, imagine, audio, synthetic data | autoregressive, diffusion, VAEs, GANs |

## 3. Familii mari de modele

### Modele liniare

Descriere scurta:

- simple, interpretabile si adesea baseline-ul corect
- foarte bune pentru probleme tabulare bine formulate

Exemple:

- linear regression
- logistic regression
- ridge, lasso, elastic net

### Arbori si ensemble methods

Descriere scurta:

- foarte puternice pe date tabulare
- rezista bine la feature engineering incomplet

Exemple:

- decision trees
- random forest
- XGBoost
- LightGBM
- CatBoost

### Kernel methods

Descriere scurta:

- utile cand marginile si distantele conteaza
- mai putin scalabile la volume foarte mari

Exemple:

- SVM
- kernel ridge
- gaussian processes

### Modele bazate pe distante si similitudine

Descriere scurta:

- utile pentru retrieval, matching si prototipare rapida

Exemple:

- k-NN
- metric learning
- nearest neighbor retrieval

### Retele neuronale clasice

Descriere scurta:

- bune pentru functii foarte non-liniare si date complexe
- necesita mai multa atentie la regularizare si infrastructura

Exemple:

- MLP
- CNN
- RNN, LSTM, GRU

### Transformers si foundation models

Descriere scurta:

- dominante in NLP si din ce in ce mai relevante in vision, audio si multimodal
- excelente pentru pretraining, transfer si tool use

Exemple:

- encoder-only
- decoder-only
- encoder-decoder
- vision transformers
- multi-modal transformers

### Graph neural networks

Descriere scurta:

- modeleaza relatiile explicite dintre entitati
- utile in frauda, recomandare, knowledge graphs

### Diffusion, GAN, VAE si alte generative models

Descriere scurta:

- folosite pentru generare, compresie, restaurare, simulare si augmentare

### Energy-based si probabilistic deep models

Descriere scurta:

- mai putin mainstream in productie clasica, dar valoroase in cercetare si in modelarea incertitudinii

## 4. Cum alegi paradigma corecta

```mermaid
flowchart TD
    A["Ai label clar?"] -->|Da| B["Supervised"]
    A -->|Nu| C["Unsupervised sau self-supervised"]
    B --> D["Ai date multe si complexe?"]
    D -->|Nu| E["Modele tabulare clasice"]
    D -->|Da| F["Neural nets sau Transformers"]
    C --> G["Vrei reprezentari?"]
    G -->|Da| H["Self-supervised / contrastive / masked modeling"]
    G -->|Nu| I["Clustering / reduction / anomaly methods"]
```

## 5. Cand alegi modele clasice vs foundation models

### Modele clasice

Le preferi cand:

- datele sunt tabulare si curate
- explicabilitatea conteaza mult
- volumul este moderat
- costul si latenta trebuie sa fie mici

### Foundation models

Le preferi cand:

- datele sunt text, imagine, audio sau multimodale
- ai nevoie de transfer learning
- task-ul este greu de specificat manual prin features
- vrei flexibilitate mare pe multe task-uri

## 6. Pattern-uri moderne importante

| Pattern | Descriere scurta |
|---|---|
| `Pretrain -> fine-tune` | model mare invata reprezentari generale, apoi se specializeaza |
| `Pretrain -> prompt -> retrieve -> tool use` | modelul combina context recuperat si actiuni externe |
| `Teacher -> student distillation` | model mare antreneaza indirect un model mai mic |
| `Frozen backbone + adapters` | nucleul modelului ramane aproape fix, adaptarea este ieftina |
| `Hybrid symbolic + neural` | reguli, baze de cunostinte sau tool-uri combinate cu modele invatate |
| `World model + planner + executor` | pattern relevant in agenti si sisteme interactive |

## 7. Ce trebuie evitat

- alegerea modelului doar pentru ca este la moda
- ignorarea baseline-urilor simple
- folosirea LLM-ului pentru task-uri care sunt clar mai ieftine cu reguli sau retrieval
- confundarea benchmark-ului academic cu utilitatea operationala
- alegerea unei paradigme fara a intelege ce semnal exista efectiv in date
