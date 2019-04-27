This way to set up Maple is not recommended for production but takes about 5 minutes so its a good way to get things up and running. This approach uses a modified version of the Docker RShiny Server (using this docker-compose.yml file, and this Dockerfile). The R Shiny Server is created in a debian container and this install, which is in a Debian container. 

This build makes some changes to the underlying Dockerfile, by adding in libraries needed for Django application, and also adds some other install for R libraries which are needed. 

If you are doing this, simply run docker-compose up (or docker-compose up -d if you want to run in detatched mode, and wait for the install. Once installed you should log into the container (docker exec -it <container id> bash and then run python3 manage.py runserver 0.0.0.0:8000 from the command line, which create the app in local host. 

This is not recommended for production as it uses SQLite in Django. Its fine for a quick exploration of the features and can be used as a dev environment (though it would be cleaner to follow the instructinos for this here). Once its set up, this container can just be stopped and started at any time. 