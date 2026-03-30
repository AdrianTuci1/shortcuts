# Peisajul Proceselor din Machine Learning

## 1. Scop

Acest document este o harta compacta a proceselor majore din machine learning. Nu incearca sa fie o enciclopedie exhaustiva pe fiecare tehnica, ci o taxonomie practica a lucrurilor pe care un inginer sau researcher trebuie sa le recunoasca rapid.

## 2. Procesul mare, end-to-end

```mermaid
flowchart LR
    A["Problem framing"] --> B["Data sourcing"]
    B --> C["Data validation"]
    C --> D["Representation and features"]
    D --> E["Training"]
    E --> F["Evaluation"]
    F --> G["Packaging and deployment"]
    G --> H["Monitoring"]
    H --> I["Feedback and retraining"]
```

## 3. Taxonomie rapida

| Proces | Descriere scurta | Cand apare |
|---|---|---|
| `Problem framing` | definirea obiectivului, target-ului, constrangerilor si metricei reale | la inceputul oricarui proiect |
| `Data sourcing` | identificarea surselor, contractelor de date si limitelor de acces | inainte de modelare |
| `Data ingestion` | aducerea datelor in pipeline-ul de lucru | batch, streaming sau hibrid |
| `Data cleaning` | corectarea tipurilor, null-urilor, duplicatelor si erorilor evidente | dupa ingestie |
| `Data validation` | verificarea schemelor, domeniilor si regulilor de business | inainte de feature-uri si training |
| `Labeling` | definirea sau colectarea etichetelor | in supervised learning |
| `Weak labeling` | etichete indirecte obtinute prin reguli sau heuristici | cand labeling-ul uman este scump |
| `Data augmentation` | cresterea artificiala a variatiei datelor | vision, audio, NLP, low-data regimes |
| `Balancing / reweighting` | tratarea dezechilibrelor de clasa | fraud, anomalii, medical, risc |
| `Feature engineering` | construirea de variabile utile din date brute | mai ales in ML tabular si forecasting |
| `Representation learning` | invatarea automata de embeddings sau alte reprezentari | deep learning, self-supervised, multimodal |
| `Dimensionality reduction` | reducerea spatiului de reprezentare | explorare, vizualizare, compresie |
| `Train / validation / test split` | separarea corecta a datelor pentru selectie si estimare finala | in aproape orice proiect |
| `Cross-validation` | estimare mai robusta a performantei | cand datele sunt putine |
| `Time-based validation` | split temporal fara leakage | forecasting, event modeling |
| `Baseline modeling` | model simplu care fixeaza pragul minim de utilitate | obligatoriu la inceput |
| `Supervised training` | invatarea din input plus eticheta | clasificare, regresie, ranking |
| `Unsupervised learning` | cautarea de structuri fara etichete explicite | clustering, embeddings, anomaly detection |
| `Semi-supervised learning` | combinarea unui set mic etichetat cu unul mare neetichetat | cand labeling-ul este scump |
| `Self-supervised learning` | invatare din sarcini construite din datele insesi | foundation models, speech, vision, NLP |
| `Transfer learning` | pornirea de la un model preantrenat | aproape standard in DL modern |
| `Fine-tuning` | adaptarea unui model preantrenat la un task nou | LLM-uri, vision, speech |
| `Parameter-efficient tuning` | adaptare cu un numar mic de parametri adaugati | LoRA, adapters, prefix tuning |
| `Few-shot / in-context learning` | rezolvarea task-ului prin prompt si exemple, fara training clasic | LLM inference workflows |
| `Reinforcement learning` | invatare din reward si interactiune secventiala | control, bandits, alignment, agents |
| `Bandit optimization` | selectie adaptiva de actiuni pe termen scurt | recomandare, experimente online |
| `Online learning` | actualizare continua pe flux de date | medii dinamice, streaming |
| `Continual learning` | invatare incrementala cu minimizarea uitarii | sisteme care evolueaza in timp |
| `Active learning` | modelul cere explicit exemple utile pentru etichetare | cand labeling-ul este scump |
| `Meta-learning` | invatare a modului de a invata mai rapid task-uri noi | research si few-shot adaptation |
| `Multitask learning` | un model serveste mai multe task-uri in paralel | cand task-urile impart semnal util |
| `Multi-modal learning` | combinarea textului, imaginii, audio sau tabelelor | sisteme moderne generative si retrieval |
| `Probabilistic modeling` | modelare explicita a incertitudinii si a distributiilor | risk, simulation, uncertainty-aware systems |
| `Causal modeling` | cautarea relatiilor cauzale, nu doar corelatii | policy, interventions, econometrics |
| `Graph learning` | modelare pe noduri si relatii | frauda, knowledge graphs, retele |
| `Generative modeling` | modelare a distributiei datelor pentru generare sau simulare | LLM, diffusion, VAEs, GANs |
| `Retrieval` | cautare de documente, exemple sau memorii relevante | search, RAG, agents |
| `RAG` | combinarea retrieval-ului cu generarea | enterprise knowledge, copilots, assistants |
| `Tool use / agentic execution` | modelul foloseste tool-uri, API-uri si planuri | sisteme AI moderne orientate pe actiuni |
| `Hyperparameter tuning` | cautare sistematica sau adaptiva in spatiul de configuratii | dupa stabilirea baseline-ului |
| `Ablation study` | eliminarea controlata a componentelor pentru a izola contributia lor | research si debugging serios |
| `Error analysis` | investigarea sistematica a esecurilor modelului | intre evaluare si retraining |
| `Calibration` | alinierea scorurilor cu probabilitatile reale | risk, triage, ranking, decision support |
| `Interpretability` | explicarea predictiilor sau a comportamentului global | banking, healthcare, audit |
| `Robustness testing` | evaluarea sub shift, zgomot sau atacuri | sisteme critice si productie |
| `Fairness assessment` | masurarea diferentelor intre grupuri | domenii reglementate |
| `Privacy-preserving learning` | antrenare cu protectii pentru date sensibile | federated, DP, secure ML |
| `Compression` | reducerea costului modelului | edge, cost optimization, latency |
| `Distillation` | transfer de comportament din model mare in model mic | deployment eficient |
| `Quantization` | reducerea preciziei numerice pentru cost si viteza | inference optimization |
| `Pruning` | eliminarea parametrilor sau canalelor putin utile | optimizare de runtime |
| `Serving` | expunerea modelului pentru batch sau online | productie |
| `Monitoring` | urmarirea performantei, drift-ului si a latentei | dupa deploy |
| `Human-in-the-loop` | includerea omului in validare sau override | high-stakes decisions |
| `Retraining` | reantrenarea periodica sau conditionata de drift | productie pe termen lung |
| `Governance` | controlul accesului, auditului, versiunilor si aprobarilor | sisteme mature |

## 4. Gruparea pe familii de procese

### Procese data-centric

- sourcing
- labeling
- cleaning
- validation
- augmentation
- balancing
- feature engineering

### Procese model-centric

- alegerea familiei de model
- training
- tuning
- regularizare
- distilare
- compresie

### Procese evaluation-centric

- metrici
- benchmarking
- error analysis
- calibration
- fairness
- robustness

### Procese system-centric

- packaging
- serving
- monitoring
- rollout
- rollback
- retraining

### Procese research-centric

- ablations
- scaling studies
- synthetic data
- transfer studies
- generalization analysis
- replication

## 5. Ce face diferenta la nivel senior

Un senior sau researcher bun nu confunda:

- `a antrena un model` cu `a construi un sistem ML`
- `o metrica buna` cu `valoare reala in productie`
- `mai mult model` cu `mai buna formulare a problemei`
- `mai mult tuning` cu `mai bune date`
- `demo reusit` cu `sistem robust`

## 6. Heuristica rapida

Daca problema pare confuza, intreaba in ordinea aceasta:

1. Care este decizia reala?
2. Ce date sunt cu adevarat disponibile la inferenta?
3. Ce baseline minim trebuie batut?
4. Ce tip de invatare se potriveste?
5. Cum evaluam fara leakage?
6. Ce risc aduce deploy-ul?
7. Cum monitorizam si cand reantrenam?
