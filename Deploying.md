The system is deployed on two docker images.
One that serves as a backend, and one that serves as a combined frontend and reverse proxy.
The reverse proxy is needed as both systems are available on the same ports.

***

To configure the frontend, hostname and protocol (https/http) must be configured at build time.

***
The containers need environment variables as described [here.](./Runtime-Environment-Variables)

***

To build the images the following scripts can be used.\
[Frontend build script](/aslakjohansen/ScalableTeachingInSTEM-VM-Deployment/blob/main/Server/BuildFrontend.py)\
[Backend build script](/aslakjohansen/ScalableTeachingInSTEM-VM-Deployment/blob/main/Server/BuildBackend.py)

Otherwise the Dockerfiles themselves can be used, [Frontend](/aslakjohansen/ScalableTeachingInSTEM-VM-Deployment/blob/main/Server/Dockerfile-Backend), [Backend](/aslakjohansen/ScalableTeachingInSTEM-VM-Deployment/blob/main/Server/Dockerfile-Backend).
