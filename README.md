# CroPIEs-1k: Croatian Potentially Idiomatic Expressions Dataset

**CroPIEs-1k** is an expert-annotated dataset of 1,000 Croatian corpus concordances for **literal vs. idiomatic disambiguation** of potentially idiomatic expressions (PIEs). This repository contains the dataset and the prompts used in the experiments reported in:

> Beliga, S., Filipović Petrović, I., & Meštrović, A. (2026). *Injecting Structured Lexicographic Knowledge into LLMs for Non-Literal Expression Disambiguation: A Controlled Study on Croatian.* In Proceedings of Learning Non-Literal Expressions with Small Data @ LREC 2026 (pp. 21–30). Palma de Mallorca: ELRA. https://doi.org/10.63317/4s8wcqht63fc

## Dataset

- **Source corpus:** Croatian web corpus CLASSLA-web.hr 2.0, part of the [CLASSLA-web 2.0 collection](http://hdl.handle.net/11356/2079) (CLARIN.SI, CC0), accessed via the CLARIN.SI NoSketch Engine concordancer. All instances are authentic corpus attestations, not synthetic data.
- **Size:** 10 verb-based phraseological units × 100 randomly sampled concordances = **1,000 instances**.
- **Context:** KWIC concordance lines with ±100 characters of left and right context.
- **Annotation:** each instance was manually annotated by an expert linguist in Croatian phraseology as *Literal* (compositional) or *Idiomatic* (phraseological).

| File | Expression (Croatian) | Literal gloss | Idiomatic meaning |
|---|---|---|---|
| `Data/1.csv` | bacati mrvice | to throw crumbs | to offer small concessions in order to appease someone |
| `Data/2.csv` | okrenuti leđa | to turn one's back | to abandon or withdraw support |
| `Data/3.csv` | isplivati na površinu | to float to the surface | to become visible or publicly known |
| `Data/4.csv` | dati crveni karton | to give a red card | to remove someone from a political or institutional position |
| `Data/5.csv` | graditi mostove | to build bridges | to promote cooperation or reconciliation |
| `Data/6.csv` | biti u sjeni | to be in the shadow | to remain overshadowed or unnoticed |
| `Data/7.csv` | naletjeti na minu | to run into a mine | to encounter an unexpected hidden problem |
| `Data/8.csv` | biti u komi | to be in a coma | to be in a state of lethargy or inactivity |
| `Data/9.csv` | stati na noge | to stand on one's feet | to recover or regain stability |
| `Data/10.csv` | znati koliko je sati | to know what time it is | to know what is going on |

### Format

Each file is a semicolon-separated CSV (UTF-8) with two columns:

| Column | Description |
|---|---|
| `konkordancija` | concordance line containing the expression |
| `gold_label` | `frazeolosko` = Idiomatic, `doslovno` = Literal |

## Prompts

The `Prompts/` folder contains the prompt templates for the four experimental conditions:

| File | Condition |
|---|---|
| `prompt_baseline.txt` | baseline, no external knowledge |
| `prompt_RAG_def.txt` | RAG with dictionary definitions |
| `prompt_RAG_exs.txt` | RAG with curated usage examples |
| `prompt_RAG_def+exs.txt` | RAG with definitions and examples |

Lexicographic knowledge for RAG was drawn from the [Online Dictionary of Croatian Idioms](https://lexonomy.elex.is/#/frazeoloskirjecnikhr) (Croatian Academy of Sciences and Arts). Experiments were run with the open-weight models [GaMS-2B-Instruct](https://huggingface.co/cjvt/GaMS-2B-Instruct) and [GaMS-9B-Instruct](https://huggingface.co/cjvt/GaMS-9B-Instruct).

## How to cite

If you use this dataset or the prompts, please cite our paper:

```bibtex
@inproceedings{beliga-etal-2026-injecting,
  title     = {Injecting Structured Lexicographic Knowledge into {LLM}s for Non-Literal Expression Disambiguation: A Controlled Study on {C}roatian},
  author    = {Beliga, Slobodan and Filipovi{\'c} Petrovi{\'c}, Ivana and Me{\v{s}}trovi{\'c}, Ana},
  editor    = {Egg, Markus and Kordoni, Valia},
  booktitle = {Proceedings of Learning Non-Literal Expressions with Small Data @ LREC 2026},
  pages     = {21--30},
  year      = {2026},
  address   = {Palma de Mallorca, Spain},
  publisher = {ELRA Language Resources Association},
  doi       = {10.63317/4s8wcqht63fc}
}
```

## License

The dataset and prompts are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. You are free to share and adapt the material for any purpose, provided you give appropriate credit by citing the paper above.

## Acknowledgements

This research was supported by the project *Hybrid AI Approaches to Natural Language Processing and Knowledge Generation – HyAI* (uniri-iz-25-215), funded by the European Union – NextGenerationEU.

## Contact

Slobodan Beliga, Faculty of Informatics and Digital Technologies, University of Rijeka, Croatia
sbeliga@uniri.hr
