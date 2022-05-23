## NCE Documentation

The [Project Structure](work_pipeline.pdf) diagram below  the general idea of the experiment.

1. First intolerant tweets are downloaded, then labeled and tweets are sent out afterwards. The [ER-Diagram](delab_twintolerancerating.png) shows the databasestructure. The download for the intolerant tweet runs as a django-background task on a daily basis.
2. The downloaded tweets are linked to a simplerequest object that holds the query used and the general topic. From these tweets there is a 1:1 relationship to candidates that could be considered intolerant (based on slurs occuring at the moment).
3. After labeling the candidate (the label is stored in twintolerancerating) the delab_intolerance_answer entry is created which contains alternative answers to the intolerant tweet.
4. The intoleranceanswervalidation table holds the entries when one or more researchers have reviewed the generated answers and the intolerant tweet and have given their ok with sending out the generated response.

### Run the Experiment

1. Run the website as described [here](https://github.com/juliandehne/delab#running-the-project-as-a-website)

2. Label the tweets as intolerant or not on the website
![screenshot1](https://user-images.githubusercontent.com/22906595/169826475-5fdf1d51-a99e-4842-94e5-333f5061e7c1.png)

3. Validate the answers as acceptable or not (the data is faked in this screenshot, so no privacy rights or twitter contracts are broken)
![screenshot2](https://user-images.githubusercontent.com/22906595/169826501-bb602d41-f145-41e3-befc-2ea799c5a834.png)

4. Have a look on the twitter account who is posting (https://twitter.com/DeliberationAi/with_replies)


