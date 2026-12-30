# Student dropout: explaining an early-warning model

Some students drop out, and a university would like to know early who might need help. A model can guess that. But if it only says "this student will drop out", nobody knows why, or how sure it is, or what to do about it.

That is what we worked on in this project. It was a group project for the Explainable AI course at Stockholm University in autumn 2026. We trained the model on 4,424 real students, and then spent most of our time asking if we could trust what it says.

Everything is in one notebook: [student_dropout.ipynb](student_dropout.ipynb). You can read it here on GitHub with all the results.

## What we found

**How early can you tell?** We trained one model on what is known when a student enrols, and one that also sees the results of the first two semesters. On students the models had never seen, the AUC was 0.85 for the first and 0.93 for the second (0.5 is guessing). At enrolment, the strongest sign was unpaid fees.

![The most important variables in both models](figures/importance.png)

**What would change the prediction?** We picked three students the model expected to drop out and looked for the smallest change that would turn the prediction around. We only allowed things the student or the school can do something about, like fees or a scholarship. Never age, gender or family. For one student, paying the fees was enough. Another one needed four changes at once, and even that only worked in 2 of the 6 models we tried.

![What would change the prediction for three students](figures/what_would_change_it.png)

**Do age and admission grade matter?** The grade only a little. Age more: the risk goes up by about 12 points between 20 and 26, and then stays flat.

**When is the model sure?** This was my part. I used a method called conformal prediction, which lets the model say "I can't tell". I asked for 90% coverage. With one limit for everyone it looked fine in total, but it only covered 78% of the students who really dropped out, and those are the ones you want to find. With a separate limit for each group it covered 94% of them, and about 90% when I repeated it on 500 different splits. The price is that the model says "I can't tell" for 46% of the students.

![When the model is sure and when it is not](figures/confidence.png)

## What it does not show

- It shows what the model uses, not why students drop out. Unpaid fees can be a sign of money problems, so paying them may not keep someone in school.
- The fee status may have been recorded later in the year, so the early model could know a bit more than it should.
- The model uses gender and age. That is a fairness problem if a school wants to use it for real.

## Run it

Open the notebook in Google Colab and choose *Run all*. It takes about 15 minutes, and the data is downloaded by itself. To run it on your own computer, use Python 3.13:

```
pip install -r requirements.txt
jupyter notebook student_dropout.ipynb
```


## Data

[Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) by Realinho and others, from the UCI Machine Learning Repository, licence CC BY 4.0.

## License

You're welcome to read the code and learn from it. If you'd like to use it in your own project, please send us a message first. We're happy to hear from you. The details are in the [LICENSE](LICENSE) file. The data has its own license, see above.
