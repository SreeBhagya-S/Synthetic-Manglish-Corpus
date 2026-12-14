# **Synthetic Manglish Corpus of Customer Reviews from Amazon**

CSI Score for the synthetic Manglish reviews in native script: 0.9034212958294366

CSI Score for the Manglish reviews in transliterated form: 0.9007951219242283


### How to save large files in git

Follow the commands 

cd {filepath} eg:/home

sudo apt update

sudo apt install git

sudo apt install make libssl-dev libghc-zlib-dev libcurl4-gnutls-dev libexpat1-dev gettext unzip

curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash

sudo apt-get install git-lfs

git lfs install

git clone {gitrepo_url} 

cd reponame {Datasets}

git lfs track

git add {filename} eg:amazon_fullReviews.csv # COPY file amazon_fullReviews.csv in this folder

git config --global user.email "git mail id" 

git config --global user.name "git username"

git commit -m "Add csv file"

git config --global push.default simple

git push
#while entering password, give your Personal Access Token on GitHub

## Historical Software Environment

The following versions were recovered from the archived
execution outputs of the original implementation notebooks.

| Software | Version |
|----------|---------|
| Python | 3.7 (environment path) |
| googletrans | 3.1.0a0 |
| indic-nlp-library | 0.81 |
| transformers | 4.24.0 |
| spacy | 3.4.3 |
| en_core_web_lg | 3.4.1 |
| indic-transliteration | 2.3.40 |
| huggingface-hub | 0.11.0 |
| tokenizers | 0.13.2 |

These versions document the historical implementation
environment. Complete dependency information was not
preserved for all experimental stages.
# Dataset Licence

## Synthetic Malayalam-English Code-Mixed Corpus

The authors' contributions to the synthetic corpus are
licensed under the Creative Commons Attribution-
NonCommercial-ShareAlike 4.0 International
(CC BY-NC-SA 4.0) licence.

## Original Data Source

Datafiniti – Consumer Reviews of Amazon Products

https://www.kaggle.com/datasets/datafiniti/consumer-reviews-of-amazon-products

Original dataset licence: CC BY-NC-SA 4.0

## Modifications

The original English reviews were processed through
machine translation, bilingual lexical alignment,
named entity recognition, grammatical category-based
substitution and transliteration to generate synthetic
Malayalam-English code-mixed reviews.

## Terms of Use

Users may share and adapt the licensed material under
the following conditions:

- Attribution: Appropriate credit must be provided.
- NonCommercial: The material may not be used for
  commercial purposes under this licence.
- ShareAlike: Adaptations must be distributed under
  the same or a compatible licence.
- Changes must be indicated.

Third-party content remains subject to its applicable
rights and permissions.

This licence applies to the dataset and does not
automatically apply to the software or source code.

## Full Licence

https://creativecommons.org/licenses/by-nc-sa/4.0/

To Create Personal Access Token on GitHub

From your GitHub account, go to Settings => Developer Settings => Personal Access Token => Generate New Token (Give your password) => Fillup the form ( Check all requirements) => click Generate token => Copy the generated Token, it will be something like ghp_sFhFsSHhTzMDreGRLjmks4Tzuzgthdvfsrta.
use this token as the password in the git push command
