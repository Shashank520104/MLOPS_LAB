# SCSE3040 — Machine Learning Operations
# Module 3: Assignment Questions & Answers
## Lectures 15, 17, 18 and 19

Bennett University | B.Tech CSE | 5th Semester

---

# LECTURE 15 — SOMEBODY ELSE'S COMPUTER: PUTTING THE MODEL ONLINE

## Section A — What the Cloud Rents You

### Q1. [Understand] Describe the three levels of cloud service in your own words, giving one advantage and one disadvantage of each.

**Answer:**

Cloud services are available at three broad levels:

**1. Machine / Virtual Machine (IaaS)**

The user rents a virtual computer and manages the operating system, dependencies, application and server configuration.

- Advantage: Provides maximum control and flexibility.
- Disadvantage: Requires more setup, maintenance and technical effort.

**2. Platform (PaaS)**

The user provides application code and dependencies, while the platform builds and runs the application.

- Advantage: Reduces infrastructure management and deployment effort.
- Disadvantage: Provides less control than managing a virtual machine.

**3. Model Service**

The user provides a trained machine learning model, and the provider manages model serving.

- Advantage: Requires the least infrastructure management.
- Disadvantage: Provides less control and may increase dependence on the provider.

**Conclusion:** From machine to platform to model service, the provider handles more work, but the user generally gets less control.

### Q2. [Apply] A student rents a VM to serve a model receiving only 20 requests per day and installs the operating system themselves. Which level should they choose and why? Name two specific needless tasks.

**Answer:**

The student should choose **Platform as a Service (PaaS)**.

A platform such as Render can build and host the application directly from a Git repository.

A virtual machine is unnecessary because the application receives very little traffic and does not require special infrastructure control.

Two needless tasks are:

1. Installing and maintaining the operating system manually.
2. Installing and configuring the Python runtime and server environment manually.

PaaS reduces deployment effort and is more suitable for a small student project.

### Q3. [Build] Write a one-page comparison of machine versus platform for the delivery-time service. Compare setup effort, what breaks at 3 a.m., who fixes it, and recommend one with justification.

**Answer:**

### Machine vs Platform for Delivery-Time Prediction Service

| Factor | Machine / VM | Platform / PaaS |
|---|---|---|
| Setup effort | High | Low |
| Operating system | User manages it | Platform manages much of it |
| Dependency installation | User configures environment | Platform installs from requirements.txt |
| Deployment | Manual configuration | Usually Git-based deployment |
| Application failure | Developer investigates application and infrastructure | Developer investigates application; platform handles much of the infrastructure |
| Maintenance | More responsibility for developer | Less infrastructure responsibility |
| Control | High | Limited compared with VM |

**What happens if the service fails at 3 a.m.?**

In a VM setup, the developer may need to investigate operating system, server configuration, dependencies and application logs.

In a PaaS setup, the platform manages much of the underlying infrastructure, but the developer is still responsible for fixing application bugs and incorrect configurations.

**Recommendation:**

For the student delivery-time prediction project, I recommend PaaS because the application is small and does not require extensive infrastructure customisation.

It reduces setup effort and allows the student to focus on model serving and API development instead of maintaining a virtual machine.

---

## Section B — The Student Path

### Q1. [Understand] Describe the four steps from pushing code to receiving a public web address. Name two pieces of information the host needs.

**Answer:**

The deployment process follows four steps:

1. **Push code to Git:** Upload the application code to a Git repository.
2. **Build application:** The hosting platform downloads the code and installs the required dependencies.
3. **Start service:** The platform executes the application's start command.
4. **Generate public URL:** The platform makes the running application accessible through a public web address.

Two important things the host needs are:

1. `requirements.txt` — specifies the Python dependencies.
2. Start command — specifies how to start the application.

Example start command:

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

### Q2. [Apply] Deployment builds successfully but requests time out. The start command is `uvicorn app:app --host 127.0.0.1 --port 8000`. Identify both mistakes and write the corrected command.

**Answer:**

There are two mistakes:

**Mistake 1: Using 127.0.0.1**

- `127.0.0.1` allows the service to listen only on the local loopback interface.
- The hosting platform may not be able to reach the application externally.

**Correction:** Use `0.0.0.0` to listen on all network interfaces.

**Mistake 2: Hard-coding port 8000**

- The hosting provider may assign a different port.
- The application should use the port provided by the host.

**Correction:** Use `$PORT`.

Correct command:

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

### Q3. [Build] Deploy the delivery-time service to a free host. Submit its public URL, start command, screenshot of a successful request and first-request latency if the service sleeps.

**Answer:**

This is an actual deployment task, so the public URL, screenshot and latency must come from the student's own deployment.

**Step 1: Prepare the project**

Ensure the project contains:

```text
delivery-api/
├── app.py
├── model.joblib
└── requirements.txt
```

**Step 2: Add dependencies**

Example `requirements.txt`:

```text
fastapi
uvicorn
scikit-learn
joblib
```

Use the exact versions required by the project.

**Step 3: Configure the start command**

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

**Step 4: Deploy**

1. Push the application to GitHub.
2. Create a service on the selected free hosting platform.
3. Connect the Git repository.
4. Set the build and start commands if required.
5. Deploy the application.

**Step 5: Test the public service**

Health check:

```bash
curl https://YOUR_PUBLIC_URL/health
```

Prediction:

```bash
curl -X POST https://YOUR_PUBLIC_URL/predict \
-H "Content-Type: application/json" \
-d '{"distance_km":4.2,"prep_time_min":15,"traffic_level":2,"rain":0}'
```

**Submission should contain:**

- Actual public URL.
- Actual start command.
- Screenshot showing successful `/health` or `/predict` request.
- First-request latency, if the service sleeps after inactivity.

Do not use an invented URL or latency.

---

## Section C — The Company Path

### Q1. [Understand] Explain what a managed ML service bundles. Define vendor lock-in and give two ways to reduce it.

**Answer:**

A managed ML service provides several machine learning infrastructure components through one platform.

It may bundle:

1. Model training.
2. Model registry.
3. Model deployment endpoints.
4. Model monitoring.
5. Access control.

Examples include Google Vertex AI, AWS SageMaker and Azure Machine Learning.

**Vendor lock-in** means becoming dependent on a particular cloud provider's proprietary services, making migration to another provider difficult and expensive.

Two ways to reduce vendor lock-in are:

1. Use standard model formats instead of provider-specific formats.
2. Keep training code portable so it can run on a normal machine or another platform.

Containers can also help improve portability.

### Q2. [Apply] A startup with 40 users per day moves to a managed endpoint and receives a surprising bill. Explain why and recommend a cheaper setup that meets the same need.

**Answer:**

The bill may be high because managed endpoints can charge for:

1. Running compute instances.
2. Allocated resources even during idle periods.
3. Storage and data transfer.
4. Additional managed platform services.

For only 40 users per day, a continuously running managed endpoint may be unnecessary.

**Cheaper recommendation:**

Use a small PaaS deployment or a suitable low-cost hosting platform to run the FastAPI model service.

The application can be deployed from Git using a pinned `requirements.txt` and a start command.

This setup reduces infrastructure management and avoids paying for an unnecessarily large managed ML endpoint.

The exact cost depends on the provider's pricing and usage limits.

### Q3. [Build] Write a recommendation for the delivery-time project at three stages: class demo, 100 users and 100,000 users. Name the hosting choice at each stage and one signal to move on.

**Answer:**

### Hosting Recommendation at Different Growth Stages

**1. Class Demo**

Recommended hosting: Free-tier PaaS such as Render or a suitable student hosting platform.

Reason:
- Very low traffic.
- Minimal setup.
- Low or no initial hosting cost within free-tier limits.

Signal to move on:
- The free-tier limitations or cold starts begin affecting demonstrations and users.

**2. Around 100 Users**

Recommended hosting: A small paid PaaS service.

Reason:
- More predictable availability.
- Easier deployment and maintenance.
- Sufficient for a small application with moderate traffic.

Signal to move on:
- Increasing request latency, resource exhaustion or inability to meet availability requirements.

**3. Around 100,000 Users**

Recommended hosting: Scalable cloud infrastructure or a managed ML endpoint, depending on workload requirements.

Reason:
- Greater traffic.
- Need for scaling.
- Stronger availability and monitoring requirements.
- More infrastructure and access-control requirements.

Signal to move on:
- Traffic exceeds the current infrastructure's capacity or the service fails to meet its latency and availability targets.

**Conclusion:** Start with simple hosting and move to more scalable infrastructure when actual usage and performance requirements justify the additional cost.

---

# LECTURE 17 — DOCKER I: THE TIFFIN THAT WORKS IN ANY KITCHEN

## Section A — Why Containers?

### Q1. [Understand] Define a container in two sentences. Then differentiate a container from a virtual machine, naming the one layer a container does without and why that matters for start-up time.

**Answer:**

A Docker container is an isolated environment that packages an application with its required libraries and runtime dependencies. It allows the application to run consistently across different machines.

**Container vs Virtual Machine:**

| Container | Virtual Machine |
|---|---|
| Shares host OS kernel | Has its own guest OS |
| Lightweight | Generally heavier |
| Starts faster | Usually takes longer to start |
| Lower resource overhead | Higher resource overhead |

A container does not need a separate guest operating system.

It shares the host operating system kernel, reducing overhead and allowing faster startup.

### Q2. [Apply] A teammate says: "Our API is slow, so let us put it in Docker." Explain in three or four sentences why this will not help, and state what problem Docker would solve for that team.

**Answer:**

Docker does not automatically make an application faster.

It packages the application and its dependencies into a consistent environment.

If the API is slow because of inefficient code, slow database queries or an inefficient ML model, Docker will not directly solve that performance problem.

Docker would solve the **"works on my machine" problem** by ensuring that the API runs with the same environment and dependencies across different machines.

### Q3. [Build] Write down every piece of information someone would need to run your delivery-time API on a fresh laptop, without asking you anything: Python version, every library with its version, the start command and the port.

**Answer:**

A reproducible run specification should contain:

**1. Python version**

```text
Python 3.11
```

**2. Required libraries and versions**

Example:

```text
fastapi==0.116.1
uvicorn==0.35.0
scikit-learn==1.9.0
joblib==1.5.1
```

These versions are illustrative. The actual project must use its installed and compatible versions.

**3. Application files**

```text
serve/
├── app.py
├── model.joblib
└── requirements.txt
```

**4. Installation command**

```bash
pip install -r requirements.txt
```

**5. Start command**

```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

**6. Port**

```text
8000
```

**7. Test URL**

```text
http://localhost:8000/docs
```

This information allows another developer to recreate the application environment and run the API without asking for missing configuration details.

---

## Section B — Images and Layers

### Q1. [Understand] Explain the difference between an image and a container, using an example of your own. Then explain what a layer is and why Docker caches them.

**Answer:**

A Docker image is a read-only template containing application code, libraries and runtime dependencies.

A container is a running instance created from that image.

Example:

- `delivery-api:v1` is the Docker image.
- A running delivery API created using that image is a container.

**Docker Layer:**

A layer is a filesystem change or build step that contributes to a Docker image.

Dockerfiles contain instructions such as `FROM`, `COPY` and `RUN`, which produce image build layers.

**Why does Docker cache layers?**

Docker caches unchanged layers so that it does not need to rebuild them during every image build.

This reduces build time and avoids reinstalling dependencies unnecessarily.

### Q2. [Apply] A Dockerfile copies all project files first and installs the libraries afterwards. The team complains that every one-line code edit triggers a three-minute rebuild. Explain exactly why and write the corrected order of instructions.

**Answer:**

When the Dockerfile copies all project files first, even a small code change invalidates the COPY layer.

All later instructions that depend on that layer may need to run again.

Therefore, Docker reinstalls the libraries during every rebuild.

**Corrected Dockerfile order:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Explanation:**

1. Copy `requirements.txt` first.
2. Install dependencies.
3. Copy application code afterwards.

Now, when only `app.py` changes, Docker can reuse the cached dependency layer and rebuild only the changed application-code layer.

### Q3. [Build] For the delivery-time project, list the layers you expect your image to have, in build order, and mark each one as rarely changes, changes sometimes or changes every edit. Then say which single layer you would move to make rebuilds fastest.

**Answer:**

Expected Docker image build order:

| Order | Instruction / Layer | Change frequency |
|---|---|---|
| 1 | Python base image | Rarely changes |
| 2 | Working directory | Rarely changes |
| 3 | Copy requirements.txt | Changes sometimes |
| 4 | Install dependencies | Changes sometimes |
| 5 | Copy application code | Changes every edit |

The application code should be copied last.

**Recommended order:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .
```

**Reason:**

Application code changes more frequently than dependencies.

Copying the application code last allows Docker to reuse the previously built dependency layer and reduces rebuild time.

---

## Section C — Writing a Dockerfile

### Q1. [Understand] Explain in one sentence each what FROM, WORKDIR, COPY, RUN and CMD do. Then state the difference between EXPOSE 8000 and -p 8000:8000.

**Answer:**

| Instruction | Explanation |
|---|---|
| `FROM` | Selects the base image used to build the Docker image. |
| `WORKDIR` | Sets the working directory inside the image. |
| `COPY` | Copies files from the build context into the image. |
| `RUN` | Executes a command during image building. |
| `CMD` | Specifies the default command executed when the container starts. |

**EXPOSE vs -p:**

- `EXPOSE 8000` documents that the application uses port 8000 inside the container.
- `-p 8000:8000` publishes the container port and maps it to host port 8000.

Example:

```bash
docker run -p 8000:8000 delivery-api:v1
```

### Q2. [Apply] A container starts with no errors, but http://localhost:8000 returns nothing. The Dockerfile ends with CMD ["uvicorn", "app:app", "–port", "8000"] and it was started with docker run delivery-api:v1. Identify the two separate mistakes and write the corrected line for each.

**Answer:**

There are two mistakes.

**Mistake 1: Incorrect port option and missing host**

The command uses an incorrect dash character before `port` and does not specify the host.

Correct CMD:

```dockerfile
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Mistake 2: Port is not published**

The container was started without port mapping.

Incorrect:

```bash
docker run delivery-api:v1
```

Correct:

```bash
docker run -p 8000:8000 delivery-api:v1
```

**Conclusion:** The application must listen on `0.0.0.0` inside the container, and its port must be published using `-p`.

### Q3. [Build] Write a Dockerfile for the delivery-time API, ordered so that editing app.py does not reinstall the libraries. Build it as delivery-api:v1, run it with the port published and check that the docs page loads. Submit the Dockerfile and your docker images output.

**Answer:**

**Dockerfile:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Step 1: Build image**

```bash
docker build -t delivery-api:v1 .
```

**Step 2: Run container**

```bash
docker run -d -p 8000:8000 --name delivery-api delivery-api:v1
```

**Step 3: Check running container**

```bash
docker ps
```

**Step 4: Open documentation**

```text
http://localhost:8000/docs
```

**Step 5: List images**

```bash
docker images
```

The actual `docker images` output and screenshot of `/docs` must be captured from the student's own Docker environment.

---

# LECTURE 18 — PACKING OUR OWN TIFFIN: BUILD, RUN, PUSH

## Section A — The Real Dockerfile

### Q1. [Understand] What is the build context? What does .dockerignore do? Why is the training data excluded from the image?

**Answer:**

**Build context** is the set of files and directories that Docker can access during an image build.

For example:

```bash
docker build -t delivery-api:0.1 .
```

Here, `.` represents the current directory as the build context.

**.dockerignore** is a file that specifies which files and folders should be excluded from the build context.

Example:

```text
data/
.venv/
.git/
__pycache__/
*.ipynb
```

**Why exclude training data?**

The serving application only needs the trained model to generate predictions.

The training dataset is usually unnecessary during inference.

Excluding it:

1. Reduces image size.
2. Reduces build and upload time.
3. Avoids unnecessarily exposing data.
4. Keeps the serving image focused on runtime requirements.

**Memory line:** Ship the model, not the textbook.

### Q2. [Apply] The model was trained with scikit-learn 1.9.0 but the container installs 1.6.1. The log shows InconsistentVersionWarning. Explain why and fix it.

**Answer:**

The model was trained and saved using scikit-learn 1.9.0, but the container loads it using scikit-learn 1.6.1.

Different library versions may use different internal implementations or serialization expectations.

Therefore, loading the model under a different version can cause compatibility warnings or errors.

**Solution:**

Pin the training-compatible version in `requirements.txt`.

```text
scikit-learn==1.9.0
```

Then rebuild the Docker image:

```bash
docker build -t delivery-api:0.1 .
```

This makes the serving environment consistent with the training environment.

### Q3. [Build] Create your own serve/ folder, pinned requirements, Dockerfile and .dockerignore. Build the image and justify every ignored entry.

**Answer:**

**Project structure:**

```text
serve/
├── app.py
├── model.joblib
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── data/
```

**requirements.txt:**

```text
fastapi==0.116.1
uvicorn==0.35.0
scikit-learn==1.9.0
joblib==1.5.1
```

These are example versions; use the actual compatible versions of your project.

**Dockerfile:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

**.dockerignore:**

```text
data/
__pycache__/
*.pyc
.venv/
.git/
mlruns/
*.ipynb
```

**Justification:**

- `data/`: Training dataset is not needed for prediction.
- `__pycache__/`: Python cache files are unnecessary.
- `*.pyc`: Compiled Python cache files are unnecessary.
- `.venv/`: Local virtual environment should not be copied.
- `.git/`: Git history is not needed inside the image.
- `mlruns/`: Local MLflow experiment files are not needed for serving.
- `*.ipynb`: Experiment notebooks are not required by the API.

**Build image:**

```bash
docker build -t delivery-api:0.1 .
```

---

## Section B — Build and Run

### Q1. [Understand] List the five build steps shown in the Docker output, and identify which is usually slowest and why. What changes when app.py is edited and the image is rebuilt?

**Answer:**

The five main build steps are:

1. `FROM` — Select the base Python image.
2. `WORKDIR` — Set the working directory.
3. `COPY requirements.txt .` — Copy dependency information.
4. `RUN pip install` — Install required libraries.
5. `COPY . .` — Copy application files.

**Usually slowest step:**

The dependency installation step is generally the slowest because packages must be downloaded and installed.

**What happens when app.py changes?**

When only `app.py` changes:

1. Docker checks previously built layers.
2. Unchanged dependency layers are reused from cache.
3. The final application-code COPY layer is rebuilt.
4. Dependencies do not need to be installed again.

This saves build time.

### Q2. [Apply] A Dockerfile puts COPY . . before COPY requirements.txt . and RUN pip install. The team edits app.py and every rebuild takes three minutes. Explain the problem and give the corrected order.

**Answer:**

The problem is that `COPY . .` copies the complete project before dependencies are installed.

Any application-code change invalidates this COPY layer.

Since the dependency installation step comes afterwards, Docker may need to reinstall all packages during every rebuild.

**Corrected order:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .
```

This allows Docker to reuse the dependency layer when only application code changes.

### Q3. [Build] Build your own image, capture the build logs, run it, and capture successful /health and /predict outputs.

**Answer:**

**Step 1: Build image**

```bash
docker build -t delivery-api:0.1 .
```

**Step 2: Check image**

```bash
docker images
```

**Step 3: Run container**

```bash
docker run -d -p 8000:8000 --name delivery-api delivery-api:0.1
```

**Step 4: Check logs**

```bash
docker logs delivery-api
```

**Step 5: Test health endpoint**

```bash
curl http://localhost:8000/health
```

Expected lecture-style response:

```json
{
  "status": "ok",
  "model_loaded": true
}
```

**Step 6: Test prediction endpoint**

```bash
curl -X POST http://localhost:8000/predict \
-H "Content-Type: application/json" \
-d '{"distance_km":4.2,"prep_time_min":15,"traffic_level":2,"rain":0}'
```

The actual prediction depends on the trained model.

**Submission:**

- Dockerfile.
- Actual build logs.
- `docker images` output.
- Successful `/health` output.
- Actual `/predict` output.

The outputs must be captured from the student's own machine.

---

## Section C — Tag and Push

### Q1. [Understand] Write the four parts of a full image name and explain why tagging is nearly instant.

**Answer:**

A full Docker image name follows this structure:

```text
registry/username/repository:tag
```

Example:

```text
docker.io/shashank/delivery-api:0.1
```

Four parts:

1. **Registry:** Where the image is stored, e.g. `docker.io`.
2. **Username:** Docker Hub account name.
3. **Repository:** Image repository name, e.g. `delivery-api`.
4. **Tag:** Image version, e.g. `0.1`.

**Why is tagging nearly instant?**

Tagging adds another name or reference to an existing image.

It does not create a complete new copy of the image.

Example:

```bash
docker tag delivery-api:0.1 username/delivery-api:0.1
```

Both names refer to the same image ID.

### Q2. [Apply] A push is denied. Give two likely causes and the commands to fix them.

**Answer:**

Two common causes are:

**Cause 1: Not logged in to Docker Hub.**

Solution:

```bash
docker login
```

**Cause 2: Incorrect image name or missing Docker Hub username.**

Solution:

```bash
docker tag delivery-api:0.1 username/delivery-api:0.1
```

Then push:

```bash
docker push username/delivery-api:0.1
```

The user must also have permission to push to the target repository.

### Q3. [Build] Create a Docker Hub account, tag and push your image, then pull and run it on a different machine. Show /health.

**Answer:**

This task requires a real Docker Hub account and two machines or suitable separate environments.

**Step 1: Login**

```bash
docker login
```

**Step 2: Tag the image**

```bash
docker tag delivery-api:0.1 username/delivery-api:0.1
```

**Step 3: Push image**

```bash
docker push username/delivery-api:0.1
```

**Step 4: On another machine, pull the image**

```bash
docker pull username/delivery-api:0.1
```

**Step 5: Run the container**

```bash
docker run -d -p 8000:8000 --name delivery-api username/delivery-api:0.1
```

**Step 6: Test health endpoint**

```bash
curl http://localhost:8000/health
```

Expected lecture-style response:

```json
{
  "status": "ok",
  "model_loaded": true
}
```

**Submission:**

- Docker Hub repository link.
- Actual push output.
- Actual pull output from another machine.
- Successful `/health` output or screenshot.

---

## Section D — What Stays Outside?

### Q1. [Understand] Give two reasons why training data should stay outside the serving image. Explain the phrase "ship the model, not the textbook."

**Answer:**

Training data should generally stay outside the serving image for two reasons:

1. **Smaller image size:** Large datasets increase image size, build time and transfer time.
2. **Data protection:** Including training data may expose unnecessary or sensitive information.

The trained model already contains the learned parameters required to make predictions.

Therefore, the serving application generally needs the trained model, not the complete dataset used during training.

**"Ship the model, not the textbook"** means distributing the trained model for inference instead of unnecessarily packaging the training dataset.

### Q2. [Apply] Explain the problems with `COPY data/ /app/data` and `ENV DB_PASSWORD=secret123`. Rewrite the approach using runtime configuration.

**Answer:**

**Problem 1:**

```dockerfile
COPY data/ /app/data
```

This copies the training dataset into the image.

Problems:
- Increases image size.
- Increases build and transfer time.
- May expose unnecessary data.

The dataset should be excluded using `.dockerignore` when it is not required for serving.

**Problem 2:**

```dockerfile
ENV DB_PASSWORD=secret123
```

This stores a password inside the Docker image configuration.

Image configuration and history may be inspected, exposing the secret.

**Correct approach:**

Pass the password at runtime:

```bash
docker run -d \
-p 8000:8000 \
-e DB_PASSWORD="your_password" \
delivery-api:0.1
```

For production, use a proper secret manager.

### Q3. [Build] Audit your running container using docker exec ... ls /app and docker history. Name one item that should move out of the image and explain why.

**Answer:**

**Step 1: Inspect application files**

```bash
docker exec delivery-api ls -la /app
```

This displays files and folders inside the running container.

**Step 2: Inspect image history**

```bash
docker history delivery-api:0.1
```

This displays the image's build history and helps identify how image layers were created.

**Step 3: Identify an unnecessary item**

Example: Training data stored in `/app/data`.

It should move outside the image because the serving API only requires the trained model for prediction.

Keeping training data outside reduces image size and avoids unnecessary data exposure.

The actual output of both commands should be captured from the student's environment.

---

# LECTURE 19 — WIRING THE BOXES: NETWORKS, VOLUMES, LIFECYCLE

## Section A — Networking

### Q1. [Understand] Explain how one container reaches another on a Docker network, why a name is used rather than an address, and what localhost means inside a container.

**Answer:**

Docker containers connected to the same Docker network can communicate with each other using their container names.

Docker provides DNS functionality that resolves a container name into its current IP address.

Example:

```text
http://mlflow:5000
```

The API container uses the name `mlflow` to reach the MLflow server.

**Why use names instead of IP addresses?**

Container IP addresses can change when containers restart, but their container names remain the same.

Therefore, names provide more reliable communication.

**Meaning of localhost:**

Inside a container, `localhost` refers to the current container itself.

For example:
- Inside API, localhost means API container.
- Inside MLflow, localhost means MLflow container.

Therefore, API should use `http://mlflow:5000` instead of `http://localhost:5000`.

### Q2. [Apply] An API container cannot reach its tracking server. The code uses http://localhost:5000 and both containers were started without --network. Identify both faults and write the corrected address and run commands.

**Answer:**

There are two faults:

**Fault 1: Incorrect address**

The API uses:

```text
http://localhost:5000
```

Inside the API container, localhost refers to the API container itself, not MLflow.

Correct address:

```text
http://mlflow:5000
```

**Fault 2: Both containers were started without a shared network.**

They should be attached to the same Docker network.

**Corrected commands:**

Create network:

```bash
docker network create delivery-net
```

Start MLflow:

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

Start API:

```bash
docker run -d \
--name api \
--network delivery-net \
-p 8000:8000 \
gtiiitl/delivery-api:0.1
```

Now API can access MLflow using:

```text
http://mlflow:5000
```

### Q3. [Build] Start your delivery-time service and MLflow server image on a network you create. From inside the service container, prove you reach the server by name, and show the same call to localhost failing. Hand in both outputs.

**Answer:**

**Step 1: Create network**

```bash
docker network create delivery-net
```

**Step 2: Start MLflow**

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

**Step 3: Start API**

```bash
docker run -d \
--name api \
--network delivery-net \
-p 8000:8000 \
gtiiitl/delivery-api:0.1
```

**Step 4: Test using container name**

Run from inside API container:

```bash
docker exec api python -c "import urllib.request; r=urllib.request.urlopen('http://mlflow:5000/health'); print('status', r.status, r.read().decode())"
```

Expected lecture-style result:

```text
status 200 OK
```

**Step 5: Test localhost**

```bash
docker exec api python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"
```

Expected result: Connection refused, because no MLflow server is listening on port 5000 inside the API container.

**Submission:** Capture both actual terminal outputs.

---

## Section B — Volumes

### Q1. [Understand] Explain why data written inside a container does not survive it, and differentiate a volume from a bind mount, giving one good use of each.

**Answer:**

Data written only inside a container's writable filesystem layer is deleted when that container is removed.

A new container starts with a new writable layer, so the old data is not automatically available.

### Volume

A Docker volume is storage managed by Docker that exists independently of a container.

Example:

```bash
-v mlflow-data:/data
```

Good use: Storing MLflow experiment data or database files.

### Bind Mount

A bind mount maps a specific folder from the host machine into the container.

Example:

```bash
-v ./app:/app
```

Good use: Development, where local code changes should appear inside the container.

| Volume | Bind Mount |
|---|---|
| Docker manages storage | User specifies host folder |
| Good for persistent application data | Good for development |
| Independent of container lifecycle | Maps host folder into container |

### Q2. [Apply] A team runs their tracking server with no volume. They redeploy weekly and are puzzled that all runs keep disappearing. Explain exactly when the data is lost, and write the corrected docker run command.

**Answer:**

The MLflow tracking database is stored inside the container's writable filesystem layer.

When the team removes the old container during redeployment, that writable layer is deleted along with the container.

The new container starts with a fresh filesystem, so the old experiments and runs disappear.

**Solution:** Create and attach a named Docker volume.

Create volume:

```bash
docker volume create mlflow-data
```

Corrected command:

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

Now MLflow stores its database at `/data/mlflow.db`, which is backed by the named volume.

When the container is replaced, attaching the same volume preserves the existing tracking data.

### Q3. [Build] Repeat the experiment: run the MLflow server with a named volume, log one run, delete the container, start a fresh one on the same volume and show the run still there. Hand in every command and final output.

**Answer:**

**Step 1: Create volume**

```bash
docker volume create mlflow-data
```

**Step 2: Start MLflow with the volume**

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

**Step 3: Log one experiment run**

Use an MLflow client or training script configured to connect to:

```text
http://localhost:5000
```

The run should be logged into the MLflow tracking server.

**Step 4: Delete the container**

```bash
docker rm -f mlflow
```

**Step 5: Start a fresh container using the same volume**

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

**Step 6: Verify the experiment**

Use the MLflow API:

```bash
curl "http://localhost:5000/api/2.0/mlflow/experiments/get-by-name?experiment_name=by-hand"
```

If the experiment was successfully logged before deleting the container, the same experiment should still be available.

**Reason:** The tracking database was stored in the named volume, not in the container's writable layer.

**Submission:** Provide all actual commands, the original run confirmation and the final experiment lookup output.

---

## Section C — Container Lifecycle

### Q1. [Understand] Differentiate docker stop from docker rm, explain Exited (0) versus Exited (1), and state what docker ps -a shows that docker ps hides.

**Answer:**

### docker stop

```bash
docker stop api
```

Stops a running container but does not delete it.

The same container can be started again using:

```bash
docker start api
```

### docker rm

```bash
docker rm api
```

Deletes a stopped container.

After removal, that container cannot be started again.

### Exit codes

| Exit status | Meaning |
|---|---|
| Exited (0) | Container process exited successfully |
| Exited (1) | Container process exited with an error |

### docker ps vs docker ps -a

- `docker ps` displays only running containers.
- `docker ps -a` displays all containers, including stopped and exited containers.

Therefore, `docker ps -a` can show containers that are no longer running.

### Q2. [Apply] A teammate's container shows Exited (1) 2 minutes ago and they are about to docker rm -f it and rebuild. Name the two commands to run first, and say what you would look for in each output.

**Answer:**

Before removing the container, run these two commands.

**Command 1:**

```bash
docker logs api
```

Look for:
- Python exceptions.
- Missing dependencies.
- Invalid configuration.
- Application startup failures.
- Port-related errors.

This helps identify why the container crashed.

**Command 2:**

```bash
docker ps -a
```

Look for:
- Container name.
- Image name.
- Exit status.
- Exit code.
- Time since the container exited.

**Conclusion:** Inspect logs and status first, identify the root cause, and then fix the problem. Do not delete the container immediately because useful debugging evidence may be lost.

### Q3. [Build] On your own two-container setup: stop the service, capture the failing request, show its Exited state, start it again and show recovery. Then run docker system df, prune stopped containers and report how much space came back.

**Answer:**

This task requires actual execution.

**Step 1: Stop the API container**

```bash
docker stop api
```

**Step 2: Send a request**

```bash
curl http://localhost:8000/health
```

The request should fail because the API container is stopped.

**Step 3: Show container status**

```bash
docker ps -a
```

The API container should show an exited status.

**Step 4: Start the same container again**

```bash
docker start api
```

**Step 5: Verify recovery**

```bash
curl http://localhost:8000/health
```

Expected lecture-style response:

```json
{
  "status": "ok",
  "model_loaded": true
}
```

**Step 6: Check Docker disk usage**

```bash
docker system df
```

This shows the disk usage of images, containers, volumes and build cache.

**Step 7: Remove stopped containers**

```bash
docker container prune
```

To skip confirmation:

```bash
docker container prune -f
```

**Step 8: Check disk usage again**

```bash
docker system df
```

Report the actual reclaimed space shown by Docker.

**Important:** `docker container prune` removes all stopped containers, not only the student's API container. Avoid using it casually on shared machines.

---

# FINAL QUICK REVISION — ALL 39 ASSIGNMENTS

## Lecture 15

1. Three cloud levels: Machine, Platform, Model Service.
2. Small student project: Prefer PaaS over manually managed VM.
3. Compare machine vs platform and justify hosting choice.
4. Deployment: Git push → Build → Start → Public URL.
5. Correct hosted command: `uvicorn app:app --host 0.0.0.0 --port $PORT`.
6. Managed ML service bundles training, registry, endpoints, monitoring and access control.
7. Vendor lock-in = difficulty moving between providers.
8. Managed endpoints may charge for allocated resources even during idle periods.
9. Hosting should evolve according to traffic and performance needs.

## Lecture 17

1. Container packages application and environment.
2. Container shares host kernel; VM has guest OS.
3. Docker does not automatically improve API speed.
4. Image = template; container = running instance.
5. Docker caches unchanged layers.
6. Copy requirements before application code.
7. `FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD` meanings.
8. `EXPOSE` documents port; `-p` publishes it.
9. Correct Dockerfile should bind Uvicorn to `0.0.0.0`.

## Lecture 18

1. Build context = files available to Docker during build.
2. `.dockerignore` excludes unnecessary files.
3. Pin dependencies using exact versions.
4. Docker cache avoids reinstalling unchanged dependencies.
5. Build using `docker build -t delivery-api:0.1 .`
6. Run using `docker run -d -p 8000:8000 ...`
7. Tag adds another image reference.
8. Push uploads image; pull downloads image.
9. Training dataset and secrets should stay outside the image.
10. Ship model, not training data.

## Lecture 19

1. Same-network containers communicate using container names.
2. `localhost` inside a container means that container.
3. Use `http://mlflow:5000` to access MLflow from API.
4. Volume preserves data when a container is deleted.
5. Bind mount maps a host folder into the container.
6. `docker ps` shows running; `docker ps -a` shows all.
7. `docker logs` helps debug; `docker exec` runs commands inside.
8. `docker stop` keeps the container; `docker rm` deletes it.
9. `Exited (0)` = clean exit; `Exited (1)` = error.
10. `docker container prune` removes all stopped containers.

---

# MOST IMPORTANT COMMANDS

```bash
# Build
docker build -t delivery-api:0.1 .

# Run
docker run -d -p 8000:8000 --name api delivery-api:0.1

# List containers
docker ps
docker ps -a

# Logs and debugging
docker logs api
docker exec -it api sh

# Stop and start
docker stop api
docker start api

# Remove
docker rm api
docker rm -f api

# Docker Hub
docker login
docker tag delivery-api:0.1 username/delivery-api:0.1
docker push username/delivery-api:0.1
docker pull username/delivery-api:0.1

# Networking
docker network create delivery-net

# Volume
docker volume create mlflow-data

# Disk usage and cleanup
docker system df
docker container prune
docker volume ls
```

**Final exam memory line:**

- L15: Put the application online.
- L17: Package the application consistently.
- L18: Build, run and distribute the image.
- L19: Connect containers, preserve data and manage their lifecycle.
