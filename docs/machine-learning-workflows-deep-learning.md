# Machine Learning Workflows, RNN, CNN si Deep Learning pentru Analiza Datelor

## 1. Viziunea end-to-end

Un proiect de machine learning matur nu inseamna doar antrenarea unui model. Inseamna un flux repetabil de la date brute pana la monitorizare in productie.

```mermaid
flowchart LR
    A["Business problem"] --> B["Definire target si metrici"]
    B --> C["Colectare date"]
    C --> D["Curatare si validare"]
    D --> E["Feature engineering"]
    E --> F["Split train/validation/test"]
    F --> G["Antrenare model"]
    G --> H["Evaluare"]
    H --> I["Deploy"]
    I --> J["Monitorizare"]
    J --> K["Retraining / feedback loop"]
```

## 2. Pasii principali intr-un workflow de ML

### 2.1 Definirea problemei

Intrebari cheie:

- Ce decizie vrem sa automatizam sau sa asistam?
- Care este variabila tinta?
- Este clasificare, regresie, forecasting, clustering sau ranking?
- Ce inseamna succesul in termeni de metrica?
- Exista constrangeri de timp, cost, explainability sau fairness?

### 2.2 Colectarea datelor

Surse comune:

- baze relationale
- data lake
- log-uri aplicatie
- stream-uri de evenimente
- imagini, text, audio
- API-uri externe

Ce verifici:

- acoperirea datelor
- bias de selectie
- consistenta schemelor
- granularitatea temporala
- lipsa de etichete

### 2.3 Curatarea datelor

Actiuni frecvente:

- tratarea valorilor lipsa
- corectarea tipurilor
- eliminarea duplicatelor
- detectia outlier-ilor
- alinierea timestamp-urilor
- deduplicarea entitatilor

### 2.4 Feature engineering

Exemple:

- scalare sau normalizare
- encoding pentru categorice
- agregari pe ferestre temporale
- text vectorization
- embeddings
- interactiuni intre variabile
- lag features pentru serii temporale

### 2.5 Split corect

- `train` pentru antrenare
- `validation` pentru selectie si tuning
- `test` pentru estimarea finala

Important:

- nu folosi date viitoare in forecasting
- nu amesteca aceeasi entitate in train si test daca exista leakage
- daca datele sunt dezechilibrate, pastreaza distributia

## 3. Tipuri de probleme si modele

| Tip problema | Exemple | Modele uzuale |
|---|---|---|
| Clasificare | fraud detection, churn, spam | logistic regression, random forest, XGBoost, neural nets |
| Regresie | pret, consum, revenue | linear regression, gradient boosting, neural nets |
| Clustering | segmentare clienti | k-means, DBSCAN, hierarchical clustering |
| Forecasting | cerere, trafic | ARIMA, Prophet, LSTM, Temporal CNN, Transformers |
| NLP | clasificare text, sumarizare | embeddings, RNN, Transformers |
| Vision | detectie, clasificare imagini | CNN, Vision Transformers |

## 4. Deep Learning pe scurt

Deep learning inseamna folosirea retelelor neuronale cu mai multe straturi pentru a invata reprezentari complexe direct din date.

Componente:

- straturi
- activari
- functie de pierdere
- optimizator
- backpropagation
- regularizare

Cand este potrivit:

- ai mult volum de date
- ai input complex: text, imagine, audio, secvente
- ai nevoie de reprezentari invatate automat

Cand poate fi excesiv:

- dataset mic
- explicabilitate stricta
- problema se rezolva bine cu modele tabulare clasice

## 5. CNN - Convolutional Neural Networks

CNN-urile sunt foarte bune pentru date cu structura spatiala:

- imagini
- harti de senzori
- unele tipuri de semnale

### Cum functioneaza

- filtrele convolueaza peste input
- extrag pattern-uri locale
- straturile adanci compun pattern-uri mai abstracte
- pooling reduce dimensionalitatea

```mermaid
flowchart LR
    A["Imagine / matrice input"] --> B["Convolution"]
    B --> C["Activation"]
    C --> D["Pooling"]
    D --> E["Convolution mai adanc"]
    E --> F["Flatten / Global Pooling"]
    F --> G["Dense layers"]
    G --> H["Predictie"]
```

### Ce invata

- margini
- texturi
- forme
- structuri compuse

### Utilizari

- image classification
- object detection
- segmentation
- anomaly detection pe imagini

## 6. RNN - Recurrent Neural Networks

RNN-urile sunt concepute pentru date secventiale:

- text
- time series
- semnale
- evenimente ordonate

### Ideea de baza

La fiecare pas, reteaua proceseaza input-ul curent si poarta o stare ascunsa din trecut.

```mermaid
flowchart LR
    X1["x1"] --> H1["h1"]
    H1 --> H2["h2"]
    X2["x2"] --> H2
    H2 --> H3["h3"]
    X3["x3"] --> H3
    H3 --> Y["output"]
```

### Limitari

- vanishing gradient
- antrenare mai grea pe secvente lungi
- paralelizare mai slaba decat la alte arhitecturi

### Variante mai bune

- `LSTM` - memorie mai buna pe distante mai mari
- `GRU` - varianta mai simpla si adesea eficienta

### Observatie moderna

Pentru multe sarcini secventiale, Transformers au depasit RNN-urile, dar RNN/LSTM/GRU raman importante pentru intelegerea bazei si pentru anumite scenarii cu latenta sau date limitate.

## 7. Deep learning pentru analiza datelor

### Pentru date tabulare

De multe ori modelele clasice castiga:

- gradient boosting
- random forest
- logistic regression

Deep learning pe tabular devine atractiv cand:

- ai foarte multe date
- ai multe interactiuni complexe
- combini tabular cu text, imagini sau secvente

### Pentru date nestructurate

Deep learning este adesea alegerea naturala:

- NLP
- CV
- speech
- evenimente secventiale complexe

### Pentru feature learning

Un avantaj major este ca modelul invata automat reprezentari bogate, reducand nevoia de feature engineering manual foarte complex.

## 8. Evaluare corecta

| Tip sarcina | Metrici comune |
|---|---|
| Clasificare binara | accuracy, precision, recall, F1, ROC-AUC, PR-AUC |
| Clasificare multi-clasa | accuracy, macro F1, confusion matrix |
| Regresie | MAE, MSE, RMSE, R2 |
| Forecasting | MAE, RMSE, MAPE, sMAPE |
| Ranking | NDCG, MAP |

Important:

- metrica trebuie sa reflecte costul real al erorii
- accuracy singura este slaba pe seturi dezechilibrate
- compara intotdeauna cu un baseline simplu

## 9. Leakage si capcane clasice

- feature construit cu informatie din viitor
- validare gresita pe serii temporale
- target leakage prin agregari post-eveniment
- oversampling facut inainte de split
- test set atins in mod repetat in procesul de tuning

## 10. Pipeline operational de training

```mermaid
flowchart TD
    A["Raw data"] --> B["Validation checks"]
    B --> C["Feature pipeline"]
    C --> D["Train job"]
    D --> E["Validation metrics"]
    E --> F{"Model acceptat?"}
    F -- Nu --> G["Retuning / feature update"]
    G --> C
    F -- Da --> H["Model registry"]
    H --> I["Deploy batch sau online"]
    I --> J["Monitoring drift, quality, latency"]
```

## 11. Batch inference vs real-time inference

| Mod | Cand | Avantaj | Risc |
|---|---|---|---|
| Batch | scoring zilnic sau orar | ieftin si simplu | latenta mare pentru decizii |
| Online | decizie instant | raspuns imediat | operare mai complexa |

## 12. Cand folosesti ce familie de model

- date tabulare moderate -> gradient boosting, regresie, random forest
- imagine -> CNN sau modele vision mai moderne
- text secvential simplu -> embeddings, RNN, sau mai des Transformers
- forecasting simplu -> baseline statistic + modele clasice
- forecasting complex multivariate -> LSTM, temporal conv nets, Transformers

## 13. MLOps pe scurt

Un flux matur de ML include:

- versionare date si cod
- reproducibilitate
- pipeline automat de training
- model registry
- deployment controlat
- monitorizare a performantei si drift-ului
- retraining guvernat, nu haotic

## 14. Checklist de proiect

1. Problema de business este formulata clar.
2. Exista baseline simplu.
3. Split-ul este corect si fara leakage.
4. Metrica reflecta costul real al erorii.
5. Feature pipeline-ul este reproductibil.
6. Hyperparameter tuning este separat de test.
7. Deploy-ul are monitorizare de latenta, calitate si drift.
8. Exista plan de rollback.
