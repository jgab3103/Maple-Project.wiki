There are of course many different ways to set up these types of applications and the overall approach here is very simple, so you may have your own way and that is fine, using Docker. There are both lots of different ways to set up Django applications, everybody has an opinion and that is fine. I will provide the standard steps for cloud deployment, beyond that I would suggest if you are using many data apis, Kubernetes, and I will leave that. 

## Deploying to Digital Ocean

This deployment will use Docker on Digital Ocean usilise <b>Postgres</b>, <b>Nginx</b>, <b>Gunicorn</b>, and a Shiny server

For the sake of production, , I will provide  I will provide steps below for a guide for installation I will provide here will be for a Cloud deployment in Digital Ocean, using a seperate server for R Shiny Server, and the Django Application. The Maple will be deployed using Nginx and Gunicorn, pretty standard set up. It should give you a pretty good idea of the different bits and pieces for this application which will allow you to manage the config in a number of different settings. 

## Using R Connect

Note that the application consists of two components. A stand along R Shiny Server, and the Maple Application itself. If you are swapping out out the R Shiny server for an R connect server, pay careful to managing the Authenticatino

## Deploying as a Google cloud solution

asdfas