This way to set up Maple is <i>really not recommended for production</i> but as it takes about 2 minutes its a great way to get things up and running just you want to take a quick look around. I sometimes use this type of approach as my own development environment. 

This approach uses Docker and assumes you have installed Docker on Linux, Mac or Windows. The basic idea here is just to use my slightly modified version of <a href="https://hub.docker.com/r/rocker/shiny/">https://hub.docker.com/r/rocker/shiny/</a>, which has a few add ons to manage Django and R libraries. 

Start by running the following Docker image (found at: <a href="https://hub.docker.com/r/rocker/shiny/">https://jgab3103/maple-dev</a>): <code>docker run -p 3838:3838 -p 8000:8000</code>

This will spin up a Debian container with a bunch of handy stuff inside (you can check this with <code>docker container ls</code>. You will also see that ports 3838 and 8000 have been exposed. You can also visit <code>localhost:3838</code> and see the Shiny Apps. 

To start the application, you will need to pop into your container and start your Django development server. 

Do this by typing <code>docker exec -it <CONTAINER_ID> bash</code>. That will take you to the bash prompt on your docker container. Then navigate to the Django app (<code>cd /home/maple </code>, and run <code>python3 manage.py runserver 0.0.0.0:8000</code> It will then be running on <code>localhost:8000</code>. 

That's it. feel free to have a look around. 

Now let me just say again that while this is super easy, and sometimes for handy for development, beyond that you are just asking for trouble. This set up actually kind of betraying the idea of Docker which has been purpose built for throwawy purpose built containers. 

