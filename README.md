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



# Python DevSpace Kubernetes: a deep dive

A small Python web server, used to learn how [DevSpace](https://www.devspace.sh/) works. The app is about ten lines. The interesting part is `devspace.yaml` and what it does to the cluster when you run `devspace dev`.

The first half gets the project running. The second half explains what DevSpace does behind each command, using the config in this repo.

**Contents**

1. [Project facts](#1-project-facts)
2. [Fix this first: the `docker.io/` prefix](#2-fix-this-first-the-dockerio-prefix)
3. [Quick start](#3-quick-start)
4. [The idea behind DevSpace](#4-the-idea-behind-devspace)
5. [What happens when you run `devspace dev`](#5-what-happens-when-you-run-devspace-dev)
6. [`devspace.yaml`, section by section](#6-devspaceyaml-section-by-section)
7. [File sync](#7-file-sync)
8. [Restarting the app after a change](#8-restarting-the-app-after-a-change)
9. [`devspace deploy` and image tags](#9-devspace-deploy-and-image-tags)
10. [Extending the pipelines](#10-extending-the-pipelines)
11. [Variables, imports and dependencies](#11-variables-imports-and-dependencies)
12. [Debugging and IDE access](#12-debugging-and-ide-access)
13. [Troubleshooting](#13-troubleshooting)
14. [Command reference](#14-command-reference)
15. [Security notes](#15-security-notes)
16. [Known gaps and next steps](#16-known-gaps-and-next-steps)

---

## 1. Project facts

| Item | Value |
| --- | --- |
| Source repo | [`anjijava16/python-devspace-kubernetes`](https://github.com/anjijava16/python-devspace-kubernetes) |
| Image | [`anjaiahspr/devspace-python-kubernetes`](https://hub.docker.com/r/anjaiahspr/devspace-python-kubernetes), tag `v1` |
| DevSpace project name | `devspace-quickstart-python` |
| Kubernetes context | `colima` |
| Namespace | `my-namespace` |
| Helm chart | `component-chart` from `https://charts.devspace.sh` |
| Helm release and Deployment name | `app` |
| Port | `8080` |

Versions used on the development machine (Apple silicon Mac):

| Tool | Version |
| --- | --- |
| DevSpace | 6.3.21 |
| Colima | 0.10.3, Docker runtime, `aarch64` |
| Docker client / server | 24.0.7 / 29.5.2 |
| kubectl | 1.28.2 |
| Helm | 3.14.0 |
| Git | 2.50.1 |

```text
python-devspace-kubernetes/
├── main.py              # the app: a static file server on port 8080
├── index.html           # the page it serves
├── requirements.txt     # empty for now
├── Dockerfile           # the deployable image
├── .dockerignore        # also used as the sync upload exclude list
├── devspace.yaml        # everything DevSpace does is defined here
├── devspace_start.sh    # runs when the dev terminal opens
└── README.md
```

## 2. Fix this first: the `docker.io/` prefix

The committed `devspace.yaml` writes the image as `docker.io/anjaiahspr/...`. That is a valid image name, but it causes two problems in DevSpace 6.3.21:

- **`devspace dev` can't find the app.** On a clean namespace it fails with `couldn't find a matching deployment, statefulset or replica set`.
- **`devspace deploy` ships the old image.** It builds and pushes a new image tagged with the git commit, then deploys `:v1` anyway.

Both have the same cause. DevSpace strips `docker.io/` from an image name before comparing it, but it compares the result with the unstripped name from your config. The two never match.

The fix is to drop the prefix in all three places:

```diff
 images:
   app:
-    image: docker.io/anjaiahspr/devspace-python-kubernetes
+    image: anjaiahspr/devspace-python-kubernetes

 deployments:
   app:
     helm:
       values:
         containers:
-          - image: docker.io/anjaiahspr/devspace-python-kubernetes:v1
+          - image: anjaiahspr/devspace-python-kubernetes:v1

 dev:
   app:
-    imageSelector: docker.io/anjaiahspr/devspace-python-kubernetes
+    imageSelector: anjaiahspr/devspace-python-kubernetes
```

Here is what DevSpace 6.3.21 resolves in each case. `d9eef07` stands for the git commit.

| Config | Image deployed before any build | Image deployed after a build | `dev` selector matches? |
| --- | --- | --- | --- |
| With `docker.io/` | `:v1` | `:v1` | No |
| Without it | `:v1` | `:d9eef07` | Yes |

Keep the `:v1` in `values`. It is the fallback tag for a machine that has never run a build. The rest of this README assumes the fix is in place.

## 3. Quick start

### Prerequisites

- [Colima](https://github.com/abiosoft/colima) and the Docker CLI. Docker Desktop also works, but you don't need both.
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [DevSpace CLI](https://www.devspace.sh/docs/getting-started/installation)
- [Helm](https://helm.sh/docs/intro/install/)
- Git, plus a Docker Hub account if you want to push images

### Run it

```bash
# 1. Start a local cluster
colima start --kubernetes
kubectl get nodes

# 2. Get the code
git clone https://github.com/anjijava16/python-devspace-kubernetes.git
cd python-devspace-kubernetes

# 3. Point DevSpace at the right place
devspace use context colima
devspace use namespace my-namespace --create

# 4. Start developing
devspace dev
```

`devspace use` changes your kubeconfig, so plain `kubectl` commands use the same context and namespace from then on.

When the terminal opens you are inside a container in the cluster. Start the app:

```bash
python3 main.py
# serving at port 8080
```

DevSpace opens <http://localhost:8080> once the app responds.

### Try the loop

1. Edit `index.html` on your Mac and refresh the browser. The change is there. The server reads the file from disk on each request.
2. Edit `main.py` and refresh. Nothing changes, because Python already loaded the old code. Press `Ctrl+C` in the dev terminal and run `python3 main.py` again.

No image was built and nothing was redeployed. [Section 8](#8-restarting-the-app-after-a-change) shows how to automate the restart.

### Stop and clean up

| You want to | Do this |
| --- | --- |
| Stop the Python app | `Ctrl+C` in the dev terminal |
| End the DevSpace session | `exit` in the dev terminal |
| Swap the dev container back for the real app | `devspace reset pods` |
| Delete everything the project deployed | `devspace purge` |

Ending the session leaves the dev container running in the cluster. That makes the next `devspace dev` fast, but the "real" app stays scaled to zero until you reset or purge.

## 4. The idea behind DevSpace

Without DevSpace, testing a one-line change in Kubernetes looks like this:

```text
edit → docker build → docker push → helm upgrade → wait for the pod → port-forward → test
```

With `devspace dev` it becomes:

```text
edit → file is synced into the running container → test
```

DevSpace is a CLI on your machine. It uses your kubeconfig and your permissions, and there is no DevSpace server or operator to install in the cluster. It copies a small helper binary into the dev container to handle sync, SSH and proxied commands.

It doesn't replace the other tools. It drives them:

| Tool | Its job here |
| --- | --- |
| Docker | Builds the image during `devspace deploy` |
| Helm | Installs the chart that creates the Deployment and Service |
| kubectl | Used by custom commands, and by you for inspection |
| DevSpace | Runs those steps in order, then swaps in a dev container and connects it to your laptop |

## 5. What happens when you run `devspace dev`

The `dev` pipeline has four steps:

```yaml
pipelines:
  dev:
    run: |-
      run_dependencies --all       # nothing defined yet, so this does nothing
      ensure_pull_secrets --all    # create registry pull secrets if needed
      create_deployments --all     # helm upgrade --install the "app" release
      start_dev app                # everything interesting happens here
```

There is no `build_images`. Development uses a ready-made dev image, so you never wait for a build.

```mermaid
sequenceDiagram
    participant You as Your Mac
    participant DS as DevSpace CLI
    participant K8s as Kubernetes API
    participant Pod as Dev pod

    You->>DS: devspace dev
    DS->>K8s: Helm install or upgrade of release app
    DS->>K8s: Find the Deployment that matches imageSelector
    DS->>K8s: Scale Deployment app to 0
    DS->>K8s: Create Deployment app-devspace with devImage
    K8s->>Pod: Start the container with a sleep command
    DS->>Pod: Inject helper, run initial sync
    DS->>Pod: Forward port 8080
    DS->>Pod: Start SSH and proxy commands
    DS->>Pod: Open terminal, run devspace_start.sh
```

### The pod swap

This is the part worth understanding, because it explains most surprises. DevSpace does not edit the pod that Helm created. `start_dev app` does the following:

1. Looks through the namespace for a workload whose container image matches `imageSelector`.
2. Copies that workload's pod template.
3. Changes the copy: it swaps the image for `devImage`, removes the liveness, readiness and startup probes, and replaces the start command with a long `sleep`.
4. Scales the original Deployment to zero and records the old replica count in an annotation.
5. Creates a second Deployment named `app-devspace` from the modified copy.

You can see it from a second Mac terminal while `devspace dev` is running:

```bash
kubectl get deployments -n my-namespace
```

```text
NAME           READY   UP-TO-DATE   AVAILABLE
app            0/0     0            0
app-devspace   1/1     1            1
```

What follows from this:

- **The app doesn't start by itself.** The container is only sleeping. You start Python from the terminal.
- **`app` at 0/0 is normal.** It isn't a failed deployment.
- **Pod labels are kept.** The `app` Service therefore sends in-cluster traffic to your dev container, so other services can call the code you are editing.
- **Pod logs are empty in this mode.** `kubectl logs` shows the output of the main process, which is `sleep`. Your app's output is in the dev terminal.
- **The probes are gone.** You can stop the app or sit on a breakpoint without Kubernetes restarting the container.

## 6. `devspace.yaml`, section by section

```mermaid
flowchart LR
    P[pipelines] -->|build_images| I[images]
    P -->|create_deployments| D[deployments]
    P -->|start_dev| V[dev]
    I -.->|image name and tag| D
    D -.->|running container| V
    C[commands] -.->|devspace run| U[your shell]
```

`pipelines` decides what runs and in what order. The other sections only describe things. An image listed under `images` is not built until a pipeline calls `build_images`.

### `images`

```yaml
images:
  app:
    image: anjaiahspr/devspace-python-kubernetes
    dockerfile: ./Dockerfile
    context: ./
```

The key `app` is a label you choose, and it is what you pass to `build_images app`. Leave the tag out of `image`, since DevSpace manages tags.

### `deployments`

```yaml
deployments:
  app:
    helm:
      chart:
        name: component-chart
        repo: https://charts.devspace.sh
      values:
        containers:
          - image: anjaiahspr/devspace-python-kubernetes:v1
            imagePullPolicy: Always
        service:
          ports:
            - port: 8080
              containerPort: 8080
```

`component-chart` is DevSpace's general-purpose chart. These few lines produce a Deployment and a ClusterIP Service, both named `app` after the deployment key. The same chart supports probes, resource limits, volumes, ingress and autoscaling through more values.

If you have your own chart, set `chart.name` to its path, such as `./chart`. Plain manifests work too, with `kubectl.manifests` instead of `helm`.

### `dev`

| Field | Value here | What it does |
| --- | --- | --- |
| `imageSelector` | the app image | Finds the workload to replace. `labelSelector` is the alternative. |
| `devImage` | `ghcr.io/loft-sh/devspace-containers/python:3-alpine` | Replaces the app image during development. It includes bash, git, curl and vim. |
| `sync` | `./` | Keeps your project folder and the container's working directory in step. |
| `terminal` | `./devspace_start.sh` | Opens a shell in the container and runs this script. |
| `ssh` | enabled | Starts an SSH server in the container for IDEs. |
| `proxyCommands` | `devspace`, `kubectl`, `helm`, git credentials | Commands typed in the container that actually run on your Mac. |
| `ports` | `8080` | Forwards `localhost:8080` to port 8080 in the container. Use `"9090:8080"` for a different local port. |
| `open` | `http://localhost:8080` | Opens the browser when the URL answers with anything other than 502 or 503. Gives up after five minutes. |

`terminal`, `attach` and `logs` are three ways to use your one local terminal, so pick one per dev config:

- `terminal`: a new shell. You start the app yourself.
- `attach`: connects to the container's main process.
- `logs`: streams output. This one works for several containers at once.

### `commands`

These are project shortcuts, run with `devspace run <name>`:

```bash
devspace run show-pods
devspace run show-services
```

The committed `show-logs` command points at `deployment/app`, which has no pods during development. Selecting by label works in both modes:

```yaml
commands:
  show-logs:
    description: Follow logs of the app pod
    command: kubectl logs -f -n ${DEVSPACE_NAMESPACE} -l app.kubernetes.io/component=app
```

`migrate-db` is a placeholder that only prints a message.

## 7. File sync

Sync runs in both directions. Save a file on your Mac and it is uploaded. Create a file in the container and it appears on your Mac.

```yaml
sync:
  - path: ./                          # local folder → container working directory
    uploadExcludeFile: .dockerignore
```

To name the target explicitly, use `path: ./:/app`.

### The first sync can delete files

The default strategy is `mirrorLocal`, which makes the container folder match your local one. **Anything in the synced container folder that doesn't exist on your Mac is deleted.** Sync only the folder your source lives in, never a path like `/`.

| `initialSync` | Deletes | When both sides differ |
| --- | --- | --- |
| `mirrorLocal` (default) | extra files in the container | local wins |
| `preferLocal` | nothing | local wins |
| `mirrorRemote` | extra files **on your Mac** | container wins |
| `preferRemote` | nothing | container wins |
| `preferNewest` | nothing | newest wins |
| `keepAll` | nothing | both are left as they are |
| `disabled` | nothing | no initial sync |

### Excludes

All three options use `.gitignore` syntax. Each also has a file version: `excludeFile`, `uploadExcludeFile` and `downloadExcludeFile`.

| Option | Effect |
| --- | --- |
| `excludePaths` | Ignored in both directions |
| `uploadExcludePaths` | Never sent to the container |
| `downloadExcludePaths` | Never sent back to your Mac |

This project reuses `.dockerignore` for uploads, so `Dockerfile` and `.git` stay on your Mac. Downloads aren't filtered, so `__pycache__` folders created in the container will come back. A tidier setup:

```yaml
sync:
  - path: ./
    excludePaths:
      - .git/
      - .venv/
      - __pycache__/
    uploadExcludePaths:
      - Dockerfile
      - .env
```

Excluding `.venv/` matters on a Mac. A macOS virtual environment won't run in a Linux container.

### When you add Python packages

`requirements.txt` is empty today and nothing installs it in the dev container. Once you add a package, put this in `devspace_start.sh`, above the last line:

```bash
pip install -r requirements.txt
```

Packages live in the container's filesystem, so they are lost when the pod is replaced. To speed up reinstalls, keep the pip cache on a volume:

```yaml
dev:
  app:
    persistPaths:
      - path: /root/.cache/pip
    persistenceOptions:
      size: 1Gi          # the default is 10Gi
```

`devspace reset pods` deletes that volume along with the dev pod.

## 8. Restarting the app after a change

Python doesn't reload code by itself. There are three ways to deal with that.

**Restart by hand.** `Ctrl+C`, then `python3 main.py`. This is the current setup and is fine for a small project.

**Use your framework's reloader.** This is usually the best option once you move to a real framework, for example `uvicorn main:app --reload --host 0.0.0.0 --port 8080`. DevSpace syncs the file and the framework reloads it.

**Let DevSpace restart the process.** This works with any program:

```yaml
dev:
  app-autoreload:
    imageSelector: anjaiahspr/devspace-python-kubernetes
    devImage: ghcr.io/loft-sh/devspace-containers/python:3-alpine
    command: ["python", "main.py"]     # required, so DevSpace knows what to restart
    sync:
      - path: ./
        excludePaths:
          - .git/
          - __pycache__/
        startContainer: true           # wait for the first sync before starting
        onUpload:
          restartContainer: true       # restart after each upload
          exec:
            - command: pip install -r requirements.txt
              onChange: ["requirements.txt"]
    logs: {}                           # stream output instead of opening a shell
    ports:
      - port: "8080"
```

DevSpace runs your command under a small restart script, so only the Python process restarts. The pod stays up. The `exec` commands run on later changes to `requirements.txt`, not during the first sync, so packages the app needs at startup must already be in the dev image.

[Section 10](#10-extending-the-pipelines) shows how to put this behind a `--reload` flag.

## 9. `devspace deploy` and image tags

```yaml
pipelines:
  deploy:
    run: |-
      run_dependencies --all
      ensure_pull_secrets --all
      build_images --all -t $(git describe --always)
      create_deployments --all
```

| | `devspace dev` | `devspace deploy` |
| --- | --- | --- |
| Builds an image | No | Yes, from the `Dockerfile` |
| What runs | `devImage`, asleep until you start the app | Your image, with its `CMD` |
| Source code | Synced live | Copied in at build time |
| Probes | Removed | Kept, if you define them |
| Use it for | Writing code | Checking that the real image works |

Code that works in `dev` can still fail in `deploy`, because they run different images. Run `devspace deploy` before you call something finished:

```bash
docker login
devspace reset pods      # if a dev session was active
devspace deploy
kubectl get pods -n my-namespace
```

### How the tag gets into Helm

`git describe --always` gives the short commit hash, or a tag name if the repo has tags. After the build, DevSpace remembers that tag in the local `.devspace/` folder. It then scans the Helm values for the same image name and swaps in the new tag before calling Helm. Your `devspace.yaml` isn't modified. Set `updateImageTags: false` on a deployment to turn this off.

You can also reference the values directly:

```yaml
image: ${runtime.images.app.image}:${runtime.images.app.tag}
```

Two things to watch:

- **Uncommitted changes reuse the old hash.** Two different builds can end up with the same tag. Commit first, or use `git describe --always --dirty` to mark them.
- **DevSpace skips unchanged images.** It rebuilds when the Dockerfile, build context or image config changes. Force a rebuild with `devspace deploy -b`.

### Colima isn't detected as a local cluster

DevSpace skips the push for clusters it recognizes as local, such as Docker Desktop, minikube, kind and OrbStack. It goes by the context name, and `colima` isn't on the list. So with Colima:

- Images are pushed to Docker Hub, which needs `docker login`.
- If you don't have push access, DevSpace starts a small registry inside your cluster and uses that. If an unexpected `registry` workload shows up in the namespace, this is why.

Colima with the Docker runtime shares its images with the cluster, so you can skip the push:

```bash
devspace deploy --skip-push
```

For this to work, change `imagePullPolicy: Always` to `IfNotPresent`. Otherwise Kubernetes still tries to pull the tag from Docker Hub.

### Building by hand

Run these on the Mac, not in the dev container, which has no Docker CLI:

```bash
docker build -t anjaiahspr/devspace-python-kubernetes:v1 .
docker push anjaiahspr/devspace-python-kubernetes:v1
```

An image built on an Apple silicon Mac is `arm64` and won't start on `amd64` nodes, which many cloud clusters use. Build for both when you need to:

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t anjaiahspr/devspace-python-kubernetes:v2 --push .
```

## 10. Extending the pipelines

A pipeline is a shell script with extra built-in functions. DevSpace runs it with its own shell interpreter, so it behaves the same on macOS, Linux and Windows.

| Function | Purpose |
| --- | --- |
| `build_images` | Build, tag and push |
| `create_deployments` / `purge_deployments` | Deploy or remove |
| `start_dev` / `stop_dev` | Start or stop a dev config |
| `run_dependencies` | Run the pipelines of dependent projects |
| `run_pipelines` | Run other pipelines, in parallel if you name several |
| `run_default_pipeline` | Call the built-in version of `dev`, `deploy`, `build` or `purge` |
| `exec_container`, `wait_pod`, `select_pod` | Work with running pods |
| `get_flag`, `is_true`, `is_equal`, `is_empty` | Flags and conditions |

The commands `dev`, `deploy`, `build` and `purge` are themselves pipelines with built-in defaults. This project overrides the first two. The built-in `dev` includes `build_images --all`, which this project leaves out on purpose.

**Add a flag.** With the `app-autoreload` config from section 8:

```yaml
pipelines:
  dev:
    flags:
      - name: reload
        short: r
        description: Restart the app on every change
    run: |-
      run_dependencies --all
      ensure_pull_secrets --all
      create_deployments --all
      if is_true $(get_flag "reload"); then
        start_dev app-autoreload
      else
        start_dev app
      fi
```

`devspace dev` opens a shell as before, and `devspace dev --reload` runs the app and restarts it on each save. Run `devspace reset pods` when switching between them, because both replace the same Deployment.

**Add a pipeline.** Any name works:

```yaml
pipelines:
  smoke-test: |-
    run_default_pipeline deploy
    wait_pod --image-selector ${runtime.images.app.image}:${runtime.images.app.tag}
    echo "app is running"
```

```bash
devspace run-pipeline smoke-test
```

**Override config for one step.** Most functions accept `--set`:

```bash
create_deployments app --set helm.values.replicas=2
```

## 11. Variables, imports and dependencies

The image name appears three times in this config. A variable keeps the copies in step:

```yaml
vars:
  IMAGE: anjaiahspr/devspace-python-kubernetes

images:
  app:
    image: ${IMAGE}
deployments:
  app:
    helm:
      values:
        containers:
          - image: ${IMAGE}:v1
dev:
  app:
    imageSelector: ${IMAGE}
```

Variables can also come from the environment, a command or a prompt:

```yaml
vars:
  LOG_LEVEL:
    source: env
    default: info
  GIT_SHA: $(git rev-parse --short HEAD)
  DB_PASSWORD:
    question: Database password for local development?
    password: true
```

Answers to prompts are cached. Clear them with `devspace reset vars`. Override a variable for one run with `devspace dev --var IMAGE=someone/other-image`.

DevSpace also provides built-in variables, including `${DEVSPACE_NAMESPACE}`, `${DEVSPACE_CONTEXT}`, `${DEVSPACE_GIT_BRANCH}` and `${DEVSPACE_GIT_COMMIT}`.

To see the config with everything filled in:

```bash
devspace print
```

`imports` and `dependencies` look alike but solve different problems:

| | `imports` | `dependencies` |
| --- | --- | --- |
| Question it answers | "How do I share this config?" | "What else must be running?" |
| Effect | Merges another `devspace.yaml` into this one | Treats another project as separate and runs its pipeline |
| Example | A team-wide set of pipelines | An API that needs its database project deployed |

```yaml
dependencies:
  api:
    git: https://github.com/your-org/api.git
    tag: v1.0.0
```

## 12. Debugging and IDE access

### SSH

`ssh.enabled: true` makes DevSpace add a host to `~/.ssh/config`. While `devspace dev` is running:

```bash
ssh app.devspace-quickstart-python.devspace
```

The pattern is `<dev config>.<project name>.devspace`. Any editor with remote SSH support can use the same host name, including VS Code and PyCharm.

### Python debugger

Forward the debug port:

```yaml
dev:
  app:
    ports:
      - port: "8080"
      - port: "5678"
```

In the dev terminal:

```bash
pip install debugpy
python3 -m debugpy --listen 0.0.0.0:5678 --wait-for-client main.py
```

Then attach from VS Code. `remoteRoot` must match what `pwd` prints in the dev terminal. This example assumes `/app`:

```json
{
  "name": "Attach to DevSpace",
  "type": "debugpy",
  "request": "attach",
  "connect": { "host": "localhost", "port": 5678 },
  "pathMappings": [
    { "localRoot": "${workspaceFolder}", "remoteRoot": "/app" }
  ]
}
```

### Reaching a service on your Mac

`reversePorts` works the other way. Code in the container can call something running on your laptop:

```yaml
dev:
  app:
    reversePorts:
      - port: "5432"    # localhost:5432 in the container → your Mac
```

### Proxy commands

Typing `kubectl get pods` in the dev container works even though no kubeconfig is there. DevSpace sends the command to your Mac, runs it there and returns the output. `gitCredentials: true` does the same for git logins, so `git push` works from inside the container.

## 13. Troubleshooting

Start with these:

```bash
devspace print                 # is the config what you think it is?
devspace analyze               # checks the namespace for common problems
kubectl get events -n my-namespace --sort-by=.metadata.creationTimestamp
devspace dev --debug           # full detail, including the modified pod spec
```

### `couldn't find a matching deployment, statefulset or replica set`

DevSpace found no workload whose image matches `imageSelector`. In this repo, check the [`docker.io/` prefix](#2-fix-this-first-the-dockerio-prefix) first. Then compare the selector with what is deployed:

```bash
kubectl get deployments -n my-namespace \
  -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image
```

If image matching keeps causing trouble, select by label instead:

```yaml
dev:
  app:
    labelSelector:
      app.kubernetes.io/component: app
```

### `localhost:8080` doesn't respond

1. Is `python3 main.py` running in the dev terminal? DevSpace doesn't start it for you.
2. Does the app listen on all interfaces? `main.py` uses `("", 8080)`, which is correct.
3. Is something else using port 8080 on your Mac? Check with `lsof -i :8080`.

If you pressed `Ctrl+Z`, the app is suspended and still holds the port. Run `fg`, then `Ctrl+C`.

### Other problems

| Symptom | Cause and fix |
| --- | --- |
| Old code still runs after a save | Python needs a restart. See [section 8](#8-restarting-the-app-after-a-change). |
| `deployment/app` shows `0/0` | Normal during `devspace dev`. `devspace reset pods` brings it back. |
| `kubectl logs` is empty | Normal in terminal mode. The app's output is in the dev terminal. |
| `devspace deploy` runs old code | The `docker.io/` prefix, or a reused tag. See [section 9](#9-devspace-deploy-and-image-tags). |
| `ImagePullBackOff` | Wrong tag, private repo without a pull secret, or no network. Check `kubectl describe pod`. |
| `exec format error` in pod logs | The image was built for a different CPU type. Build with `--platform`. |
| `docker: command not found` | You are in the dev container. Run Docker commands on the Mac. |
| `client version ... is too old` from Docker | The Docker CLI is older than the Colima engine accepts. Run `brew upgrade docker`. |
| DevSpace asks which context to use | Your context or namespace changed since the last run. Read it before you answer. |
| Dev pod is in a strange state | `devspace reset pods`, then `devspace dev`. |
| `git push` uses the wrong account | A `GITHUB_TOKEN` or `GH_TOKEN` variable may be taking over. Run `unset GITHUB_TOKEN GH_TOKEN` and try again. |

To check whether those variables are set without printing the token:

```bash
[ -n "$GITHUB_TOKEN" ] && echo "GITHUB_TOKEN is set"
[ -n "$GH_TOKEN" ] && echo "GH_TOKEN is set"
```

## 14. Command reference

### DevSpace

| Command | What it does |
| --- | --- |
| `devspace dev` | Start development mode |
| `devspace deploy` | Build, push and deploy |
| `devspace build` | Build and push only |
| `devspace render` | Print the manifests without deploying. It builds images first unless you add `--skip-build`. |
| `devspace enter` | Open another shell in a container |
| `devspace logs -f` | Follow container logs |
| `devspace sync --path=.:/app` | Run sync on its own |
| `devspace run <name>` | Run a custom command |
| `devspace list commands` | List custom commands |
| `devspace run-pipeline --help` | List this project's pipelines |
| `devspace print` | Show the resolved config |
| `devspace ui` | Open the local web UI |
| `devspace reset pods` | Undo the pod swap |
| `devspace purge` | Delete what was deployed |

Useful flags: `-n <namespace>`, `--kube-context <name>`, `--var KEY=value`, `-b` to force a build, `-d` to force a deploy, `--debug`.

### kubectl

```bash
kubectl get all -n my-namespace
kubectl get pods -n my-namespace --show-labels
kubectl describe pod <pod-name> -n my-namespace
kubectl logs -f <pod-name> -n my-namespace
kubectl exec -it <pod-name> -n my-namespace -- sh
```

## 15. Security notes

- **The app serves its whole folder.** `main.py` uses Python's `SimpleHTTPRequestHandler`, so <http://localhost:8080/devspace.yaml> returns your config. The deployed image does the same for every file copied into it. This is fine for a local demo. Don't expose it publicly. To limit it, move the page to a `public/` folder and serve only that.
- **Nothing excludes `.env`.** It isn't in `.gitignore` or `.dockerignore`. Add it to both before you create one. Otherwise it can end up in Git, in the image and on the web server above.
- **Proxy commands run on your Mac with your credentials.** While a session is active, anyone who can get into the dev container can use your `kubectl`, `helm` and `devspace`. That is reasonable on a local cluster. On a shared one, remove the commands you don't need, and never proxy `bash` or `sh`.
- **Check the context before `purge` or `deploy`.** DevSpace acts on whatever context is active. `kubectl config current-context` takes a second.
- **Keep secrets out of `devspace.yaml`.** Use Kubernetes Secrets, or `password: true` variables for local values.

## 16. Known gaps and next steps

Things in this repo worth fixing, most important first:

- [ ] Remove the `docker.io/` prefix ([section 2](#2-fix-this-first-the-dockerio-prefix))
- [ ] Add `.env` to `.gitignore` and `.dockerignore`
- [ ] Move off `python:3.8-slim-buster`. Python 3.8 and Debian Buster no longer get regular updates.
- [ ] Use the same Python version in both images. The `Dockerfile` has 3.8 and the dev image follows the moving `3-alpine` tag. `python:3.11-slim` with the `python:3.11-alpine` dev image would match.
- [ ] Point `show-logs` at the pod label instead of `deployment/app`
- [ ] Run the container as a non-root user
- [ ] Add readiness and liveness probes and resource limits to the Helm values

Ideas for learning more, in a sensible order:

1. Replace the static server with a small FastAPI app and use its reloader.
2. Add a database as a second deployment and connect to it by service name.
3. Swap `component-chart` for your own Helm chart.
4. Split out a second service and connect it with `dependencies`.
5. Run `devspace deploy` from GitHub Actions against a test cluster.

## Links

- [DevSpace documentation](https://www.devspace.sh/docs) and [source](https://github.com/devspace-sh/devspace)
- [DevSpace component chart](https://github.com/devspace-sh/component-chart)
- [Kubernetes](https://kubernetes.io/docs/), [kubectl](https://kubernetes.io/docs/reference/kubectl/), [Helm](https://helm.sh/docs/) and [Docker](https://docs.docker.com/) documentation

---

Maintained by [@anjijava16](https://github.com/anjijava16)

This is a hands-on learning project for understanding Python application
development and Kubernetes workflows using DevSpace, Docker, Helm, and
`kubectl`.
