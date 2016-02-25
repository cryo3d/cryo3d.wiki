##LEMP Stack
So basically what we have here is what the web dev community calls the **LEMP** stack which stands for Linux, Nginx ("Engine X"), PHP, and MySQL.

## What do all of these fancy things mean?
####Nginx
Nginx is an HTTP and reverse proxy server, it is what serves up our webpages and handles HTTP requests.

####PHP
PHP is a server-side scripting language designed for web development, it is what allows us to perform server-side tasks such as handling a database, creating/modifying files on the server, etc.

####MySQL
An open-source relational database management system, how we will be storing flightpaths, waypoints, user data, etc.

## How do these get incorporated with our web-app's Docker container?
PHP and MySQL are both considered 'internet applications'. Docker images that help provide these services already exist:
* nmcteam/php56
* sameersbn/mysql 

The above Docker images can be found on Docker hub, and will be pulled and linked to our Docker container using the `run.sh` script.

####run.sh


	echo "Stopping all Docker containers..."
	docker stop $(docker ps -a -q);

	echo "Removing all Docker containers..."
	docker rm $(docker ps -a -q);

	echo "Pulling down php and mysql docker images"
	docker pull nmcteam/php56;
	docker pull sameersbn/mysql;

	echo "Building the Docker image..."
	docker build -t some-content-nginx .;


	echo "Running sameersbn/mysql image and configuring the environment"
	docker run \
	    -d \
	    -v /var/lib/mysql \
	    -e "DB_NAME=demoDb" \
	    -e "DB_USER=demoUser" \
	    -e "DB_PASS=demoPass" \
	    --name mysql \
	    sameersbn/mysql;

	echo "Running nmcteam/php56 image and linking up to mysql database"
	docker run \
	    -d \
	    -p 9000:9000 \
	    -v $(pwd)/php-fpm.conf:/etc/php5/fpm/php-fpm.conf \
	    -v $(pwd):/var/www \
	    --link mysql \
	    --name php \
	    nmcteam/php56;

	echo "Running some-content-nginx image, linking php and mysql,"
	echo "and exposing Docker container's port 80 to localhost's port 8080"
	docker run \
	    -d \
	    -p 8080:80 \
	    -v $(pwd)/vhost.conf:/etc/nginx/sites-enabled/vhost.conf \
	    -v $(pwd):/var/www \
	    --link php \
	    --name web \
	    some-content-nginx;

	echo "You may now navigate to Local Host 8080"


First the script removes and kills all running Docker containers (the first time I ran this I had to kill and restart the docker daemon). Then it pulls down the Docker images for the PHP and MySQL services. Then we build our some-content-nginx image which will be the Nginx server that serves our web application. Then we will perform a few `docker run` commands that will start the Docker containers for our web-app, PHP, and MySQL images. The script links these containers together and then serves our index.html web page at `localhost:8080`

## What the heck are all these files for?
####Dockerfile
Our Dockerfile starts by pulling down from phusion/baseimage, which is a version of Ubuntu that is helpful for handling asynchronous web requests on Nginx. It also installs Nginx and configures it to point to our web-app's directory.
####vhost.conf
Creates the virtual host for our Nginx server. It helps configure some server settings like what port to listen to requests on, the root directory of our project, and how to run PHP scripts when the user requests them.
####start.sh
Automatically executes when we perform the docker run command,this script starts the Nginx server.
####php-fpm.conf
Takes care of spawning the processes that run the PHP scripts, also takes care of pooling these requests. 

## Okay cool...so how do I actually start our web-app?
EXACTLY the same as before, just do `./run.sh` from the project's root directory.
If it doesn't work, make sure you have the updated Dockerfile and run.sh, and also all of the new files I listed above. Try pulling from the develop branch to ensure you have the most up to date changes. If it STILL doesn't work, contact me (Annie) and I will help you!

NOTE: The first time you execute the run.sh script it may take a few minutes to complete. Every time you execute the script after that it will be MUCH faster because Docker will cache any of the files that have already been installed.