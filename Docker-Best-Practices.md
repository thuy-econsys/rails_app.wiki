## Chain commands in `RUN`
[Multiple RUN vs. single chained RUN in Dockerfile, what is better?](https://stackoverflow.com/questions/39223249/multiple-run-vs-single-chained-run-in-dockerfile-what-is-better)

In particular, 
> Always combine RUN apt-get update with apt-get install in the same RUN statement.

Running them separately can cause caching issues and running `apt-get install` later will fail.

- [Best practices for writing Dockerfiles - Run | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#run)

## References
- [Docker development best practices | Docker Documentation](https://docs.docker.com/develop/dev-best-practices/)
- [Best practices for writing Dockerfiles | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
