####DockerHub
DockerHub commands are very similar to GitHub: push, pull, tag, etc.

You should have docker installed and own a DockerHub account at this point, if not go here to make one: https://hub.docker.com/
Email annie.kelly@colorado.edu asking for permission to our cryo3d repository and I will give you access.

When trying to push/pull to our repo first do a `docker login` and login with your proper credentials. When builing tag the image using this command `docker tag some-content-nginx cryo3d/cryo3d` then push `docker push cryo3d/cryo3d`
To pull use `docker pull cryo3d/cryo3d`

THIS PAGE IS STILL UNDER DEVELOPMENT