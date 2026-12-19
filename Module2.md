# MLOps – MODULE 2 COMPLETE REVISION NOTES
## Lectures 9, 10, 11, 12, 13 & 14
### Exam-Oriented Hinglish Notes

---

# MODULE 2 – COMPLETE FLOW

Sabse pehle poore Module 2 ki story samjho.

Imagine karo humne Food Delivery Time Prediction ka ML model banaya hai. Ab is model ko real-world application mein use karna hai.

Iske liye:

1. Lecture 9: Notebook ke code ko reusable Python package banayenge.
2. Lecture 10: Settings ko config file mein rakhenge aur testing karenge.
3. Lecture 11: Har model training experiment ka record MLflow mein rakhenge.
4. Lecture 12: Best model ko Model Registry mein register karke champion banayenge.
5. Lecture 13: Model ko HTTP address denge taaki other applications use kar sakein.
6. Lecture 14: FastAPI se proper API banayenge with validation and documentation.

**Complete flow:**

Notebook → Python Package → Config + Testing → MLflow Tracking → Model Registry → Model Serving → FastAPI → Client Applications

Yaad rakhna: Code → Test → Track → Register → Serve → API.

---

# LECTURE 9 – OUT OF THE NOTEBOOK: CODE SOMEONE ELSE CAN RUN

## 1. Notebook ki problems

Notebook experimentation ke liye useful hai, lekin production mein kuch problems create karta hai.

### A. Hidden State

Notebook ka kernel variables aur execution history ko memory mein store karta hai.

Example:

Cell 1:
```python
x = 10
```

Cell 2:
```python
y = x + 5
```

Agar hum Cell 2 ko pehle run kar dein, toh purana kernel variable use ho sakta hai ya error aa sakta hai.

Problem:
- Cells out of order execute ho sakte hain.
- Output visible cells ke order se different ho sakta hai.
- Fresh machine par notebook fail ho sakta hai.

**Exam Definition:**

Hidden state refers to variables and execution history stored in the notebook kernel, which may cause different results when cells are executed in a different order.

### B. Absolute Path Problem

Example:
```python
C:\Users\Shashank\Desktop\data.csv
```

Ye path sirf ek particular computer par work karega.

Doosre developer ke computer par ye path exist nahi karega.

Solution: Relative/configurable paths use karo.

Example:
```python
data/delivery_times.csv
```

### C. Notebook vs Python Package

| Notebook | Python Package |
|---|---|
| Experimentation | Reusable code |
| Cells | Functions and modules |
| Hidden state possible | Clear execution flow |
| Testing difficult | Testing easy |
| Sharing/reuse difficult | Importable by other programs |

Notebook = Experimentation  
Package = Reusable production code

---

## 2. Functions

Function reusable code ka block hota hai jo particular task perform karta hai.

Example:

```python
def calculate_average(values):
    return sum(values) / len(values)
```

### Function Contract

Function contract define karta hai:

1. Input – Function ko kya milega?
2. Output – Function kya return karega?
3. Behaviour – Function kya kaam karega?
4. Side Effects – Kya unwanted changes ho rahe hain?

**Exam Definition:**

A function contract defines the expected inputs, outputs and behaviour of a function. It makes code predictable, reusable and easier to test.

### Good Function Characteristics

- Clear input and output.
- Single responsibility.
- Avoid unnecessary global variables.
- Prefer return over print.
- Easy to test.

Remember: Function ka kaam result return karna hai, sirf print karna nahi.

---

## 3. Classes

Class data/state aur related methods ko ek unit mein combine karti hai.

Example: A trained ML model stores learned parameters and provides methods such as predict().

| Function | Class |
|---|---|
| Performs a specific task | Combines data and methods |
| Input → Output | Maintains object state |
| Simple reusable operation | Useful when state persists |

Class tab use karo jab state ko multiple method calls ke beech maintain karna ho.

Har function ko class mein convert karna necessary nahi hai.

---

## 4. Refactoring

Refactoring means improving the internal structure of code without changing its external behaviour.

Simple example:

Pehle notebook mein:
- Data loading
- Cleaning
- Training
- Evaluation

Sab ek hi cell mein tha.

Refactoring ke baad:
- load_data()
- clean_data()
- train_model()
- evaluate_model()

Ab code clean aur reusable ho gaya.

### Safe Refactoring Steps

1. Original output/metric record karo.
2. Ek cell ko function mein convert karo.
3. Code execute karo.
4. Old aur new output compare karo.
5. Git commit karo.
6. Next function refactor karo.

Important: Refactoring ke baad behaviour same rehna chahiye.

---

## 5. Python Project Structure

```text
delivery-time/
|
|-- src/
|   |-- delivery/
|       |-- __init__.py
|       |-- data.py
|       |-- model.py
|
|-- tests/
|-- data/
|-- requirements.txt
|-- pyproject.toml
```

### Each File ka Purpose

| File/Folder | Purpose |
|---|---|
| src/ | Source code |
| delivery/ | Python package |
| __init__.py | Package identification |
| data.py | Data loading and cleaning |
| model.py | Model training and prediction |
| tests/ | Automated tests |
| data/ | Dataset storage |
| requirements.txt | Dependencies |
| pyproject.toml | Project/build configuration |

### Editable Installation

Command:

```bash
pip install -e .
```

Meaning:
- `pip install` installs the package.
- `-e` means editable installation.
- Source code changes can be reflected during development without repeatedly reinstalling the package.

Avoid hacks like:
```python
sys.path.append("..")
```

Proper package structure use karo.

### Lecture 9 – Exam Answer

**Question: Why should we convert a notebook into a Python package?**

A notebook may contain hidden state, cells executed out of order and machine-specific paths. These issues reduce reproducibility. Converting notebook code into functions and modules improves reusability, maintainability and testing. A Python package also allows other developers to install and import the code easily.

### Lecture 9 Quick Revision

- Notebook = Experimentation.
- Hidden state = Kernel memory and execution history.
- Function = Reusable task.
- Class = Data + Methods.
- Refactoring = Internal structure change, behaviour same.
- `pip install -e .` = Editable installation.
- `src/` = Source code directory.

---

# LECTURE 10 – SETTINGS AND PROOF: CONFIGS AND TESTS

Lecture 10 ka main idea:

**Settings ko code se separate rakho aur tests se verify karo ki code correctly work kar raha hai.**

## 1. Configuration File

Configuration file stores values that may change frequently without modifying source code.

Example: `params.yaml`

```yaml
data:
  path: data/delivery_times.csv
  test_size: 0.2
  random_state: 42

model:
  n_estimators: 150
  max_depth: 8
```

### YAML Rules

1. Indentation defines hierarchy.
2. Usually two spaces use hote hain.
3. Tabs avoid karo.
4. `#` comments ke liye use hota hai.
5. Key-value format use hota hai.

### YAML Load Karna

```python
import yaml

with open("params.yaml") as file:
    params = yaml.safe_load(file)
```

Important: `yaml.safe_load()` use karte hain because it safely parses YAML data.

Values access:

```python
test_size = params["data"]["test_size"]
depth = params["model"]["max_depth"]
```

### Config File Mein Kya Store Karte Hain?

- Dataset path.
- Test size.
- Random state.
- Model hyperparameters.
- Thresholds.

### Kya Store Nahi Karna?

- Passwords.
- API keys.
- Database credentials.
- Other sensitive secrets.

Secrets environment variables ya secret manager mein rakho.

### Why Configuration Files?

Without configuration, values code mein hardcoded hoti hain. Har experiment ke liye source code edit karna padta hai.

Configuration files allow us to modify settings without changing source code.

---

## 2. Testing with pytest

Testing verifies whether code behaves as expected.

Python mein pytest commonly use hota hai.

### pytest Naming Rules

- File name: `test_*.py`
- Function name: `test_*`
- Use `assert` to check expected results.

Example:

```python
def test_addition():
    assert 2 + 3 == 5
```

Run command:

```bash
python -m pytest -q
```

Output:
- `.` = Test passed.
- `F` = Test failed.

### Print vs Assert

Print sirf output display karta hai.

Assert actual result ko expected result ke saath compare karta hai.

Therefore, print is not a replacement for testing.

---

## 3. Parametrized Testing

Parametrized testing allows one test function to run with multiple input values.

Example:

```python
import pytest

@pytest.mark.parametrize(
    "a,b,expected",
    [
        (2, 3, 5),
        (0, 0, 0),
        (-1, 1, 0)
    ]
)
def test_add(a, b, expected):
    assert a + b == expected
```

Benefit:
- Multiple test cases.
- Less duplicate code.
- Better test coverage.

Remember: One function, multiple input combinations.

---

## 4. Exception Testing

Agar invalid input par error expected hai:

```python
import pytest

def test_invalid_input():
    with pytest.raises(ValueError):
        validate_distance(-5)
```

`pytest.raises()` checks whether the expected exception occurs.

Use this only when the actual function is designed to raise that exception.

---

## 5. Testing ML Models

ML model testing mein exact prediction ko hardcode karna reliable approach nahi hota.

Model versions, libraries aur data changes ki wajah se exact predictions change ho sakti hain.

Instead, stable properties test karo.

### What Should We Test?

1. Input data is valid.
2. Number of predictions is correct.
3. Output shape is correct.
4. Predictions are within valid ranges.
5. Model can save and load successfully.
6. Model meets minimum quality threshold.

Example:

```python
predictions = model.predict(X_test)

assert len(predictions) == len(X_test)
assert (predictions >= 0).all()
assert mae < 5.0
```

Here `5.0` is an illustrative threshold; actual threshold project requirement par depend karega.

### ML Testing Best Practices

- Test on held-out test data.
- Avoid training data for final quality checks.
- Keep tests fast.
- Avoid full expensive model training inside every test.
- Prefer stable properties over exact predictions.

### Lecture 10 – Exam Answer

**Question: Why are configuration files and automated tests important in ML projects?**

Configuration files separate frequently changing settings from source code, making experiments easier to reproduce and modify. Automated tests verify expected behaviour and detect errors early. In ML projects, tests should validate input data, output shape, prediction ranges and model quality thresholds.

### Lecture 10 Quick Revision

- YAML = Configuration file.
- `safe_load()` = Safe YAML parsing.
- pytest = Testing framework.
- `assert` = Expected result check.
- Parametrize = Multiple test inputs.
- `pytest.raises()` = Exception testing.
- ML testing = Shape, range, validity and quality.

---

# LECTURE 11 – MLFLOW: NEVER LOSE AN EXPERIMENT AGAIN

## 1. Experiment Tracking

ML training mein multiple experiments perform hote hain.

Example:
- Model 1: 50 trees.
- Model 2: 150 trees.
- Model 3: 300 trees.

Agar sirf model files save kar dein, toh baad mein confusion hoga:
- Which settings were used?
- Which model had the best score?
- Which dataset was used?
- Which model file belongs to which experiment?

Solution = Experiment Tracking.

**Exam Definition:**

Experiment tracking is the process of recording parameters, metrics, artifacts and trained models for every machine learning training run.

### Important Terms

- Run = One training attempt.
- Experiment = Collection of related runs.

---

## 2. Four Things Stored in MLflow

Remember: P-M-A-M.

| Component | Meaning | Example |
|---|---|---|
| Parameters | Input settings | max_depth=8 |
| Metrics | Performance score | MAE=2.4 |
| Artifacts | Supporting files | Plots, YAML, reports |
| Model | Trained model | Random Forest |

Easy way:

Parameters = Humne kya set kiya?

Metrics = Model ne kaisa perform kiya?

Artifacts = Supporting files kya hain?

Model = Trained model itself.

---

## 3. MLflow Code

```python
import mlflow
import mlflow.sklearn

mlflow.set_tracking_uri("sqlite:///mlflow.db")

mlflow.set_experiment("delivery-time-prediction")

with mlflow.start_run(run_name="rf-n150-d8"):

    mlflow.log_param("model_type", "RandomForestRegressor")
    mlflow.log_param("n_estimators", 150)
    mlflow.log_param("max_depth", 8)

    model.fit(X_train, y_train)

    mae = calculate_mae(model, X_test, y_test)

    mlflow.log_metric("mae_minutes", mae)

    mlflow.sklearn.log_model(model, name="model")

    mlflow.log_artifact("params.yaml")
```

### Code Explanation

1. `set_tracking_uri()` – Tracking data location set karta hai.
2. `set_experiment()` – Experiment select/create karta hai.
3. `start_run()` – New run start karta hai.
4. `log_param()` – Parameters store karta hai.
5. Model train hota hai.
6. `log_metric()` – Performance score store karta hai.
7. `log_model()` – Trained model store karta hai.
8. `log_artifact()` – Supporting files store karta hai.

`with` block finish hone par run automatically close ho jata hai.

### Important Exam Trap

Wrong:
```python
mlflow.log_param("mae", 2.4)
```

Correct:
```python
mlflow.log_metric("mae", 2.4)
```

Reason: MAE performance score hai, parameter nahi.

---

## 4. MLflow Run Comparison

Lecture example:

| Run | Parameters | MAE |
|---|---|---|
| rf-n50-d4 | 50 trees, depth 4 | 3.529 |
| rf-n150-d8 | 150 trees, depth 8 | 2.427 |
| rf-n300-d12 | 300 trees, depth 12 | 2.379 |

Important:
- Lower MAE = Better.
- Higher trees/depth can increase complexity.
- Best model decision should consider accuracy, complexity and resources.

Here:
- 300/depth12 has the lowest MAE.
- 150/depth8 is simpler and only 0.048 minute worse.

A small score improvement may not justify a much more complex model.

### Fair Comparison

All runs should use the same dataset and same train/test split.

Otherwise MAE comparison may not be fair.

If two parameters change simultaneously, we cannot confidently identify which parameter caused the improvement.

---

## 5. MLflow UI

MLflow UI provides:
- Run comparison.
- Parameter comparison.
- Metric comparison.
- Artifact inspection.
- Model details.
- Parallel coordinates visualization.

One row = One run.

---

## 6. Tracking URI vs Backend Store URI

Tracking URI tells training code where MLflow tracking data is stored.

Example:

```python
mlflow.set_tracking_uri("sqlite:///mlflow.db")
```

Start MLflow server:

```bash
mlflow server --backend-store-uri sqlite:///mlflow.db --port 5000
```

Open browser:

```text
http://127.0.0.1:5000
```

Backend store URI tells the MLflow server where to read/write tracking data.

Important: Training code and MLflow server should point to the same database.

If they point to different databases, UI may show empty or different runs.

### Important Ports

- 5000 = MLflow tracking UI/server.
- 5001 = MLflow model serving.
- 8000 = FastAPI application in Lecture 14.

### Localhost

127.0.0.1 means the local machine only.

0.0.0.0 means listen on all network interfaces. Firewall and network permissions must also allow access.

### Lecture 11 – Exam Answer

**Question: Why do we use MLflow?**

MLflow provides systematic experiment tracking by recording parameters, metrics, artifacts and trained models for every run. It improves reproducibility, enables comparison between experiments and helps identify the model configuration responsible for a particular result.

### Lecture 11 Quick Revision

- Run = One training attempt.
- Experiment = Collection of runs.
- Parameters = Settings.
- Metrics = Performance.
- Artifacts = Files.
- Model = Trained object.
- `log_param()` = Settings.
- `log_metric()` = Scores.
- `log_artifact()` = Files.
- Tracking URI = Data location.

---

# LECTURE 12 – THE REGISTRY DECIDES WHAT SHIPS

## 1. What is Model Registry?

Lecture 11 mein MLflow runs ka record maintain karta tha.

Lecture 12 mein Model Registry best model ko official name and version provide karti hai.

Analogy:

- Run = Scorecard.
- Registered Model = Official team/player name.
- Version = Numbered release.
- Alias = Movable label.

### Difference

| Term | Meaning |
|---|---|
| Run | One training attempt |
| Registered Model | Common official model name |
| Version | Specific numbered model release |
| Alias | Movable reference to a model version |

Example registered model name:

```text
delivery-time-model
```

Versions:
- Version 1
- Version 2
- Version 3

---

## 2. Registering a Model

Code:

```python
mlflow.register_model(
    f"runs:/{run_id}/model",
    "delivery-time-model"
)
```

Explanation:

- `runs:/` identifies the source model logged in a run.
- `run_id` identifies the training run.
- `model` is the logged model artifact path.
- `delivery-time-model` is the registered model name.

First registration generally creates Version 1.

Next registration under the same name creates Version 2, then Version 3, and so on.

Important: Version number is a registry identifier. Actual model artifact remains linked to its source storage/run.

---

## 3. Registry is NOT Backup

Registry model ko organize aur identify karti hai.

It does not replace actual model artifact storage or backup.

If source run/artifact is deleted or unavailable, loading the registered version may fail.

Remember:

Registry = Model identity + Version management.

Registry ≠ Model backup.

---

## 4. Choosing the Best Model

Lecture results:

| Run | MAE |
|---|---|
| rf-n50-d4 | 3.529 |
| rf-n150-d8 | 2.426 |
| rf-n300-d12 | 2.377 |

Lower MAE is better.

However, model selection also considers:
- Quality gate.
- Complexity.
- Prediction speed.
- Resource consumption.
- Team approval.
- Whether improvement is meaningful.

---

## 5. Staging/Production vs Aliases

Older MLflow workflows used model stages:

- Staging.
- Production.
- Archived.

In MLflow 3, classic stages are deprecated.

Modern workflows use aliases and tags.

Examples:

- `@challenger` = Candidate model under evaluation.
- `@champion` = Currently selected model for serving.

### Set Champion Alias

```python
client.set_registered_model_alias(
    "delivery-time-model",
    "champion",
    version=2
)
```

Meaning: Version 2 ko champion label assign kar diya.

### Load Champion Model

```python
model = mlflow.pyfunc.load_model(
    "models:/delivery-time-model@champion"
)
```

Now:

```python
model.predict(order)
```

---

## 6. Why Aliases Are Important?

Suppose serving code directly loads:

```text
models:/delivery-time-model/2
```

Now Version 3 is approved.

If serving code uses fixed version 2, we need to change application code.

Instead, use:

```text
models:/delivery-time-model@champion
```

Now we only move the champion alias from Version 2 to Version 3.

Serving code remains unchanged.

**Alias = Movable pointer to a model version.**

### Promotion Requirements

Before promoting a model to champion:

1. Same test dataset par evaluation.
2. Quality gate pass.
3. Improvement meaningful ho.
4. Team review/approval.
5. Operational requirements satisfy hon.

### Registration vs Deployment

Registration means adding a model to the registry with a name and version.

Deployment means making the model available to applications through a running service.

Registration does NOT automatically deploy the model.

### Lecture 12 – Exam Answer

**Question: Why are model aliases useful?**

Model aliases provide a stable reference to a registered model version. A serving application can load a model using an alias such as `@champion`. When a new model version is approved, the alias can be moved to that version without changing application code.

### Lecture 12 Quick Revision

- Run = Training attempt.
- Registry = Model catalogue.
- Version = Numbered release.
- Alias = Movable pointer.
- Champion = Current selected model.
- Challenger = Candidate model.
- Registration ≠ Deployment.
- Registry ≠ Backup.

---

# LECTURE 13 – THE MODEL GETS AN ADDRESS: SERVING FUNDAMENTALS

## 1. Why Does a Model Need an HTTP Address?

Suppose we trained a model in Python.

Now an Android application is developed in Kotlin and website is developed in JavaScript.

These applications cannot simply import our Python model file.

Solution: Expose the model through an HTTP endpoint.

Client sends input → Server processes input → Model predicts → Server returns output.

### Architecture

```text
Client Application
(Web / Android / Python)
          |
          | HTTP Request + JSON
          |
          v
     Model Server
          |
          v
      ML Model
          |
          v
    Prediction
          |
          | HTTP Response + JSON
          |
          v
     Client Application
```

### Exam Definition

Model serving is the process of exposing a trained machine learning model through an endpoint so that applications can send input data and receive predictions over a network.

---

## 2. REST and Statelessness

REST = Representational State Transfer.

REST-style APIs expose resources through URLs and use standard HTTP methods.

### Statelessness

Stateless means every request contains all the information required to process it.

Server does not need to remember previous requests.

Benefits:
1. Easier horizontal scaling.
2. Any available server can process a request.
3. Server restart does not require previous request state.
4. Requests can be handled independently.

### Problems with Stateful Server

If server remembers the last order:

1. Next request may go to another server that does not know the previous order.
2. Server restart can erase stored state.

---

## 3. JSON Request Format

JSON is a common data format used for communication between clients and servers.

MLflow native serving lecture uses `dataframe_split` format.

Example:

```json
{
  "dataframe_split": {
    "columns": [
      "distance_km",
      "prep_time_min",
      "traffic_level",
      "rain"
    ],
    "data": [
      [4.2, 15, 2, 1]
    ]
  }
}
```

Explanation:

- columns = Feature names.
- data = Feature values.
- One row = One input example/order.

Important: JSON strings must use double quotes. Python-style single-quoted dictionaries are not valid JSON.

---

## 4. HTTP Methods: GET vs POST

| GET | POST |
|---|---|
| Used to retrieve information | Used to submit data |
| Read-oriented | Data processing |
| Commonly used for health checks | Used for predictions |
| Usually no request body dependency | Data sent in request body |

Prediction uses POST because client sends input features in the request body and asks server to process them.

Health check uses GET because it simply checks whether the service is available.

### Content-Type Header

```text
Content-Type: application/json
```

Meaning: Request body is in JSON format.

---

## 5. HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | OK – Request successful |
| 400 | Bad Request |
| 404 | Not Found |
| 500 | Internal Server Error |

Remember:
- 200 = Success.
- 400 = Invalid/bad request.
- 404 = Endpoint not found.
- 500 = Server-side error.

---

## 6. MLflow Native Model Serving

Command:

```bash
export MLFLOW_TRACKING_URI=sqlite:///mlflow.db

mlflow models serve \
  -m "models:/delivery-time-model@champion" \
  --port 5001 --env-manager local
```

Windows PowerShell:

```powershell
$env:MLFLOW_TRACKING_URI = "sqlite:///mlflow.db"
```

### Command Explanation

- `mlflow models serve` = Starts model serving.
- `-m` = Model URI.
- `models:/...@champion` = Loads champion model.
- `--port 5001` = Server port.
- `--env-manager local` = Uses the current environment.

### Important Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/ping` | GET | Health check |
| `/invocations` | POST | Model prediction |

### Prediction Request

```bash
curl -X POST http://127.0.0.1:5001/invocations \
  -H "Content-Type: application/json" \
  -d @order.json
```

---

## 7. Localhost vs 0.0.0.0

127.0.0.1:
- Loopback address.
- Accessible only from the same machine.

0.0.0.0:
- Server listens on all network interfaces.
- Other machines may access it using host machine's LAN IP.
- Firewall and network permissions must allow access.

Important ports:

- 5000 = MLflow tracking UI.
- 5001 = MLflow model serving.
- 8000 = FastAPI application.

### Lecture 13 – Exam Answer

**Question: Why is HTTP serving required for ML models?**

HTTP serving exposes a trained ML model through a network endpoint. Applications written in different programming languages can send JSON requests and receive predictions without importing the Python model directly. Stateless communication also makes the service easier to scale and maintain.

### Lecture 13 Quick Revision

- Model Serving = Exposing model through endpoint.
- REST = Standard API architecture.
- Stateless = Each request is independent.
- JSON = Communication format.
- GET = Retrieve/check.
- POST = Submit/process.
- `/ping` = Health.
- `/invocations` = Prediction.
- 127.0.0.1 = Local machine.
- 0.0.0.0 = All interfaces.

---

# LECTURE 14 – LETTING OTHER SOFTWARE CALL IT: FASTAPI

## 1. Why FastAPI?

Lecture 13 used MLflow native serving.

But production applications may need:
- Custom validation.
- Custom response format.
- API documentation.
- Application-specific endpoints.

Solution = FastAPI.

Example endpoints:

GET `/health` → Checks service health.

POST `/predict` → Accepts order and returns prediction.

### API Definition

API (Application Programming Interface) is an interface that allows two software systems to communicate through predefined endpoints, request formats and response formats.

---

## 2. Flask vs FastAPI

| Flask | FastAPI |
|---|---|
| Older lightweight framework | Modern API-focused framework |
| Manual validation often needed | Pydantic validation |
| Documentation usually configured separately | Automatic interactive documentation |
| Traditional synchronous style | Supports sync and async |

### Why FastAPI?

1. Type hints and Pydantic provide request validation.
2. Automatic API documentation at `/docs`.
3. Suitable for building modern APIs.

---

## 3. Pydantic Schema and Validation

Pydantic defines the expected request structure and validation rules.

Example:

```python
from pydantic import BaseModel, Field

class Order(BaseModel):
    distance_km: float = Field(..., gt=0, le=50)
    prep_time_min: int = Field(..., ge=0, le=120)
    traffic_level: int = Field(..., ge=1, le=3)
    rain: int = Field(..., ge=0, le=1)
```

### Field Constraints

| Constraint | Meaning |
|---|---|
| gt | Greater than (>) |
| ge | Greater than or equal (>=) |
| lt | Less than (<) |
| le | Less than or equal (<=) |
| ... | Required field |

Example:

`gt=0` → Distance must be greater than 0.

`le=50` → Distance must be at most 50.

`ge=1, le=3` → Traffic level must be between 1 and 3.

### Runtime Validation

When a client sends invalid input, FastAPI validates the request before passing it to the endpoint function.

Invalid input is rejected before reaching the ML model.

This prevents nonsensical predictions.

---

## 4. Response Model

Response structure can also be defined.

```python
class Prediction(BaseModel):
    delivery_min: float
    model_version: str
```

Example response:

```json
{
  "delivery_min": 28.4,
  "model_version": "1.0.0"
}
```

This is an illustrative response, not an actual model output.

Benefits:
- Predictable response structure.
- Client knows which fields to expect.
- Model version can be communicated.

---

## 5. FastAPI Application

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(
    title="Delivery Time Predictor",
    version="1.0.0"
)

class Order(BaseModel):
    distance_km: float = Field(..., gt=0, le=50)
    prep_time_min: int = Field(..., ge=0, le=120)
    traffic_level: int = Field(..., ge=1, le=3)
    rain: int = Field(..., ge=0, le=1)

class Prediction(BaseModel):
    delivery_min: float
    model_version: str

# Load the trained model once at application startup.
_model = load_model_once()

@app.get("/health")
def health():
    return {
        "status": "ok",
        "model_loaded": _model is not None
    }

@app.post("/predict", response_model=Prediction)
def predict(order: Order) -> Prediction:

    row = [[
        order.distance_km,
        order.prep_time_min,
        order.traffic_level,
        order.rain
    ]]

    minutes = float(_model.predict(row)[0])

    return Prediction(
        delivery_min=round(minutes, 1),
        model_version="1.0.0"
    )
```

Note: `load_model_once()` is a placeholder for actual project-specific model-loading code.

### Code Explanation

`app = FastAPI()` → Creates application.

`@app.get("/health")` → Creates GET endpoint.

`@app.post("/predict")` → Creates POST endpoint.

`order: Order` → Validates request using Order schema.

`response_model=Prediction` → Defines expected response structure.

`_model.predict(row)` → Performs prediction.

`float()` → Converts NumPy value to normal Python float for JSON serialization.

`round(minutes, 1)` → Rounds prediction to one decimal place.

`model_version` → Identifies the model version.

---

## 6. Load Model Once at Startup

Wrong approach: Loading the model inside every `/predict` request.

Problems:
1. Repeated disk operations.
2. Increased latency.
3. Extra resource usage.
4. Poor performance under high traffic.

Correct approach:

Load the model once when the application starts and reuse the loaded model for every request.

---

## 7. Health and Prediction Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Check service health |
| `/predict` | POST | Generate prediction |

Example health response:

```json
{
  "status": "ok",
  "model_loaded": true
}
```

In real implementation, `model_loaded` should reflect actual model state, not be blindly hardcoded.

---

## 8. Running FastAPI

Command:

```bash
python -m uvicorn app:app --host 0.0.0.0 --port 8000
```

Explanation:

- Uvicorn = ASGI server.
- First `app` = Python file name `app.py`.
- Second `app` = FastAPI application object.
- `0.0.0.0` = Listen on all network interfaces.
- `8000` = Port number.

---

## 9. Automatic API Documentation

FastAPI automatically generates interactive documentation.

URL:

```text
http://127.0.0.1:8000/docs
```

Documentation is generated using:
- Route decorators.
- Type hints.
- Pydantic schemas.

Benefits:
1. Developers can inspect available endpoints.
2. Request and response structures are visible.
3. APIs can be tested interactively.
4. Documentation remains linked to code schemas, reducing mismatch.

---

## 10. 422 Unprocessable Entity

FastAPI commonly returns 422 when JSON is valid but input violates schema validation rules.

Examples:

- distance_km = -5, while `gt=0`.
- traffic_level = 9, while allowed range is 1–3.
- Required field is missing.

Meaning:

The request could be parsed, but its data did not satisfy validation rules.

Important: 422 does not necessarily mean server crash. It can be the expected result of validation.

### 400 vs 422 vs 500

| Status | Meaning |
|---|---|
| 400 | Bad/malformed request |
| 422 | Schema/data validation failed |
| 500 | Unexpected server error |

### Common FastAPI Mistakes

- Using GET for prediction.
- Loading model for every request.
- Not validating inputs.
- Returning NumPy scalar directly.
- Not defining response structure.
- Not including model version.
- Not providing health endpoint.

### Lecture 14 – Exam Answer

**Question: Why is FastAPI suitable for ML APIs?**

FastAPI is suitable for ML APIs because it supports type-hint-based request validation through Pydantic and automatically generates interactive API documentation. A POST `/predict` endpoint accepts validated input and returns a structured prediction, while a GET `/health` endpoint checks service availability.

### Lecture 14 Quick Revision

- FastAPI = API framework.
- Pydantic = Request schema and validation.
- `/health` = GET.
- `/predict` = POST.
- `/docs` = Automatic documentation.
- 422 = Validation error.
- Model = Load once at startup.
- `float()` = NumPy scalar to Python float.
- Uvicorn = ASGI server.

---

# MOST IMPORTANT COMPARISONS FOR EXAM

## 1. Notebook vs Package

Notebook:
- Experimentation.
- Hidden state.
- Cells.
- Difficult testing.

Package:
- Reusable code.
- Functions/modules.
- Clear imports.
- Easier testing.

## 2. Function vs Class

Function:
- Performs a task.
- Takes input and returns output.

Class:
- Combines data and methods.
- Maintains state.

## 3. Config vs Code

Config:
- Stores changeable settings.
- Example: YAML.

Code:
- Contains logic and instructions.
- Example: Python functions.

## 4. log_param vs log_metric vs log_artifact

- `log_param()` = Hyperparameters.
- `log_metric()` = Performance scores.
- `log_artifact()` = Supporting files.
- `log_model()` = Trained model.

## 5. Run vs Registry vs Version vs Alias

- Run = One training attempt.
- Registry = Model catalogue.
- Version = Numbered model release.
- Alias = Movable pointer.

## 6. Register vs Deploy

Register:
- Add model to registry.
- Assign name/version.

Deploy:
- Make model available through a running service.

Registration does not automatically deploy a model.

## 7. GET vs POST

GET:
- Retrieve/check information.
- Example: `/health`.

POST:
- Submit/process information.
- Example: `/predict`.

## 8. MLflow Native Serving vs FastAPI

| MLflow Native Serving | FastAPI |
|---|---|
| Serves logged ML model | Builds custom API |
| `/invocations` | Custom `/predict` |
| Quick model serving | Custom validation and response |
| MLflow-managed serving | Pydantic and automatic docs |

## 9. 400 vs 422 vs 500

- 400 = Bad request.
- 422 = Validation failed.
- 500 = Internal server error.

---

# COMPLETE MODULE 2 – LAST-MINUTE REVISION TABLE

| Lecture | Main Concept | Keywords |
|---|---|---|
| L9 | Notebook to Package | Hidden state, Functions, Classes, Refactoring |
| L10 | Config and Testing | YAML, safe_load, pytest, assert, parametrize |
| L11 | Experiment Tracking | MLflow, Run, Parameters, Metrics, Artifacts |
| L12 | Model Registry | Version, Alias, Champion, Challenger |
| L13 | Model Serving | REST, HTTP, JSON, Stateless, POST |
| L14 | Custom API | FastAPI, Pydantic, Validation, /docs, 422 |

---

# 15 MOST IMPORTANT FACTS TO REMEMBER

1. Notebook hidden state can reduce reproducibility.
2. Function contract defines inputs, outputs and behaviour.
3. Refactoring changes internal structure without changing external behaviour.
4. `pip install -e .` performs editable installation.
5. YAML indentation defines hierarchy.
6. `yaml.safe_load()` safely parses YAML.
7. pytest uses `test_` naming and `assert`.
8. Parametrize tests multiple inputs using one test function.
9. ML tests should check stable properties and quality thresholds.
10. MLflow stores Parameters, Metrics, Artifacts and Models.
11. MAE is a metric, so use `log_metric()`.
12. Model Registry manages model names and versions.
13. Champion alias can be moved without changing serving code.
14. Prediction requests use POST and JSON.
15. FastAPI provides Pydantic validation and automatic `/docs`.

---

# IMPORTANT COMMAND BANK

## Lecture 9 – Editable Install

```bash
pip install -e .
```

## Lecture 10 – Load YAML

```python
import yaml

with open("params.yaml") as file:
    params = yaml.safe_load(file)
```

## Lecture 10 – Run Tests

```bash
python -m pytest -q
```

## Lecture 11 – MLflow Tracking

```python
mlflow.set_tracking_uri("sqlite:///mlflow.db")

mlflow.set_experiment("delivery-time-prediction")

with mlflow.start_run():
    mlflow.log_param("max_depth", 8)
    mlflow.log_metric("mae", 2.4)
    mlflow.sklearn.log_model(model, name="model")
    mlflow.log_artifact("params.yaml")
```

## Lecture 11 – Start Tracking Server

```bash
mlflow server --backend-store-uri sqlite:///mlflow.db --port 5000
```

## Lecture 12 – Register Model

```python
mlflow.register_model(
    f"runs:/{run_id}/model",
    "delivery-time-model"
)
```

## Lecture 12 – Set Champion Alias

```python
client.set_registered_model_alias(
    "delivery-time-model",
    "champion",
    version=2
)
```

## Lecture 12 – Load Champion

```python
model = mlflow.pyfunc.load_model(
    "models:/delivery-time-model@champion"
)
```

## Lecture 13 – Serve Champion

```bash
mlflow models serve \
  -m "models:/delivery-time-model@champion" \
  --port 5001 --env-manager local
```

## Lecture 13 – Send Prediction Request

```bash
curl -X POST http://127.0.0.1:5001/invocations \
  -H "Content-Type: application/json" \
  -d @order.json
```

## Lecture 14 – Run FastAPI

```bash
python -m uvicorn app:app --host 0.0.0.0 --port 8000
```

---

# HOW TO WRITE ANSWERS IN EXAM

## For 2 Marks
- Write direct definition.
- Add 1–2 important points.
- Give one example if possible.

## For 6 Marks
- Definition and purpose.
- Working/steps.
- Small diagram or code.
- Advantages and important point.

## For 8 Marks
- Explain the problem.
- Draw architecture/flow diagram.
- Explain components.
- Write working steps.
- Add relevant code/commands.
- Mention benefits and limitations.

---

# UNIVERSAL MODULE 2 ARCHITECTURE

```text
       JUPYTER NOTEBOOK
              |
              v
      PYTHON PACKAGE
              |
              v
       CONFIG + TESTS
              |
              v
     MLFLOW EXPERIMENTS
              |
              v
       MODEL REGISTRY
              |
              v
       MODEL SERVING
              |
              v
        FASTAPI SERVER
              |
              v
     WEB / ANDROID / CLIENT
```

# FINAL MEMORY STORY

L9: Code ko reusable banao.

L10: Settings alag rakho aur testing karo.

L11: Har experiment ka record rakho.

L12: Best model ko registry mein version aur champion alias do.

L13: Model ko HTTP address do.

L14: FastAPI se validated aur documented API banao.

**MODULE 2 IN ONE LINE:**

We convert experimental ML code into a tested, tracked, versioned and accessible production service.

---

*Note: Code snippets exam-oriented templates hain. Actual project-specific model paths, function names and outputs implementation ke according adjust karne honge.*
