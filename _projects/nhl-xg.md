---
title: NHL expected goals (xG) analytics platform
order: 20
image: projects/nhl-xg.svg
---
Expected goals (xG) is a measure of shot quality: an estimate of how likely a shot is to become a goal, given the context in which it was taken. This project is an end-to-end machine learning pipeline to predict shot quality in NHL games, from data ingestion, cleaning and feature engineering to a deployed model with an interactive dashboard.

The models are trained on shot-context features such as the distance and angle to the net and the game state. The project compares boosted trees, neural networks, logistic regression and SVM models, using ROC/AUC metrics and calibration analysis. Calibration matters here because xG is meant to be read as a probability, not just as a ranking of shots.

The final model is deployed as a Flask REST API in Docker, and a Streamlit dashboard connects to it for interactive analytics.

_Tools:_ Scikit-learn, Flask, Docker, Streamlit. _Date:_ December 2025.

_Links:_ [code](https://github.com/d1amondb0t/ift-6758-m1), [blog post](https://saleemibrahim1212.github.io/blogpost-template/).
