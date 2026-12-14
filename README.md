# Supplementary word alignment evaluation • IJAACS-299072

Section 3.3 and Table 3 use one consolidated reference of 100 English–Malayalam review pairs. The archived VERIFIED field is the scoring flag. The archive does not establish independent double annotation or human adjudication. No inter-annotator agreement is claimed.

## Files and conventions

- alignment_gold_verified_100.csv contains 688 sure links and 444 additional possible links. Each i-j pair uses zero-based English and Malayalam whitespace-token indices, respectively. A semicolon separates links. Preserve these columns as text when importing into spreadsheet software.
- alignment_reference_completeness.csv reports token coverage by source row.
- 03_alignment_threshold_results.csv gives all 18 results (two methods at nine thresholds). Strict precision, recall and F1 use sure links. AER also credits possible links.
- Notebook 03 implements contextual LaBSE alignment (hidden layer 8). This supplementary evaluation did not regenerate the published synthetic corpus.

## Scoring in Google Colab

Upload alignment_gold_verified_100.csv to /content/ before running notebook 03. Use the supplied reference for scoring. The generated blank template is for new annotation only. Check that both methods report 100 scored pairs and 688 sure links. Results are written to /content/manglish_revision_outputs/alignment_03/. Network access and model downloads are required. A GPU is recommended.

## Source and terms

source_row is the zero-based row in Datasets/amazon_eng_mal_parallelreviews.csv in https://github.com/SreeBhagya-S/Synthetic-Manglish-Corpus (checked at commit 8fee5c22a7a6c08ad573f8293ed6b4b01bbf836d).
Original reviews from Datafiniti, Consumer Reviews of Amazon Products, https://www.kaggle.com/datasets/datafiniti/consumer-reviews-of-amazon-products . The dataset incorporates Malayalam translations, token indices and alignment annotations. See the repository's dataset terms and https://creativecommons.org/licenses/by-nc-sa/4.0/ . Third-party rights remain applicable. The dataset licence does not cover notebook code.
