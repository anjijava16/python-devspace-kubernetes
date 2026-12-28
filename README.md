# Python DevSpace Kubernetes

A hands-on Python application project demonstrating Kubernetes-native
development with [DevSpace](https://www.devspace.sh/), Docker, Docker
Hub, Helm, and `kubectl`.

This repository is designed as a learning project: develop a Python
application locally, synchronize source code into a Kubernetes
development container, expose the application through port forwarding,
and build/publish a container image for deployment.

## Project status

  Component                       Configuration
  ------------------------------- -----------------------------------------
  Application                     Python
  Development orchestration       DevSpace
  Container runtime/image build   Docker
  Image registry                  Docker Hub
  Image repository                `anjaiahspr/devspace-python-kubernetes`
  Published image tag             `v1`
  Kubernetes CLI                  `kubectl`
  Local Kubernetes context        `colima`
  Kubernetes namespace            `my-namespace`
  Helm chart                      DevSpace component chart
  Application port                `8080`
  Source control                  GitHub

> The Docker image `anjaiahspr/devspace-python-kubernetes:v1` has been
> built and pushed to Docker Hub. The GitHub source repository is
> `anjijava16/python-devspace-kubernetes`.

## Architecture

``` mermaid
flowchart TD
    A[Developer on macOS] --> B[Git working tree]
    B --> C[DevSpace CLI]
    C --> D[kubectl / Kubernetes API]
    C --> E[Helm]
    E --> F[Deployment resources]
    F --> G[Pod and development container]
    B <-->|File synchronization| G
    A <-->|Port forward: localhost:8080| G
    H[Dockerfile and application source] --> I[Docker build]
    I --> J[Docker Hub]
    J --> F
    B --> K[GitHub repository]
```

### Main components

-   **DevSpace CLI**: Runs the development and deployment pipelines
    defined in `devspace.yaml`.
-   **Kubernetes**: Schedules and manages the application pod.
-   **kubectl**: Inspects and operates the Kubernetes cluster.
-   **Helm**: Installs and upgrades the chart used by the project.
-   **Development container**: Provides the remote environment where the
    application can be run while source files are synchronized from the
    local machine.
-   **Docker**: Builds the deployable application image.
-   **Docker Hub**: Hosts the published image.
-   **GitHub**: Stores the source code and deployment configuration.

## Repository structure

``` text
python-devspace-kubernetes/
├── main.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
├── devspace.yaml
├── devspace_start.sh
└── README.md
```

The exact files may vary as the project evolves. Keep `devspace.yaml`,
the Dockerfile, and the application startup command consistent with the
actual application.

## Prerequisites

Install and configure the following on your macOS development machine:

-   [Docker Desktop](https://www.docker.com/products/docker-desktop/)
    (or another Docker engine)
-   [kubectl](https://kubernetes.io/docs/tasks/tools/)
-   [Colima](https://github.com/abiosoft/colima) if using the local
    `colima` Kubernetes context
-   [DevSpace CLI](https://www.devspace.sh/docs/quickstart)
-   [Helm](https://helm.sh/docs/intro/install/)
-   Git
-   A GitHub account
-   A Docker Hub account

Check the tools:

``` bash
docker --version
kubectl version --client
devspace version
helm version
git --version

(base) welcome@jaisairams-Laptop devspace-quickstart-python % docker --version
kubectl version --client
devspace version
helm version
git --version
Docker version 24.0.7, build afdd53b
Client Version: v1.28.2
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
DevSpace version : 6.3.21
version.BuildInfo{Version:"v3.14.0", GitCommit:"3fc9f4b2638e76f26739cd77c7017139be81d0ea", GitTreeState:"clean", GoVersion:"go1.21.6"}
git version 2.50.1 (Apple Git-155)

(base) welcome@jaisairams-Laptop devspace-quickstart-python % colima status
INFO[0000] colima is running using macOS Virtualization.Framework 
INFO[0000] arch: aarch64                                
INFO[0000] runtime: docker                              
INFO[0000] mountType: virtiofs                          
INFO[0000] docker socket: unix:///Users/welcome/.colima/default/docker.sock 
INFO[0000] containerd socket: unix:///Users/welcome/.colima/default/containerd.sock 
INFO[0000] kubernetes: enabled                          
(base) welcome@jaisairams-Laptop devspace-quickstart-python % colima version
colima version 0.10.3
git commit: 00f6c297e92a82c04a4ab507db0a61435650d7e8

runtime: docker
arch: aarch64
client: v24.0.7
server: v29.5.2
(base) welcome@jaisairams-Laptop devspace-quickstart-python % 

```

Check that the local Kubernetes cluster is available:

``` bash
kubectl config get-contexts
kubectl config current-context
kubectl get nodes
```

If using Colima, make sure the Colima Kubernetes cluster is started and
that `kubectl` is using the `colima` context.

## Quick start

### 1. Clone the repository

``` bash
git clone https://github.com/anjijava16/python-devspace-kubernetes.git
cd python-devspace-kubernetes
```

### 2. Select the Kubernetes context and namespace

The original development setup used the `colima` context and
`my-namespace` namespace:

``` bash
devspace use context colima
devspace use namespace my-namespace
```

Verify the active context and namespace:

``` bash
kubectl config current-context
kubectl get namespace
kubectl get pods -n my-namespace
```

### 3. Start the development workflow

``` bash
devspace dev
```

The configured development pipeline is intended to:

1.  Deploy project dependencies, if configured.
2.  Ensure image pull secrets, if required.
3.  Create or update the Kubernetes deployment.
4.  Wait for a matching pod.
5.  Start DevSpace development mode.
6.  Synchronize local files into the development container.
7.  Forward the configured application port.
8.  Open a terminal in the development container.

The project configuration forwards port `8080`, so the application
should listen on `0.0.0.0:8080` inside the container.

### 4. Run the Python application

From the DevSpace terminal, run:

``` bash
python3 main.py
```

Expected application output in the current example:

``` text
serving at port 8080
```

Open the application locally:

``` text
http://localhost:8080
```

Keep the process running while testing the application. Use `Ctrl+C` to
stop it cleanly; `Ctrl+Z` suspends the process instead of terminating
it.

## Kubernetes operations with kubectl

The project uses `kubectl` directly for inspection and troubleshooting.
These commands can be run from the Mac terminal when the correct context
and namespace are selected.

``` bash
# Current cluster and namespace
kubectl config current-context
kubectl config view --minify

# Workloads and networking
kubectl get pods -n my-namespace
kubectl get deployments -n my-namespace
kubectl get services -n my-namespace
kubectl get all -n my-namespace

# Inspect a pod
kubectl describe pod <pod-name> -n my-namespace

# View logs
kubectl logs <pod-name> -n my-namespace
kubectl logs -f <pod-name> -n my-namespace
kubectl logs <pod-name> -n my-namespace --tail=100

# Follow logs for a deployment, if its selector and deployment name match
kubectl logs -f deployment/<deployment-name> -n my-namespace

# Execute a shell in a pod
kubectl exec -it <pod-name> -n my-namespace -- sh

# Recent cluster events
kubectl get events -n my-namespace --sort-by=.metadata.creationTimestamp
```

To stop a log-following command, press `Ctrl+C`.

## Docker image build and publish

The published image is:

``` text
docker.io/anjaiahspr/devspace-python-kubernetes:v1
```

Build the image from the project root (where the Dockerfile is located):

``` bash
docker build -t anjaiahspr/devspace-python-kubernetes:v1 .
```

Inspect the local image:

``` bash
docker images
```

Authenticate to Docker Hub:

``` bash
docker login
```

Push the image:

``` bash
docker push anjaiahspr/devspace-python-kubernetes:v1
```

Pull it again to verify that it is available from the registry:

``` bash
docker pull anjaiahspr/devspace-python-kubernetes:v1
```

Docker commands should be run on the Mac host (or another machine with a
Docker engine), not automatically inside the DevSpace development
container. The development container in the recorded session did not
have the Docker CLI installed.

Docker Hub repository:
https://hub.docker.com/r/anjaiahspr/devspace-python-kubernetes

## DevSpace workflows

The project uses `devspace.yaml` to define repeatable workflows.

``` bash
# Start development mode
devspace dev

# Deploy using the configured deploy pipeline
devspace deploy

# Print the resolved DevSpace configuration
devspace print

# Show DevSpace commands and pipelines
devspace help
```

### Development versus deployment

**Development (`devspace dev`)** is optimized for the inner development
loop. DevSpace deploys the development workload, synchronizes source
files, forwards ports, and opens a development terminal.

**Deployment (`devspace deploy`)** runs the configured deployment
pipeline. Depending on the `images` and `deployments` configuration, it
can build and publish an image and apply the Helm deployment.

Do not assume that a development image and a production image are
interchangeable. The development image may contain tools and use a
different startup process. The deployable Docker image should contain
the application and its runtime dependencies.

## GitHub workflow

The source repository is:

https://github.com/anjijava16/python-devspace-kubernetes

After changing files:

``` bash
git status
git add .
git commit -m "Describe the change"
git push origin main
```

If GitHub CLI environment variables interfere with the credential
selected by Git on macOS, inspect the current shell environment before
changing credentials:

``` bash
echo "$GITHUB_TOKEN"
echo "$GH_TOKEN"
```

In the recorded setup, clearing the shell variables with
`unset GITHUB_TOKEN` and `unset GH_TOKEN` allowed the existing Git
authentication flow to push successfully. This does not delete
credentials from macOS Keychain or revoke the token.

## Troubleshooting

### DevSpace cannot find a pod matching the selector

Check the resources and labels:

``` bash
kubectl get pods -n my-namespace --show-labels
kubectl get deployments -n my-namespace
kubectl describe deployment <deployment-name> -n my-namespace
```

Compare the actual pod's container image and labels with
`dev.app.imageSelector` in `devspace.yaml`. The selector must match the
image used by the deployed workload. Also inspect events and pod status:

``` bash
kubectl get events -n my-namespace --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name> -n my-namespace
```

Do not change the selector based only on the pod name; verify the actual
deployed image and DevSpace configuration first.

### Application is not reachable on localhost:8080

Confirm that:

1.  The Python process is running.
2.  The application binds to `0.0.0.0`, not only `127.0.0.1`.
3.  The application listens on port `8080`.
4.  DevSpace reports port forwarding for `8080 -> 8080`.
5.  The Kubernetes service and container ports are configured
    consistently.

### `docker: command not found` inside the development container

This is expected when the development image does not include the Docker
CLI. Run Docker build, login, and push commands from the Mac host where
Docker Desktop is available.

### Pod is not ready

``` bash
kubectl get pods -n my-namespace
kubectl describe pod <pod-name> -n my-namespace
kubectl logs <pod-name> -n my-namespace --tail=100
kubectl get events -n my-namespace --sort-by=.metadata.creationTimestamp
```

Check image pull errors, container startup errors, readiness probes, and
application logs.

### Stop DevSpace development mode

Use `Ctrl+C` in the terminal running `devspace dev`. This stops the
foreground DevSpace session; it does not necessarily remove the deployed
Kubernetes resources.

## Security practices

-   Never commit `.env` files, passwords, access tokens, or registry
    credentials.
-   Keep secrets out of `devspace.yaml`, Dockerfiles, and Git history.
-   Use Kubernetes image pull secrets for private registries.
-   Use least-privilege credentials for GitHub and Docker Hub.
-   Pin production image versions or immutable digests rather than
    relying only on `latest`.
-   Review the Docker build context and `.dockerignore` to avoid copying
    local secrets into images.

## Learning roadmap

1.  **Foundations:** containers, images, registries, pods, deployments,
    services, namespaces, and contexts.
2.  **DevSpace:** configuration, pipelines, development mode, file
    synchronization, port forwarding, and terminal access.
3.  **Helm:** charts, values, releases, upgrades, and rollbacks.
4.  **Kubernetes operations:** `kubectl`, labels, selectors, events,
    logs, probes, resources, and troubleshooting.
5.  **Container delivery:** Dockerfiles, image tags, registries, image
    pull secrets, and versioning.
6.  **CI/CD:** GitHub Actions, automated tests, image builds, registry
    publishing, and deployment automation.
7.  **Production readiness:** observability, security, resource limits,
    health checks, and deployment strategies.

## Useful links

-   DevSpace: https://www.devspace.sh/
-   DevSpace documentation: https://www.devspace.sh/docs
-   Kubernetes documentation: https://kubernetes.io/docs/
-   kubectl reference: https://kubernetes.io/docs/reference/kubectl/
-   Helm documentation: https://helm.sh/docs/
-   Docker documentation: https://docs.docker.com/
-   Docker Hub: https://hub.docker.com/
-   GitHub repository:
    https://github.com/anjijava16/python-devspace-kubernetes

## Author and project

**GitHub:** [@anjijava16](https://github.com/anjijava16)

**Repository:**
[python-devspace-kubernetes](https://github.com/anjijava16/python-devspace-kubernetes)

This is a hands-on learning project for understanding Python application
development and Kubernetes workflows using DevSpace, Docker, Helm, and
`kubectl`.
