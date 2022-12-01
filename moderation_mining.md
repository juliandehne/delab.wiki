## Moderation_Mining

**Warnning: Deprecated. This is the old formula based approach for moderation mining. Currently we are using a phrase based approach.**

### Introduction

The idea is to find tweets online that are trying to moderate a twitter discussion. 
When running the website, these can be labeled as moderating or not. For an intuition, a screenshot is here:
![moderation_label_view](https://user-images.githubusercontent.com/22906595/169798741-16bef15d-68f9-41fd-b923-5dbaa515f75e.png)


### Complete Basic Setup

First complete the [basic setup](https://github.com/juliandehne/delab#basic-setup-and-requirements). 

### Download NLP-requirements

1. Run the following commands:

```bash 

python -m nltk.downloader twitter_samples
python -m nltk.downloader stopwords
python -m nltk.downloader vader_lexicon

```

2. Download the sentence-transformer models used for bertopic:

At the time of writing this they are available here: https://public.ukp.informatik.tu-darmstadt.de/reimers/sentence-transformers/v0.2/ and in the delab project share under topic_modelling

- download distiluse-base-multilingual-cased-v2
- download all-mpnet-base-v2
- unpack the files in the home directory so they can be found under the same name
- (alternative) change the bertopic models to 'sentence-transformers/all-mpnet-base-v2' in the method 
  get_embedding_model(language) in the train_topic_model.py file in delab/topic. This will lead to downloading the 
  model. However. When running this code regularly, the server will at some point forbid another download. 

3. (optional) configure your python torch installation to support CUDA in order to use the GPU which improves the 
   performance drastically

### Download Twitter Data

1. Option A: Start the website as described [here](https://github.com/juliandehne/delab#running-the-project-as-a-website). Use the Query Tab to download Twitter Data. It will be 
   stored in the postgres db. This way is preferable as the website is needed anyways to label the data in the 
   following steps.  
2. Option B: Run the command: python manage.py runscript download_conversations 

### Run the analytics script

1. (optional) The pipeline will be run for the data that is in available on the postgres_port. In the normal 
   circumstances, 
   this 
is the data that you downloaded when hosting the website. However, if you intend on analyzing the data on the server 
you need to create a port forwarding of the 5432 port. 
2. Run the command 'python manage.py runscript pipeline [--script-args [v0.0.1] [True|False] [twitter|reddit]]'. The first script argument is the version of the experiment run. This should correspond to the version selected when downloading the data in the web interface. The second argument asks whether the topic model should be retrained based on the new data. The third argument asks whether twitter or reddit data in the database should be used.  This will fill the delab_twcandidate table with possible candidates that are moderating based on a this formula:

![moderator_indesx](https://user-images.githubusercontent.com/22906595/169807208-87c65623-8c9f-458c-8479-694555fbdba2.jpg)

The formula calculates the sentiment before and after each tweet, the number of different authors before and after the tweet. The number of deleted or banned tweets before and after, and the variance of the topics before and after each tweet, finally it takes into account the sentiment of the tweet itself. The arguments, ethotical attacks as well as the bans that are included in the formula are not implemented yet.

### Label/Validate Candidates as moderating/or not

1. Run the website 
2. Go to "labeling moderation" as shown in the screenshot in the beginning
3. Analyze the results with the jupyter notebook (notebooks/weekly_6.ipynb) or have a look [here](https://github.com/juliandehne/delab/blob/master/notebooks/weekly_6.ipynb)