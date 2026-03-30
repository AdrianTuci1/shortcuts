# Workflows pentru Agenti AI

Acest folder contine instructiuni reutilizabile pentru agenti AI care trebuie sa execute task-uri tehnice cap-coada, nu doar sa raspunda cu text. Fiecare workflow este gandit ca document operational: spune ce intra, ce iese, ce trebuie verificat si cum testam rezultatul.

## Continut

| Fisier | Scop |
|---|---|
| `huggingface-model-modal-inference.md` | Descarcare model din Hugging Face, persistare in Modal si testare de inference |
| `azure-agent-etl-automation.md` | Creare de agenti in ecosistemul Azure pentru automatizarea ETL sau a unui DAG si strategia de testare |
| `banking-etl-ml-automation-deployment.md` | Workflow pentru o banca: permisiuni IT, observabilitate, deployment controlat, MLOps si BI de big data |
| `daft-ray-kubernetes-llm-diffusion-training.md` | Workflow pentru Daft pe Ray si Kubernetes, cu ramuri pentru data prep, training de LLM-uri si training/fine-tuning pentru modele de difuzie |

## Conventii pentru noile workflow-uri

Fiecare document nou din acest folder ar trebui sa includa, ideal in ordinea de mai jos:

1. contextul si obiectivul
2. inputurile asteptate de la utilizator sau din mediu
3. outputurile si livrabilele
4. pasii operationali
5. guardrails si riscuri
6. strategia de testare
7. criterii de acceptanta
8. referinte oficiale

## Principii comune

- nu hardcoda secrete, token-uri sau chei in cod
- trateaza workflow-ul ca idempotent, astfel incat rerularea sa nu strice mediul
- separa clar fazele de build, execute si verify
- prefera artefacte persistente pentru modele, date intermediare si rezultate de test
- include observabilitate minima: loguri, erori clare, metrici de latenta sau succes

## Nota despre denumiri

Pentru Azure, in documentatia Microsoft din 2026 apar atat denumiri istorice precum `Azure AI Foundry`, cat si denumiri mai noi precum `Microsoft Foundry` si `Foundry Agent Service`. In workflow-uri am mentionat explicit unde aceasta nomenclatura poate varia, ca sa fie usor de cautat in documentatie si portal.
