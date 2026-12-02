# BPE tokenization and n-gram language models: English vs. Darija

**Status: in progress.** No results yet.

## Question

Does subword tokenization (BPE) help a trigram language model compared with
word-level tokens, and is the effect different for English and Algerian Darija
(including Arabizi, Darija written in Latin letters)?

## Pipeline

corpus -> BPE tokenizer (C++) -> token sequences -> trigram LM (C++) -> bits per character (Python)

Models are compared in bits per character (BPC), not perplexity, because
perplexity depends on the token unit and is not comparable across tokenizations.

## Layout

- `bpe/`: tokenizer (train, encode, decode)
- `ngram/`: trigram LM (add-one, Kneser-Ney)
- `common/`: shared UTF-8 helpers
- `experiments/`: Python scripts for data prep, runs, tables, plots
- `data/`: corpora (not committed)
- `results/`: generated tables and figures

## Data

In progress.

## Results

In progress.

## Limitations

In progress.

---

Developed with AI assistance (Claude Code) for boilerplate, debugging and code review; core algorithms written by me.
