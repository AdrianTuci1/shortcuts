# Arhitectura Pipeline-ului pentru LLM de la Zero

## Componente

| Componenta | Responsabilitate |
|---|---|
| Corpus ingestion | preia surse text, documente, code, metadata |
| Data curation | filtru de calitate, deduplicare, sanitizare |
| Tokenizer pipeline | invata si valideaza vocabularul si encoding-ul |
| Packing pipeline | shard-uri, sequence packing, batching |
| Training engine | pretraining distribuit, checkpointing, resume |
| Evaluation engine | benchmark-uri, perplexity, task eval, safety |
| Release layer | model card, registry, governance |

## Harta logica

```mermaid
flowchart TD
    A["Text sources"] --> B["Curation"]
    B --> C["Tokenizer"]
    C --> D["Prepared token data"]
    D --> E["Distributed training"]
    E --> F["Checkpoints"]
    F --> G["Evaluation + safety"]
    G --> H["Registry / release"]
```

## Decizii importante

- dimensiunea modelului si context window
- strategia tokenizer-ului
- politica de deduplicare
- curriculum sau amestec uniform al datelor
- checkpoint frequency
- criterii de oprire sau selectie a run-ului

## Riscuri majore

- corpus zgomotos sau cu licente neclare
- tokenizer prost adaptat domeniului
- cost de pretraining foarte mare
- evaluare prea ingusta
- lipsa de trasabilitate intre date, config si checkpoint-uri
