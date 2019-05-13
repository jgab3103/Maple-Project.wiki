While **Maple** is predominantly geared to being a UI solution, if you are planning to scale, I would suggest some kind of variation of the architecture below. If you are setting up a standard environment for doing data science to scale, I would suggest the kind of set up below, but **Maple** is pretty plug and play components to manage typical data engineering and data science processes, microservices, api-first approach. Below is a high overview of the project's achitecture. 

![](https://github.com/jgab3103/maple-project/blob/master/Blank%20Diagram%20(3).png)

For ETL / ITL I tend to use R at the moment, as <a href="#">Dplyr</a> is such a powerful library. If you want to use Python, or even SSIS, clean code, and version controlled your data prep code. R has alot of maturity. This will depend, for example if you are using Google cloud storage to SQL you will. In many environments, MS SQL cluster. In older school environments. 

But overall, I would suggest this kind of architecture. Some kind of blob storage, some kind of pushing to SQL DBs, a web API layer. Maple itself has a Data API, so you might be calling this data during the staging process. It also has inbuilt logging and will. 

This is really the simplest set up, beyond that the next intergration I tend to come across is using something like elasticDB


![](https://github.com/jgab3103/maple-project/blob/master/MAPLE%20ERD.png)

