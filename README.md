# COPG-Bench

**Benchmarking and Diagnosing Constrained Open-Ended Patent Generation**  
Enbo Wang, Wenzhi Liu, and Muyun Yang · AAAI 2027

COPG-Bench contains 400 English-language tasks derived from U.S. patents on AI-related inventions published in May 2026. Each task gives a problem (P), an expected effect (E), and key technical concepts (T). The goal is to design a technical solution and describe it consistently in a patent draft.

## Data and evaluation

| File | Contents |
| --- | --- |
| [pets.jsonl](data/pets.jsonl) | 400 inputs with `id`, `problem`, `expected_effect`, and `key_technical_concepts`. |
| [patent_sources.jsonl](data/patent_sources.jsonl) | Source publication numbers, titles, and Google Patents links, matched by `id`. |
| [evaluation_criteria.md](evaluation_criteria.md) | COPG-Eval's 31 semantic criteria, eight format checks, and scoring rules. |

Both data files use UTF-8 JSON Lines, with one record per line. Give the generator only the three PET fields. Evaluate the resulting draft against the same PET. Keep the source index separate for provenance, since different solutions can satisfy the same requirements.

## Citation

```bibtex
@inproceedings{wang2027copgbench,
  title     = {{COPG-Bench}: Benchmarking and Diagnosing Constrained Open-Ended Patent Generation},
  author    = {Wang, Enbo and Liu, Wenzhi and Yang, Muyun},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## License

The authors' original contributions to the dataset and evaluation criteria are available under [CC BY 4.0](LICENSE-DATA). The linked patent documents retain their own terms.
