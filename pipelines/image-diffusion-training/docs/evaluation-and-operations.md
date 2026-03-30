# Evaluare si Operare pentru Pipeline-ul de Difuzie

## Evaluare offline

Elemente frecvente:

- set fix de prompt-uri standard
- set de prompt-uri de edge cases
- evaluare umana pe realism, compozitie, coerenta si varietate
- verificare de safety si policy alignment

## Evaluare online

Poate include:

- feedback explicit al utilizatorilor
- rata de reject
- timp de generare
- consum compute

## Operare

Pentru un pipeline matur, documentezi:

- cum reiei un training din checkpoint
- cum ingheti o configuratie pentru reproducibilitate
- cum compari doua versiuni de model
- cum marchezi un model drept experimental sau production candidate

## Incident scenarios

- degradare vizuala dupa o schimbare de date
- prompting incoerent din cauza tokenizarii
- sample-uri sensibile scapate de filtre
- cost peste buget din cauza batch-ului sau rezolutiei
