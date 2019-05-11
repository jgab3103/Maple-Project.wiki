This way to set up Maple is <i>not recommended for production</i> but as it takes about 5 minutes its a great way to get things up and running just you want to take a quick look around. I also often use this type of approach as a Dev environment so its, change This approach uses Docker and assumes you have installed Docker on Linux, Mac or Windows. THe basic idea is just to spin up a Shiny Server ina Debian install, and just run Django inside it. 

There are two steps to take in this install. The first is to run the Maple application. You can do this by spinning up a Docker container to host the Django Maple application. The second is to create an R Shiny server to hold your analytics. Note there are far more sophisticated ways of doing this, and if you have spent any time with Docker you will set it up this way, but its a good place to start. I would suggest you can use this <a href="#">resource</a> which is great.  

## Step 1: Spin up a Shiny Server in a Debian based Docker

R has some really nice Docker resources, and the image found at <a href="https://hub.docker.com/r/rocker/shiny/">https://hub.docker.com/r/rocker/shiny/</a> is really nice to use. It is as simple as <code>docker-compose up</code> and this will create the working server, and make any shiny apps available. 


## Step 2: Install Django in the Container

To run a django application, I have used <a href="https://docs.docker.com/compose/django/">this resource</a> as a starting point. To keep things super simple, I have made a couple of changes to this process, to remove the Postgres depedency and this just uses SQLite as its just for demo purposes. I have also set restart always. To run the app you should be able to simply go into this folder and run <code>docker-compose up</code> and then head over to <a href="http://localhost:8000/maple/">http://localhost:8000/maple/</a> and see everything. Again, please note this is not production, and even when doing dev I would advise using using the official django compose integrated with Postgres. 


This will allow you to have localhost. Hello world will work with no problem, but if you are doing anyting more, you will soon want to put libraries (Tidyverse, Dplyr, etc.). The simple way to do this is to <code>docker exec -it <container id> bash </code> and go into the container. Under the hood, this image is just a Debian box, so you can access R via <code>R</code> in the console, and then install whatever you like. 

## A far better way to do this

Now lets be clear - this is kind of kind of betraying the idea of Docker, ready made throw away containers
Note this is simplest way to get things up and running. You will soon want to automate the build of R libraries, which you can look at the docs for, and also run the whole thing in a singe docker-compose set up. The next thing you might like to do is To run a django application, I have used <a href="https://docs.docker.com/compose/django/">this resource</a> as a starting point. To keep things super simple, I have made a couple of changes to this process, to remove the Postgres depedency and this just uses SQLite as its just for demo purposes