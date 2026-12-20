# SCSE3040 -- Machine Learning Operations

## Lectures 20, 21, 22 & 23 --- Assignments with Answers

> Exam-oriented revision notes. Answers are written in simple, clear
> English. For practical questions, commands and configuration are
> provided; actual terminal output must be captured from your own
> execution.

------------------------------------------------------------------------

# Lecture 20 --- The Whole Stack, One Command (Docker Compose)

## Assignment 1 --- From flags to a file

### Q1. Explain what Docker Compose does. Name the two top-level sections and explain why the file belongs in Git.

**Answer:**

Docker Compose manages multiple containers, networks and volumes using a
single YAML configuration file.

The two important top-level sections are:

1.  `services`: Defines application services, their images/build
    settings, ports, environment variables and volumes.
2.  `volumes`: Defines persistent storage volumes used by services.

The `compose.yaml` file belongs in Git because it documents the complete
application setup and allows team members to reproduce the same stack.

### Q2. A tutorial uses `version: "3"` and `docker-compose up`. Identify the outdated habits and write modern equivalents.

**Answer:**

1.  The top-level `version: "3"` field is obsolete in modern Docker
    Compose and is ignored. Remove it.
2.  `docker-compose` is the older standalone command. Modern Docker uses
    the Compose plugin.

Modern command:

``` bash
docker compose up -d
```

Preferred filename: `compose.yaml`.

### Q3. Convert two Docker run commands into a Compose file and validate it.

**Answer:**

A representative Compose configuration for an API and MLflow service:

``` yaml
services:
  api:
    image: gtiiitl/delivery-api:0.1
    ports:
      - "8000:8000"
    depends_on:
      - mlflow

  mlflow:
    image: ghcr.io/mlflow/mlflow
    ports:
      - "5000:5000"
```

Validate the YAML:

``` bash
docker compose config
```

This checks whether the Compose configuration is valid. The exact
translated file should preserve all options from the original
`docker run` commands.

## Assignment 2 --- The Project Stack

### Q1. Why does the API service use `image:` while a service under development uses `build:`? Why does MLflow need volumes but the API does not?

**Answer:**

-   `image:` is used when an already-built image is available from a
    registry.
-   `build:` is used when Docker must build an image from a local
    Dockerfile.

MLflow needs volumes because it stores experiment runs, metrics,
tracking database data and model artifacts that must survive container
deletion.

The API may not need a persistent volume when its application code and
model are already packaged inside the Docker image.

### Q2. MLflow uses `sqlite:///mlflow/db/mlflow.db` but mounts `mlflow-db:/mlflow/db`. Why do runs disappear? Correct the line.

**Answer:**

Three slashes in a SQLite URL indicate a relative path. The database may
therefore be created somewhere other than the mounted volume.

Use an absolute path with four slashes:

``` text
sqlite:////mlflow/db/mlflow.db
```

This stores the database inside `/mlflow/db`, which is backed by the
named volume.

### Q3. Add a third service named `api-staging`, using the same image but laptop port 8001.

**Answer:**

``` yaml
services:
  api:
    image: gtiiitl/delivery-api:0.1
    ports:
      - "8000:8000"

  api-staging:
    image: gtiiitl/delivery-api:0.1
    ports:
      - "8001:8000"
```

Start the services:

``` bash
docker compose up -d
```

The two services use the same image but different host ports.

## Assignment 3 --- Up, and Prove It

### Q1. What does `docker compose up -d` create, and what does `docker compose down` remove?

**Answer:**

`docker compose up -d` creates or updates the required resources and
starts the containers in detached mode. These resources generally
include the Compose network, named volumes and containers.

`docker compose down` removes the containers and default Compose network
but preserves named volumes.

To remove named volumes too:

``` bash
docker compose down -v
```

### Q2. Docker Compose fails with `port is already allocated`. How do you find and remove the culprit? Give an alternative.

**Answer:**

Find running containers:

``` bash
docker ps
```

Stop and remove the container occupying the port:

``` bash
docker stop <container_name>
docker rm <container_name>
```

Alternatively, change the host port in `compose.yaml`:

``` yaml
ports:
  - "8001:8000"
```

### Q3. Prove that an MLflow run survives a full Compose restart.

**Answer:**

1.  Start the stack:

``` bash
docker compose up -d
```

2.  Log an experiment run to MLflow.
3.  Stop and remove containers:

``` bash
docker compose down
```

4.  Check that named volumes still exist:

``` bash
docker volume ls
```

5.  Start the stack again:

``` bash
docker compose up -d
```

6.  Open the MLflow UI and verify that the earlier run is still present.

**Reason:** Named volumes store data outside the container's writable
layer, so data survives container removal.

## Assignment 4 --- Habits and Limits

### Q1. Differentiate Started from Ready. What does `condition: service_healthy` do?

**Answer:**

-   **Started:** The container process has started.
-   **Ready/Healthy:** The application has completed initialization and
    can handle requests.

`condition: service_healthy` makes a dependent service wait until the
required service passes its health check.

Example:

``` yaml
depends_on:
  mlflow:
    condition: service_healthy
```

### Q2. A password is committed publicly inside `compose.yaml`. Explain the damage and rewrite the setup using `.env`.

**Answer:**

The password becomes visible to people who can access the public
repository. Attackers may use it to access the application or related
services.

`.env`:

``` env
MLFLOW_TRACKING_PASSWORD=secret123
```

`compose.yaml`:

``` yaml
services:
  mlflow:
    environment:
      MLFLOW_TRACKING_PASSWORD: ${MLFLOW_TRACKING_PASSWORD}
```

`.gitignore`:

``` text
.env
```

Do not commit `.env`. If a secret has already been exposed, rotate it;
adding it to `.gitignore` is not enough.

### Q3. Add a health check to the API and make it depend on healthy MLflow.

**Answer:**

``` yaml
services:
  mlflow:
    image: ghcr.io/mlflow/mlflow
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"]
      interval: 5s
      retries: 12

  api:
    image: gtiiitl/delivery-api:0.1
    ports:
      - "8000:8000"
    depends_on:
      mlflow:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 5s
      retries: 12
```

Apply the configuration:

``` bash
docker compose up -d
```

The API waits for MLflow to become healthy. The health-check command
assumes Python and the specified health endpoints are available in the
images.

------------------------------------------------------------------------

# Lecture 21 --- Pipelines, and What the Logs Whisper

## Assignment 1 --- Why Pipelines?

### Q1. Define a pipeline. Explain rerunning and auditing with examples.

**Answer:**

A pipeline is a named, ordered and repeatable sequence of steps written
in code so that a person or machine can execute them consistently.

1.  **Rerunning:** The same steps can be executed again to reproduce a
    process. Example: retraining a model using the same data and
    configuration.
2.  **Auditing:** We can track what ran, when it ran and which
    data/configuration was used. Example: identifying which dataset
    produced a particular model version.

### Q2. Why is a manually executed notebook not necessarily a proper pipeline? Give three reasons.

**Answer:**

1.  A notebook may require a person to remember the correct execution
    order.
2.  Cells may be skipped or executed in the wrong order, causing
    inconsistent results.
3.  There may be no single entry point or reliable record of what ran,
    making the process difficult to reproduce and audit.

A proper pipeline is written as an ordered, executable process.

### Q3. Write the complete steps to retrain and redeploy the delivery-time model.

**Answer:**

1.  Collect fresh CSV data.
2.  Validate the dataset using a schema check.
3.  Version the dataset using DVC.
4.  Train the model.
5.  Track parameters, metrics and artifacts using MLflow.
6.  Register the best model, for example with the `@champion` alias.
7.  Build a Docker image containing the application and required model.
8.  Push the image to a registry.
9.  Start the API and MLflow services using Docker Compose.
10. Perform smoke tests using `/health` and a known prediction.

The first three steps belong to the data pipeline, steps 4--6 to the
model pipeline, and steps 7--10 to the deployment pipeline.

## Assignment 2 --- The Three Pipelines

### Q1. Name the three pipelines, their outputs and place DVC, `docker build`, MLflow tracking and schema gate in the correct lanes.

**Answer:**

  -----------------------------------------------------------------------
  Pipeline                Steps                   Output
  ----------------------- ----------------------- -----------------------
  Data                    Collect → Validate →    Validated, versioned
                          Version                 dataset

  Model                   Train → Track →         Registered model
                          Register                

  Deploy                  Build → Compose Up →    Running, verified
                          Smoke Test              application
  -----------------------------------------------------------------------

Tool mapping:

-   DVC → Data pipeline
-   Schema gate → Data pipeline
-   MLflow tracking → Model pipeline
-   `docker build` → Deployment pipeline

### Q2. A team retrains weekly, but the training script also rebuilds the Docker image and restarts the stack. Which lanes are tangled? How can they be separated?

**Answer:**

The model and deployment pipelines are tangled.

-   The model pipeline should train, track and register the best model.
-   The deployment pipeline should build the Docker image, deploy the
    application and perform smoke tests when deployment is required.

Separating them avoids unnecessary image rebuilds and application
restarts after every training run.

### Q3. Sort the steps of retraining and redeploying into the three pipelines.

**Answer:**

**Data pipeline:** - Collect CSV data. - Validate schema and data
types. - Version the dataset using DVC.

**Model pipeline:** - Train the model. - Track parameters and metrics
using MLflow. - Register the best model.

**Deployment pipeline:** - Build and push the Docker image. - Start the
stack using Docker Compose. - Perform health and prediction smoke tests.

## Assignment 3 --- Logging Fundamentals

### Q1. Name four parts of a good log record. Why is `print()` insufficient? Which severity levels are normally recorded in production?

**Answer:**

Four parts of a good log record:

1.  Timestamp --- when the event occurred.
2.  Level --- severity of the event.
3.  Logger/module --- where the event occurred.
4.  Message/details --- what happened.

`print()` is insufficient because it generally does not provide
structured timestamps, severity levels or source information. This makes
production monitoring and debugging difficult.

Production commonly records INFO and more severe levels:

-   INFO
-   WARNING
-   ERROR
-   CRITICAL

### Q2. Assign the correct logging level to each event.

**Answer:**

  -----------------------------------------------------------------------
  Event                   Level                   Reason
  ----------------------- ----------------------- -----------------------
  Model file missing at   CRITICAL                Application cannot
  startup                                         start correctly

  Unusual                 WARNING                 Unusual input;
  `traffic_level=9`                               application may
  request                                         continue

  Prediction successfully INFO                    Normal application
  served                                          operation

  Detailed feature row    DEBUG                   Developer-level
  built for a request                             diagnostic detail
  -----------------------------------------------------------------------

Logging levels from least to most severe:

`DEBUG → INFO → WARNING → ERROR → CRITICAL`

### Q3. Add Python logging to a FastAPI service: INFO for successful predictions and ERROR for invalid payloads.

**Answer:**

``` python
import logging
import time

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s"
)

logger = logging.getLogger("delivery.api")

def serve_prediction(inputs, model_version):
    start = time.time()

    try:
        prediction = model.predict(inputs)
        duration = (time.time() - start) * 1000

        logger.info(
            "prediction served inputs=%s output=%s duration_ms=%.2f model=%s",
            inputs, prediction, duration, model_version
        )

        return prediction

    except ValueError as error:
        logger.error("invalid payload: %s", error)
        raise
```

The INFO log records successful predictions, while ERROR records invalid
payload failures. Never log passwords, API keys or sensitive customer
information.

## Assignment 4 --- Logs in Containers

### Q1. Why should a containerized service log to stdout rather than a file? What does `docker compose logs` read? What happens after container removal?

**Answer:**

Containers should generally write logs to stdout/stderr because Docker
automatically captures these output streams.

``` bash
docker compose logs api
```

This displays logs captured by Docker for the API container.

When a container is removed, its container-specific logs may become
unavailable. Production systems therefore use logging agents to collect
logs and send them to a centralized logging backend.

### Q2. A Dockerfile redirects Uvicorn output to `/app/app.log`. List two problems and write the corrected command.

**Answer:**

Problems:

1.  Logs are redirected to an internal file instead of stdout/stderr, so
    the normal Docker logging workflow may not capture them.
2.  The file is inside the container and may disappear when the
    container is removed.

Correct command:

``` dockerfile
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Uvicorn writes logs to stdout/stderr, allowing Docker to collect them.

### Q3. Send one valid and one invalid `/predict` request, capture access logs and write an alert rule.

**Answer:**

Start the stack:

``` bash
docker compose up -d
```

Valid request:

``` bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"distance_km":4.2,"traffic_level":2}'
```

Invalid request:

``` bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{}'
```

Read logs:

``` bash
docker compose logs api
```

A valid request should succeed if the payload matches the API schema. An
invalid request should produce a validation error, often HTTP 422 in
FastAPI.

**Alert rule:** Trigger an alert when the error rate crosses a defined
threshold over a time window, for example more than 1% errors in five
minutes. Alert on meaningful rates rather than every individual log
line.

------------------------------------------------------------------------

# Lecture 22 --- Kubernetes: The Manager That Never Sleeps

## Assignment 1 --- Why an Orchestrator?

### Q1. Explain orchestration and the difference between declarative and imperative approaches.

**Answer:**

Orchestration is the automated management of containers. It starts,
restarts, replaces and scales workloads across machines.

1.  **Declarative:** Specify the desired final state. Example: request
    three replicas; Kubernetes works to maintain three replicas.
2.  **Imperative:** Specify exact commands or steps. Example: run
    commands to create a deployment and then scale it.

### Q2. A team runs one container on one rented machine and proposes Kubernetes for reliability. Give two questions and a cheaper possible solution.

**Answer:**

Questions:

1.  Does the application actually need multiple machines, high
    availability or automatic scaling?
2.  Is the actual problem simply that the one container needs to restart
    after a crash?

A cheaper solution may be a Docker restart policy:

``` bash
docker run -d --restart unless-stopped myapp
```

This restarts the container after it exits without requiring a
Kubernetes cluster.

### Q3. List manual actions needed at 2 a.m. if the service crashes and traffic triples. Mark which actions Kubernetes can perform.

**Answer:**

  Action                            Kubernetes capability
  --------------------------------- ---------------------------------------------
  Detect a failed Pod               Automated through health checks/controllers
  Replace a failed Pod              Automated when managed by a controller
  Maintain desired replica count    Automated
  Schedule Pods on suitable nodes   Automated
  Scale replicas                    Automated when autoscaling is configured
  Investigate application bugs      Human responsibility
  Fix incorrect model predictions   Human responsibility

Kubernetes reduces manual operational work by continuously maintaining
the desired cluster state.

## Assignment 2 --- The Cluster

### Q1. Differentiate Control Plane from Worker Node. Explain API Server, etcd, Scheduler and kubelet.

**Answer:**

A Kubernetes cluster contains a Control Plane and Worker Nodes.

-   **Control Plane:** Manages the cluster and makes decisions.
-   **Worker Node:** Runs application workloads inside Pods.

Components:

1.  **API Server:** Receives and processes requests from users and
    Kubernetes components.
2.  **etcd:** Stores the cluster's configuration and state.
3.  **Scheduler:** Selects a suitable Worker Node for a newly created
    Pod.
4.  **kubelet:** Ensures Pods assigned to its Worker Node are running
    properly.

Remember: Control Plane decides; kubelet on each node does.

### Q2. A cluster loses etcd without a backup. What is lost? Do running containers stop immediately? How can the team recover?

**Answer:**

etcd stores the Kubernetes cluster's state and configuration, including
information about resources and desired workloads.

If etcd is lost:

-   The cluster's stored state and configuration are lost.
-   Already-running containers may continue running initially because
    they are managed by the node's container runtime.
-   Kubernetes loses the stored information needed to manage and
    reconcile the cluster properly.
-   The team should restore etcd from a valid backup. Without a backup,
    they may need to rebuild cluster state and redeploy workloads from
    manifests and configuration.

Running containers do not necessarily stop immediately when etcd is
lost.

### Q3. Design a Kubernetes cluster for a delivery-time service in production. State the number of Control Plane machines and Worker Nodes with justification.

**Answer:**

One possible production design is:

``` text
              Kubernetes Cluster
                      |
          -------------------------
          |                       |
    Control Plane             Worker Nodes
      3 machines                3 machines
          |                       |
  API Server, etcd          API Pods
  Scheduler                 API Pods
  Controllers               API Pods
```

-   **3 Control Plane machines:** Supports high availability and etcd
    quorum if one machine fails.
-   **3 Worker Nodes:** Distributes workloads across machines and
    improves availability.
-   **Application Pods:** Run on Worker Nodes.

The actual number depends on workload, traffic and availability
requirements.

## Assignment 3 --- Pods

### Q1. Define a Pod. Why does Kubernetes schedule Pods rather than containers? Explain "cattle, not pets".

**Answer:**

A Pod is the smallest deployable and schedulable unit in Kubernetes. It
contains one or more containers that run on the same Worker Node and
share the same network namespace; they can also share storage volumes.

Kubernetes schedules Pods because containers inside a Pod are closely
related and are intended to run together.

"Cattle, not pets" means Pods are disposable. If a Pod crashes, it
should be replaced rather than manually repaired or treated as a unique
permanent machine.

### Q2. A team puts a web service and database inside the same Pod. Describe two problems and the correct arrangement.

**Answer:**

1.  **Independent scaling:** If web traffic increases, the web service
    may need more replicas, but the database does not necessarily need
    the same scaling.
2.  **Independent lifecycle:** If the Pod restarts, both containers are
    affected.

Correct arrangement:

-   Run the web service in separate Pods managed by a Deployment.
-   Run the database separately, with its own storage and lifecycle
    management.

This allows independent scaling, restarting and resource management.

### Q3. For the delivery-time service, identify what goes inside the Pod, what stays outside and what must survive Pod deletion.

**Answer:**

  -----------------------------------------------------------------------
  Component               Location                Reason
  ----------------------- ----------------------- -----------------------
  FastAPI application     Inside API Pod          Handles prediction
                                                  requests

  Model file              Inside API Pod or       Required for
                          mounted read-only       predictions

  Database                Separate Pod/service    Independent lifecycle

  Persistent              Persistent storage      Must survive Pod
  tracking/database data  outside Pod             deletion

  Configuration/secrets   External configuration  Avoid hardcoding
                          or Kubernetes Secret    sensitive values
  -----------------------------------------------------------------------

Important data must be stored using persistent volumes or external
storage so it survives Pod deletion.

------------------------------------------------------------------------

# Lecture 23 --- Module III Consolidation

## Assignment 1 --- The Box

### Q1. Why does editing only `app.py` rebuild the image quickly, while editing `requirements.txt` takes longer? Name the rule.

**Answer:**

Docker builds images in layers and uses layer caching.

-   If only `app.py` changes, Docker can reuse the cached dependency
    installation layer and rebuild the changed application layer.
-   If `requirements.txt` changes, the dependency installation layer
    becomes invalid and Docker must reinstall dependencies.

This is the **Docker layer caching rule**.

Best practice: Copy less frequently changing files, such as
`requirements.txt`, before frequently changing application files.

### Q2. A push fails with `push access denied, repository does not exist`. The image is tagged `delivery-api:0.2`. Explain the cause and write two commands to fix it.

**Answer:**

The image is not tagged with the correct Docker Hub username and
repository name. Docker therefore attempts to push to an incorrect or
unauthorized repository.

``` bash
docker tag delivery-api:0.2 username/delivery-api:0.2
docker push username/delivery-api:0.2
```

Replace `username` with the actual Docker Hub username.

### Q3. Pull the public image and run it with port publishing.

**Answer:**

Pull the image:

``` bash
docker pull gtiiitl/delivery-api:0.1
```

Run the container:

``` bash
docker run -d \
  -p 8000:8000 \
  --name delivery-api \
  gtiiitl/delivery-api:0.1
```

Send a prediction request:

``` bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"distance_km":4.2,"traffic_level":2}'
```

The API should return a prediction in JSON format if the payload matches
its schema.

## Assignment 2 --- The Wiring

### Q1. Explain what localhost means inside a container. Why does the API need no manual `--network` flag in Compose?

**Answer:**

`localhost` inside a container refers to that same container, not
another container or the host machine.

Docker Compose automatically creates a shared network for services in
the same Compose project. Services can communicate using service names
as hostnames.

Example:

``` text
http://mlflow:5000
```

The API can access MLflow using its service name without manually
creating or attaching a network.

### Q2. MLflow loses runs after redeployment because its service has no `volumes:` entry. Explain why and add the required configuration.

**Answer:**

MLflow stores its database and artifacts inside the container's writable
layer. When the container is removed and recreated, this data may be
lost.

Use named volumes:

``` yaml
services:
  mlflow:
    image: ghcr.io/mlflow/mlflow
    volumes:
      - mlflow-db:/mlflow/db
      - mlflow-artifacts:/mlflow/artifacts

volumes:
  mlflow-db:
  mlflow-artifacts:
```

Named volumes persist independently of the container and preserve
tracking data after redeployment.

### Q3. Prove that an MLflow run survives a complete stack restart.

**Answer:**

``` bash
docker compose up -d
```

Log one MLflow run, then:

``` bash
docker compose down
docker volume ls
docker compose up -d
```

Open the MLflow UI and verify that the previously logged run is still
present.

Evidence should include the named volumes and the MLflow run visible
after restart.

## Assignment 3 --- The Bigger Picture

### Q1. Name the three pipelines and explain what Kubernetes adds over Docker Compose. What does it not solve better on one laptop?

**Answer:**

Three pipelines:

1.  **Data:** Collect → Validate → Version. Output: validated, versioned
    dataset.
2.  **Model:** Train → Track → Register. Output: registered model.
3.  **Deploy:** Build → Compose Up → Smoke Test. Output: running,
    verified application.

Kubernetes adds cluster-level orchestration, automated recovery,
scheduling and scaling across multiple machines.

Docker Compose is generally suitable for managing a multi-container
application on one machine.

Kubernetes does not automatically make a slow model faster. It runs and
manages workloads; it does not optimize the model's underlying
prediction algorithm.

### Q2. At 2 a.m., the API restarts silently. Which command helps in Compose, and what would a Kubernetes team use?

**Answer:**

Docker Compose:

``` bash
docker compose logs api
```

Kubernetes:

``` bash
kubectl logs <pod-name>
```

Both commands display application logs to help investigate failures and
troubleshoot issues.

### Q3. Draw the three pipelines and identify one manual step in each that Module IV CI/CD should automate first.

**Answer:**

``` text
DATA PIPELINE
Collect CSV
     |
Validate Schema
     |
Version Dataset (DVC)
     |
     v
MODEL PIPELINE
Train Model
     |
Track with MLflow
     |
Register @champion
     |
     v
DEPLOY PIPELINE
Build Docker Image
     |
Push to Registry
     |
Compose Up
     |
Smoke Test
```

  -----------------------------------------------------------------------
  Pipeline                Manual step             Automation
  ----------------------- ----------------------- -----------------------
  Data                    Running schema          Automatically validate
                          validation              new datasets

  Model                   Starting model training Trigger training after
                                                  successful validation

  Deploy                  Building and deploying  Automatically build,
                          image                   push and deploy after
                                                  checks
  -----------------------------------------------------------------------

CI/CD automates these steps so the workflow becomes repeatable and less
dependent on manual work.

------------------------------------------------------------------------

# Final Quick Revision --- Important Commands

## Docker

``` bash
docker ps
docker build -t delivery-api:0.2 .
docker tag delivery-api:0.2 username/delivery-api:0.2
docker push username/delivery-api:0.2
docker pull gtiiitl/delivery-api:0.1
docker stop <container_name>
docker rm <container_name>
```

## Docker Compose

``` bash
docker compose config
docker compose up -d
docker compose down
docker compose down -v
docker compose ps
docker compose logs api
docker compose exec api sh
docker volume ls
```

## Kubernetes

``` bash
kubectl get pods
kubectl get nodes
kubectl get deployments
kubectl logs <pod-name>
kubectl describe pod <pod-name>
```

## Must-Remember Concepts

1.  `image` uses an existing image; `build` builds an image from a
    Dockerfile.
2.  `ports: "8000:5000"` maps host port 8000 to container port 5000.
3.  `docker compose down` preserves named volumes; `down -v` removes
    them.
4.  Inside a container, `localhost` means that same container.
5.  Compose services communicate using service names.
6.  Started does not necessarily mean Ready; health checks verify
    readiness.
7.  Data pipeline = Collect, Validate, Version.
8.  Model pipeline = Train, Track, Register.
9.  Deployment pipeline = Build, Deploy, Smoke Test.
10. Log records include timestamp, level, logger and message.
11. Containers should write logs to stdout/stderr.
12. Kubernetes maintains desired state and replaces failed Pods.
13. Control Plane decides; kubelet ensures Pods run on its node.
14. Pods are disposable; use Services for stable communication.
15. Deployments maintain the desired number of Pod replicas.
16. CI/CD automates repeatable build, test and deployment steps.
