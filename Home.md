1. [Introduction](#introduction)
2. [Dataset](#dataset)
3. [Terminology Used](#terminology-used)
4. [Features](#features)
5. [Feature Engineering](#feature-engineering)
6. [Models](#models)
7. [Conclusion](#conclusion)

# Introduction

![Baseball](https://media.istockphoto.com/id/1190211599/vector/baseball-game-flat-banner-vector-template.jpg?s=612x612&w=0&k=20&c=7HdDIMrU34GievWhJqCZC_z0vEyIf0Q1XupVs4ZwBqI=)

### <a href="https://en.wikipedia.org/wiki/Baseball#History" target="_blank">Baseball</a>

The main objective of this project is to predict whether HomeTeam wins for a baseball game.
This would provide insight and analysis to fans, bettors, and analysts. By using statistical models and historical
data , predictions can help individuals make informed decisions when it comes to betting on games or simply just to
understand the potential outcome.

![Betting](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSdj_OUQmcOUG9ZzbF8dipBXVPe-7fzYopW3g&usqp=CAU)

Based on historical data from 2008 to 2012, several features have been engineered using the baseball statistics
from <a href="https://en.wikipedia.org/wiki/Baseball_statistics" target="_blank">Wikipedia</a> and
<a href="https://www.mlb.com/glossary/advanced-stats" target="_blank">MLB</a>. I will discuss how these features
have been developed in detail later in this project, some performed good and most not so good. That is how it is,
creating anything that relate to our objective and testing whether it is actually good, would yield better
results.

One of the top priorities is the reproducibility of this project with the exact results that have been discussed
below. Code has been developed in Python, and Mariadb was used to play with the data, loading the dataset, and
creating features. Reproducibility is ensured by setting this entire project to run in docker. Cloning this
repository and running

`docker-compose up`

will build the required docker images, run the containers, and generate the output
inside your repo to `Backup/Output`
