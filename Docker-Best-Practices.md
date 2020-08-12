## leverage _build cache_

Each step of instructions in your Dockerfile creates a layer and an intermediate container. If you organize the Dockerfile from _least changed_ to _most changed_, it allows for earlier layers to be cached and reused. Otherwise it's a domino-effect of changes where each layer after a change occurs must also be rebuilt from scratch even if no changes occur in all subsequent layers.

- [Best practices for writing Dockerfiles - leverage build cache | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#leverage-build-cache) 

## chain commands in `RUN`

Extraneous `RUN` commands causes unnecessary overheads and possible issues with dependency installations.

In particular, 
> Always combine RUN apt-get update with apt-get install in the same RUN statement.

Running them separately can cause caching issues and running `apt-get install` later will fail.

- [Best practices for writing Dockerfiles - Run | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#run)
- [Multiple RUN vs. single chained RUN in Dockerfile, what is better?](https://stackoverflow.com/questions/39223249/multiple-run-vs-single-chained-run-in-dockerfile-what-is-better)

## References
- [Docker development best practices | Docker Documentation](https://docs.docker.com/develop/dev-best-practices/)
- [Best practices for writing Dockerfiles | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
