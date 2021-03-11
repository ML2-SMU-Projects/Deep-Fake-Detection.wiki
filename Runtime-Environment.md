The runtime environment is a [docker image](https://github.com/ML2-SMU-Projects/Deep-Fake-Detection/blob/main/Dockerfile).
Be sure that [docker](https://www.docker.com/) is installed before attempting to build/run the environment.

The environment can be built using the following commands. **Note**: This image is about 3 Gb.

```bash
$ docker build -t <tag_name>:<version> .
$ docker run --<name> -it <tag_name>:<version>
```

Once the container is running, VSCode can be attached to the container using the [remote-containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).