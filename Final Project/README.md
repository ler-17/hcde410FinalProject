Dialect and Archaic Features in the Gutenberg Poetry Corpus

A final project for HCDE 410, through the University of Washington
Author: Lauren Roberts

## Overview

The purpose of this project is to describe the langauge varieties represented in the Gutenberg Poetry Corpus and how its linguistic composition might introduce algorithmic bias in creative computational langague models. 

The product of this analysis is a summary of the presense of different langauge varieties in the corpus, a written analysis of how this composition might introduce bias, and recommendations for improving the linguistic diversity of creative computational language models.

### Research questions

1. How are dialect-marked and archaic lexical features distributed across the Gutenberg Poetry Corpus, and how does this vary by era?
2. What do these distributions suggest about which English varieties a generator trained on it would reproduce or omit?

### Summary of findings

- The corpus is dominated by 19th and early 20th century verse. About 41% of lines come from authors active 1850-1950, and about a quarter could not be dated.
- Archaic forms are common (about 7% of lines) and persist through the 1800s, which suggests a poetic register more than a historical stage of English.
- Scots markers are present but concentrated in one era and probably a few works. AAVE and Southern markers are rare and driven by a few word families. Irish and Welsh markers are at or near the noise floor.
- Early Irish and Welsh results were driven by Scottish poets whose spellings overlap with those lists, showing that orthographic markers alone cannot reliably separate varieties that share a respelling convention.
- No generator was tested, so implications for text generation are hypotheses, not demonstrated outcomes.

See `Final Report.ipynb` for the full results and limitations. 

File list:

# Project Files

| File | Description |
|:---|:---|
| `Final Report.ipynb` | The written report for the project. It covers the introduction and motivation, background and related work, methodology, findings, discussion (including limitations), and conclusion, with the key tables and figures. |
| `LICENSE` | The MIT License, which covers the code and written materials in this repository. It does not cover the Gutenberg Poetry Corpus or Gutenberg, Dammit datasets, which keep their own licenses. |
| `Project Code.ipynb` | The annotated analysis code. It contains the data cleaning (duplicate detection), marker matching, era assignment, robustness checks, and figure generation, with comments explaining each step so the results can be reproduced by rerunning the notebook in order. |
| `Stakeholders.ipynb` | A discussion of what the findings mean for different stakeholders, such as developers of poetry generation tools, researchers who use the corpus, and communities whose language varieties are under-represented. |

# Data Folder Contents

### Source data

| File | Description |
|:---|:---|
| `poetry.ndjson` | The Gutenberg Poetry Corpus (Parrish), newline-delimited JSON with one line of poetry per record. Each record has the line text (`s`) and the Gutenberg ID of its source work (`gid`). Not modified. |
| `gutenberg-metadata.json` | The Gutenberg, Dammit metadata (Parrish) for all Project Gutenberg works. It includes author, birth and death years, language, title, and Gutenberg ID. Not modified. |

### Processed data

| File | Description |
|:---|:---|
| `metadata_poetry_only.csv` | The metadata filtered to works that appear in the poetry corpus, with duplicate works removed and a normalized integer ID column (`gid_int`). This file feeds the language and era analyses. |
| `wordlist.csv` | An earlier version of the marker word list, with one column per dialect category. Cells hold word families, with variants separated by slashes (e.g. `thee/thou/thy`). Kept for reference. |
| `wordlist_v3.csv` | The final marker word list used in the analysis. It has seven categories (Archaic, Scots, Irish, Welsh, British, Southern, AAVE), with *frae* and *o't* assigned to Scots only. |

### Results

| File | Description |
|:---|:---|
| `era_df_v2.csv` | Marker prevalence by category and era from an earlier run, saved before the word list was revised. Columns include lines, share of lines with at least one marker, matches per 1,000 lines, and the same measures excluding the most frequent family. Kept for comparison. |
| `top_works_v2.csv` | The works contributing the most matched lines in each category, from the earlier run. This is the version that showed Scottish poets driving the Irish and Welsh matches. |
| `top_works_v3.csv` | The same table after the word list revision and duplicate removal. |

### Figures

| File | Description |
|:---|:---|
| `fig1_era_breakdown.png` | The corpus by estimated era of author activity, showing files and lines side by side, with undated works in gray. |
| `fig2_dialect_by_era.png` | Share of lines containing at least one marker, by era, with one panel per category and each panel on its own y-axis. The dashed line shows the rate with the most frequent marker family removed. |
| `fig2b_dialect_by_era_shared_axes` | The same measure with all categories except Archaic on a shared y-axis, so bar heights are comparable across panels. Numbers above bars are matched-line counts. |

## Methods in brief

1. **Cleaning.** Lines of 25 or more characters were fingerprinted, and works sharing at least 80% of the smaller work's lines with another were grouped, keeping the most complete copy. [N works and M lines excluded.] No other cleaning was done.
2. **Composition.** Each work was assigned one representative year (the midpoint of the author's lifespan, or birth + 35 / death − 35 when only one date was known), then binned into 50-year eras. Undated works were kept as their own row.
3. **Marker matching.** Seven word lists were matched as whole words, case-insensitively, with apostrophes normalized. Variants separated by slashes count as one family. Two measures were reported: the share of lines with at least one marker, and matches per 1,000 lines.
4. **Robustness.** Each category was recomputed without its most frequent family, pre-1750 AAVE and Southern rates served as a noise floor, and a top-works diagnostic identified single works driving results.
5. **Validation.** [Describe your hand-labeled sample and precision results, or note that it is unfinished.]

## How to run

1. Install Python 3 with `pandas`, `numpy`, and `matplotlib`.
2. Download the two datasets (links below) and place them in `data/` as `poetry.ndjson` and `gutenberg-metadata.json`. If your copy of the corpus is gzipped, the code also accepts `.gz`.
3. Open `Project Code.ipynb` and **run all cells in order from top to bottom**. The cleaning cell must run first, because later steps depend on the set of excluded works it produces.
4. The corpus is read one line at a time and only small counters are kept in memory, so the notebook runs within a 2,000 MB memory limit. The full pass over the corpus takes a few minutes.

## Data sources and licensing

- **Gutenberg Poetry Corpus:** Allison Parrish. https://github.com/aparrish/gutenberg-poetry-corpus
- **Gutenberg, Dammit:** Allison Parrish. https://github.com/aparrish/gutenberg-dammit/
- The underlying texts come from Project Gutenberg. [State each repository's license as written in its README. The underlying texts being US public domain does not automatically determine the terms of the compiled datasets.]
- **Code and written materials** in this repository are released under the MIT License (see `LICENSE`).
- Some marker words came from Lahti, D. (2018), "Talk Like a Highlander – 1000 Archaic and Scottish Words from the Works of Sir Walter Scott," Great Lit (CUNY Commons). [Add the source for each marker in the marker table.]

## Limitations
- Only spelling and word choice were measured, not grammar, phonology, or context.
- The marker lists are illustrative and differ in size and kind, so rates are not comparable across categories. Not every marker has a peer-reviewed source.
- Many markers are ambiguous: archaic, poetic contractions, shared across varieties, or ordinary words in other languages. OCR errors and non-English passages were not audited.
- Era describes the author, not the publication. Translations are dated by the original author, anthologies by their editor, and a quarter of lines are undated.
- Only duplicate works were checked. Anthologies, line-level junk, and metadata errors were not audited.
- Several categories depend on one word family or a few works, and many cells have very few matched lines.
- Author backgrounds are unknown, so insider representations cannot be separated from outsider representations or caricature.
- Low counts show that these spellings are rare in the corpus, not that the varieties are absent from English.
- The corpus reflects who was published and digitized, mostly educated, Western, male authors writing before the 1920s.

## Ethical considerations

The project uses open historical text and no human subjects. "Non-standard" is used as a descriptive term, not a judgment of correctness. Matches for African American and other marginalized varieties are treated as representations of speech by authors of unknown background, not transcriptions, and are limited to documented literary respellings. Potentially offensive or stereotyped dialect material is quoted as little as possible.

## References

[1] https://posts.decontextualize.com/language-models-poetry/
[2] https://cdt.org/insights/mixed-messages-the-limits-of-automated-social-media-content-analysis/
[3] https://aclanthology.org/2024.emnlp-main.750/
[4] Jacobs, A.M. [add full citation]
[5] Messner and Lippincott [add full citation]