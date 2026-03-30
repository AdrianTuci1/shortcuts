# Date si Tokenizare

## Corpus design

Trebuie stabilite foarte clar:

- tipurile de surse permise
- licentele si drepturile de utilizare
- proportiile intre domenii
- politica de filtrare si eliminare
- regulile de deduplicare

## Etape recomandate

1. Ingestie de surse.
2. Curatare si normalizare encoding.
3. Filtrare de calitate si safety.
4. Deduplicare document si near-duplicate.
5. Estimare distributii si sampling mix.
6. Antrenare tokenizer.
7. Validare tokenizer pe corpus si pe task-uri tinta.

## Ce trebuie sa documentezi

- marimea corpusului brut si curatat
- criterii de excludere
- statistici pe lungime
- acoperirea vocabularului
- rata de unknown sau fragmentare excesiva

## Semne ca tokenizer-ul nu este bun

- fragmenteaza excesiv termeni comuni in domeniul tau
- produce secvente foarte lungi pentru texte simple
- degradeaza datele de cod, tabele sau simboluri tehnice
