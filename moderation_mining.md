## Moderation_Mining


### Introduction

The idea is to find tweets online that are trying to moderate a twitter discussion. 
When running the website, these can be labeled as moderating or not. For an intuition, a screenshot is
![Labeling Moderation In Delab Software](https://github.com/juliandehne/delab/wiki/moderation_mining/moderation_label_view.png)


### Complete Basic Setup

First complete the [basic setup](https://github.com/juliandehne/delab#basic-setup-and-requirements). 

### Download NLP-requirements

Run the following commands:

```bash 

python -m nltk.downloader twitter_samples
python -m nltk.downloader stopwords
python -m nltk.downloader vader_lexicon

```

