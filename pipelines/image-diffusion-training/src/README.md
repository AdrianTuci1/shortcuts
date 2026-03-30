# Src

Acest director contine implementarea modulara a pipeline-ului. O impartire recomandata:

- `data/` pentru ingestie, validare, curation si preprocessing
- `models/` pentru componente de model, wrappers si loading
- `training/` pentru loop-uri, optimizer, scheduler, checkpointing
- `evaluation/` pentru sampling, scoring si comparatii intre run-uri
- `utils/` pentru logging, config loading si helpers comuni

Scopul este sa tii shell scripts si notebook-urile la periferie, iar logica principala aici.
