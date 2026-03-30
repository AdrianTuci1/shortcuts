# Machine Learning: Baze, Hiperparametri si Concepte Fundamentale

## 1. Concepte de baza

### Feature

Variabila de intrare folosita de model.

Exemple:

- varsta
- numar de tranzactii
- text vectorizat
- imagine transformata in tensor

### Label / Target

Valoarea pe care modelul incearca sa o prezica.

### Sample / Observation

Un rand sau un exemplu individual.

### Model

Functie invatata din date care mapeaza input-uri la predictii.

### Loss function

Masoara cat de departe este predictia fata de adevar.

### Optimization

Procesul de ajustare a parametrilor modelului pentru a minimiza loss-ul.

## 2. Parametri vs hiperparametri

| Tip | Cine ii invata | Exemple |
|---|---|---|
| Parametri | modelul in training | greutati, bias-uri, coeficienti |
| Hiperparametri | inginerul / pipeline-ul | learning rate, numar de straturi, max_depth, batch size |

Parametrii sunt invatati.
Hiperparametrii sunt alesi.

## 3. Bias, variance, underfitting, overfitting

### Bias mare

- model prea simplu
- nu captureaza relatia reala
- train si validation merg prost

### Variance mare

- model prea sensibil la date
- train merge bine, validation prost
- overfitting

### Underfitting

- capacitate insuficienta
- feature-uri slabe
- training insuficient

### Overfitting

- model memoreaza zgomotul
- performanta slaba pe date noi

## 4. Regularizare

Scopul regularizarii este sa reduca overfitting-ul.

Forme comune:

- L1
- L2 / weight decay
- dropout
- early stopping
- data augmentation
- reducerea capacitatii modelului

## 5. Optimizare

### Gradient Descent

Actualizeaza parametrii in directia care reduce loss-ul.

Variante:

- Batch Gradient Descent
- Stochastic Gradient Descent
- Mini-batch Gradient Descent

### Optimizatori populari

| Optimizator | Avantaj |
|---|---|
| `SGD` | simplu, robust, bun pentru intelegere si anumite modele mari |
| `Momentum` | accelereaza pe directii consistente |
| `Adam` | foarte popular, adaptiv |
| `AdamW` | gestioneaza mai bine weight decay in multe scenarii |
| `RMSprop` | util istoric pe anumite retele recurente |

## 6. Hiperparametri importanti

### Hiperparametri generali

| Hiperparametru | Ce controleaza | Daca e prea mic | Daca e prea mare |
|---|---|---|---|
| Learning rate | marimea pasului de update | training lent | instabilitate, divergenta |
| Batch size | cate exemple vezi pe update | update zgomotos, mai multe iteratii | memorie mare, generalizare uneori mai slaba |
| Numar epoci | de cate ori vezi datele | undertraining | overfitting |
| Weight decay | penalizarea greutatilor mari | regularizare prea slaba | model prea constrans |
| Dropout | regularizare prin dezactivare stochastica | efect mic | pierdere de semnal |

### Pentru arbori si boosting

| Hiperparametru | Explicatie |
|---|---|
| `max_depth` | adancimea arborelui |
| `min_samples_split` / `min_child_weight` | prag de impartire |
| `n_estimators` | numar de arbori |
| `subsample` | fractie de date pe arbore |
| `colsample_bytree` | fractie de feature-uri pe arbore |

### Pentru retele neuronale

| Hiperparametru | Explicatie |
|---|---|
| `hidden_dim` | latimea straturilor |
| `num_layers` | adancimea retelei |
| `activation` | non-linearitatea |
| `optimizer` | regula de update |
| `scheduler` | cum se schimba learning rate |

## 7. Cum alegi hiperparametrii

```mermaid
flowchart TD
    A["Pornesti de la baseline"] --> B["Definesti metrica principala"]
    B --> C["Alegi intervale rezonabile"]
    C --> D["Rulezi tuning pe validation"]
    D --> E{"Ai castig real?"}
    E -- Nu --> F["Revii la date si features"]
    E -- Da --> G["Fixezi modelul"]
    G --> H["Evaluezi o singura data pe test"]
```

## 8. Metode de tuning

| Metoda | Avantaj | Dezavantaj |
|---|---|---|
| Grid Search | simplu si sistematic | cost mare |
| Random Search | mai eficient in multe spatii | mai putin exhaustiv |
| Bayesian Optimization | cauta inteligent | implementare si tuning mai complexe |
| Hyperband / ASHA | opreste devreme modelele slabe | mai bun cand training-ul este scump |

### Regula practica

- incepe cu random search
- foloseste grid doar pe spatii mici
- foloseste metode adaptive cand costul pe experiment este mare

## 9. Feature scaling

Conteaza mai ales pentru:

- regresie liniara
- logistic regression
- SVM
- k-NN
- retele neuronale

Conteaza mai putin pentru:

- arbori
- random forest
- gradient boosting trees

## 10. Metrica potrivita

Nu optimizezi doar "ce e usor de masurat", ci ce reflecta obiectivul real.

Exemple:

- fraud detection -> recall si precision, nu doar accuracy
- forecasting stocuri -> MAE sau cost operational
- ranking -> NDCG
- medical -> sensibilitate, specificitate, calibrare

## 11. Validare

### Hold-out

Simplu, dar mai sensibil la varianta setului ales.

### Cross-validation

Buna cand ai date mai putine.

### Time-series split

Obligatoriu cand ordinea timpului conteaza.

## 12. Leakage

Orice informatie din viitor sau din procesul de inferenta care ajunge in training si nu va fi disponibila in productie.

Exemple:

- folosesti eticheta indirect in features
- normalizezi pe tot dataset-ul inainte de split
- agregi date folosind si perioada viitoare

## 13. Drift

Tipuri:

- data drift: distributia input-urilor se schimba
- concept drift: relatia input -> target se schimba

Semne:

- scad metricile online
- distributiile nu mai seamana cu train
- apar segmente noi de utilizatori sau comportamente noi

## 14. Calibration

Important cand scorul modelului este interpretat ca probabilitate.

Exemplu:

- daca modelul spune 0.8, in medie ar trebui sa aiba dreptate aproximativ 80% in acea zona

## 15. Explainability

Abordari:

- feature importance
- SHAP
- partial dependence
- exemple de predictii

Important mai ales in:

- finante
- medicina
- risc
- audit si conformitate

## 16. Diagnosticare rapida

| Simptom | Posibila cauza | Directie de investigare |
|---|---|---|
| train si validation slabe | model prea simplu sau date slabe | feature engineering, capacitate, calitate date |
| train bun, validation slab | overfitting | regularizare, mai multe date, simplificare |
| training instabil | learning rate prea mare | reduce learning rate, verifica normalizarea |
| performanta buna offline, slaba online | leakage sau drift | compara pipeline-urile si distributiile |

## 17. Reguli de aur

- baseline mai intai, sofisticare dupa
- test set o singura data la final
- datele si definirea target-ului conteaza mai mult decat fine tuning-ul orb
- hiperparametrii repara rar date proaste
- monitorizarea post-deploy este parte din model, nu optionala
