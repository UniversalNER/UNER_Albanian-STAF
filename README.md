# UNER_Albanian-STAF

Named-entity annotation of the Universal Dependencies treebank
[UD_Albanian-STAF](https://github.com/UniversalDependencies/UD_Albanian-STAF) under the
[Universal NER (UNER)](https://www.universalner.org/) guidelines, as part of the UNER project.

## Data

| split | sentences | tokens | PER | ORG | LOC | names |
|---|---|---|---|---|---|---|
| train | 160 | 2,879 | 27 | 0 | 4 | 31 |
| dev | 20 | 312 | 1 | 0 | 1 | 2 |
| test | 20 | 372 | 4 | 0 | 4 | 8 |
| **total** | **200** | **3,563** | **32** | **0** | **9** | **41** |

Files: `sq_staf-ud-{train,dev,test}.iob2`, in the layout of the other UNER datasets: token
id, token, UNER label (IOB2), original label (`-`), annotator. Sentences, sentence ids,
tokens and split are UD's (release r2.18). Tokens are UD's syntactic words, so a multi-word
token such as "s'mora" appears as "s'" and "mora", and `# text` is those words joined by
spaces, as in some other UNER datasets; UD's original text is in the treebank itself.

The annotator column is `-` on words outside a name; on names it is `both` where the two
annotators agreed, or the id of the annotator whose label was kept. The annotator ids are
`megi` (Megi Nuhaj) and `alex` (Alex Thomo).

Labels: PER, ORG, LOC. The type OTH, used while annotating (nationalities, languages,
named events), is removed from the released files.

## Source

STAF is fiction: sentences chosen at random from works by seven Albanian-language authors (Dritëro
Agolli, Flutura Açka, Ridvan Dibra, Ismail Kadare, Fatos Kongoli, Enkelejd Lamaj and Rexhep
Qosja), as listed in the treebank's `# source` lines. The treebank was created by Luigi Talamo et al.;
see its README for all contributors.

## Annotation

Both annotators, Albanian speakers, labelled all 200 sentences separately, by hand, with no
automatic draft, under the UNER guidelines and the written Albanian rules in
`albanian-notes.md` (the rules shared with `UNER_Albanian-AlbNER` and
`UNER_Albanian-Wikipedia`). Disagreements were decided together and logged.

## Inter-annotator agreement

Entity-level F1 over this treebank and UD_Albanian-TSA together (260 sentences, 55 names
in the final labels), computed as UNER does (exact span and type, OTH left out): PER 1.000,
ORG 1.000 (one name), LOC 0.938; together 0.981. There are too few names for figures per
treebank or per split.

## Licence

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), like the UD treebank
and most UNER datasets.

## Citation

If you use this dataset, please cite the dataset and the Universal NER paper, and credit the
[UD_Albanian-STAF](https://github.com/UniversalDependencies/UD_Albanian-STAF) treebank, created by
Luigi Talamo et al. A paper describing the Albanian UNER
datasets is in preparation; its citation will replace the first one below.

This dataset:

```
@misc{nuhaj2026unerstaf,
  title={{UNER\_Albanian-STAF}: Named Entity Annotation of the {UD\_Albanian-STAF} Treebank under the {Universal NER} Guidelines},
  author={Megi Nuhaj and Alex Thomo},
  year={2026},
  url={https://github.com/UniversalNER/UNER_Albanian-STAF}
}
```

Universal NER:

```
@inproceedings{
  mayhew2024universal,
  title={{Universal NER}: A Gold-Standard Multilingual Named Entity Recognition Benchmark},
  author={Stephen Mayhew and Terra Blevins and Shuheng Liu and Marek Šuppa and Hila Gonen and Joseph Marvin Imperial and Börje F. Karlsson and Peiqin Lin and Nikola Ljubešić and LJ Miranda and Barbara Plank and Arij Riabi and Yuval Pinter},
  booktitle={Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics (NAACL)},
  year={2024},
  url={https://aclanthology.org/2024.naacl-long.243/}
}
```
