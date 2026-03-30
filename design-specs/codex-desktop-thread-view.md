# Design Spec: Codex Desktop Thread View

Referinta vizuala: `/Users/adriantucicovenco/Desktop/Screenshot 2026-03-29 at 20.38.33.png`

## 1. Scop

Acest ecran reprezinta o interfata desktop de lucru pentru un produs de tip AI workspace / coding assistant. Experienta este centrata pe conversatie, istoric de thread-uri, context de proiect si feedback vizual asupra modificarilor produse in workspace.

Obiectivul designului este:

- sa permita navigare rapida intre thread-uri si proiecte
- sa mentina focusul pe continutul conversatiei curente
- sa redea clar modificarile produse de model
- sa ofere un composer persistent si usor de accesat
- sa transmita densitate informationala mare fara sa para haotic

## 2. Tipul de produs

Acest UI se comporta ca un hibrid intre:

- chat interface pentru asistenta AI
- IDE companion
- workspace navigator pentru proiecte si thread-uri

## 3. Layout general

Ecranul este compus din doua zone majore:

- sidebar stanga pentru navigatie si lista de thread-uri
- canvas principal pentru conversatie, rezultate si composer

```mermaid
flowchart LR
    A["Sidebar navigatie"] --> B["Canvas principal"]
    B --> C["Header thread"]
    B --> D["Mesaje si raspunsuri"]
    B --> E["Card modificari fisiere"]
    B --> F["Composer fixat jos"]
```

## 4. Structura ecranului

### 4.1 Sidebar stanga

Contine:

- bara compacta de navigatie sus cu icon-uri de back/forward sau navigare contextuala
- actiune primara `New thread`
- intrari globale precum `Plugins` si `Automations`
- sectiune `Threads`
- grupuri sau foldere de proiecte
- thread-uri individuale cu stare si modificari
- zona inferioara cu `Settings`

### 4.2 Canvas principal

Contine:

- titlul thread-ului in header
- corpul conversatiei cu raspunsul AI
- un card mare pentru changed files / diff summary
- composer in partea de jos, lat, cu text multi-line
- selector de model si alte controale auxiliare langa composer

## 5. Directie vizuala

### Stil

- dark interface, low-glare
- ton profesional, tehnic, calm
- accent pe lizibilitate si densitate informationala
- folosire moderata a culorii doar pentru semnale importante

### Personalitate

- serioasa si concentrata
- nu jucausa
- orientata pe productivitate
- usor "editorial-tech", nu consumer social

## 6. Paleta vizuala aproximativa

Valorile de mai jos sunt aproximative, deduse din screenshot, si pot fi rafinate in implementare:

| Token | Rol | Valoare aproximativa |
|---|---|---|
| `bg.app` | fundal principal | `#141414` |
| `bg.sidebar` | fundal sidebar | `#171717` |
| `bg.panel` | panou ridicat | `#202022` |
| `bg.input` | composer / input | `#1E1E20` |
| `border.subtle` | separatoare si margini discrete | `#2A2A2D` |
| `text.primary` | text principal | `#F3F4F6` |
| `text.secondary` | text secundar | `#A1A1AA` |
| `text.muted` | meta foarte discret | `#71717A` |
| `accent.blue` | selectie, focus, indicatore active | `#4F8CFF` |
| `accent.green` | adaugari sau contori pozitivi | `#4ADE80` |
| `accent.red` | stergeri sau contori negativi | `#F87171` |

## 7. Tipografie

### Font principal

Un sans tehnic, compact, foarte lizibil la dimensiuni mici. Potrivite:

- `SF Pro Text`
- `Inter`
- `IBM Plex Sans`

### Font secundar / mono

Pentru nume de fisiere, diff-uri si controale tehnice:

- `SF Mono`
- `JetBrains Mono`
- `IBM Plex Mono`

### Ierarhie aproximativa

| Element | Dimensiune | Greutate |
|---|---|---|
| Titlu thread | 18-20 px | 600 |
| Nume proiect / sectiune | 13-14 px | 600 |
| Item thread | 13-14 px | 400-500 |
| Meta secundar | 12 px | 400 |
| Composer text | 14-15 px | 400 |

## 8. Sistem de spacing

Un grid de 4 px este suficient.

Recomandare de token-uri:

- `space-1 = 4`
- `space-2 = 8`
- `space-3 = 12`
- `space-4 = 16`
- `space-5 = 20`
- `space-6 = 24`

## 9. Sidebar spec

### Latime

- recomandat intre 240 si 280 px
- screenshot-ul sugereaza o latime vizual echilibrata, probabil in jur de 260 px

### Componente

1. Header minim cu icon-uri.
2. Shortcut-uri globale.
3. Lista thread-uri grupata pe proiecte.
4. State active si hover discrete.
5. Footer cu `Settings`.

### Comportamente

- item-ul activ are fundal mai deschis si contur subtil
- thread-urile afiseaza indicatori de timp si schimbari
- folderele de proiect pot fi expand/collapse
- textul lung este trunchiat cu ellipsis

## 10. Canvas principal spec

### Header

Contine titlul thread-ului aliniat stanga si un set de actiuni in dreapta.

Actiuni observabile sau inferate:

- play/run
- selector model/agent
- meniuri de actiuni contextuale

### Corp continut

Are latime relativ mare, dar nu full bleed. Continutul este centrat intr-o coloana generoasa, cu padding consistent si spatiu vertical aerisit.

### Composer

Caracteristici:

- card mare, cu colturi rotunjite
- fundal usor ridicat fata de canvas
- suport pentru text multi-linie
- controale auxiliare pe linia de jos
- indicator clar pentru modelul selectat

## 11. Card-ul de fisiere modificate

Acesta este unul dintre elementele-cheie din ecran.

Trebuie sa contina:

- summary line cu numar de fisiere schimbate
- total add/remove counts
- lista de fisiere
- metrici colorate pentru linii adaugate si sterse
- actiune contextuala de tip `Undo`

### Cerinte UX

- fisierele sunt scanabile foarte rapid
- numele de fisier trebuie sa ramana clar lizibil
- culorile verde/rosu nu trebuie sa fie singurul canal de semnalizare
- card-ul trebuie sa suporte multe intrari fara sa rupa layout-ul

## 12. Stari si interactiuni

### Sidebar

- `default`
- `hover`
- `active`
- `project collapsed`
- `project expanded`

### Thread view

- `idle`
- `streaming response`
- `files changed available`
- `undo pending`
- `composer focused`

### Composer

- placeholder clar
- suport pentru attach sau plus actions
- submit state
- disabled state

## 13. Accesibilitate

### Minime obligatorii

- contrast suficient intre fundal si text
- focus ring clar pentru navigare din tastatura
- dimensiune minima buna pentru hit targets
- culorile add/remove completate de text si iconografie
- suport pentru zoom fara ruperea ierarhiei

### Recomandari

- `Cmd+Enter` sau `Ctrl+Enter` pentru submit
- `Cmd+K` pentru navigare rapida intre thread-uri
- `Esc` pentru iesire din moduri contextuale

## 14. Responsive behavior

Desi screenshot-ul este desktop-first, specificatia ar trebui sa prevada:

- desktop large: sidebar fixa + canvas larg
- desktop compact: sidebar colapsabila
- tablet: sidebar overlay
- mobile: experienta separata, nu doar comprimare fortata

## 15. Motion

Animatiile trebuie sa fie subtile si functionale.

Recomandari:

- fade scurt pentru hover si selectie
- expand/collapse fluid pentru foldere
- aparitie discreta pentru card-ul de schimbari
- tranzitie lina la focus in composer

Durate recomandate:

- 120-160 ms pentru hover/focus
- 180-220 ms pentru expand/collapse

## 16. Data model UI

Obiectele importante din ecran:

- `Workspace`
- `ProjectGroup`
- `Thread`
- `Message`
- `ChangeSet`
- `ChangedFile`
- `ComposerState`

```mermaid
flowchart TD
    A["Workspace"] --> B["ProjectGroup"]
    B --> C["Thread"]
    C --> D["Message list"]
    C --> E["ChangeSet"]
    C --> F["ComposerState"]
```

## 17. UX goals

- utilizatorul intelege instant unde se afla
- poate sari rapid intre contexte
- poate vedea ce a produs AI-ul fara sa caute
- poate continua conversatia fara frictiune
- poate asocia schimbarea din cod cu discutia care a generat-o

## 18. Ce merita pastrat daca redesign-ul evolueaza

- raportul bun dintre navigatie si focus
- ierarhia clara dintre proiect, thread si continut
- card-ul de changed files ca obiect central de feedback
- composer-ul lat si persistent
- dark theme discret, orientat pe sesiuni lungi de lucru

## 19. Ce se poate imbunatati intr-o iteratie viitoare

- contrast usor mai puternic pentru unele meta label-uri
- evidentierea mai clara a thread-ului activ
- mai multa distinctie intre nivelele din sidebar
- actiuni contextuale mai explicite pentru fisierele schimbate

## 20. Deliverables recomandate daca acest spec merge in implementare

- tokens vizuale in CSS sau design system
- component map pentru sidebar, thread view, changes card si composer
- prototip desktop high-fidelity
- varianta responsive pentru breakpoints critice
- checklist de accesibilitate si de keyboard navigation
