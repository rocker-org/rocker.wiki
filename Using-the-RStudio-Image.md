## Getting started:

Install the Docker software [as indicated for your platform](https://docs.docker.com/installation).  Note that for Mac or Windows users, this works by creating a small virtual machine called [`boot2docker`](http://boot2docker.io/).  These users will have to launch `boot2docker` first and enter the docker commands in shown in the resulting window.  Linux users (on either local or remote/cloud platforms) can simply enter these commands into a terminal once `docker` is installed.  


_Note: RStudio requires docker version `>= 1.2`_  Some Linux repositories may have only older versions available. Fresh installs for Mac/Windows following the instructions above should be fine.  


Before we begin, Mac/Windows users should first take note of the ip address assigned by `boot2docker`.  Run the command:

```bash
boot2docker ip
```

which should return an ip address (probably `http://192.168.59.103`, but that can change) which we'll need later. Linux users can just use `http://localhost` or the IP address of their remote server.  


## Running RStudio Server ##

From the docker window, run:

```bash
sudo docker run -d -p 8787:8787 rocker/rstudio
```

That will take a while to download the image the first time you run it.  (Note: the `sudo` prefix may not be necessary.  Linux users might want to add their user to the `docker` group to avoid having to use `sudo`.  To do so, just run `sudo groupadd <username> docker`. 

2) Once the download is finished RStudio-Server will launch.  To connect to it, open a browser and enter in the ip address noted above followed by `:8787`, e.g. http://92.168.59.103:8787, and you should be greeted by the RStudio welcome screen.  Log in using:

- username: rstudio
- password: rstudio

and you should be good to go. If you are using `boot2docker` and you get a connection error at this point, you can get around that by forcing a port open when starting `boot2docker` with the command `boot2docker ssh -L 8787:localhost:8787 ` followed by `sudo docker run -d -p 8787:8787 rocker/rstudio` and then refreshing your browser at `http://localhost:8787`.

## Custom use

- Customize the username and password: (important for publicly hosted/cloud instances)

```bash
docker run -d -p 8787:8787 -e USER=<username> -e PASSWORD=<password> rocker/rstudio
```

- Link the container to a local folder (directory) using the `-v` option. (Works on Linux-based platforms only. A more elaborate solution is possible using boot2docker). This acts much like running `RStudio` in the working directory.  This example uses your local username so that RStudio won't change the ownership of any of your files.  

```bash
docker run -d -p 8787:8787 -v $(pwd):/home/$USER/$(basename "$PWD") -e USER=$USER rocker/rstudio
```


- Launch an R terminal session instead of using RStudio.  While not strictly necessary, we recommend always running interactive sessions with `--user docker` to avoid working as root.  This is primarily a concern if you are linking local volumes (see below).

```bash
docker run --rm -it --user docker rocker/rstudio /usr/bin/R
```


- You can also launch a plain bash session

```bash
docker run --rm -it --user docker rocker/rstudio /bin/bash
```
