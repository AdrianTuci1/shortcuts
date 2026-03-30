# Data Structures si Algorithms

## 1. Fundatia: complexitate

### Notatii importante

- `O(1)` - timp constant
- `O(log n)` - crestere lenta, tipica pentru arbori balansati sau binary search
- `O(n)` - parcurgere liniara
- `O(n log n)` - sortari eficiente prin comparatie
- `O(n^2)` - dublu loop clasic
- `O(2^n)` sau `O(n!)` - explozie combinatorica

### Ce conteaza in practica

- complexitatea in timp
- complexitatea in spatiu
- costul constant ascuns
- locality of reference
- usurinta de implementare si mentenanta

## 2. Structuri de date populare

| Structura | Acces | Inserare | Stergere | Utilizare tipica |
|---|---|---|---|---|
| Array | `O(1)` index | `O(n)` in mijloc | `O(n)` in mijloc | date compacte, acces rapid dupa index |
| Linked List | `O(n)` | `O(1)` daca ai nodul | `O(1)` daca ai nodul | inserari locale, cozi simple |
| Stack | `O(1)` top | `O(1)` push | `O(1)` pop | undo, parsare, DFS |
| Queue | `O(1)` capete | `O(1)` enqueue | `O(1)` dequeue | BFS, task scheduling |
| Hash Map | medie `O(1)` | medie `O(1)` | medie `O(1)` | lookup rapid dupa cheie |
| Set | medie `O(1)` | medie `O(1)` | medie `O(1)` | membership, deduplicare |
| Heap | `O(1)` min/max | `O(log n)` | `O(log n)` | prioritati, scheduling |
| BST balansat | `O(log n)` | `O(log n)` | `O(log n)` | date ordonate |
| Trie | `O(L)` | `O(L)` | `O(L)` | prefix matching |
| Graph | variaza | variaza | variaza | relatii complexe |

## 3. Structuri de date esentiale explicate

### Array

- memorie contigua
- bun pentru iterare rapida si binary search pe date sortate
- slab la inserari frecvente in mijloc

### Linked List

- fiecare nod stie urmatorul sau precedentul
- bun cand inserarile si stergerile locale sunt multe
- slab la acces random si CPU cache locality

### Stack

- regula `LIFO`
- bun pentru:
  - expresii
  - backtracking
  - call stack
  - monotonic stack

### Queue / Deque

- regula `FIFO`
- `deque` permite operatii la ambele capete
- bun pentru BFS, sliding window, cozi de procesare

### Hash Map / Hash Set

- ofera lookup foarte rapid in medie
- depind de functie de hash si load factor
- capcana: ordinea nu este garantata in toate limbajele sau implementari

### Heap

- arbore aproape complet
- nu este total sortat
- doar varful este garantat minim sau maxim
- bun pentru top-k, stream-uri, shortest path

### Tree

Tipuri:

- Binary Tree
- Binary Search Tree
- AVL / Red-Black Tree
- Segment Tree
- Fenwick Tree
- Trie

### Graph

Reprezentari:

- lista de adiacenta: eficienta pentru grafuri sparse
- matrice de adiacenta: utila pentru verificari rapide de muchie, dar scumpa ca memorie

## 4. Algoritmi de baza pe care trebuie sa-i stii foarte bine

### Searching

| Algoritm | Complexitate | Cand |
|---|---|---|
| Linear Search | `O(n)` | lista nesortata sau mica |
| Binary Search | `O(log n)` | lista sortata sau raspuns monotonic |

Binary search nu inseamna doar cautare exacta. Este foarte util pentru:

- lower bound
- upper bound
- primul adevar intr-o functie booleana monotona
- optimizare pe raspuns

### Sorting

| Algoritm | Timp mediu | Spatiu | Observatie |
|---|---|---|---|
| Bubble Sort | `O(n^2)` | `O(1)` | educativ, rar util |
| Insertion Sort | `O(n^2)` | `O(1)` | bun pe input mic sau aproape sortat |
| Merge Sort | `O(n log n)` | `O(n)` | stabil, predictibil |
| Quick Sort | medie `O(n log n)` | variaza | foarte rapid in practica, worst-case `O(n^2)` |
| Heap Sort | `O(n log n)` | `O(1)` | memorie mica, dar mai putin cache-friendly |

### Traversari

- DFS
- BFS
- inorder / preorder / postorder pentru arbori

## 5. Pattern-uri algoritmice foarte frecvente

### Two Pointers

Cand:

- array sortat
- intervale
- cautare perechi
- string-uri si palindroame

Exemple:

- two sum pe array sortat
- mutarea elementelor valide la inceput
- detectarea duplicatei in fereastra

### Sliding Window

Cand:

- subarray sau substring continuu
- conditie pe frecventa, suma, distincte, maxim/minim

Idee:

- extinzi capatul drept
- restrangi capatul stang cand regula este incalcata

### Prefix Sums

Cand:

- sume pe intervale
- numar de aparitii pana la index
- transformi query-uri repetate din `O(n)` in `O(1)`

### Hashing

Cand:

- membership rapid
- frecvente
- detectie duplicate
- mapare valoare -> index / count

### Greedy

Cand:

- alegerea locala optima duce la solutia globala
- programari de intervale
- Huffman
- activitati compatibile

Capcana:

- multe probleme "par" greedy dar cer de fapt DP

### Dynamic Programming

Model:

1. definesti starea
2. definesti tranzitia
3. alegi ordine top-down sau bottom-up
4. optimizezi spatiu daca se poate

Exemple clasice:

- Fibonacci
- knapsack
- longest increasing subsequence
- longest common subsequence
- edit distance
- coin change

### Backtracking

Cand:

- generezi combinatii
- permutari
- cauti in spatiu de stari cu pruning

## 6. Algoritmi pe grafuri

| Algoritm | Ce rezolva | Complexitate tipica |
|---|---|---|
| BFS | distante minime in graf neponderat | `O(V + E)` |
| DFS | componente, cicluri, topologie | `O(V + E)` |
| Topological Sort | ordonare dependente in DAG | `O(V + E)` |
| Dijkstra | shortest path cu ponderi pozitive | `O((V + E) log V)` |
| Bellman-Ford | shortest path cu ponderi negative | `O(VE)` |
| Floyd-Warshall | shortest path all-pairs | `O(V^3)` |
| Union-Find | conectivitate dinamica | aproape `O(1)` amortizat |
| Kruskal | MST | `O(E log E)` |
| Prim | MST | `O(E log V)` |

### Union-Find / DSU

Foarte util pentru:

- detectie de cicluri
- componente conexe
- grupare dinamica
- probleme cu "merge sets"

## 7. Algoritmi mai avansati, dar foarte buni de stiut

### Monotonic Stack

Rezolva elegant probleme de tip:

- next greater element
- largest rectangle in histogram
- daily temperatures

Ideea:

- mentii o stiva ordonata strict sau slab
- elementele care nu mai pot fi raspuns pentru viitor sunt eliminate

### Monotonic Queue

Utila pentru:

- maximum sau minimum pe fereastra glisanta
- DP optimizat pe intervale

### Segment Tree

Cand:

- multe query-uri pe intervale
- update-uri dese
- vrei `range sum`, `range min`, `range max`

Complexitati:

- build `O(n)`
- query `O(log n)`
- update `O(log n)`

### Fenwick Tree / Binary Indexed Tree

Mai simplu decat segment tree pentru:

- prefix sums
- update point, query prefix

### Trie

Cand:

- autocomplete
- prefix search
- dictionare de string-uri
- XOR maxim pe biti, in unele variante

### KMP

Pattern matching eficient in string-uri.

Ideea:

- folosesti un tabel prefix-suffix pentru a evita reinceperea comparatiilor de la zero

### Rabin-Karp

- foloseste hashing pentru cautare de substring
- bun cand cauti multiple pattern-uri similare

### Bitmasking

Cand:

- submultimi
- stare compacta pentru DP
- reprezentare de set mic

### DP pe biti

Foarte bun pentru:

- traveling salesman pe input mic
- asignari
- optimizari pe subset-uri

## 8. Cum alegi structura potrivita

```mermaid
flowchart TD
    A["Ce operatie domina?"] --> B{"Lookup rapid dupa cheie?"}
    B -- Da --> C["Hash Map / Hash Set"]
    B -- Nu --> D{"Ai nevoie de ordine sortata?"}
    D -- Da --> E["BST balansat / Heap / array sortat"]
    D -- Nu --> F{"Ai nevoie de intervale?"}
    F -- Da --> G["Prefix sums / Fenwick / Segment Tree"]
    F -- Nu --> H{"Ai relatii noduri-muchii?"}
    H -- Da --> I["Graph + BFS/DFS/Dijkstra/DSU"]
    H -- Nu --> J["Array / Stack / Queue / Deque"]
```

## 9. Intrebari bune cand proiectezi o solutie

- Input-ul este sortat?
- Exista constrangere de memorie?
- Am query-uri repetate pe aceeasi structura?
- Caut doar existenta sau si ordinea?
- Datele se schimba des?
- Problema are substructura optima sau alegeri locale bune?
- Exista monotonicitate care imi permite binary search?

## 10. Scurtaturi mentale utile

- lookup rapid -> hash
- minim sau maxim repetat -> heap
- procesare pe nivele -> BFS
- toate caile sau combinatiile -> backtracking
- subarray continuu -> sliding window
- multe intervale -> prefix sums sau segment tree
- dependente -> topological sort
- conectivitate dinamica -> DSU
- "ceva cu string-uri si prefixe" -> trie sau KMP

## 11. Greseli frecvente

- alegi linked list cand array este mai bun in practica
- folosesti DFS recursiv pe input mare si lovesti recursion depth
- uiti sa tratezi duplicate la binary search
- folosesti Dijkstra cu muchii negative
- faci backtracking fara pruning
- construiesti un segment tree cand prefix sums erau suficiente
- ignori costul de memorie si localitatea cache-ului
