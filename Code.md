# SCSE3040 — MLOps
# COMPLETE COMMAND CHEAT SHEET
### Module 1, 2, 3 & 4 | Exam Revision

---

# MODULE 1 — PYTHON, GIT, DVC & ML BASICS

## 1. Python Environment Commands

```bash
# Clone repository
git clone <repository-url>

# Enter project folder
cd mlops-starter-kit

# Create virtual environment
python -m venv .venv

# Activate on Windows
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install a package
pip install pandas

# Check installed packages
pip list

# Verify libraries
python -c "import pandas, sklearn; print('ready')"
```

## 2. Git Commands

```bash
# Initialize repository
git init

# Check file status
git status

# Add one file
git add app.py

# Add all changes
git add .

# Commit changes
git commit -m "Add delivery prediction"

# View commit history
git log --oneline

# Clone remote repository
git clone <repository-url>

# Push commits
git push

# Pull remote changes
git pull

# List branches
git branch

# Create and switch to new branch
git switch -c feature-login

# Switch branch
git switch main

# Merge another branch
git merge feature-login
```

### Git workflow — Remember

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Repository
       |
       | git push
       v
Remote Repository
```

## 3. DVC Commands

```bash
# Initialize DVC
dvc init

# Track dataset
dvc add data/delivery_times.csv

# Upload dataset to configured remote storage
dvc push

# Download dataset from remote storage
dvc pull

# Restore dataset corresponding to current Git receipt
dvc checkout

# Restore an older Git commit
git checkout <commit-id>

# Restore its corresponding dataset
dvc checkout
```

### New Dataset Version

```bash
# After modifying CSV
dvc add data/delivery_times.csv

# Track updated DVC receipt
git add data/delivery_times.csv.dvc

# Commit new dataset version
git commit -m "Update dataset version"
```

### Important DVC Concept

```text
Git checkout = Old .dvc receipt
DVC checkout = Actual matching dataset
```

Both commands are required to restore the complete dataset version.

## 4. Machine Learning — Scikit-learn Commands

```python
# Train-test split
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

```python
# Linear Regression
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)

predictions = model.predict(X_test)
```

```python
# Random Forest
from sklearn.ensemble import RandomForestRegressor

model = RandomForestRegressor(
    n_estimators=300,
    random_state=42
)

model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

```python
# MAE
from sklearn.metrics import mean_absolute_error

mae = mean_absolute_error(y_test, predictions)
```

```python
# RMSE
from sklearn.metrics import root_mean_squared_error

rmse = root_mean_squared_error(y_test, predictions)
```

```python
# Save model
import joblib

joblib.dump(model, "model.joblib")

# Load model
model = joblib.load("model.joblib")
```

---

# MODULE 2 — PACKAGING, TESTING, MLFLOW & FASTAPI

## 1. Python Package Commands

```bash
# Editable installation of current project
pip install -e .

# Install requirements
pip install -r requirements.txt
```

`pip install -e .` means changes in the project source are reflected without reinstalling the package each time.

## 2. YAML Commands

```python
import yaml

with open("config.yaml", "r") as file:
    config = yaml.safe_load(file)

print(config)
```

**Remember:** `yaml.safe_load()` safely reads/parses YAML configuration.

## 3. Pytest Commands

```bash
# Run all tests
pytest

# Run a particular test file
pytest test_model.py

# Verbose output
pytest -v

# Run a particular test
pytest test_model.py::test_prediction
```

### Pytest Example

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
```

### Parametrize Example

```python
import pytest

@pytest.mark.parametrize(
    "a,b,expected",
    [
        (2, 3, 5),
        (4, 5, 9),
        (1, 1, 2)
    ]
)
def test_add(a, b, expected):
    assert a + b == expected
```

**Remember:**
- `test_` = Test function/file naming convention.
- `assert` = Checks expected condition.
- `parametrize` = Multiple test cases using one function.

## 4. MLflow Commands

```bash
# Start MLflow UI/server
mlflow ui
```

Default local UI:

```text
http://127.0.0.1:5000
```

### MLflow Python Code

```python
import mlflow

# Set experiment
mlflow.set_experiment("delivery-time-prediction")

# Start a run
with mlflow.start_run(run_name="baseline"):
    
    # Log hyperparameter
    mlflow.log_param("n_estimators", 300)

    # Log performance metric
    mlflow.log_metric("mae", 2.1)

    # Log supporting file
    mlflow.log_artifact("report.txt")
```

### Log a Scikit-learn Model

```python
import mlflow.sklearn

mlflow.sklearn.log_model(
    model,
    name="model"
)
```

### MLflow Important Functions

| Function | Purpose |
|---|---|
| `mlflow.set_experiment()` | Select experiment |
| `mlflow.start_run()` | Start a run |
| `mlflow.log_param()` | Log hyperparameters |
| `mlflow.log_metric()` | Log performance scores |
| `mlflow.log_artifact()` | Log supporting files |
| `mlflow.sklearn.log_model()` | Log trained model |

### Model Registry — Alias

```python
from mlflow import MlflowClient

client = MlflowClient()

# Set champion alias
client.set_registered_model_alias(
    name="delivery-model",
    alias="champion",
    version="2"
)

# Retrieve model using alias
model_uri = "models:/delivery-model@champion"
```

**Remember:**
- Run = One training attempt.
- Registry = Model catalogue.
- Version = Numbered model release.
- Alias = Movable pointer.
- `@champion` = Current approved model.

## 5. MLflow Native Model Serving

```bash
# Serve a registered model using its alias
mlflow models serve \
  -m "models:/delivery-model@champion" \
  -p 5001
```

Native MLflow serving commonly exposes:

```text
/invocations
```

## 6. FastAPI Commands

```bash
# Install FastAPI and Uvicorn
pip install fastapi uvicorn

# Start API server
uvicorn app:app --reload

# Start on a specific host and port
uvicorn app:app --host 0.0.0.0 --port 8000
```

### FastAPI URLs

```text
http://127.0.0.1:8000/health
http://127.0.0.1:8000/predict
http://127.0.0.1:8000/docs
```

### FastAPI Example

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class DeliveryInput(BaseModel):
    distance_km: float = Field(gt=0, le=25)
    prep_time_min: float = Field(gt=0)
    traffic_level: int = Field(ge=1, le=3)
    rain: int = Field(ge=0, le=1)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/predict")
def predict(data: DeliveryInput):
    prediction = model.predict([[
        data.distance_km,
        data.prep_time_min,
        data.traffic_level,
        data.rain
    ]])

    return {"prediction": float(prediction[0])}
```

**Remember:**
- GET `/health` = Check API availability.
- POST `/predict` = Send input and get prediction.
- `/docs` = Interactive API documentation.
- Pydantic = Request validation.
- 422 = Validation failed.
- 500 = Internal server error.
- Load model once at startup, not for every request.

---

# MODULE 3 — DOCKER, COMPOSE & KUBERNETES

## 1. Docker Basic Commands

```bash
# Check Docker version
docker --version

# Show running containers
docker ps

# Show all containers
docker ps -a

# List images
docker images

# Pull image
docker pull python:3.11-slim

# Build image
docker build -t delivery-api:0.1 .

# Run container
docker run delivery-api:0.1

# Run in background with port mapping
docker run -d -p 8000:8000 delivery-api:0.1

# Run with a name
docker run -d -p 8000:8000 --name delivery-api delivery-api:0.1

# View logs
docker logs delivery-api

# Stop container
docker stop delivery-api

# Start stopped container
docker start delivery-api

# Remove container
docker rm delivery-api

# Execute command inside running container
docker exec -it delivery-api sh

# Remove stopped containers
docker container prune
```

## 2. Docker Build, Tag, Push & Pull

```bash
# Build image
docker build -t delivery-api:0.1 .

# Tag image for Docker Hub
docker tag delivery-api:0.1 username/delivery-api:0.1

# Login to Docker Hub
docker login

# Push image
docker push username/delivery-api:0.1

# Pull image on another machine
docker pull username/delivery-api:0.1
```

**Remember:** Push and pull images, not containers.

## 3. Dockerfile — Important Instructions

```dockerfile
# Base image
FROM python:3.11-slim

# Working directory
WORKDIR /app

# Copy dependency file
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application files
COPY . .

# Document application port
EXPOSE 8000

# Start application
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Instruction | Meaning |
|---|---|
| `FROM` | Base image |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files |
| `RUN` | Execute build-time command |
| `EXPOSE` | Document intended container port |
| `CMD` | Default startup command |

## 4. .dockerignore

```text
.venv/
__pycache__/
*.pyc
.git/
*.ipynb
data/
mlruns/
```

`.dockerignore` excludes unnecessary files from Docker build context.

## 5. Docker Networking & Volumes

Example service address:

```text
http://mlflow:5000
```

`mlflow` is the service/container hostname on the shared Docker network.

**Important:** `localhost` inside a container refers to that same container.

### Docker Volume Commands

```bash
# List volumes
docker volume ls

# Inspect a volume
docker volume inspect <volume-name>

# Remove unused volumes
docker volume prune
```

## 6. Docker Compose Commands

```bash
# Validate Compose configuration
docker compose config

# Start complete stack in background
docker compose up -d

# Show service status
docker compose ps

# Show all logs
docker compose logs

# Show API logs
docker compose logs api

# Follow logs live
docker compose logs -f api

# Execute command inside API service
docker compose exec api sh

# Stop and remove containers/network
docker compose down

# Stop and remove containers/network AND named volumes
docker compose down -v
```

**Most important difference:**

```text
docker compose down
= Named volumes preserved.

docker compose down -v
= Named volumes removed.
```

## 7. Kubernetes Commands

```bash
# List Pods
kubectl get pods

# List Nodes
kubectl get nodes

# List Deployments
kubectl get deployments

# Show Pod logs
kubectl logs <pod-name>

# Describe Pod
kubectl describe pod <pod-name>
```

**Remember:**
- Pod = Smallest schedulable workload unit.
- Node = Machine running workloads.
- Deployment = Manages Pods.
- Scheduler = Selects a Node.
- kubelet = Ensures Pods run on its Node.
- Control Plane = Makes cluster decisions.

---

# MODULE 4 — CI/CD, GITHUB ACTIONS, AIRFLOW, KAFKA & MONITORING

## 1. GitHub Actions

Workflow file location:

```text
.github/workflows/ci.yml
```

### Basic GitHub Actions YAML

```yaml
name: ML CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run tests
        run: pytest
```

### Important GitHub Actions Keywords

| Keyword | Meaning |
|---|---|
| `name` | Workflow name |
| `on` | Trigger/event |
| `jobs` | Jobs in workflow |
| `runs-on` | Runner environment |
| `steps` | Steps inside job |
| `uses` | Use an existing action |
| `run` | Execute shell command |
| `needs` | Job dependency/order |
| `secrets` | Secure stored values |

### Secrets Example

```yaml
env:
  DOCKER_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
```

**Remember:**
- `uses:` = Existing action.
- `run:` = Shell command.
- `needs:` = Job dependency.
- Secrets should never be hardcoded in source code.

## 2. CI/CD Pipeline

```text
Push Code
   |
   v
Run Tests
   |
   v
Build Docker Image
   |
   v
Push Image
   |
   v
Deploy
   |
   v
Smoke Test
   |
   v
Rollback if required
```

### Important test commands

```bash
pytest
docker build -t delivery-api:0.1 .
docker push username/delivery-api:0.1
docker compose up -d
docker compose logs api
```

## 3. Apache Airflow

Airflow is used for scheduled and dependency-based workflows.

### Important Airflow Code

```python
from airflow.decorators import dag, task
from datetime import datetime

@dag(
    schedule="0 2 * * SUN",
    start_date=datetime(2026, 1, 1),
    catchup=False
)
def delivery_pipeline():

    @task
    def validate_data():
        print("Validating data")

    @task
    def train_model():
        print("Training model")

    @task
    def evaluate_model():
        print("Evaluating model")

    validate = validate_data()
    train = train_model()
    evaluate = evaluate_model()

    validate >> train >> evaluate

delivery_pipeline()
```

### Airflow Important Terms

- `@dag` = Defines DAG.
- `@task` = Defines task.
- `schedule` = Defines schedule.
- `start_date` = Starting date for DAG scheduling.
- `catchup=False` = Do not run missed historical intervals.
- `retries=2` = Retry configuration when included in task/operator settings.
- `>>` = Defines task dependency.

### Cron Example

```text
0 2 * * SUN
```

Meaning: Every Sunday at 2:00 AM.

## 4. Apache Kafka

Kafka is an event-streaming platform.

Important components:

```text
Producer
   |
   v
Kafka Topic
   |
   v
Consumer
```

- Producer = Publishes events.
- Topic = Stores/organises event stream.
- Consumer = Reads events.
- Consumer lag = Consumer is behind incoming events.

Kafka is used for continuous event streams; Airflow is used for scheduled workflows.

## 5. Evidently — Data Drift Monitoring

### Import

```python
from evidently import Report
from evidently.presets import DataDriftPreset
```

### Create Drift Report

```python
result = Report([
    DataDriftPreset()
]).run(
    current_data=cur,
    reference_data=ref
)
```

### Extract Drift Share

```python
drift_share = result.dict()["metrics"][0]["value"]["share"]

print(drift_share)
```

**Meaning:**
- `reference_data` = Reference/training window.
- `current_data` = Current production window.
- `drift_share` = Share of columns detected as drifted.

Example:

```python
drift_share = 0.8
```

Means 80% of the checked columns are drifted.

## 6. Calculate Current MAE

```python
from sklearn.metrics import mean_absolute_error

mae_current = mean_absolute_error(
    cur["delivery_min"],
    model.predict(cur[F])
)
```

Example quality condition:

```python
assert mae_current < 5.0
```

If MAE is 5.99, the condition fails because 5.99 is not less than 5.0.

## 7. Log Monitoring Metrics to MLflow

```python
import mlflow

mlflow.set_experiment("delivery-time-prediction")

with mlflow.start_run(run_name="sep-check"):

    mlflow.log_metric("drift_share", drift_share)

    mlflow.log_metric(
        "mae_current",
        round(mae_current, 2)
    )
```

**Remember:** Drift metrics and current MAE should be logged in MLflow so they remain associated with the monitoring run.

## 8. Retraining Commands / Code

```python
import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error

# Load recent production data
cur = pd.read_csv("current.csv")

# Split data
train, test = train_test_split(
    cur,
    test_size=50,
    random_state=42
)

# Train new model
new_model = LinearRegression().fit(
    train[F],
    train["delivery_min"]
)

# Predict
predictions = new_model.predict(test[F])

# Calculate new MAE
mae_new = mean_absolute_error(
    test["delivery_min"],
    predictions
)
```

### Log Retraining Run

```python
with mlflow.start_run(run_name="sep-retrain"):

    mlflow.log_param(
        "window",
        "sep-monsoon-200"
    )

    mlflow.log_metric(
        "mae_minutes",
        round(mae_new, 2)
    )

    mlflow.sklearn.log_model(
        new_model,
        name="model"
    )
```

## 9. Champion Alias — Model Promotion

```python
from mlflow import MlflowClient

client = MlflowClient()

# Promote new version
client.set_registered_model_alias(
    name="delivery-model",
    alias="champion",
    version="2"
)
```

### Rollback

```python
# Move champion alias back to old version
client.set_registered_model_alias(
    name="delivery-model",
    alias="champion",
    version="1"
)
```

**Important:** A human owner approves promotion. New model must pass the quality bar, beat the old model on the same held-out test data, and pass the required audit.

## 10. Grafana

Grafana is used for:
- Dashboards.
- Visualising metrics.
- Monitoring system/model indicators.
- Alerts.

**Exam point:** Grafana displays and alerts on metrics; it does not automatically retrain or promote the model.

## 11. Fairness / Responsible MLOps

Fairlearn is the course's fairness-related tool.

Remember:
- Audit performance across different segments.
- Empty segment = Unknown performance, not zero error.
- Check proxy attributes.
- Validate unsupported inputs.
- Avoid logging sensitive personal information.
- Repeat segment audit after retraining.

---

# FINAL — MOST IMPORTANT COMMAND DIFFERENCES

| Command / Function | Purpose |
|---|---|
| `git add` | Stage code changes |
| `git commit` | Save Git snapshot |
| `git push` | Upload Git commits |
| `dvc add` | Track dataset |
| `dvc push` | Upload dataset to DVC remote |
| `dvc pull` | Download dataset |
| `dvc checkout` | Restore dataset version |
| `pytest` | Run tests |
| `mlflow.start_run()` | Start MLflow run |
| `mlflow.log_param()` | Log hyperparameters |
| `mlflow.log_metric()` | Log scores |
| `mlflow.log_artifact()` | Log supporting files |
| `mlflow.sklearn.log_model()` | Log trained model |
| `uvicorn` | Run FastAPI application |
| `docker build` | Build image |
| `docker run` | Create/start container |
| `docker tag` | Add image tag/name |
| `docker push` | Upload image |
| `docker pull` | Download image |
| `docker logs` | Read container logs |
| `docker compose up -d` | Start stack |
| `docker compose down` | Stop/remove stack, preserve named volumes |
| `docker compose down -v` | Also remove named volumes |
| `kubectl get pods` | List Pods |
| `kubectl logs` | Read Pod logs |
| `pytest` in CI | Test code automatically |
| Airflow DAG | Schedule and organise tasks |
| Kafka Producer | Publish events |
| Kafka Consumer | Read events |
| `Report([DataDriftPreset()])` | Generate data drift report |
| `client.set_registered_model_alias()` | Move model alias |

---

# 20 COMMANDS TO MEMORISE FIRST

```bash
git clone <url>
git status
git add .
git commit -m "message"
git push

python -m venv .venv
pip install -r requirements.txt
pip install -e .

dvc init
dvc add data/delivery_times.csv
dvc push
dvc pull
dvc checkout

pytest
mlflow ui
uvicorn app:app --host 0.0.0.0 --port 8000

docker build -t delivery-api:0.1 .
docker run -d -p 8000:8000 delivery-api:0.1
docker push username/delivery-api:0.1
docker compose up -d
docker compose down
kubectl get pods
```

**Final memory sequence:**

```text
MODULE 1: Git → DVC → ML
MODULE 2: Package → Pytest → MLflow → FastAPI
MODULE 3: Docker → Compose → Kubernetes
MODULE 4: CI/CD → Airflow/Kafka → Monitoring → Retraining → Fairness
```
