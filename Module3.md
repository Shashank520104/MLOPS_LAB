# SCSE3040 — Machine Learning Operations
# Module 3 Revision Notes: Lectures 15, 17, 18 & 19

**Bennett University | B.Tech CSE | 5th Semester | 2026–27**

These notes cover all major concepts, terminology, commands, examples, comparisons, common mistakes and lecture summaries from the four lectures.

---

# LECTURE 15 — SOMEBODY ELSE'S COMPUTER: PUTTING THE MODEL ONLINE

## 1. Why do we need cloud deployment?

Till Lecture 14, we created a FastAPI service with a `/predict` endpoint. But it was running only on our laptop.

Think about this situation:

- Your laptop is running the API.
- Someone wants to use the API.
- You close your laptop or switch it off.
- The API becomes unavailable.

A real application needs:

1. **Uptime:** The service should remain available even when we are sleeping or our laptop is switched off.
2. **Public address:** Other people and applications should be able to access it.
3. **Reliability:** The service should not depend on our personal laptop.

### What is cloud computing?

**Cloud computing means using computing resources hosted and maintained by another provider instead of managing our own physical computer.**

Simple analogy: Instead of buying and maintaining your own car, you rent one whenever needed.

Cloud is essentially somebody else's computer, professionally maintained and kept running.

## 2. Three levels of cloud services

Cloud providers offer three broad levels.

### A. Machine / Virtual Machine (IaaS)

You rent a virtual computer and install everything yourself.

You manage:
- Operating system.
- Python and dependencies.
- Application code.
- Server configuration.
- Updates and maintenance.

**Advantage:** Maximum control and flexibility.

**Disadvantage:** Maximum responsibility and setup work.

Example: Renting a virtual machine on a cloud provider.

### B. Platform (PaaS)

You provide your application code, and the platform builds and runs it.

You generally provide:
- Git repository.
- Dependencies (`requirements.txt`).
- Start command.

The platform manages much of the server infrastructure.

**Advantage:** Less setup and server maintenance.

**Disadvantage:** Less control than managing your own machine.

Example: Render.

### C. Model Service

You provide the trained model, and the provider manages model serving.

**Advantage:** Least infrastructure work.

**Disadvantage:** Least control over the underlying serving setup and greater dependence on the provider.

### Comparison

| Feature | Machine / VM | Platform / PaaS | Model Service |
|---|---|---|---|
| What you provide | Machine configuration and code | Application code | Trained model |
| Setup work | High | Medium/Low | Low |
| Control | Highest | Medium | Lowest |
| Responsibility | Mostly you | Shared with provider | Mostly provider |
| Best for | Custom infrastructure | Student and web applications | Managed model deployment |

**Remember:** Moving from machine → platform → model service means the provider does more work for you, but you generally get less control.

## 3. What are we actually paying for?

Cloud services provide three important benefits:

### A. Uptime

The provider maintains infrastructure so that your service can remain available.

### B. Elasticity

Resources can increase or decrease according to demand.

Example:
- Friday night: 10 machines may be required.
- Tuesday: Only 1 machine may be required.

### C. No hardware ownership

You don't need to:
- Buy physical servers.
- Cool the servers.
- Replace damaged hardware.
- Maintain the physical infrastructure.

### The cloud cost trap

Cloud can be cheap to start, but expensive if you forget about running resources.

Example: You rent a machine for a project and forget to shut it down during holidays. It can continue generating charges even when nobody uses it.

**Important exam point:** Cloud is not automatically cheaper. It is easier to start, but at steady usage it may not be cheaper than owning infrastructure.

### Common cloud mistakes

1. Assuming cloud is always cheaper.
2. Leaving unused machines running and wasting free credits.
3. Renting a VM when a platform would be sufficient.
4. Putting API keys or passwords directly inside code. They may end up in Git and become publicly exposed.

---

## 4. Student deployment path

For college projects and final-year projects, we generally do not need expensive corporate cloud infrastructure.

The lecture introduces two options:

### A. Hugging Face Spaces

- Push your application repository.
- Hugging Face hosts the application.
- You get a public web page/address.

### B. Render

- Connect your Git repository.
- Render builds your application.
- Render hosts and runs your service.

Both are presented in the lecture as options with free tiers suitable for a delivery-time prediction service. Free-tier limits and availability can change.

## 5. How does deployment actually happen?

The deployment process follows four steps:

```text
Push code to Git
       |
       v
Host builds application
       |
       v
Host starts service
       |
       v
Public web address is generated
```

The host needs two main things:

### 1. requirements.txt — What to install

Example:

```text
fastapi
uvicorn
scikit-learn
```

It tells the host which Python packages are required.

### 2. Start command — What to run

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

Understand each part:

| Part | Meaning |
|---|---|
| `uvicorn` | Starts the ASGI server |
| `app:app` | File `app.py`, FastAPI object `app` |
| `--host 0.0.0.0` | Listen on all network interfaces |
| `--port $PORT` | Use the port assigned by the hosting provider |

### Why 0.0.0.0?

`127.0.0.1` means the service listens only on the local loopback interface.

`0.0.0.0` means the service listens on all available network interfaces.

For hosted applications, the host needs to be able to reach the service. Therefore, use `0.0.0.0`.

### Why $PORT?

The hosting provider assigns a port to your application.

Therefore, do not hard-code port 8000.

Use:

```bash
--port $PORT
```

This lets the application use the port provided by the host.

## 6. Four-item pre-deployment checklist

Before deploying an application, verify these four things:

1. `requirements.txt` contains every required import/dependency, preferably with versions.
2. The application binds to `0.0.0.0` and reads the host's port.
3. Secrets are read from environment variables, not hard-coded in source code.
4. `/health` endpoint responds successfully so the host can check whether the service is alive.

### Common free-tier deployment errors

| Mistake | Why it causes a problem |
|---|---|
| Hard-coding port 8000 | Host may assign a different port |
| Using `127.0.0.1` | External requests cannot reach the service |
| Committing a very large model file | Host may have file-size limits |
| Expecting service to stay active | Free services may sleep when idle |

**Cold start:** When a free service sleeps after inactivity, the first request after waking it up may take longer than usual.

---

## 7. When is a free host not enough?

Companies may have requirements that free hosting cannot satisfy.

Examples:

1. Customer data must remain in a particular country.
2. The service must provide a written 99.9% availability commitment.
3. The application must handle hundreds of requests per second at unpredictable times.

At this point, the company is paying not only for computing but also for reliability, accountability and managed infrastructure.

## 8. Managed Machine Learning Services

Large cloud providers offer complete machine learning platforms.

Examples from the lecture:

| Provider | Managed ML service |
|---|---|
| Google Cloud | Vertex AI |
| AWS | SageMaker |
| Microsoft Azure | Azure Machine Learning |

### What do managed ML services bundle?

They can provide:

1. Model training.
2. Model registry.
3. One-click model endpoints.
4. Monitoring.
5. Access control.

Instead of building and maintaining all these components independently, the company rents them as a managed service.

## 9. Advantages and disadvantages of managed ML services

| What you gain | What you give up |
|---|---|
| Someone else handles infrastructure support | Understanding exactly how everything works |
| Scaling infrastructure | Easy movement to another provider |
| Audit trails | Predictable billing |
| Access control | Pipeline portability |
| Weeks of engineering time saved | Some control over the platform |

**Why do we learn open-source tools first?**

Because understanding tools such as MLflow, FastAPI and Docker helps us understand what managed services are doing internally.

## 10. Vendor Lock-in

**Vendor lock-in means becoming dependent on one cloud provider's proprietary services, making it difficult and expensive to move to another provider.**

Example:

A company builds its entire ML pipeline using one provider's special APIs and services.

Later, it wants to move to another cloud provider. The company may need to rewrite significant parts of its pipeline.

### How to reduce vendor lock-in?

1. Keep models in standard formats instead of provider-specific formats.
2. Keep training code runnable on a normal machine.
3. Keep containers at the centre of deployment rather than depending entirely on one platform.

### Common managed-service mistakes

- Starting with a managed service for a basic student project and learning only its console instead of the underlying concepts.
- Never checking the cloud bill.
- Assuming managed endpoints are free when idle. They may continue charging.
- Writing pipeline code that only one provider can execute.
- Assuming managed services automatically monitor model quality. You still need to define what model degradation means.

## 11. Lecture 15 — Final summary

1. Cloud rents a machine, a platform or a model service.
2. Renting is cheap to start but can become expensive if unused resources keep running.
3. Free hosting can be sufficient for student projects.
4. Use `0.0.0.0` and `$PORT` for hosted services.
5. Managed ML services provide training, registry, endpoints, monitoring and access control.
6. Managed services provide convenience but reduce portability and control.
7. Vendor lock-in can be reduced using standard model formats, portable training code and containers.

**One-line memory trick:** Rent the computer, not the ability to move.

---

# LECTURE 17 — DOCKER I: THE TIFFIN THAT WORKS IN ANY KITCHEN

## 1. Why do we need Docker?

You developed an ML application on your laptop.

It works perfectly.

You send it to your friend, but it crashes on their machine.

Why?

Because both machines may have different:

- Python versions.
- Installed libraries.
- Library versions.
- Operating systems.
- Environment variables and configurations.

This is called the **"It works on my machine" problem.**

### Example

Your project uses:

```text
Python 3.11
scikit-learn 1.9
FastAPI
Uvicorn
```

Your friend's machine has Python 3.9 and a different scikit-learn version.

The application may behave differently or fail.

### What is Docker?

**Docker is a platform used to package and run applications inside containers.**

A container packages:

- Application code.
- Required libraries.
- Dependencies.
- Configuration.
- Required runtime environment.

This makes the application behave consistently across different machines.

### Tiffin analogy

Imagine packing food in a tiffin.

You pack the food at home and take the tiffin to college. You don't need the college kitchen to prepare the same food again.

Similarly, a Docker container carries the application and its required environment.

The host machine mainly provides the operating system kernel and resources.

---

## 2. Container vs Virtual Machine

Both containers and virtual machines help isolate applications, but their architecture is different.

### Virtual Machine (VM)

A virtual machine runs a complete guest operating system on virtualized hardware.

Typical structure:

```text
Physical Hardware
       |
Host Operating System
       |
Hypervisor
       |
Guest Operating System
       |
Application + Libraries
```

Every VM has its own guest OS, which creates extra overhead.

### Container

A container shares the host operating system kernel.

```text
Physical Hardware
       |
Host Operating System
       |
Docker Engine
       |
Container 1     Container 2
   App             App
   Libraries       Libraries
```

### Comparison

| Feature | Virtual Machine | Container |
|---|---|---|
| OS | Separate guest OS | Shares host kernel |
| Size | Generally larger | Generally lightweight |
| Startup | Usually slower | Usually faster |
| Resource overhead | Higher | Lower |
| Isolation | Virtualized machine | Process/container isolation |
| Portability | Yes | Yes |

**Important exam point:** A container is not a complete mini-VM. It shares the host OS kernel.

---

## 3. Docker Architecture

Docker has three important components.

### A. Docker Client

The user interacts with Docker using commands.

Example:

```bash
docker build
docker run
docker pull
```

The client sends instructions to the Docker daemon.

### B. Docker Daemon

The Docker daemon performs the actual Docker operations.

It manages:

- Images.
- Containers.
- Networks.
- Volumes.

### C. Docker Registry

A registry stores and distributes Docker images.

Example: Docker Hub.

### Architecture

```text
User
  |
  v
Docker Client
  |
  v
Docker Daemon
  |
  |------ Builds Images
  |
  |------ Runs Containers
  |
  |------ Manages Networks
  |
  |------ Manages Volumes

Docker Registry / Docker Hub
  |
  |------ Stores Images
  |------ Shares Images
```

**Remember:** Client gives commands, daemon performs operations, registry stores images.

---

## 4. Image vs Container

These are two of the most important Docker terms.

### Docker Image

**An image is a saved, read-only template used to create containers.**

It contains application code and the environment required to run it.

### Docker Container

**A container is a running instance of a Docker image.**

### Tiffin analogy

- Image = Recipe.
- Container = Prepared meal using that recipe.

One image can create multiple containers.

```text
             Docker Image
                  |
        ---------------------
        |         |         |
        v         v         v
    Container  Container  Container
        1         2         3
```

### Difference

| Image | Container |
|---|---|
| Template | Running instance |
| Read-only image layers | Has writable container layer |
| Used to create containers | Runs the application |
| Can be stored in registry | Runs on Docker Engine |

---

## 5. Docker Image Layers

A Docker image is made up of multiple layers.

Each instruction in a Dockerfile generally creates a layer or contributes to the image's build process.

Example:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

Conceptual layer flow:

```text
Layer 1: Python base image
       |
Layer 2: Working directory
       |
Layer 3: requirements.txt
       |
Layer 4: Installed dependencies
       |
Layer 5: Application code
```

### What is Docker layer caching?

Docker can reuse unchanged layers during a rebuild.

Example:

1. First build installs all Python dependencies.
2. You modify only `app.py`.
3. You rebuild the image.
4. Docker reuses the dependency-installation layer.
5. Only the changed application-code layer needs to be rebuilt.

This saves time.

### Best practice: Copy less-changing files first

Correct order:

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

Why?

- Dependencies usually change less frequently.
- Application code changes more frequently.
- Keeping dependency installation before application code helps Docker reuse cached layers.

**Exam line:** Docker layer caching avoids rebuilding unchanged layers and reduces image build time.

---

## 6. What is a Dockerfile?

**A Dockerfile is a text file containing instructions to build a Docker image.**

It tells Docker:

- Which base image to use.
- Where to work.
- Which files to copy.
- Which dependencies to install.
- Which port the application uses.
- Which command starts the application.

### Important Dockerfile instructions

| Instruction | Meaning |
|---|---|
| `FROM` | Select base image |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files into image |
| `RUN` | Execute command during image build |
| `EXPOSE` | Document intended container port |
| `CMD` | Default command when container starts |

### Example Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Explanation line by line

**1. FROM**

```dockerfile
FROM python:3.11-slim
```

Selects Python 3.11 slim as the base image.

**2. WORKDIR**

```dockerfile
WORKDIR /app
```

Sets `/app` as the working directory inside the image.

**3. COPY requirements**

```dockerfile
COPY requirements.txt .
```

Copies dependency information into the image.

**4. RUN**

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

Installs required Python packages while building the image.

**5. COPY application code**

```dockerfile
COPY . .
```

Copies the remaining application files into `/app`.

**6. EXPOSE**

```dockerfile
EXPOSE 8000
```

Documents that the application is expected to use port 8000 inside the container.

**Important:** `EXPOSE` alone does not publish the port to the host.

**7. CMD**

```dockerfile
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Defines the default command that starts the FastAPI application when the container runs.

---

## 7. Build a Docker image

Command:

```bash
docker build -t delivery-api:v1 .
```

Understand the command:

| Part | Meaning |
|---|---|
| `docker build` | Build image |
| `-t` | Assign image name/tag |
| `delivery-api` | Image name |
| `v1` | Image tag |
| `.` | Current directory is build context |

### What is build context?

**Build context is the set of files and directories Docker can access during the image build.**

In the command:

```bash
docker build -t delivery-api:v1 .
```

The `.` means the current directory is the build context.

Docker can use files from that context when executing `COPY` instructions.

### Important: .dockerignore

A `.dockerignore` file tells Docker which files should be excluded from the build context.

Example:

```text
.venv/
__pycache__/
.git/
*.ipynb
data/
```

Why ignore these files?

- `.venv/`: Local virtual environment is unnecessary inside the image.
- `__pycache__/`: Python cache files are unnecessary.
- `.git/`: Git history is not needed to run the application.
- `*.ipynb`: Experiment notebooks are not required for serving.
- `data/`: Training data should not be included unnecessarily.

**Important:** `.dockerignore` reduces unnecessary build-context content and helps avoid including large or sensitive files.

### Lecture 17 summary

1. Docker solves the "works on my machine" problem.
2. A container packages application code and dependencies.
3. Containers share the host OS kernel; VMs have a guest OS.
4. An image is a template; a container is its running instance.
5. Docker uses client, daemon and registry.
6. Docker images use layers and caching.
7. Dockerfile defines image-building instructions.
8. Copy files that change less frequently first.

---

# LECTURE 18 — PACKING OUR OWN TIFFIN: BUILD, RUN, PUSH

Lecture 17 explained Docker concepts. Lecture 18 applies them to our actual delivery-time prediction service.

## 1. Project folder structure

The lecture uses a `serve/` folder.

```text
serve/
│
├── app.py
├── model.joblib
├── requirements.txt
├── Dockerfile
├── .dockerignore
│
└── data/
```

Understand every file:

| File/Folder | Purpose |
|---|---|
| `app.py` | FastAPI application |
| `model.joblib` | Trained ML model |
| `requirements.txt` | Required Python libraries and versions |
| `Dockerfile` | Instructions to build Docker image |
| `.dockerignore` | Files excluded from build context |
| `data/` | Training data |

**Important concept:** We need the trained model for prediction, but we do not need the complete training dataset inside the serving image.

## 2. requirements.txt and dependency pinning

The model was trained using a particular version of scikit-learn.

Suppose the training environment used:

```text
scikit-learn==1.9.0
```

But the container installs:

```text
scikit-learn==1.6.1
```

The model may produce an `InconsistentVersionWarning` when loaded.

### Why does this happen?

A model is created and serialized using a particular library version. Loading it under a different version may cause compatibility problems.

### Solution: Pin dependency versions

Example:

```text
fastapi==0.116.1
uvicorn==0.35.0
scikit-learn==1.9.0
joblib==1.5.1
```

These are illustrative versions; use the exact versions required by the project.

**Dependency pinning means specifying exact package versions so that the environment can be reproduced consistently.**

Benefits:

- Reduces version mismatch.
- Makes builds reproducible.
- Helps avoid unexpected compatibility issues.

---

## 3. Actual Dockerfile for the delivery-time service

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Why is this order important?

First:

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

Then:

```dockerfile
COPY . .
```

Dependencies are copied and installed before application code.

If only `app.py` changes, Docker can reuse the dependency layer from its cache.

This makes rebuilding faster.

---

## 4. .dockerignore

Example:

```text
data/
__pycache__/
*.pyc
.venv/
.git/
mlruns/
*.ipynb
```

### Why are these files ignored?

| File/Folder | Reason |
|---|---|
| `data/` | Training dataset is not needed for serving |
| `__pycache__/` | Python cache files are unnecessary |
| `*.pyc` | Compiled Python cache files are unnecessary |
| `.venv/` | Host virtual environment should not be copied |
| `.git/` | Git history is unnecessary inside the image |
| `mlruns/` | Local MLflow experiment data is unnecessary for serving |
| `*.ipynb` | Notebooks are not required to run the API |

**Remember:** The model file `model.joblib` must be included because the API needs it to generate predictions.

---

## 5. Building the Docker image

Command:

```bash
docker build -t delivery-api:0.1 .
```

Explanation:

- `docker build`: Build an image.
- `-t`: Assign a tag.
- `delivery-api`: Image name.
- `0.1`: Image version/tag.
- `.`: Current directory is build context.

### What happens during the build?

Docker executes the Dockerfile instructions:

1. Pull/use the base Python image.
2. Set working directory.
3. Copy requirements.
4. Install dependencies.
5. Copy application files.

The first build may take longer because dependencies need to be downloaded and installed.

### What happens if app.py changes?

When you rebuild:

```bash
docker build -t delivery-api:0.1 .
```

Docker can reuse unchanged layers.

The dependency installation layer may show:

```text
CACHED
```

Only the changed application-code layer needs to be processed again.

**Exam point:** Docker cache avoids repeating unchanged build steps.

---

## 6. Running the Docker container

Command:

```bash
docker run -d -p 8000:8000 --name delivery-api delivery-api:0.1
```

Understand the flags:

| Part | Meaning |
|---|---|
| `docker run` | Create and start container |
| `-d` | Run in detached/background mode |
| `-p 8000:8000` | Map host port 8000 to container port 8000 |
| `--name delivery-api` | Give container a name |
| `delivery-api:0.1` | Image used to create container |

### Port mapping

```text
-p HOST_PORT:CONTAINER_PORT
```

Example:

```bash
-p 8000:8000
```

Means requests to host port 8000 are forwarded to container port 8000.

**Difference:**

- `EXPOSE 8000` documents the container's intended port.
- `-p 8000:8000` publishes/maps the port.

### Check container logs

```bash
docker logs delivery-api
```

This helps verify whether the application started correctly or encountered an error.

---

## 7. Testing the container

### Health endpoint

```bash
curl http://localhost:8000/health
```

Lecture example response:

```json
{
  "status": "ok",
  "model_loaded": true
}
```

This indicates that the service is responding and the model is loaded.

### Prediction endpoint

Prediction requires a POST request.

Example:

```bash
curl -X POST http://localhost:8000/predict \
-H "Content-Type: application/json" \
-d '{"distance_km":4.2,"prep_time_min":15,"traffic_level":2,"rain":0}'
```

Lecture example response:

```json
{
  "delivery_min": 35.4,
  "model_version": "1.0.0"
}
```

Another lecture example, using a heavy-rain order, produces an estimate of 69.7 minutes.

**Important:** These are slide examples, not guaranteed predictions from another model.

### Common testing mistake

Opening `/predict` directly in the browser address bar sends a GET request.

But our prediction endpoint expects POST.

Use:
- `curl` with POST.
- FastAPI `/docs` interface.

---

## 8. Docker Image Naming

A complete image name follows this structure:

```text
registry/username/repository:tag
```

Example:

```text
docker.io/username/delivery-api:0.1
```

| Part | Meaning |
|---|---|
| `docker.io` | Registry |
| `username` | Docker Hub username |
| `delivery-api` | Repository/image name |
| `0.1` | Version tag |

### What is a Docker tag?

A tag identifies a particular named version of an image.

Example:

```text
delivery-api:0.1
delivery-api:0.2
delivery-api:1.0
```

Using versioned tags makes it easier to identify and distribute the intended image.

### Tag an image

```bash
docker tag delivery-api:0.1 username/delivery-api:0.1
```

This adds another name to the same image.

**Important:** Tagging does not create a new copy of the image. It adds another reference/name to the same image ID.

---

## 9. Push image to Docker Hub

### Step 1: Login

```bash
docker login
```

This authenticates the user with Docker Hub.

### Step 2: Push

```bash
docker push username/delivery-api:0.1
```

This uploads the image to Docker Hub.

### What happens during push?

Docker uploads the image layers to the registry.

If some layers already exist in the registry, Docker can reuse them instead of uploading them again.

At the end, Docker displays a digest, which acts as a content fingerprint for the pushed image.

## 10. Pull image on another machine

On another computer:

```bash
docker pull username/delivery-api:0.1
```

This downloads the image.

Then run it:

```bash
docker run -d -p 8000:8000 username/delivery-api:0.1
```

Test it:

```bash
curl http://localhost:8000/health
```

This demonstrates the main benefit of Docker: the same packaged application can run on another machine without manually recreating its Python environment.

### Complete Docker workflow

```text
Dockerfile + Application
          |
          v
       BUILD
          |
          v
      Docker Image
          |
          v
        RUN
          |
          v
     Test Container
          |
          v
        TAG
          |
          v
       LOGIN
          |
          v
        PUSH
          |
          v
      Docker Hub
          |
          v
        PULL
          |
          v
    Another Machine
```

---

## 11. What should stay inside and outside the image?

This is a very important concept.

### What goes inside the Docker image?

- Application code.
- Required libraries.
- Trained model file.
- Start command.
- Required runtime files.

### What stays outside?

- Training datasets.
- Passwords and secrets.
- Machine-specific settings.
- Temporary logs and outputs.

### Why not include training data?

The serving application only needs the trained model to generate predictions.

The complete training dataset is usually unnecessary.

Including it can:
- Increase image size.
- Increase build and transfer time.
- Expose unnecessary data.

**Remember:** Ship the model, not the textbook.

### Why should secrets not be placed inside Dockerfile?

Bad example:

```dockerfile
ENV DB_PASSWORD=secret123
```

Problem:

- Image layers can be inspected.
- Secrets may remain in image history.
- Anyone who gets access to the image may discover sensitive information.

Better approach: Pass secrets at runtime.

```bash
docker run -d \
-p 8000:8000 \
-e DB_PASSWORD="your_password" \
delivery-api:0.1
```

For production systems, use a proper secret manager rather than hard-coding sensitive values into commands.

---

## 12. Common Docker errors and solutions

| Error | Possible cause / solution |
|---|---|
| Docker daemon not running | Start Docker Desktop or Docker Engine |
| Port already allocated | Stop/remove old container or use another host port |
| Container exits immediately | Inspect using `docker logs` |
| `/predict` fails in browser | Browser sends GET; use POST |
| Push denied | Check Docker login and image username/name |
| Dependency warning | Check and pin compatible package versions |
| Image too large | Use `.dockerignore` and avoid unnecessary files |

### Important Docker commands

| Command | Purpose |
|---|---|
| `docker build -t name:tag .` | Build image |
| `docker images` | List images |
| `docker run -d -p 8000:8000 image` | Run container in background |
| `docker ps` | Show running containers |
| `docker logs name` | Show container logs |
| `docker exec name ls /app` | Run command inside container |
| `docker tag old new` | Add another image name/tag |
| `docker login` | Login to registry |
| `docker push image` | Upload image |
| `docker pull image` | Download image |
| `docker rm -f name` | Force remove container |
| `docker rmi image:tag` | Remove image |

## 13. Lecture 18 — Final summary

1. The `serve/` folder contains API, trained model, dependencies and Docker configuration.
2. Dependency versions should be pinned for reproducibility.
3. Dockerfile builds the image.
4. `.dockerignore` excludes unnecessary files.
5. Docker build uses layers and cache.
6. `docker run` starts the container and `-p` publishes the port.
7. The image can be tagged and pushed to Docker Hub.
8. Another machine can pull and run the same image.
9. Training data and secrets should stay outside the image.

**One-line memory trick:** Build → Run → Test → Tag → Login → Push → Pull.

---

# LECTURE 19 — WIRING THE BOXES: NETWORKS, VOLUMES, LIFECYCLE

Lecture 18 created and pushed one Docker image.

But a real application requires multiple services.

Our delivery-time API may need:

- MLflow server for experiment tracking.
- Database for storing real orders.
- Cache for future performance improvements.

Now we need to connect and manage multiple containers.

## 1. Docker Networking

### What is a Docker Network?

**A Docker network is a private network that allows connected containers to communicate with each other.**

Example:

```text
Network: delivery-net

     API Container
           |
           | communicates with
           v
    MLflow Container
```

The API container needs to access the MLflow server.

Instead of using its IP address, it can use the MLflow container's name.

Example:

```text
http://mlflow:5000
```

### How does it work?

Docker provides DNS functionality inside the network.

DNS (Domain Name System) translates a hostname into the appropriate IP address.

```text
API container requests:

http://mlflow:5000
          |
          v
Docker DNS resolves "mlflow"
          |
          v
Correct container IP is found
          |
          v
Connection established
```

### Why use names instead of IP addresses?

Container IP addresses may change when containers restart.

But the container name remains the same.

Therefore, using names is more reliable than hard-coding container IP addresses.

**Important:** Containers outside the network cannot automatically access services through that private network.

---

## 2. localhost inside a container

This is one of the most important exam concepts.

Suppose the API container needs to access the MLflow server.

Wrong address:

```text
http://localhost:5000
```

Correct address:

```text
http://mlflow:5000
```

### Why?

`localhost` always refers to the current container when the request is made from inside that container.

| Where request is made | Meaning of localhost |
|---|---|
| Inside API container | API container itself |
| Inside MLflow container | MLflow container itself |
| On host machine | Host machine |

Therefore, API cannot reach MLflow using `localhost:5000`, because MLflow is running in another container.

### Easy memory trick

**localhost = myself.**

To contact another container, use its container name.

---

## 3. Create a Docker Network

### Step 1: Create network

```bash
docker network create delivery-net
```

This creates a network named `delivery-net`.

### Step 2: Start MLflow container

```bash
docker run -d \
--name mlflow \
--network delivery-net \
-p 5000:5000 \
ghcr.io/mlflow/mlflow:v3.15.1 \
mlflow server \
--backend-store-uri sqlite:///mlflow.db \
--host 0.0.0.0 \
--port 5000
```

### Step 3: Start API container

```bash
docker run -d \
--name api \
--network delivery-net \
-p 8000:8000 \
gtiiitl/delivery-api:0.1
```

Both containers use:

```bash
--network delivery-net
```

Therefore, they are connected to the same network.

The API can contact MLflow using:

```text
http://mlflow:5000
```

### Important flags

| Flag | Meaning |
|---|---|
| `--name mlflow` | Name of container |
| `--network delivery-net` | Attach container to network |
| `-p 5000:5000` | Publish/map port |
| `-d` | Run in background |

**Remember:** `--name` defines the name other containers can use to contact the container.

### Proving that networking works

From inside the API container:

```bash
docker exec api python -c "import urllib.request; r=urllib.request.urlopen('http://mlflow:5000/health'); print('status', r.status)"
```

Lecture example:

```text
status 200
```

Now try:

```bash
docker exec api python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"
```

This fails because localhost inside API refers to API itself, not MLflow.

---

## 4. Common networking mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Using localhost to access another container | localhost means current container | Use container name |
| Publishing database port unnecessarily | Other machines may be able to reach it | Publish only required ports |
| Forgetting `--network` | Containers cannot communicate through the intended network | Attach both containers to same network |
| Hard-coding container IP | IP may change after restart | Use container name |

**Security point:** Do not publish ports that do not need to be accessible from outside. For example, a database usually should not be publicly exposed unnecessarily.

---

# 5. Docker Volumes — Persistent Storage

## The problem: Data disappears with the container

Imagine:

1. MLflow container starts.
2. You log an experiment run.
3. The experiment information is stored inside the container's filesystem.
4. You delete the container.
5. You create a new MLflow container.

What happens?

The old experiment data disappears because it was stored in the container's writable filesystem layer.

**Important:** A container's writable layer does not survive container deletion.

### What is a Docker Volume?

**A Docker volume is storage managed by Docker that exists independently of a container.**

Even if the container is deleted, the volume and its data remain.

### Simple analogy

A container is like a gas stove.

A volume is like a gas cylinder.

You can replace the stove, but the cylinder remains and can be connected to another stove.

```text
       Container 1
            |
            | uses
            v
       Docker Volume
            |
            | survives deletion
            v
       Container 2
            |
            | uses same data
            v
       Existing Data
```

## 6. Volume vs Bind Mount

Both connect storage to a container, but they work differently.

### Docker Volume

Storage managed by Docker.

Example:

```bash
-v mlflow-data:/data
```

- `mlflow-data` = volume name.
- `/data` = path inside container.

**Best use:** Persistent application data such as database files and MLflow tracking data.

### Bind Mount

Maps a specific folder on the host machine into a container.

Example:

```bash
-v ./app:/app
```

- `./app` = folder on host machine.
- `/app` = folder inside container.

**Best use:** Development, when you want changes in local code to appear inside the container.

### Comparison

| Docker Volume | Bind Mount |
|---|---|
| Managed by Docker | Uses a host folder/path |
| Docker manages storage location | User specifies host path |
| Good for persistent data | Good for development/code editing |
| Example: database data | Example: source code folder |

**Remember:**
- Real application data → Volume.
- Code editing during development → Bind mount.

---

## 7. Create and attach a named volume

### Step 1: Create volume

```bash
docker volume create mlflow-data
```

### Step 2: Start MLflow with volume

```bash
docker run -d \
--name mlflow \
--network delivery-net \
-p 5000:5000 \
-v mlflow-data:/data \
ghcr.io/mlflow/mlflow:v3.15.1 \
mlflow server \
--backend-store-uri sqlite:////data/mlflow.db \
--host 0.0.0.0 \
--port 5000
```

Understand this part:

```bash
-v mlflow-data:/data
```

| Part | Meaning |
|---|---|
| `mlflow-data` | Docker volume |
| `/data` | Mount location inside container |

Now the database is stored at:

```text
/data/mlflow.db
```

But the data physically lives in the Docker-managed volume, not in the container's writable layer.

### Why are there four slashes?

```text
sqlite:////data/mlflow.db
```

The four slashes represent an absolute filesystem path `/data/mlflow.db` after the SQLite URI prefix.

This tells MLflow to use the database file inside `/data`.

## 8. What happens when we replace the container?

Without a volume:

```text
Create MLflow container
        |
        v
Log experiments
        |
        v
Delete container
        |
        v
Create new container
        |
        v
Old experiment data is lost
```

With a volume:

```text
Create MLflow container
        |
        v
Attach mlflow-data volume
        |
        v
Log experiments into volume
        |
        v
Delete container
        |
        v
Create new container
        |
        v
Attach same volume
        |
        v
Old experiment data survives
```

### Check volume information

```bash
docker volume ls
```

This lists Docker volumes.

### Important warning: Volume is not a backup

A volume survives container deletion, but it is generally stored on the same machine.

If the machine or its disk fails, the volume data may also be lost.

A backup must be stored separately.

### Common volume mistakes

1. Storing important data only inside the container.
2. Accidentally mounting over application code, causing the expected files to become hidden by an empty host folder.
3. Never cleaning unused volumes, which can consume disk space.
4. Assuming a Docker volume is a backup.

---

# 9. Container Lifecycle and Management

Now we have multiple containers, networks and volumes.

We need to manage containers properly.

The important Docker management commands are:

- `ps`
- `logs`
- `exec`
- `stop`
- `start`
- `rm`
- `prune`

## A. docker ps — Check running containers

```bash
docker ps
```

Shows currently running containers.

Example:

```text
NAME      IMAGE                       STATUS
mlflow    ghcr.io/mlflow/mlflow       Up
api       delivery-api:0.1            Up
```

### Show all containers

```bash
docker ps -a
```

Difference:

| Command | What it shows |
|---|---|
| `docker ps` | Only running containers |
| `docker ps -a` | Running and stopped containers |

**Exam trap:** If a container has crashed or exited, it may not appear in `docker ps`, but it will appear in `docker ps -a`.

## B. docker stop — Stop a container

```bash
docker stop api
```

Stops the running container.

But the container is not deleted.

## C. docker start — Start an existing container

```bash
docker start api
```

Starts the same existing stopped container again.

### stop vs start

- `stop` stops the container.
- `start` starts that same container again.
- Neither command deletes the container.

## D. Exited (0) vs Exited (1)

When a container stops, its status may look like:

```text
Exited (0)
```

or:

```text
Exited (1)
```

| Exit code | Meaning |
|---|---|
| `Exited (0)` | Clean/successful exit |
| `Exited (1)` | Error or unsuccessful exit |

An exit code helps identify whether the process finished normally or encountered a problem.

## E. docker logs — Read container logs

```bash
docker logs api
```

Displays output and error messages generated by the container.

Example:

```text
ModuleNotFoundError: No module named 'fastapi'
```

This tells us that the FastAPI dependency is missing.

**Logs are like the diary of a container.**

### Why check logs before rebuilding?

If a container crashes, the logs may contain the exact error.

If you immediately delete or rebuild it, you may lose useful evidence for debugging.

## F. docker exec — Execute command inside a running container

Example:

```bash
docker exec api ls /app
```

This runs `ls /app` inside the API container.

To open an interactive shell:

```bash
docker exec -it api sh
```

Uses:

- Inspect files.
- Check database location.
- Debug the application.
- Run commands inside a container.

## G. docker rm — Delete a container

```bash
docker rm api
```

Removes a stopped container.

To forcefully remove a running container:

```bash
docker rm -f api
```

**Important:** Removing a container deletes the container itself. Data stored only inside its writable layer is also lost.

A separately attached named volume survives unless that volume is separately removed.

## H. docker system df — Check Docker disk usage

```bash
docker system df
```

Shows the disk space used by:

1. Images.
2. Containers.
3. Local volumes.
4. Build cache.

Example from the lecture:

| Type | Example size |
|---|---:|
| Images | 1.903 GB |
| Containers | 1.962 MB |
| Local volumes | 1.745 MB |
| Build cache | 1.238 GB |

The example demonstrates that images and build cache can consume much more space than containers.

## I. docker container prune — Remove stopped containers

```bash
docker container prune
```

Removes all stopped containers.

To skip the confirmation prompt:

```bash
docker container prune -f
```

**Warning:** This command removes every stopped container, not just the one you created.

On a shared machine, it may remove a teammate's stopped containers too.

---

## 10. Important command comparison

| Command | Meaning |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker logs name` | Read container logs |
| `docker exec name command` | Run command inside container |
| `docker stop name` | Stop container |
| `docker start name` | Start existing container |
| `docker rm name` | Remove stopped container |
| `docker rm -f name` | Forcefully remove container |
| `docker system df` | Check Docker disk usage |
| `docker container prune` | Remove all stopped containers |
| `docker volume ls` | List Docker volumes |

## 11. How to debug a crashed container

Suppose a teammate's container shows:

```text
Exited (1) 2 minutes ago
```

They want to immediately run:

```bash
docker rm -f api
```

That is not the correct first step.

First inspect:

### Step 1: Read logs

```bash
docker logs api
```

Look for:
- Missing dependencies.
- Invalid configuration.
- Application exceptions.
- Port or startup errors.

### Step 2: Check container status

```bash
docker ps -a
```

Confirm:
- Container name.
- Exit status.
- Exit code.
- Whether it is still stopped.

Then fix the root cause before rebuilding or recreating the container.

**Exam line:** Always inspect logs before removing or rebuilding a failed container.

## 12. Common lifecycle mistakes

1. Restarting a crashed container without checking logs.
2. Running `docker rm -f` immediately and deleting debugging evidence.
3. Confusing `stop` with `rm`.
4. Running `prune` casually on a shared machine.

### Difference between stop, rm and prune

| Command | Effect |
|---|---|
| `stop` | Stops one container but keeps it |
| `rm` | Deletes a container |
| `prune` | Deletes all stopped containers |

---

## 13. Complete Lecture 19 architecture

```text
                    HOST MACHINE
                         |
                  Docker Network
                   delivery-net
                         |
               ---------------------
               |                   |
               v                   v
          API Container       MLflow Container
               |                   |
          Port 8000             Port 5000
               |                   |
               |---- mlflow:5000 ->|
                                   |
                              /data/mlflow.db
                                   |
                                   v
                             Docker Volume
                              mlflow-data
```

### What is happening?

1. API and MLflow containers are connected to the same Docker network.
2. API contacts MLflow using the name `mlflow`.
3. MLflow stores tracking data in `/data/mlflow.db`.
4. `/data` is connected to a named Docker volume.
5. The volume preserves data when the MLflow container is deleted.
6. Docker lifecycle commands help inspect, debug and manage both containers.

## 14. Lecture 19 — Final summary

1. Containers on the same Docker network communicate using container names.
2. `localhost` inside a container refers to that same container.
3. Data stored only in a container's writable layer is lost when the container is deleted.
4. Volumes preserve data independently of containers.
5. Bind mounts map host folders into containers and are useful during development.
6. `docker ps` lists running containers; `docker ps -a` lists all containers.
7. `docker logs` helps identify why a container failed.
8. `docker exec` runs commands inside a running container.
9. `docker stop` keeps the container; `docker rm` deletes it.
10. `docker container prune` deletes all stopped containers.

**One-line memory trick:** Wire it, keep its data, and read its diary.

---

# FINAL COMPARISON — ALL FOUR LECTURES

| Lecture | Main topic | Main problem solved |
|---|---|---|
| L15 | Cloud deployment | Application should be accessible online |
| L17 | Docker fundamentals | Application should run consistently on different machines |
| L18 | Docker build, run and push | Package and distribute the application |
| L19 | Networks, volumes and lifecycle | Connect containers, preserve data and manage services |

## How all four lectures connect

```text
LECTURE 15 — CLOUD
Deploy application on a public host
             |
             v
LECTURE 17 — DOCKER FUNDAMENTALS
Understand images, containers and Dockerfiles
             |
             v
LECTURE 18 — BUILD, RUN, PUSH
Build image and publish it to Docker Hub
             |
             v
LECTURE 19 — NETWORKS, VOLUMES, LIFECYCLE
Connect API and MLflow containers
Preserve MLflow data using volumes
Manage containers using Docker commands
```

---

# LAST-MINUTE EXAM REVISION SHEET

## Lecture 15 — Must remember

- Cloud = somebody else's professionally maintained computer.
- Three levels: Machine, Platform, Model Service.
- Machine = most control and most work.
- Platform = push code, platform builds and runs it.
- Model Service = push model, provider serves it.
- Uptime = service availability.
- Elasticity = resources adjust according to demand.
- Free deployment options in lecture: Hugging Face Spaces and Render.
- Host needs `requirements.txt` and a start command.
- Start command:

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

- `0.0.0.0` = listen on all interfaces.
- `$PORT` = host-assigned port.
- `/health` = health check.
- Vendor lock-in = difficulty/cost of moving away from provider.
- Managed ML examples: Vertex AI, SageMaker, Azure ML.

## Lecture 17 — Must remember

- Docker solves "works on my machine".
- Container = application + dependencies + runtime environment.
- Container shares host OS kernel.
- VM has its own guest OS.
- Image = read-only template.
- Container = running image instance.
- Docker Client sends commands.
- Docker Daemon performs operations.
- Docker Registry stores images.
- Dockerfile builds image.
- `FROM` = base image.
- `WORKDIR` = working directory.
- `COPY` = copy files.
- `RUN` = build-time command.
- `EXPOSE` = documents intended port.
- `CMD` = default startup command.
- Layer caching reuses unchanged layers.
- Copy less-changing files before frequently changing files.

## Lecture 18 — Must remember

- `requirements.txt` = dependencies.
- Pin versions using `==`.
- `.dockerignore` = exclude unnecessary files from build context.
- Build:

```bash
docker build -t delivery-api:0.1 .
```

- Run:

```bash
docker run -d -p 8000:8000 --name delivery-api delivery-api:0.1
```

- `-d` = background.
- `-p` = host-to-container port mapping.
- `docker logs` = inspect output/errors.
- `docker tag` = add another image name.
- `docker login` = authenticate.
- `docker push` = upload image.
- `docker pull` = download image.
- Ship model, not training dataset.
- Never bake secrets into Dockerfile.

## Lecture 19 — Must remember

- Network = communication between containers.
- Same network = containers can reach each other by name.
- `http://mlflow:5000` = correct container-to-container address.
- `localhost` = current container.
- Volume = persistent Docker-managed storage.
- Bind mount = host folder mapped into container.
- `-v mlflow-data:/data` = named volume mounted at `/data`.
- `docker ps` = running containers.
- `docker ps -a` = all containers.
- `docker logs` = debugging.
- `docker exec` = command inside container.
- `docker stop` = stop but keep.
- `docker start` = restart existing container.
- `docker rm` = delete.
- `Exited (0)` = clean exit.
- `Exited (1)` = error exit.
- `docker system df` = disk usage.
- `docker container prune` = remove all stopped containers.

---

# IMPORTANT EXAM DIFFERENCES

| Comparison | Correct distinction |
|---|---|
| Machine vs Platform | Machine requires more manual setup; platform manages much of it |
| Platform vs Model Service | Platform runs application code; model service manages model serving |
| Container vs VM | Container shares host kernel; VM has guest OS |
| Image vs Container | Image is template; container is running instance |
| RUN vs CMD | RUN executes during build; CMD runs when container starts |
| EXPOSE vs -p | EXPOSE documents port; `-p` publishes port |
| Build vs Run | Build creates image; run creates/starts container |
| Tag vs Push | Tag adds image reference; push uploads image |
| Volume vs Bind Mount | Docker-managed storage vs host-folder mapping |
| localhost vs Container Name | localhost is current container; name identifies another container |
| stop vs rm | stop keeps container; rm deletes it |
| ps vs ps -a | running only vs all containers |
| logs vs exec | logs inspect output; exec runs command inside container |
| Volume vs Backup | Volume persists locally; backup should be stored separately |

---

# HIGH-VALUE COMMANDS TO MEMORISE

## Cloud deployment

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

## Docker build and run

```bash
docker build -t delivery-api:0.1 .

docker run -d -p 8000:8000 --name api delivery-api:0.1
```

## Docker Hub

```bash
docker tag delivery-api:0.1 username/delivery-api:0.1

docker login

docker push username/delivery-api:0.1

docker pull username/delivery-api:0.1
```

## Docker networking

```bash
docker network create delivery-net
```

```bash
docker run -d --name mlflow --network delivery-net -p 5000:5000 IMAGE
```

```bash
docker run -d --name api --network delivery-net -p 8000:8000 IMAGE
```

Container-to-container URL:

```text
http://mlflow:5000
```

## Docker volumes

```bash
docker volume create mlflow-data
```

```bash
docker run -d --name mlflow -v mlflow-data:/data IMAGE
```

## Container management

```bash
docker ps
docker ps -a
docker logs api
docker exec -it api sh
docker stop api
docker start api
docker rm api
docker system df
docker container prune
docker volume ls
```

---

# Final memory map

Remember these four sentences:

1. **L15:** Cloud gives our application a publicly accessible place to run.
2. **L17:** Docker packages our application so it works consistently across machines.
3. **L18:** We build, run, tag, push and pull the Docker image.
4. **L19:** We connect containers using networks, preserve data using volumes, and manage containers using lifecycle commands.

If you understand these four lectures as one continuous deployment journey, you can answer both conceptual and scenario-based questions much more easily.
























# SCSE3040 — Machine Learning Operations
# Complete Revision Notes: Lecture 20, 21, 22 & 23

> **Goal:** Ek baar properly padhne ke baad concepts, architecture, commands aur exam scenarios clearly samajh aa jaayein.

---

# LECTURE 20 — The Whole Stack, One Command

## 1. What is Docker Compose?

Earlier, we used Docker to run individual containers. But an ML application may require multiple containers, such as:

1. FastAPI — Prediction API.
2. MLflow — Experiment tracking server.

Manually running each container requires multiple commands and configurations.

**Docker Compose** allows us to define and manage multiple containers, networks and volumes using a single YAML file.

### Analogy

Imagine a restaurant with a kitchen and billing counter. Instead of opening each department manually, the manager gives one instruction: "Start the restaurant."

Docker Compose works similarly.

**Main configuration file:**

```text
compose.yaml
```

## 2. Important Components of Compose File

### A. Services

A service represents an application component/container.

```yaml
services:
  api:
    image: delivery-api:0.1

  mlflow:
    image: ghcr.io/mlflow/mlflow:v3.15.1
```

Here, `api` and `mlflow` are two services.

**Important:** A service name automatically becomes its hostname inside the Compose network.

Example:

```text
http://mlflow:5000
```

The API can access the MLflow service using its service name.

### B. Image vs Build

| image | build |
|---|---|
| Uses an existing image. | Builds an image using a Dockerfile. |
| Image may be local or pulled from a registry. | Requires source/build context. |

Example:

```yaml
services:
  api:
    image: delivery-api:0.1
```

Or:

```yaml
services:
  api:
    build: .
```

### C. Ports

Maps the host machine's port to the container's port.

```yaml
ports:
  - "8000:8000"
```

Format:

`HOST_PORT:CONTAINER_PORT`

Host port 8000 forwards traffic to container port 8000.

### D. Volumes

Volumes provide persistent storage.

```yaml
volumes:
  - mlflow-data:/data
```

Data stored in the volume can survive container replacement.

## 3. Important Docker Compose Commands

| Command | Purpose |
|---|---|
| `docker compose up -d` | Starts the complete stack in background. |
| `docker compose ps` | Shows service/container status. |
| `docker compose logs` | Displays service logs. |
| `docker compose exec api bash` | Executes a command inside API container. |
| `docker compose down` | Removes containers and network. |
| `docker compose down -v` | Also removes named volumes. |

**Important exam trap:**

- `docker compose down` → Named volumes normally survive.
- `docker compose down -v` → Named volumes are also deleted, causing persistent data loss.

## 4. Docker Compose Networking

Docker Compose automatically creates a shared network for its services.

Example:

```text
API Container → MLflow Container
```

API accesses MLflow using:

```text
http://mlflow:5000
```

### Why not localhost?

Inside a container, `localhost` means the current container itself.

| Address | Meaning |
|---|---|
| localhost | Current container |
| mlflow | MLflow service |
| api | API service |

Containers on the same network can communicate using service names without publishing ports to the host.

**Exam statement:** Publish only the ports that need to be accessed from outside the Docker network.

## 5. Started vs Ready

Suppose API depends on MLflow.

MLflow container starts, but its application is still loading the database.

If API sends a request immediately, it may fail.

- **Started:** Container process has started.
- **Ready/Healthy:** Application is ready to handle requests.

### Solution: Health Check

A health check periodically checks whether an application is healthy.

Example:

```yaml
depends_on:
  mlflow:
    condition: service_healthy
```

This makes API wait for MLflow to become healthy.

**Remember:** `depends_on` alone generally controls startup order. Health checks are needed to verify readiness.

## 6. Environment Variables and Secrets

Passwords, API keys and database credentials should not be hardcoded inside `compose.yaml`.

Use environment variables or a runtime secret manager.

Example:

```yaml
services:
  api:
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
```

Store values in `.env`.

Important points:

- Add `.env` to `.gitignore`.
- Never commit passwords or API keys to GitHub.
- Never bake secrets into public Docker images.
- Use a proper secret manager in production.

## 7. Limitations of Docker Compose

Docker Compose is mainly suitable for managing application stacks on one machine.

It does not provide full multi-machine orchestration, cluster-wide scaling or high availability.

Kubernetes is used for these larger production requirements.

### L20 Quick Revision

- Docker Compose = Multiple containers managed using one YAML file.
- Services = Application components.
- `image` = Existing image.
- `build` = Build image.
- `ports` = Host-container port mapping.
- `volumes` = Persistent data.
- Service name = Internal hostname.
- Health check = Application readiness.
- `down` = Volumes preserved.
- `down -v` = Named volumes deleted.
- `.env` = Environment configuration/secrets.

---

# LECTURE 21 — Pipelines, and What the Logs Whisper

Two major concepts:

1. Pipelines — Organising ML workflow into repeatable steps.
2. Logging — Recording application events and errors.

## 1. What is a Pipeline?

A pipeline is a named, ordered sequence of steps written in code so that the process can be rerun and audited.

### Analogy

Think of a cooking recipe:

1. Collect ingredients.
2. Clean ingredients.
3. Prepare food.
4. Cook.
5. Serve.

If the recipe is written down, anyone can follow the same steps in the same order.

Similarly, an ML pipeline defines the steps required to process data, train a model or deploy an application.

### Two Important Benefits

**1. Reproducibility:** The same process can be executed again.

**2. Auditability:** We can check what ran, when it ran and with which data/configuration.

A notebook where someone manually runs cells in a remembered order is not a proper pipeline.

Pipeline steps should be written in code with a clear entry point.

## 2. Three Pipelines of an ML Project

### A. Data Pipeline

**Steps:**

```text
Collect → Validate → Version
```

1. Collect fresh data.
2. Validate schema, types, ranges and expected columns.
3. Version the dataset using DVC.

**Output:** Validated and versioned dataset.

Example of schema validation:

Expected columns:

```text
distance_km
traffic_level
delivery_time
```

If a required column is missing or has an invalid type, validation should fail.

### B. Model Pipeline

**Steps:**

```text
Train → Track → Register
```

1. Train the model.
2. Track experiments using MLflow.
3. Register the winning model.

MLflow records:

- Model parameters.
- Performance metrics such as MAE.
- Model artifacts/files.

**Champion Alias:** The best selected model can be identified using an alias such as `@champion` in the model registry.

**Output:** Registered and versioned model.

### C. Deploy Pipeline

**Steps:**

```text
Build → Compose Up → Smoke Test
```

1. Build Docker image.
2. Push image to registry.
3. Start services using Docker Compose.
4. Test `/health`.
5. Test one known prediction.

**Output:** Running and verified application.

### Tool Mapping — Very Important

| Tool | Pipeline |
|---|---|
| DVC | Data |
| Schema validation | Data |
| MLflow tracking | Model |
| Model Registry | Model |
| Docker build | Deploy |
| Docker Compose | Deploy |
| Smoke test | Deploy |

## 3. Why Keep Three Pipelines Separate?

Suppose we retrain a model using new data.

We do not need to unnecessarily rebuild the entire MLflow infrastructure or restart unrelated services.

Separating pipelines provides:

- Clear responsibilities.
- Easy debugging.
- Better reproducibility.
- Independent execution.
- Easier automation.

Training should not be unnecessarily mixed into the API container.

**Important:** Each pipeline should perform its own responsibility.

## 4. What is Logging?

Logging is the process of recording application events, errors and operational information for debugging and monitoring.

### Analogy

Think of logging as an application's diary.

The diary records important events so we can understand what happened, even if the problem occurred at 2 AM.

## 5. Four Components of a Log Record

| Component | Meaning |
|---|---|
| Timestamp | When did it happen? |
| Log Level | How serious was it? |
| Logger/Module | Where did it happen? |
| Message/Details | What happened? |

Example:

```text
2026-12-20 INFO delivery.api
prediction served: distance_km=4.2 duration_ms=11 model=1.0.0
```

## 6. Five Logging Levels

| Level | Meaning | Example |
|---|---|---|
| DEBUG | Detailed developer information | Feature row created |
| INFO | Normal application operation | Prediction served |
| WARNING | Unusual situation, but service continues | Traffic near limit |
| ERROR | An operation failed | Invalid request |
| CRITICAL | Serious failure; application may stop | Model missing at startup |

**Severity order:**

```text
DEBUG → INFO → WARNING → ERROR → CRITICAL
```

Production usually records INFO and above.

## 7. Why is print() Not Enough?

`print()` gives simple output but is insufficient for production monitoring.

Problems:

1. No proper severity levels.
2. No automatic structured timestamps.
3. No logger/module information.
4. Searching and monitoring output is difficult.

Python logging example:

```python
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Prediction served")
logging.warning("Traffic near limit")
logging.error("Invalid request")
```

### Important: Never Ignore Errors

Wrong:

```python
try:
    predict()
except:
    pass
```

This silently hides the error.

Instead, log the exception and handle it properly.

**Security:** Never log passwords, API keys, customer phone numbers or addresses.

## 8. Logging in Containers

Containers should generally send logs to stdout/stderr instead of storing them only inside a file in the container.

Why?

If a container is deleted, its writable layer and internal log file may disappear.

**stdout = Standard Output**

Docker captures stdout/stderr so that logs can be accessed using:

```bash
docker compose logs api
```

This displays the captured logs of the API service.

### Industry Logging Flow

```text
Application
     ↓
stdout / stderr
     ↓
Logging Agent
     ↓
Central Logging System
     ↓
Search + Monitoring + Alerts
```

Central logging systems allow teams to search and analyse logs.

### Alerts

Alerts should be based on meaningful conditions rather than every individual log.

Example:

If ERROR logs exceed 1% within 5 minutes, an alert can be generated.

Too many alerts create noise, while too few can hide important failures.

### L21 Quick Revision

- Pipeline = Written, ordered and repeatable steps.
- Reproducibility = Repeat the same process.
- Auditability = Maintain process history.
- Data = Collect → Validate → Version.
- Model = Train → Track → Register.
- Deploy = Build → Compose Up → Smoke Test.
- Log = Timestamp + Level + Logger + Message.
- Levels = DEBUG → INFO → WARNING → ERROR → CRITICAL.
- Production containers = stdout/stderr.
- View logs = `docker compose logs api`.

---

# LECTURE 22 — Kubernetes: The Manager That Never Sleeps

## 1. Why Do We Need Kubernetes?

Suppose our delivery prediction application is running.

Suddenly:

- Traffic increases three times.
- One container crashes at night.
- The machine requires maintenance.

Someone must restart containers, create additional copies and move workloads to other machines.

Managing all this manually is difficult.

**Kubernetes** is a container orchestration platform that automatically manages containers across multiple machines.

### Analogy

Imagine a restaurant manager:

- If a worker is absent, the manager arranges a replacement.
- If one counter is busy, additional workers are assigned.
- Work is distributed between different stations.

Kubernetes performs similar management for containers.

## 2. What is Orchestration?

Orchestration means automatically starting, restarting, replacing and managing containers according to the desired configuration.

### Desired State vs Actual State

Suppose we declare:

```text
Desired State = 3 Pods
Actual State  = 2 Pods
```

Kubernetes detects the difference and works to restore the desired state.

- Desired State = What we want.
- Actual State = What is currently running.
- Reconciliation = Detecting and fixing the difference.

### Declarative vs Imperative

| Imperative | Declarative |
|---|---|
| Tells the system how to do something. | Tells the system what final state is required. |
| Start one container. | Maintain 3 replicas. |
| Individual actions. | Desired outcome. |

Kubernetes primarily follows a declarative approach.

## 3. Docker Compose vs Kubernetes

| Docker Compose | Kubernetes |
|---|---|
| Mainly one machine | Multiple machines |
| Restarts a container | Can replace workload on another node |
| Scaling generally configured manually | Supports automated scaling |
| Development/small stacks | Production orchestration |
| Simple management | Advanced cluster management |

Important:

- Docker Compose is suitable for small projects and development.
- Kubernetes is useful for large-scale orchestration.
- Kubernetes does not make a slow ML model faster.
- Kubernetes does not replace Docker image building. Images still need to be built.

## 4. What is a Kubernetes Cluster?

A cluster is a group of machines managed together by Kubernetes.

It has two main parts:

### A. Control Plane

The brain or management office of Kubernetes.

It manages the cluster and makes decisions.

### B. Worker Nodes

Machines where application workloads actually run.

**Remember:**

- Control Plane = Makes decisions.
- Worker Node = Runs application workloads.

In a learning environment, one machine can perform both roles.

## 5. Control Plane Components

### A. API Server

Acts as the front desk of Kubernetes.

All instructions and requests go through the API Server.

### B. etcd

Stores the complete cluster state and configuration.

Think of it as Kubernetes' notebook/database.

**Important:** etcd must be backed up. If etcd is lost without a backup, stored cluster state is lost.

Running containers do not necessarily stop immediately, but cluster management and recovery are seriously affected.

### C. Scheduler

Decides which worker node should run a newly created Pod.

Example:

- Node 1 has sufficient resources.
- Node 2 does not have sufficient resources.

Scheduler selects a suitable node.

### D. Controller Manager

Manages controllers that watch desired state versus actual state and correct differences.

Example:

Desired Pods = 3.

Running Pods = 2.

The controller mechanism works to create a replacement.

### Control Plane Quick Table

| Component | Work | Analogy |
|---|---|---|
| API Server | Receives requests | Front desk |
| etcd | Stores cluster state | Notebook |
| Scheduler | Selects node for Pod | Allocator |
| Controller Manager | Maintains desired state | Manager |

## 6. Worker Node Components

### A. kubelet

Communicates with the Control Plane and ensures Pods/containers run on its node.

### B. kube-proxy

Helps manage network traffic so it reaches the appropriate Pods.

### C. Container Runtime

Actually runs containers.

Example: `containerd`.

| Component | Work |
|---|---|
| kubelet | Ensures Pods run |
| kube-proxy | Helps manage networking |
| Container Runtime | Runs containers |

**Most Important Line:**

The Control Plane decides; the kubelet on each node does.

## 7. What is a Pod?

Kubernetes does not directly schedule individual containers. It schedules Pods.

**Definition:** A Pod is the smallest deployable and schedulable unit in Kubernetes. It contains one or more containers that share networking and storage resources and run together on the same node.

### Analogy: Lunch Tray

Imagine a lunch tray:

- Tray = Pod.
- Food items = Containers.

All items stay together on the same tray.

Important points:

1. A Pod can contain one or more containers.
2. Usually one Pod contains exactly one application container.
3. Containers in the same Pod share a network namespace.
4. Containers in the same Pod can communicate using localhost.
5. Containers can share storage.
6. The entire Pod runs on the same node.

### Why Can Containers Inside a Pod Use localhost?

Because they share the same network namespace.

Two containers inside the same Pod can communicate through localhost.

Different Pods have different network namespaces.

## 8. Pods Are Disposable

Suppose an API Pod crashes.

If it is managed by a Deployment, Kubernetes can create a replacement Pod.

Important:

- The new Pod is not the same old Pod.
- Pod IP address can change.
- Data stored only inside the Pod can be lost.
- Important data should be stored outside the Pod using persistent storage.

### Cattle, Not Pets

This means Pods should not be treated as permanent machines.

Instead of repairing an old Pod, Kubernetes replaces it with a new one.

## 9. Why Not Put API and Database in the Same Pod?

Suppose one Pod contains:

- API container.
- Database container.

Problems:

1. Both containers scale together, even if API needs more replicas than the database.
2. Both are tied to the same Pod lifecycle, so Pod replacement affects both.

**Correct approach:** Keep API and database in separate Pods so that they can scale and restart independently.

## 10. Pod vs Deployment

| Pod | Deployment |
|---|---|
| Runs one or more containers. | Manages Pods. |
| Smallest schedulable unit. | Maintains desired replica count. |
| Can be disposable. | Creates replacement Pods when needed. |

Example:

You want 3 API Pods.

A Deployment ensures the desired number of Pods remains running.

Creating Pods directly is generally avoided for normal application workloads because standalone Pods do not have a Deployment managing their replacement.

### L22 Quick Revision

- Kubernetes = Container orchestration platform.
- Orchestration = Automatic container management.
- Cluster = Group of machines.
- Control Plane = Brain.
- Worker Node = Runs workloads.
- API Server = Receives instructions.
- etcd = Stores cluster state.
- Scheduler = Selects node.
- Controller Manager = Maintains desired state.
- kubelet = Ensures Pods run.
- kube-proxy = Helps networking.
- Pod = Smallest schedulable unit.
- Deployment = Manages Pods.
- Cattle, not pets = Pods are disposable.

---

# LECTURE 23 — From Image to Stack: Complete Module III Revision

Lecture 23 is mainly a consolidation of Lectures 17–22.

Its objective is to connect the complete journey from a Dockerfile to a running and managed ML application.

## 1. Complete Module III Journey

| Lecture | Main Achievement |
|---|---|
| L17 | Docker and image creation |
| L18 | Build, run, tag and push image |
| L19 | Networking and persistent volumes |
| L20 | Complete stack using Docker Compose |
| L21 | Pipelines and logging |
| L22 | Kubernetes orchestration |
| L24 | CI/CD automation begins |

## 2. The Box — Docker Recap

- Docker packages the application and its environment.
- Image = Read-only template.
- Container = Running instance of image.
- Dockerfile = Instructions to build image.
- Docker layers enable caching.

**Layer caching rule:**

Copy files that change less frequently first and files that change frequently later.

If only `app.py` changes, unchanged dependency layers can be reused.

If `requirements.txt` changes, the dependency installation layer needs rebuilding.

## 3. The Shipped Service — Build, Run, Tag, Push

Example:

```bash
# Build
docker build -t delivery-api:0.1 .

# Run
docker run -d -p 8000:8000 delivery-api:0.1

# Tag
docker tag delivery-api:0.1 username/delivery-api:0.1

# Login
docker login

# Push
docker push username/delivery-api:0.1
```

On another machine:

```bash
docker pull username/delivery-api:0.1
```

**Remember:** Push and pull images, not containers.

### What Goes Inside the Image?

Include:

- Application code.
- Required libraries.
- Trained model.
- Runtime files and commands.

Exclude:

- Training dataset.
- Passwords and API keys.
- Unnecessary notebooks.
- Local virtual environment.
- Git history and cache files.

Secrets should be injected at runtime instead of being baked into the image.

## 4. The Wiring — Networking and Volumes

### Networking

Containers on the same Docker network can communicate using their names.

Example:

```text
http://mlflow:5000
```

`localhost` inside a container refers to that current container.

### Volumes

Volumes store persistent data outside the container's writable layer.

Important data can survive container replacement if stored in a volume.

**Remember:** Container is cattle; volume is the record book.

## 5. The Stack in a File — Docker Compose

Compose defines services, networks and volumes in a YAML file.

```text
compose.yaml
```

Important commands:

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

- `up -d` starts the stack.
- `ps` shows status.
- `logs` displays logs.
- `down` removes containers and network while preserving named volumes.

## 6. Three Pipelines — MLOps

| Pipeline | Steps | Output |
|---|---|---|
| Data | Collect → Validate → Version | Versioned dataset |
| Model | Train → Track → Register | Registered model |
| Deploy | Build → Compose Up → Smoke Test | Running application |

Every course tool belongs to one of these three lanes.

Module IV CI/CD will automate these written-down steps.

## 7. The Diary — Logging

A good log record contains:

`Timestamp + Level + Logger + Message`

Containers send logs to stdout/stderr.

Command:

```bash
docker compose logs api
```

Docker captures stdout/stderr, allowing the logs to be viewed and collected.

## 8. The Manager — Kubernetes

Kubernetes manages Pods across a cluster.

Important concepts:

- Desired state.
- Actual state.
- Control Plane.
- Worker Nodes.
- Scheduler.
- kubelet.
- Pods.
- Deployments.

Compose is suitable for our course stack, while Kubernetes provides production-oriented cluster orchestration.

## 9. Where Does Our Project Stand After Module III?

Our application can now be:

1. Packaged into a Docker image.
2. Shared using a container registry.
3. Connected to other containers using networking.
4. Protected using persistent volumes.
5. Started using Docker Compose.
6. Organised using three pipelines.
7. Monitored using logs.
8. Managed using Kubernetes concepts.

**Still, a human starts the process. Module IV will automate that work using CI/CD.**

---

# MOST IMPORTANT EXAM COMPARISONS — L20 TO L23

| Comparison | Correct Difference |
|---|---|
| Compose vs Kubernetes | Single-machine stack management vs multi-machine orchestration |
| image vs build | Existing image vs build using Dockerfile |
| down vs down -v | Preserves named volumes vs removes named volumes |
| Started vs Ready | Process started vs application healthy |
| localhost vs service name | Current container vs another service |
| Volume vs container storage | Persistent external storage vs disposable writable layer |
| Pipeline vs notebook | Written repeatable steps vs manual cell execution |
| Data vs Model pipeline | Data preparation vs training and registration |
| Model vs Deploy pipeline | Model lifecycle vs serving application |
| print vs logging | Simple output vs structured event recording |
| stdout vs internal log file | Captured container output vs file inside container |
| Control Plane vs Node | Makes decisions vs runs workloads |
| Scheduler vs kubelet | Selects node vs ensures Pod runs |
| Pod vs Node | Workload unit vs machine |
| Pod vs Deployment | Workload unit vs Pod manager |

---

# FINAL 5-MINUTE REVISION

## L20 — Docker Compose

- Multiple containers in one YAML file.
- Services, networks and volumes.
- Service name = hostname.
- `up -d` starts stack.
- `down` preserves named volumes.
- `down -v` deletes named volumes.
- Health check = Readiness.

## L21 — Pipelines and Logging

- Pipeline = Written, ordered, repeatable steps.
- Data = Collect → Validate → Version.
- Model = Train → Track → Register.
- Deploy = Build → Compose Up → Smoke Test.
- Log = Timestamp + Level + Logger + Message.
- Levels = DEBUG → INFO → WARNING → ERROR → CRITICAL.
- Containers log to stdout/stderr.

## L22 — Kubernetes

- Orchestration = Automatic container management.
- Cluster = Control Plane + Nodes.
- API Server = Receives instructions.
- etcd = Stores cluster state.
- Scheduler = Selects node.
- Controller Manager = Maintains desired state.
- kubelet = Ensures Pods run.
- Pod = Smallest schedulable unit.
- Deployment = Manages Pods.
- Pods are disposable.

## L23 — Module III

- Docker image ships the application.
- Layers make rebuilding efficient.
- Names connect containers.
- Volumes preserve data.
- Compose manages the stack.
- Pipelines organise workflows.
- Logging records events.
- Kubernetes orchestrates Pods.

---

# FINAL MEMORY TRICK

Remember this complete sequence:

```text
Dockerfile
    ↓
Docker Image
    ↓
Container
    ↓
Network + Volume
    ↓
Docker Compose
    ↓
Data + Model + Deploy Pipelines
    ↓
Logging
    ↓
Kubernetes
    ↓
CI/CD (Module IV)
```

**Module III's ultimate objective:** Make an ML application reproducible, portable, connected, persistent, observable and ready for automated deployment.
