## Moderation_Mining


### Introduction

The idea is to find tweets online that are trying to moderate a twitter discussion. 
When running the website, these can be labeled as moderating or not. For an intuition, a screenshot is here:
![moderation_label_view](https://user-images.githubusercontent.com/22906595/169798741-16bef15d-68f9-41fd-b923-5dbaa515f75e.png)


### Complete Basic Setup

First complete the [basic setup](https://github.com/juliandehne/delab#basic-setup-and-requirements). 

### Download NLP-requirements

Run the following commands:

```bash 

python -m nltk.downloader twitter_samples
python -m nltk.downloader stopwords
python -m nltk.downloader vader_lexicon

```

