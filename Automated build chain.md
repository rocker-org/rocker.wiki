_This page is of primary interest to rocker developers and contributors. Users should always be able to pull the latest version of any image from the Docker Hub._

Docker images are automatically built on the [Docker Hub](https://hub.docker.com/) using the Dockerfiles found here on Github.  The deployment chain is as follows: 

## Build chain

1. Regular commits are made to the sandbox branch on [rocker].  _Please make pull requests against the **sandbox** branch of [rocker]_.
2. Periodically, sandbox is merged into master branch on [rocker].  This automatically triggers a build of [rocker/r-base] image on the Docker Hub.  
3. Other images on rocker ([rocker/r-devel] and [rocker/rstudio]) are marked as inactive on Docker Hub's automated build.  This prevents them from starting to build immediately when master is merged, since they depend on r-base and would otherwise build before the latest r-base has finished building.  Instead:
4. [rocker/rstudio] and [rocker/r-devel] use the Docker Hub's "Repository Links" feature.  This automatically triggers a build when [rocker/r-base] build is finished.  
5. Other rocker images on the Docker Hub trigger builds using "Repository Links" of their dependencies. (e.g. [rocker/hadleyverse] will begin building when [rocker/rstudio] is finished)

## Additional build triggers

1. [rocker/r-base] (and hence the rest of the rocker images, in sequence) will also build automatically whenever [debian:testing] is updated (which is every few days, [as determined by Debian security updates](https://github.com/tianon/docker-brew-debian/issues/10)). 
2. Other repositories such as [rocker/hadleyverse] will also a trigger image builds when the master branch is updated.
3. Repositories that support multiple versions, like [rocker/r-versioned] or [rocker/ropensci] and [rocker/ropensci]:dev are all built simultaneously. 

## Notes

- The timestamp of the last build should be visible on corresponding Docker Hub pages.
- Because each image is rebuilt regularly, `apt-get upgrade` commands to update other software are unnecessary; while when an image is re-built all the software is updated to latest version available. This is consistent with the recommended Docker best practices.  

[rocker]: https://github.com/rocker-org/rocker
[rocker/r-base]: https://registry.hub.docker.com/u/rocker/r-base
[rocker/r-devel]: https://registry.hub.docker.com/u/rocker/r-devel
[rocker/rstudio]: https://registry.hub.docker.com/u/rocker/rstudio
[rocker/hadleyverse]: https://registry.hub.docker.com/u/rocker/hadleyverse
[rocker/ropensci]: https://registry.hub.docker.com/u/rocker/ropensci
[rocker/r-devel-san]: https://registry.hub.docker.com/u/rocker/r-devel-san
[rocker/r-versioned]: https://registry.hub.docker.com/u/rocker/r-versioned
[debian:testing]: https://registry.hub.docker.com/_/debian/