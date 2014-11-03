## Getting started ##

Here we outline how to use the rstudio image,  which enables you to use [RStudio](http://www.rstudio.com/products/RStudio/) in your browser via `docker`. These instructions also apply to using RStudio via the hadleyverse and ropensci images, just replace `rocker/rstudio` with `rocker/hadleyverse` or `rocker/ropensci ` in the examples below.

Install the most current version of `docker` software [as indicated for your platform](https://docs.docker.com/installation).  Mac or Windows users will need to download and install [`boot2docker`](http://boot2docker.io/), which creates a small virtual machine called `boot2docker`.  These users will have to launch `boot2docker` first (eg. from a desktop shortcut) and then enter `docker` commands in shown in the resulting window.  Linux users (on either local or remote/cloud platforms) can simply enter these commands into a terminal once `docker` is installed.  

_Note: RStudio requires docker version `>= 1.2`_  Some Linux repositories may have only older versions available, to ensure you get the latest version run `curl -sSL https://get.docker.com/ubuntu/ | sudo sh`. Fresh installs of `boot2docker` on Mac/Windows following the instructions above should be fine.  

Before we begin, Mac/Windows users should first take note of the ip address assigned by `boot2docker`.  To find this address, open a regular terminal window (not the `boot2docker` window) and run the command:

```bash
boot2docker ip
```

which should return an ip address (probably `http://192.168.59.103`, but that can change). Keep this window open or make a note of the ip address because we'll need it later. Linux users can just use `http://localhost` or the IP address of their remote server.  

## Running RStudio Server ##

1) From the docker window, run:

```bash
sudo docker run -d -p 8787:8787 rocker/rstudio
```

That will take a while to download the image the first time you run it.  Linux users might want to add their user to the `docker` group to avoid having to use `sudo`.  To do so, just run `sudo groupadd <username> docker`. 

2) Once the download is finished RStudio-Server will launch invisibly.  To connect to it, open a browser and enter in the ip address noted above followed by `:8787`, e.g. http://192.168.59.103:8787, and you should be greeted by the RStudio welcome screen.  Log in using:

- username: rstudio
- password: rstudio

and you should be able to work with RStudio in your browser in much the same way as you would on your desktop.

## Folder sharing

To share files and folders between your `docker` image and your host OS you can use the `-v` option (currently  Linux and Mac only). This acts much like running `RStudio` in the working directory.  This example uses your local username so that RStudio won't change the ownership of any of your files.  

```bash
docker run -d -p 8787:8787 -v $(pwd):/home/$USER/$(basename "$PWD") -e USER=$USER rocker/rstudio
```

To share folders and files between `docker` and Windows hosts, follow the [detailed instructions](https://github.com/boot2docker/boot2docker#folder-sharing), summarised here for convenience: 

```bash
# Make a volume container called 'my_data' (only need to do this once)
docker run -v /data --name my-data busybox true
# Share it using Samba (Windows file sharing)
docker run --rm -v /usr/local/bin/docker:/docker -v /var/run/docker.sock:/docker.sock svendowideit/samba my-data
# then find out the IP address of your Boot2Docker host (using a regular terminal)
boot2docker ip
```
That command will probably return `192.168.59.103`. Now connect to the shared folder using Windows File Explorer and paste this into the address bar: `\\192.168.59.103\data` and press enter. Then you can drag and drop or copy and paste files into the shared folder. To use this shared folder with a docker container, you need to start the container like this, including `-it --volumes-from my-data` in the command:

`docker run -itdp 8787:8787 --volumes-from my-data rocker/rstudio`

After this, when you go to http://192.168.59.103:8787 and log into RStudio you'll be able to access the `data` folder at `/data`

## Custom use

- To customize the username and password: (important for publicly hosted/cloud instances)

```bash
docker run -d -p 8787:8787 -e USER=<username> -e PASSWORD=<password> rocker/rstudio
```

- Launch an R terminal session instead of using RStudio.  While not strictly necessary, we recommend always running interactive sessions with `--user docker` to avoid working as root.  This is primarily a concern if you are linking local volumes (see below).

```bash
docker run --rm -it --user docker rocker/rstudio /usr/bin/R
```

- You can also launch a plain bash session

```bash
docker run --rm -it --user docker rocker/rstudio /bin/bash
```


## Multiple users

Once your RStudio-server instance is up and running on a publicly accessible web server, you may want to allow other users (such as collaborators or students) to access the same instance as well.  The default configuration declares only a single user. Assuming that your container is already up and running with Docker version `>= 1.3`, you can use the following command to log into the running container:

```
docker exec -it <container-id> bash
```

where `<container-id>` is the container name or id assigned to your running RStudio instance (see `docker ps`).  We can now do the usual linux root administration steps to add new users and passwords, e.g. run:

```
adduser <username>
```

to interactively create each new user and password (adding user contact details in the prompt is optional).  You can then exit the prompt (type `exit`); your RStudio container is still running and now has the new users added.  

**Note**: you should not link any shared volumes to the host on a container in which you are configuring multiple users.

## Troubleshooting

Using docker via `boot2docker` can be a slightly less smooth experience than using docker on Linux. General strategies for making it work include:
* Deleting the `.boot2docker`, `.VirtualBox` and `VirtualBox VMs` folders (take care to preserve your other VM images unrelated to `boot2docker`, if any). They will be replaced with new copies when you next run `boot2docker`. 
* Downgrading your version of [Oracle VirtualBox](https://www.virtualbox.org/wiki/Download_Old_Builds_4_3) to an earlier version. We've had success with VirtualBox 4.3.12 with `boot2docker` 1.3.0 on Windows 7. 
* If `boot2docker` is running ok but you get a connection error when trying to access RStudio in your browser, try quitting `boot2docker`, opening a regular terminal window and running `boot2docker ssh -L 8787:localhost:8787` to force a port open, then run `sudo docker run -d -p 8787:8787 rocker/rstudio` and then point your browser to `http://localhost:8787`
* If none of that helps, [ask a question](https://github.com/rocker-org/rocker/issues) to the maintainers of this repository or on [StackOverflow](http://stackoverflow.com/questions/tagged/boot2docker)


