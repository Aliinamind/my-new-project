# SmartStudy AI

Final project for the Building AI course

## Summary

SmartStudy AI is an intelligent study assistant that helps students learn more efficiently by predicting what topics they are likely to forget and recommending personalized revision plans. Building AI course project.

## Background

Many students struggle with inefficient studying and forgetting material over time. This leads to stress, poor performance, and wasted effort.

Problems this idea solves:

* Students forget learned material quickly (forgetting curve)
* Study time is often used inefficiently
* Lack of personalized learning guidance
* Difficulty identifying weak areas

My motivation comes from experiencing ineffective studying methods and seeing how many students rely on guessing what to revise instead of using data.

This topic is important because education impacts everyone, and better learning tools can improve both academic success and well-being.

## How is it used?

A student uses SmartStudy AI through a mobile or web app:

1. The student logs their study sessions or connects the app to learning platforms
2. The system tracks performance (quiz results, time spent, mistakes)
3. AI predicts which topics the student is likely to forget
4. The app recommends what to study and when

Example:

* “You are likely to forget calculus derivatives in 2 days”
* “Review chapter 3 today for best retention”

Users:

* Students (primary users)
* Teachers (optional insights)
* Schools (analytics)

![Study](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Student_Studying.jpg/640px-Student_Studying.jpg)

## Data sources and AI methods

Data sources:

* Study session logs (time, topics)
* Quiz/test results
* User interaction data

AI methods:

* Classification (predict if a topic will be forgotten)
* Regression (predict forgetting time)
* Recommendation systems (suggest what to study next)
* k-nearest neighbors or logistic regression for simple models

Example prototype idea:

```
# Predict if a student will forget a topic
model.fit(X_train, y_train)
prediction = model.predict(new_data)
```

## Challenges

* Requires user data (privacy concerns)
* Predictions may not always be accurate
* Users may not follow recommendations
* Different learning styles are hard to model
* Risk of over-reliance on AI

## What next?

Future improvements:

* Add spaced repetition algorithms
* Integrate with real learning platforms (e.g. Moodle)
* Use more advanced AI (neural networks)
* Add gamification features
* Build a working mobile app prototype

To move forward, I would need:

* More real user data
* UI/UX design skills
* Collaboration with educators

## Acknowledgments

* Inspired by spaced repetition systems like Anki
* Course materials from the Building AI course
* Open datasets on student performance (if used)
* Image: Wikimedia Commons (public domain or CC licensed)

