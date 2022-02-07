The system is deployed on two docker images.
On that serves as a backend, and one that serves as a combined frontend and reverse proxy.
The reverse proxy is needed as both systems are available on the same ports.

***
The containers need environment variables as described [here.](./Runtime-Environment-Variables)

***

To build the images the following scripts can be used.\
[Frontend build script](./blob/main/Server/Dockerfile-FrontendAndProxy)