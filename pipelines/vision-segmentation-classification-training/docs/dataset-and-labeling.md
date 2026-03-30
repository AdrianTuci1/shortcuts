# Dataset si Labeling

## Ce trebuie stabilit de la inceput

- lista claselor si definitiile lor
- politica de background sau ignore class
- formatul mastilor si conventiile de encoding
- sursa imaginilor si drepturile de folosire
- split strategy pe entitate, timp sau locatie daca e cazul

## QA pentru label-uri

Checklist recomandat:

1. Clasele au definitii fara ambiguitate.
2. Exista exemple pozitive si negative clare.
3. Mastile nu sunt decalate fata de imagini.
4. Label distribution este masurata.
5. Exista audit pe exemple dificile.

## Pentru segmentare

Verifici in plus:

- zone fara eticheta
- margini rupte
- overlap-uri imposibile
- rezolutie si aliniere imagine-masca

## Pentru clasificare

Verifici in plus:

- confuzii intre clase apropiate
- duplicate intre split-uri
- bias de context, nu doar de obiect
