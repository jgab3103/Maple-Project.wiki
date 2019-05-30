There are of course many different ways to set up these types of applications and the overall approach here is very simple, so you may have your own approach and that is fine. It is relatively straight forward to set this up on platforms such as Digital Ocean or Google Cloud and the decision will depend on how much you are planning to scale. 

I will walk through a standard deployment below, pushing the project to a Digital Ocean on an Ubuntu Machine, which is pretty much the simplest production version you can do. Beyond that, I would suggest some kind of containerized deployment through something like Kubernetes (particularly if you are planning to spin up lots of data APIs). 

If you are not quite sure where to start with this deployment (suppose you are a group of data science types new to the world of deployment) I would suggest getting comfortable with linux administration, and understand how Nginx works. 


## Deploying to Digital Ocean

This deployment will use Docker on Digital Ocean to deploy to three virtual machines. The first will run the application, usilise <b>Postgres</b>, <b>Nginx</b>, <b>Gunicorn</b>, and a Shiny server

For the sake of production, , I will provide  I will provide steps below for a guide for installation I will provide here will be for a Cloud deployment in Digital Ocean, using a seperate server for R Shiny Server, and the Django Application. The Maple will be deployed using Nginx and Gunicorn, pretty standard set up. It should give you a pretty good idea of the different bits and pieces for this application which will allow you to manage the config in a number of different settings. 

## Using R Connect

Note that the application consists of two components. A stand along R Shiny Server, and the Maple Application itself. If you are swapping out out the R Shiny server for an R connect server, pay careful to managing the Authenticatino

