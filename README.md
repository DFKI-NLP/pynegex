# PyNegEx

PyNegEx is a PyPI modular package based on Chapman's NegEx implementation. NegEx is a rule-based algorithm to detect assertion in clinical texts.

Motivation behind PyNegEx is to provide the community with a modern python packaging for the algorithm to guarantee easy usage and a space for better maintainability, e.g. add support for other languages.

## Requirements

Tested so far on:

- Python 3.8+

## Install

```sh
pip install pynegex
```

## Usage

```python
import pynegex

pynegex.run(text="patient hat kein Fieber",
            ent_tag="Fieber",
            triggerset_name="cotik-de",
            )
# ['negated', 'patient [PREN]hat kein[PREN] [NEGATED]Fieber[NEGATED]']
```

Supported languages are specificed with `triggerset_name`:

- `'en'` or `'chapman-en'` for English
- `'de'` or `'cotik-de'` for German

Speculation is enabled by default, but you can change it by passing `speculation=False`.

## Modifications

PyNegex uses the original implementation by Chapman with support for German (triggerset by Cotik etal 2016). PyNegEx includes hotfixes for known issues with the original implementation (for more details see [CHANGELOG](CHANGELOG))

## Credits & License

PyNegEx contains code parts that are released in compliance with their original license.
These code parts are anything originated from original distirbuted negex repo.

Furthermore, credits for the other languages support:

- German: Viviana Cotik, Roland Roller, Feiyu Xu, Hans Uszkoreit, Klemens Budde, Danilo Schmidt (2016). [Negation Detection in Clinical Reports Written in German](https://aclanthology.org/W16-5113/). In *Proceedings of the Fifth Workshop on Building and Evaluating Resources for Biomedical Text Mining (BioTxtM2016)*, pages 115–124, Osaka, Japan.

## Citation

PyNegEx was implemented as part of the following work. If you use PyNegEx, please cite:

Mohammed Bin Sumait, Aleksandra Gabryszak, Leonhard Hennig, Roland Roller (2023). [Factuality Detection using Machine Translation – a Use Case for German Clinical Text](https://aclanthology.org/2023.konvens-main.9/). In *Proceedings of the 19th Conference on Natural Language Processing (KONVENS 2023)*, pages 85–92, Ingolstadt, Germany.

```bibtex
@inproceedings{bin-sumait-etal-2023-factuality,
    title = "Factuality Detection using Machine Translation {--} a Use Case for {G}erman Clinical Text",
    author = "Bin Sumait, Mohammed and Gabryszak, Aleksandra and Hennig, Leonhard and Roller, Roland A.",
    booktitle = "Proceedings of the 19th Conference on Natural Language Processing (KONVENS 2023)",
    month = sep,
    year = "2023",
    address = "Ingolstadt, Germany",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2023.konvens-main.9/",
    pages = "85--92"
}

@inproceedings{cotik-etal-2016-negation,
    title = "Negation Detection in Clinical Reports Written in {G}erman",
    author = "Cotik, Viviana and Roller, Roland and Xu, Feiyu and Uszkoreit, Hans and Budde, Klemens and Schmidt, Danilo",
    booktitle = "Proceedings of the Fifth Workshop on Building and Evaluating Resources for Biomedical Text Mining ({B}io{T}xt{M}2016)",
    month = dec,
    year = "2016",
    address = "Osaka, Japan",
    publisher = "The COLING 2016 Organizing Committee",
    url = "https://aclanthology.org/W16-5113/",
    pages = "115--124"
}
```

## CONTRIBUTIONS

Feel free to support this package by adding support for other languages.
