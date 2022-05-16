# Welcome to the whowhatwhy wiki!

## Literatur overview

[NLP-Tools](nlp-tools.md)

## NCE Documentation

The project structure diagram below shows the general idea of the experiment. First intolerant tweets are downloaded, then labeled and tweets are sent out afterwards. The ER-Diagram shows the databasestructure. The downloaded tweets are linked to a simplerequest object that holds the query used and the general topic. From these tweets there is a 1:1 relationship to candidates that could be considered intolerant (based on slurs occuring at the moment). After labeling the candidate (the label is stored in twintolerancerating) the delab_intolerance_answer entry is created which contains alternative answers to the intolerant tweet. The intoleranceanswervalidation table holds the entries when one or more researchers have reviewed the generated answers and the intolerant tweet and have given their ok with sending out the generated response.

* [Project Structure](work_pipeline.pdf)
* [ER-Diagram](delab_twintolerancerating.png)