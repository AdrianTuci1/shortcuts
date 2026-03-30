# Design Patterns Uzuale si Utilizarea Lor

## 1. De ce exista design patterns

Design patterns nu sunt retete magice. Sunt solutii recurente la probleme recurente de design software.

Ele ajuta la:

- vocabular comun in echipa
- decizii de arhitectura mai rapide
- reducerea cuplarii
- cresterea extensibilitatii

Important:

- un pattern bun aplicat prost produce complexitate inutila
- codul simplu este preferabil daca problema este simpla

## 2. Categoriile mari

| Categorie | Scop |
|---|---|
| Creational | cum creezi obiecte |
| Structural | cum compui obiecte si module |
| Behavioral | cum colaboreaza obiectele |

```mermaid
flowchart TD
    A["Design Patterns"] --> B["Creational"]
    A --> C["Structural"]
    A --> D["Behavioral"]
```

## 3. Creational Patterns

### Singleton

Scop:

- o singura instanta globala

Cand:

- configuratie globala
- logger central
- connection manager foarte controlat

Riscuri:

- ascunde dependintele
- seamana cu stare globala
- dificil de testat

### Factory Method

Scop:

- delegi crearea obiectelor unei metode

Cand:

- alegi implementarea in functie de context
- vrei sa eviti `if/else` repetat la instante

### Abstract Factory

Scop:

- creezi familii de obiecte compatibile

Cand:

- UI toolkit cu teme diferite
- drivere sau adaptoare pe medii diferite

### Builder

Scop:

- construiesti obiecte complexe pas cu pas

Cand:

- multe campuri optionale
- vrei lizibilitate la initializare

### Prototype

Scop:

- clonezi un obiect existent in loc sa-l construiesti de la zero

Cand:

- configuratii complexe
- cost mare de creare

## 4. Structural Patterns

### Adapter

Scop:

- face doua interfete incompatibile sa lucreze impreuna

Cand:

- integrezi librarii externe
- migrezi treptat un API intern

### Facade

Scop:

- ofera o interfata simpla peste un subsistem complex

Cand:

- ai multe apeluri repetitive
- vrei sa ascunzi detalii de infrastructura

### Decorator

Scop:

- adaugi comportament fara a modifica clasa de baza

Cand:

- logging
- caching
- retry
- autorizare

### Proxy

Scop:

- un substitut care controleaza accesul la alt obiect

Cand:

- lazy loading
- remote calls
- control acces
- cache

### Composite

Scop:

- tratezi obiecte simple si compuse uniform

Cand:

- arbori de componente UI
- meniuri
- structuri ierarhice

### Bridge

Scop:

- separi abstractia de implementare

Cand:

- ai doua axe de variatie independente

## 5. Behavioral Patterns

### Strategy

Scop:

- schimbi algoritmul la runtime

Cand:

- mai multe moduri de calcul
- selectie de politica

Exemple:

- strategii de tarifare
- strategii de sortare sau scoring

### Observer

Scop:

- obiectele sunt notificate cand apare o schimbare

Cand:

- event systems
- UI state updates
- pub/sub intern

### Command

Scop:

- impachetezi o cerere ca obiect

Cand:

- undo/redo
- cozi de task-uri
- job scheduling

### Template Method

Scop:

- scheletul algoritmului este fix, pasii se specializeaza

Cand:

- framework-uri sau procese standard cu variatii mici

### State

Scop:

- comportamentul se schimba in functie de starea interna

Cand:

- workflow-uri
- lifecycle de obiect

### Chain of Responsibility

Scop:

- treci cererea prin mai multi handleri

Cand:

- middleware
- validari in lant
- pipeline-uri HTTP

### Mediator

Scop:

- centralizeaza comunicarea intre obiecte

Cand:

- UI complex
- colaborari multe intre componente

### Iterator

Scop:

- parcurgi o colectie fara a expune reprezentarea interna

Cand:

- structuri custom
- API-uri de traversare

## 6. Pattern-uri foarte uzuale in software modern

| Pattern | Unde apare des |
|---|---|
| Factory | SDK-uri, ORM, parsere |
| Builder | configurare clienti API, query builders |
| Facade | servicii application layer |
| Decorator | middleware, aspecte transversale |
| Strategy | pricing, scoring, routing |
| Observer | event bus, UI reactive |
| Command | cozi, job-uri, undo |
| Adapter | integrare sisteme externe |

## 7. Cum alegi pattern-ul potrivit

```mermaid
flowchart TD
    A["Ce problema ai?"] --> B{"Crearea obiectelor este complexa?"}
    B -- Da --> C["Factory / Builder / Abstract Factory"]
    B -- Nu --> D{"Vrei sa simplifici un subsistem?"}
    D -- Da --> E["Facade"]
    D -- Nu --> F{"Vrei comportament extensibil?"}
    F -- Da --> G["Strategy / Decorator / State"]
    F -- Nu --> H{"Vrei integrare cu API incompatibil?"}
    H -- Da --> I["Adapter"]
    H -- Nu --> J["Verifica daca ai nevoie de pattern sau doar de cod simplu"]
```

## 8. Exemple de utilizare practica

### Facade intr-un serviciu backend

Ai:

- repository
- validator
- notifier
- audit logger

Un `OrderService` poate fi o `Facade` care coordoneaza totul.

### Strategy pentru pricing

In loc de:

- un `if` mare cu zeci de conditii

Folosesti:

- `StandardPricingStrategy`
- `PromoPricingStrategy`
- `EnterprisePricingStrategy`

### Decorator pentru infrastructura

Poti infasura un client de baza cu:

- retry
- logging
- metrics
- cache

## 9. Anti-pattern-uri si capcane

- introduci pattern-uri doar pentru ca "asa se face"
- ai prea multe abstractii pentru un sistem mic
- folosesti Singleton in loc de dependency injection
- ai ierarhii adanci unde compozitia era mai buna
- maschezi lipsa unui model de domeniu clar prin pattern-uri

## 10. Reguli de aur

- incepe simplu
- aplica un pattern doar cand reduce clar complexitatea
- prefera compozitia in fata mostenirii, cand se poate
- gandeste-te la testabilitate si extensibilitate
- revizuieste pattern-ul dupa ce apare a doua sau a treia varianta reala a problemei

## 11. Combinatii uzuale

- Factory + Strategy
- Facade + Adapter
- Command + Queue
- Observer + State
- Decorator + Proxy

## 12. Ce merita retinut foarte bine

- `Strategy` pentru schimbarea algoritmilor
- `Decorator` pentru comportamente transversale
- `Facade` pentru simplificare de subsistem
- `Adapter` pentru integrare
- `Builder` pentru configurari complexe
- `Observer` pentru evenimente
- `State` pentru workflow-uri
