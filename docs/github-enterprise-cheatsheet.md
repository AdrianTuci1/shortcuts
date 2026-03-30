# GitHub Enterprise Cheatsheet

Acest document este gandit ca referinta practica pentru folosirea GitHub la nivel enterprise: colaborare, guvernanta, securitate, automatizare si comenzi uzuale.

## 1. Ce inseamna GitHub in mediul enterprise

La nivel enterprise, GitHub nu este doar locul unde tii codul. Este o platforma centrala pentru:

- versionare si colaborare pe cod
- code review si pull request workflows
- audit, securitate si conformitate
- CI/CD prin GitHub Actions
- management de work item-uri prin Issues si Projects
- politici de acces, branch protection si approval flows

Obiectivul in enterprise este:

- trasabilitate
- control al schimbarilor
- automatizare
- standardizare intre echipe

## 2. Concepte de baza

| Concept | Ce este | De ce conteaza |
|---|---|---|
| repository | spatiul unde stau codul, istoricul si configuratiile | unitatea principala de lucru |
| branch | ramura separata de dezvoltare | izoleaza schimbarile |
| commit | snapshot atomic al modificarilor | baza istoricului si a auditului |
| pull request | propunere de integrare a schimbarilor | review, discutii, validari |
| merge | integrarea unei ramuri in alta | livreaza schimbarile |
| tag | eticheta pe un commit | marcheaza release-uri |
| release | pachet/versionare oficiala | distribuire si comunicare |
| issue | task, bug, improvement | management de lucru |
| action/workflow | automatizare definita in YAML | build, test, deploy, scan |

## 3. Fluxul standard de lucru

```mermaid
flowchart LR
    A["main / trunk"] --> B["feature branch"]
    B --> C["commit-uri locale"]
    C --> D["push pe remote"]
    D --> E["pull request"]
    E --> F["review + checks"]
    F --> G["merge"]
    G --> H["deploy / release"]
```

Flux tipic:

1. sincronizezi branch-ul local cu `main`
2. creezi un branch nou pentru feature sau bugfix
3. faci commit-uri mici si clare
4. impingi branch-ul pe GitHub
5. deschizi pull request
6. treci prin review, checks si approval
7. faci merge conform politicii echipei

## 4. Comenzi Git esentiale folosite cu GitHub

## Initializare si conectare

```bash
git clone git@github.com:org/repo.git
git remote -v
git fetch origin
git status
git branch -a
```

Ce fac:

- `git clone` copiaza repository-ul local
- `git remote -v` arata remote-urile configurate
- `git fetch origin` aduce informatii noi fara merge
- `git status` arata starea curenta a worktree-ului
- `git branch -a` arata branch-uri locale si remote

## Lucru pe branch-uri

```bash
git switch main
git pull origin main
git switch -c feature/add-user-export
git branch
git switch feature/add-user-export
```

Ce fac:

- `git switch main` muta pe branch-ul principal
- `git pull origin main` aduce si integreaza ultimele schimbari
- `git switch -c ...` creeaza si schimba pe branch nou
- `git branch` arata branch-urile locale

## Commit-uri

```bash
git add .
git add src/api/users.ts
git commit -m "Add CSV export for users"
git commit --amend
```

Ce fac:

- `git add .` stage-uie toate modificarile detectate
- `git add <fisier>` stage-uie doar fisierul respectiv
- `git commit -m` creeaza commit cu mesaj
- `git commit --amend` modifica ultimul commit

Reguli bune in enterprise:

- commit-uri mici
- mesaje clare si orientate pe intentie
- evita commit-uri de tip `misc` sau `fix stuff`

## Sincronizare cu remote

```bash
git push origin feature/add-user-export
git pull --rebase origin main
git fetch --all --prune
```

Ce fac:

- `git push origin ...` urca branch-ul pe GitHub
- `git pull --rebase origin main` reaplica commit-urile locale peste ultimul `main`
- `git fetch --all --prune` curata referinte vechi si aduce tot ce e nou

## Istoric si comparatii

```bash
git log --oneline --graph --decorate --all
git diff
git diff --staged
git diff main...feature/add-user-export
git show <commit_sha>
```

Ce fac:

- `git log --oneline --graph --decorate --all` arata istoricul compact si relatiile intre branch-uri
- `git diff` arata modificari nestage-uite
- `git diff --staged` arata ce va intra in commit
- `git diff main...branch` compara branch-ul fata de punctul comun
- `git show` afiseaza detalii despre un commit

## 5. GitHub CLI (`gh`) in viata de zi cu zi

`gh` este foarte util in enterprise pentru a evita click-urile repetitive in UI.

## Autentificare si context

```bash
gh auth login
gh auth status
gh repo view
gh repo clone org/repo
```

## Pull requests

```bash
gh pr create --fill
gh pr list
gh pr view 142
gh pr checkout 142
gh pr diff 142
gh pr merge 142 --squash
```

Ce fac:

- `gh pr create --fill` deschide PR precompletat din commit-uri
- `gh pr list` afiseaza PR-urile curente
- `gh pr view` arata detalii, review-uri si checks
- `gh pr checkout` aduce local branch-ul PR-ului
- `gh pr diff` arata diferenta
- `gh pr merge` face merge din CLI, daca politicile permit

## Issues si Projects

```bash
gh issue list
gh issue view 88
gh issue create --title "Data drift detected" --body "Need investigation"
gh project list --owner org-name
```

## Actions

```bash
gh run list
gh run view <run-id>
gh run watch
gh workflow list
gh workflow view ci.yml
gh workflow run ci.yml
```

Foarte util pentru:

- investigare build-uri picate
- rerulare workflow-uri
- debugging rapid fara sa intri mereu in browser

## 6. Branch strategy in enterprise

Cele mai intalnite modele:

| Model | Cum functioneaza | Cand e bun |
|---|---|---|
| trunk-based development | feature branch-uri scurte integrate rapid in `main` | echipe mature, deploy frecvent |
| Git Flow | `main`, `develop`, `release`, `hotfix` | procese rigide, release-uri planificate |
| release branches | `main` + branch-uri de release pe versiuni | produse cu suport pe mai multe versiuni |

Recomandare moderna:

- `main` sau `trunk` protejat
- feature branch-uri scurte
- release tags si eventual release branches doar cand exista nevoie operationala reala

## 7. Pull request best practices

Un PR bun in enterprise trebuie sa fie:

- suficient de mic pentru review real
- legat de un issue sau ticket
- testat local si in CI
- insotit de context si impact

Structura buna pentru descriere:

- scop
- ce s-a schimbat
- impact
- risc
- pasi de testare
- screenshot-uri sau exemple daca este UI/API

Semnale de risc:

- PR foarte mare
- multe refactorizari amestecate cu bugfix
- lipsa testelor
- schimbari de schema fara plan de rollout

## 8. Politici enterprise uzuale

## Branch protection

De obicei se activeaza:

- interzicere push direct in `main`
- review obligatoriu
- minim 1-2 approvals
- status checks obligatorii
- conversatii rezolvate inainte de merge
- semnare commit-uri daca organizatia o cere

## CODEOWNERS

Fisierul `CODEOWNERS` cere review automat de la echipe sau persoane pentru anumite zone din repo.

Exemplu:

```txt
* @platform-team
/infra/ @devops-team
/services/payments/ @payments-team
```

Beneficii:

- responsabilitate clara
- review specializat
- guvernanta mai buna

## Repository rulesets

Pot impune:

- naming conventions pentru branch-uri
- verificari obligatorii
- restrictii de force push
- restrictii pe tag-uri

## 9. Securitate si conformitate

GitHub Enterprise este des folosit si pentru controale de securitate.

Capabilitati importante:

- Dependabot alerts
- Dependabot version updates
- secret scanning
- code scanning cu CodeQL sau alte tool-uri
- audit log
- SSO si SCIM
- required reviewers pentru zone sensibile

## Dependabot

Ajuta la:

- detectie vulnerabilitati in dependinte
- PR-uri automate pentru actualizari

Ce verifici:

- severitatea vulnerabilitatii
- compatibilitatea update-ului
- impactul in productie

## Secret scanning

Detecteaza:

- token-uri
- chei API
- credentiale expuse accidental

Regula practica:

- nu comite secrete in repo
- foloseste GitHub Secrets, vault-uri sau secret managers

## Code scanning

Analizeaza codul pentru:

- vulnerabilitati
- pattern-uri nesigure
- code smells relevante pentru securitate

## 10. GitHub Actions pe scurt

Un workflow tipic:

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test
```

Ce trebuie sa stii:

- `on` defineste trigger-ul
- `jobs` separa pipeline-ul pe etape logice
- `steps` sunt actiunile efective
- runner-ul poate fi GitHub-hosted sau self-hosted

Utilizari enterprise:

- build si test
- scanare securitate
- lint si quality gates
- deploy controlat pe environment-uri
- approval manual pentru productie

## 11. Environment-uri si deployment governance

In enterprise apare frecvent separarea:

- `dev`
- `test`
- `staging`
- `prod`

GitHub poate impune:

- approval pentru environment-uri critice
- secrets separate pe environment
- deploy gates
- restrictii pe cine poate lansa deployment-ul

## 12. Release management

Comenzi utile:

```bash
git tag v1.8.0
git push origin v1.8.0
gh release create v1.8.0 --generate-notes
gh release view v1.8.0
```

Ce fac:

- `git tag` marcheaza commit-ul ca versiune
- `git push origin <tag>` publica tag-ul
- `gh release create` genereaza release notes si release entry

Practici bune:

- foloseste semantic versioning unde se potriveste
- tine changelog clar
- leaga release-ul de artefacte si pipeline-uri

## 13. Probleme uzuale si comenzi de remediere

## Ai ramas in urma fata de `main`

```bash
git fetch origin
git rebase origin/main
```

Sau, daca echipa prefera merge:

```bash
git fetch origin
git merge origin/main
```

## Ai conflict la rebase

```bash
git status
git add <fisier-rezolvat>
git rebase --continue
git rebase --abort
```

## Ai impins commit-ul gresit

Situatii uzuale:

- daca nu a ajuns pe remote, poti corecta cu `git commit --amend`
- daca a ajuns pe remote si este branch comun, evita rescrierea istoricului fara acord

## Vrei commit-uri mai curate inainte de PR

```bash
git rebase -i origin/main
```

Se foloseste pentru:

- squash
- rename commit messages
- reorder
- eliminarea commit-urilor nerelevante

Atentie:

- nu rescrie istoric partajat fara aliniere cu echipa

## 14. Tipuri de merge

| Tip | Ce face | Cand il folosesti |
|---|---|---|
| merge commit | pastreaza istoricul complet al branch-ului | cand vrei context complet |
| squash merge | comprima toate commit-urile intr-unul | foarte folosit pentru istoric curat |
| rebase and merge | reaplica liniar commit-urile | cand vrei istoric linear fara commit de merge |

In enterprise, squash merge este des preferat pentru:

- istoric curat
- revert mai usor
- PR-uri mai usor de urmarit

## 15. Permisiuni si modele de acces

Niveluri uzuale:

- read
- triage
- write
- maintain
- admin

La nivel organizatie se mai folosesc:

- teams
- nested teams
- enterprise managed users
- SSO enforcement

Principiu important:

- least privilege, adica accesul minim necesar

## 16. Monorepo vs multi-repo

| Model | Avantaje | Riscuri |
|---|---|---|
| monorepo | standardizare, schimbari coordonate, tooling comun | pipeline-uri mai complexe, ownership difuz |
| multi-repo | separare clara, acces izolat, lifecycle independent | duplicare de configuratii, integrare mai grea |

GitHub sustine ambele modele, dar in enterprise trebuie gandite:

- ownership
- viteza CI
- versionarea librariilor interne
- politici de acces

## 17. Integrare cu ticketing si procese enterprise

GitHub se leaga frecvent de:

- Jira
- Azure Boards
- ServiceNow
- Slack / Teams
- registre interne de change management

Practici bune:

- leaga PR-ul de ticket
- foloseste template-uri pentru Issue si PR
- documenteaza rollback-ul pentru schimbari riscante
- automatizeaza cat mai mult din aprobarile repetitive

## 18. Comenzi utile mai avansate

```bash
git blame src/auth/service.ts
git cherry -v origin/main
git reflog
git stash push -m "wip before hotfix"
git stash list
git stash pop
git clean -nd
```

Ce fac:

- `git blame` arata cine a modificat ultima data fiecare linie
- `git cherry -v origin/main` arata commit-uri locale neintegrate
- `git reflog` ajuta la recuperarea HEAD-urilor recente
- `git stash` salveaza temporar schimbari locale
- `git clean -nd` arata ce fisiere neversionate ar fi sterse

`git clean` trebuie folosit cu mare atentie.

## 19. Checklist pentru un workflow enterprise sanatos

- lucreaza pe branch-uri scurte
- protejeaza `main`
- foloseste PR-uri mici
- cere review de la code owners
- ruleaza CI obligatoriu
- activeaza secret scanning si dependency scanning
- foloseste template-uri pentru issue si PR
- tine release-uri si changelog-uri clare
- separa environment-urile si secretele
- documenteaza rollback si incident ownership

## 20. Cand folosesti UI-ul GitHub si cand folosesti CLI-ul

Preferi UI-ul pentru:

- review vizual
- discutii pe linii de cod
- administrare repo, teams, rulesets
- analiza securitatii si dashboards

Preferi CLI-ul pentru:

- creare rapida de PR-uri si issue-uri
- inspectie Actions
- scripting si automatizari
- lucru repetitiv in mai multe repo-uri

## 21. Rezumat scurt

GitHub in enterprise inseamna mai mult decat `git push`. Inseamna control asupra schimbarii, validare, audit, securitate si automatizare. Daca stapanesti bine branch-urile, PR-urile, Actions, politicile de protectie si comenzile `git` + `gh`, poti lucra eficient chiar si in organizatii mari si reglementate.
