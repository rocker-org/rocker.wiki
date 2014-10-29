_This page is of primary interest to contributors to the Rocker project_

Docker images are automatically built on the [Docker Hub](https://hub.docker.com/) using the Dockerfiles found here on Github.  The deployment chain is as follows: 

1. Regular commits are made to the sandbox branch on [rocker].  Please make pull requests against the sandbox branch.
2. Periodically, sandbox is merged into master branch on [rocker].  This automatically triggers a build of [rocker/r-base] image on the Docker Hub.  
3. Other images on rocker (`rocker/r-devel` and `rocker/rstudio`) are marked as inactive on Docker Hub's automated build.  This prevents them from starting to build immediately when master is merged, since they depend on r-base and would otherwise build before the latest r-base has finished building.  Instead:
4. [rocker/rstudio] and [rocker/r-devel] use the Docker Hub's "Repository Links" feature.  This automatically triggers a build when [rocker/r-base] build is finished.  
5. Other rocker images on the Docker Hub (e.g. [rocker/hadleyverse]) trigger builds using "Repository Links

