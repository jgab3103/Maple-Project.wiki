This way to set up Maple is <i>really not recommended for production</i> but as it takes about 2 minutes its a great way to get things up and running just you want to take a quick look around. I sometimes use this type of approach as my own development environment. This approach uses Docker and assumes you have installed Docker on Linux, Mac or Windows. The basic idea is just to use a run slightly modified version of <a href="https://hub.docker.com/r/rocker/shiny/">https://hub.docker.com/r/rocker/shiny/</a>,which has a few add ons to manage Django. 

Start by running the following docker image (found at: <a href="https://hub.docker.com/r/rocker/shiny/">https://jgab3103/maple-dev</a>): <code>docker run -p 3838:3838 -p 8000:8000</code>

This will spin up a Debian container with a bunch of handy stuff inside. It will expose ports 3838 and 8000 and run the a server on <code>localhost:3838</code> to serve shiny apps. 

You will need to start your django devlopment server so pop into the running docker container (<code>docker exec -it <CONTAINER_ID> bash</code>, and runserver. It will then be running on <code>localhost:8000</code>. 

That's it. feel free to have a look around. 

Let me just restate - this is super fast and easy, and sometimes for handy for development and checking out. Beyond that, don't set it up this way. This actually kind of betraying the idea of Docker, ready made throw away containers, and you will just run into problems. 

