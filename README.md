# Lives of the Saints, with Reflections for Every Day in the Year (Benziger, 1894)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762075.svg)](https://doi.org/10.5281/zenodo.24762075)

The short lives of the saints, with a reflection for each day, from the one-volume *Lives of the Saints* compiled from Alban Butler and published by Benziger Brothers: 400 lives in the order of the year.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 132,060 words.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, breaks words across lines, and is not divided into the book's own parts. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with other editions and translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** Gutenberg has other editions of Butler's *Lives*, notably the 12-volume *Lives of the Fathers, Martyrs, and Other Principal Saints*, not this one. sacred-texts.com hosts a text of this edition, without a record of how it was made. This text is divided into one record per day, with its date, and documents its sources.

## Source

- **Edition:** *Lives of the Saints, with Reflections for Every Day in the Year*, compiled from the "Lives of the Saints" by Alban Butler (New York, Cincinnati and Chicago: Benziger Brothers, 1894). In the public domain.
- **Scans** on the Internet Archive:
  - https://archive.org/details/livesofsaintswith00butl
  - https://archive.org/details/livesofsaintswit00butl
  - https://archive.org/details/LivesOfTheSaints1894

## Files

| File | What |
|---|---|
| `lives.json` | 400 lives: `month`, `day`, `title`, `life` (a list of paragraphs) and `reflection` |
| `lives.txt` | The same, as plain text |

## Method

The OCR of every scan was compared word by word by a script. Where the scans disagree, the reading most of them give is kept, or, with two scans, the one that is a real word. Most OCR errors are random, so two scans rarely misread the same word in the same way, and comparing them removes most errors. Running heads, page numbers and words broken across lines were then removed, and the typeface's usual misreadings repaired. The decorated first letter of each life, which OCR drops, was restored, and a few lives were corrected by hand where all three scans failed.

### How clean the text is

The share of lower-case words not in a spelling dictionary is **0.07%**. This is a rough upper bound on the errors: it also counts British spellings, old words, Latin and names.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain.** The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- The days are those of the book, which follows the calendar of its time, not today's.
- The reflections were probably added by the American editor of this edition, John Gilmary Shea, rather than written by Butler.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762075](https://doi.org/10.5281/zenodo.24762075), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762076](https://doi.org/10.5281/zenodo.24762076)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
