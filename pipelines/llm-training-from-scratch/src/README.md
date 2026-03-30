# Src

O organizare recomandata pentru cod:

- `data/` pentru curatare, shard-ing si sampling
- `tokenizer/` pentru training si validare tokenizer
- `models/` pentru definirea arhitecturii si loading
- `training/` pentru loop distribuit, optimizare si checkpointing
- `evaluation/` pentru benchmark-uri, perplexity si analize
- `serving/` pentru export controlat sau adaptare pentru inferenta

Scopul este separarea clara intre pregatirea datelor, training si serving.
