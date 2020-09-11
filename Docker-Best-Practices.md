## leverage _build cache_

Each step of instructions in your Dockerfile creates a layer and an intermediate container. If you organize the Dockerfile from _least changed_ to _most changed_, it allows for earlier layers to be cached and reused. Otherwise it's a domino-effect of changes where each layer after a change occurs must also be rebuilt from scratch even if no changes occur in any of the subsequent layers.

Think of the layers as orders of operations and if you place one layer that doesn't change often and has a lot of overhead _after_ another layer that has the potential for changing frequently, the expensive layer will need to be rebuilt after each change in the layer before it. Consider the following scenario: 

```bash
# Dockerfile
# ...

# copy Gemfiles to container project folder, cached layer
COPY Gemfile Gemfile.lock /project/

# install Gems, cached layer 
RUN bundle install

# copy the rest of the source code for your application to container project folder
COPY . /project
```

Frequent changes to the source code are to be expected during development. If the step for copying the source code to the container is moved just before `RUN bundle install`, every single time the source code is changed, the `bundle install` layer will re-run the potentially long process of installing all the Gem dependencies instead of being able to reuse the cached layer if `bundle install` ran before `COPY . /project`. Same scenario for `npm install` which will re-install all the `package.json` dependencies from scratch after each time the source code is changed if it's placed after `COPY . /project` instructions. 

- [Best practices for writing Dockerfiles - leverage build cache | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#leverage-build-cache) 

## chain commands in `RUN`

Extraneous `RUN` commands causes unnecessary overheads and possible issues with dependency installations due to _caching_.

In particular, 
> Always combine RUN apt-get update with apt-get install in the same RUN statement.

Running them separately can cause subsequent `apt-get install` calls to fail.

- [Best practices for writing Dockerfiles - Run | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#run)
- [Multiple RUN vs. single chained RUN in Dockerfile, what is better?](https://stackoverflow.com/questions/39223249/multiple-run-vs-single-chained-run-in-dockerfile-what-is-better)

## References
- [Docker development best practices | Docker Documentation](https://docs.docker.com/develop/dev-best-practices/)
- [Best practices for writing Dockerfiles | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [How to Tell That Your Docker Setup Is Broken](https://vsupalov.com/docker-setup-broken/)
