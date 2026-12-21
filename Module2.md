# SCSE3040 — MACHINE LEARNING OPERATIONS
# MODULE 2: COMPLETE FINAL REVISION
### Lectures 9–14 | Exam-Oriented Hinglish Notes

---

# MODULE 2 — COMPLETE STORY

Imagine karo humne Food Delivery Time Prediction ka ML model bana liya hai. Ab humein ise real users ke liye production mein use karna hai.

Iske liye six steps honge:

| Lecture | Kya karenge? | Simple meaning |
|---|---|---|
| L9 | Notebook → Python Package | Code reusable banayenge |
| L10 | Config + Testing | Settings separate aur code test |
| L11 | MLflow Tracking | Har experiment ka record |
| L12 | Model Registry | Best model ko version aur alias |
| L13 | Model Serving | Model ko HTTP address |
| L14 | FastAPI | Proper validated API |

**Complete flow:**

```text
Jupyter Notebook
       |
       v
Python Package
       |
       v
Config + Testing
       |
       v
MLflow Experiment Tracking
       |
       v
Model Registry
       |
       v
Model Serving
       |
       v
FastAPI
       |
       v
Web / Android / Other Applications
```

**Yaad rakhna:** Code → Test → Track → Register → Serve → API.

---

# LECTURE 9 — NOTEBOOK SE REUSABLE PYTHON PACKAGE

## 1. Notebook ki Problems

Jupyter Notebook experimentation ke liye useful hai, lekin production mein kuch problems create karta hai.

### A. Hidden State

**Definition:** Hidden state refers to variables and execution history stored in the notebook kernel, which may cause different results when cells are executed in a different order.

**Easy explanation:**

Notebook mein cells hote hain. Un cells ko hum kisi bhi order mein execute kar sakte hain.

Example:

Cell 1:
```python
x = 10
```

Cell 2:
```python
y = x + 5
```

Agar Cell 2 ko pehle run kar diya, toh `x` available nahi hoga aur error aa sakta hai.

Kabhi-kabhi purana variable memory mein saved hota hai, jiske kaaran output confusing ho sakta hai.

**Problems:**
- Cells out of order execute ho sakte hain.
- Output visible code order se different ho sakta hai.
- Fresh machine par notebook fail ho sakta hai.
- Same experiment reproduce karna difficult ho sakta hai.

**Exam mein likhna:**

Hidden state is the information stored in a notebook kernel, such as variables and execution history. It can cause inconsistent results when cells are executed in a different order.

### B. Absolute Path Problem

Example:

```python
C:\Users\Student\Desktop\data.csv
```

Ye path tumhare computer par exist karta hai, lekin doosre developer ke computer par zaroori nahi ki same location ho.

Isliye code doosre system par fail ho sakta hai.

**Solution:** Relative ya configurable paths use karo.

```python
data/delivery_times.csv
```

**Remember:**
- Absolute path = Specific computer ki location.
- Relative path = Project ke according location.

### C. Notebook vs Python Package

| Notebook | Python Package |
|---|---|
| Mainly experimentation | Reusable code |
| Cells use karta hai | Functions and modules use karta hai |
| Hidden state possible | Clear execution flow |
| Testing difficult | Testing easier |
| Sharing and reuse difficult | Other programs can import it |

**One-line trick:**

Notebook = Experimentation.

Python Package = Reusable production code.

---

## 2. Functions

**Definition:** A function is a reusable block of code designed to perform a specific task.

Easy example:

```python
def calculate_average(values):
    return sum(values) / len(values)
```

Ab jab bhi average calculate karna ho, same function reuse kar sakte hain.

### Function Contract

Function contract batata hai ki function se hum kya expect karte hain.

Ismein four things hoti hain:

1. **Input:** Function ko kya data milega?
2. **Output:** Function kya return karega?
3. **Behaviour:** Function kya kaam karega?
4. **Side Effects:** Kya function unwanted external changes karta hai?

Example:

`calculate_average(values)`

- Input: Numbers ki list.
- Output: Average.
- Behaviour: Numbers ka average calculate karna.
- Side effect: Ideally koi unwanted change nahi.

**Exam definition:**

A function contract defines the expected inputs, outputs and behaviour of a function. It makes code predictable, reusable and easier to test.

### Good Function Characteristics

- Clear input and output.
- Single responsibility.
- Avoid unnecessary global variables.
- Prefer `return` over `print`.
- Easy to test.

**Important confusion: Return vs Print**

- `print()` sirf result screen par display karta hai.
- `return` result ko function ke bahar available karata hai, jise doosra code reuse kar sakta hai.

Example:

```python
def add(a, b):
    return a + b
```

Is result ko hum kisi variable mein store kar sakte hain.

---

## 3. Classes

**Definition:** A class combines related data and methods into a single unit.

Easy example:

Ek trained ML model ke paas learned parameters hote hain aur `predict()` jaise methods hote hain.

Class data aur usse related operations ko ek jagah organise kar sakti hai.

### Function vs Class

| Function | Class |
|---|---|
| Performs a specific task | Combines data and methods |
| Takes input and returns output | Can maintain object state |
| Useful for simple reusable operations | Useful when state persists across methods |

**Important:** Har function ko class mein convert karna zaroori nahi hai.

Class tab useful hoti hai jab related data/state ko multiple method calls ke beech maintain karna ho.

---

## 4. Refactoring

**Definition:** Refactoring means improving the internal structure of code without changing its external behaviour.

### Easy Example

Pehle notebook ke ek hi cell mein:

- Data loading
- Data cleaning
- Model training
- Evaluation

Sab kuch likha hua tha.

Ab hum ise separate functions mein divide kar dete hain:

```python
load_data()
clean_data()
train_model()
evaluate_model()
```

Ab code clean, organised aur reusable ho gaya.

Lekin final behaviour same rehna chahiye.

### Safe Refactoring Steps

1. Original output/metric record karo.
2. Ek cell ko function mein convert karo.
3. New code execute karo.
4. Old aur new output compare karo.
5. Git commit karo.
6. Next part refactor karo.

**Exam trap:** Refactoring changes code structure, not intended external behaviour.

---

## 5. Python Project Structure

Example:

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

### Files ka purpose

| File / Folder | Purpose |
|---|---|
| `src/` | Source code |
| `delivery/` | Python package |
| `__init__.py` | Package identification/initialization |
| `data.py` | Data loading and cleaning |
| `model.py` | Model training and prediction |
| `tests/` | Automated tests |
| `data/` | Dataset storage |
| `requirements.txt` | Required dependencies |
| `pyproject.toml` | Project and build configuration |

### Editable Installation

Command:

```bash
pip install -e .
```

Meaning:

- `pip install` = Package install karta hai.
- `-e` = Editable installation.
- `.` = Current directory ka project.

**Easy explanation:**

Editable installation mein development ke time source code edit karne par changes ko reflect karne ke liye baar-baar package reinstall karne ki zaroorat nahi padti.

### Why not use sys.path.append()?

```python
sys.path.append("..")
```

Aise path hacks se imports ko manually manage karna padta hai.

Proper Python package structure use karna cleaner aur more maintainable approach hai.

### Lecture 9 — Exam-Ready Answer

**Question: Why should we convert a notebook into a Python package?**

A notebook may contain hidden state, cells executed out of order and machine-specific paths. These issues reduce reproducibility. Converting notebook code into functions and modules improves reusability, maintainability and testing. A Python package also allows other developers to install and import the code easily.

### Lecture 9 Quick Recall

- Notebook = Experimentation.
- Hidden state = Kernel memory and execution history.
- Function = Reusable task.
- Function contract = Input, output, behaviour.
- Class = Data + Methods.
- Refactoring = Structure changes, behaviour same.
- `pip install -e .` = Editable installation.
- `src/` = Source code directory.

---

# LECTURE 10 — CONFIGURATION FILES AND TESTING

Lecture 10 ka central idea:

**Settings ko code se separate rakho aur tests se verify karo ki code correctly work kar raha hai.**

## 1. Configuration File

**Definition:** A configuration file stores changeable settings separately from source code.

Easy example:

Tum Random Forest ko train kar rahe ho. Kabhi 50 trees use karne hain, kabhi 150.

Agar har baar Python code edit karna pade, toh unnecessary changes honge.

Instead, settings ek separate file mein rakho.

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

### YAML kya hai?

YAML is a human-readable data serialization format commonly used for configuration files.

Easy: YAML ek simple format hai jisme hum settings ko readable way mein store kar sakte hain.

### YAML Rules

1. Indentation hierarchy define karti hai.
2. Usually two spaces use karte hain.
3. Tabs avoid karo.
4. `#` comments ke liye use hota hai.
5. Key-value format use hota hai.

Example:

```yaml
model:
  n_estimators: 150
  max_depth: 8
```

Yahan `n_estimators` aur `max_depth`, `model` ke andar hain.

### YAML Load Karna

```python
import yaml

with open("params.yaml") as file:
    params = yaml.safe_load(file)
```

Values access:

```python
test_size = params["data"]["test_size"]
depth = params["model"]["max_depth"]
```

### What is yaml.safe_load()?

It safely parses YAML data and converts it into Python objects such as dictionaries and lists.

**Remember:** `safe_load()` = YAML file ko safely Python data mein convert karna.

### Config File Mein Kya Store Karte Hain?

- Dataset path.
- Test size.
- Random state.
- Model hyperparameters.
- Quality thresholds.

### Kya Store Nahi Karna?

- Passwords.
- API keys.
- Database credentials.
- Sensitive secrets.

Secrets ko environment variables ya secret managers mein rakhna chahiye.

### Why Configuration Files?

Without configuration files, settings source code mein hardcoded hoti hain. Har experiment ke liye code modify karna pad sakta hai.

Configuration files allow us to change settings without modifying source code.

**Exam answer:**

Configuration files separate frequently changing settings from source code. They improve flexibility, maintainability and reproducibility because parameters can be modified without editing the main program.

---

## 2. Testing with pytest

**Definition:** Software testing is the process of checking whether a program behaves as expected.

Python mein `pytest` commonly used testing framework hai.

### pytest Naming Rules

- Test file name: `test_*.py`
- Test function name: `test_*`
- `assert` expected result check karne ke liye.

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

| Print | Assert |
|---|---|
| Displays output | Checks expected condition |
| Does not automatically fail when result is wrong | Test fails if condition is false |
| Mainly for displaying/debugging | Used for testing |

Example:

```python
print(2 + 3)
```

Ye sirf 5 display karega.

```python
assert 2 + 3 == 5
```

Ye verify karega ki result actually 5 hai.

**Remember:** Print is not a replacement for testing.

---

## 3. Parametrized Testing

**Definition:** Parametrized testing allows a single test function to run with multiple sets of input values.

### Easy Explanation

Suppose addition function ko 3 different inputs ke saath test karna hai.

Har input ke liye separate function banane ke bajaye ek hi function ko multiple inputs de sakte hain.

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

### Benefits

1. Multiple test cases.
2. Less duplicate code.
3. Better test coverage.
4. Easier maintenance.

**Remember:** One test function, multiple input combinations.

---

## 4. Exception Testing

Kabhi function se expected hota hai ki invalid input par error raise ho.

Example:

```python
import pytest

def test_invalid_input():
    with pytest.raises(ValueError):
        validate_distance(-5)
```

### What is pytest.raises()?

It checks whether the expected exception occurs during execution.

Easy example:

Agar distance negative hai, toh validation function `ValueError` raise kar sakta hai.

Test check karega ki error actually raise hua ya nahi.

**Important:** `pytest.raises()` tabhi use karo jab function se woh exception expected ho.

---

## 5. Testing ML Models

Normal software testing mein exact output check karna common hai.

Lekin ML model mein exact prediction hardcode karna hamesha reliable nahi hota.

Kyun?

Model version, training data aur library changes ki wajah se exact prediction change ho sakti hai.

Isliye ML testing mein stable properties test karna better hai.

### What should we test?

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

Here `5.0` is only an illustrative threshold. Actual threshold project requirement par depend karega.

### ML Testing Best Practices

- Test on held-out test data.
- Avoid training data for final quality checks.
- Keep tests fast.
- Avoid expensive full model training inside every test.
- Prefer stable properties over exact predictions.

### Why not test only on training data?

Training data wohi data hai jisse model ne already learn kiya hai.

Us par achha perform karna enough proof nahi hai.

Held-out test data par evaluation model ki unseen data performance check karta hai.

### Lecture 10 — Exam-Ready Answer

**Question: Why are configuration files and automated tests important in ML projects?**

Configuration files separate frequently changing settings from source code, making experiments easier to reproduce and modify. Automated tests verify expected behaviour and detect errors early. In ML projects, tests should validate input data, output shape, prediction ranges and model quality thresholds.

### Lecture 10 Quick Recall

- YAML = Configuration format.
- Indentation = Hierarchy.
- `safe_load()` = Safe YAML parsing.
- pytest = Testing framework.
- `assert` = Expected result check.
- Parametrize = Multiple test inputs.
- `pytest.raises()` = Exception testing.
- ML testing = Shape, range, validity and quality.

---

# LECTURE 11 — MLFLOW: EXPERIMENT TRACKING

Ye lecture important hai. Isko dhang se samjho.

## 1. Why do we need Experiment Tracking?

Suppose tumne 3 Random Forest models train kiye:

- Model 1: 50 trees.
- Model 2: 150 trees.
- Model 3: 300 trees.

Ab kuch questions hain:

- Kaunsa model best tha?
- Kaunse parameters use kiye the?
- Kis model ki MAE kitni thi?
- Kaunsa dataset use hua tha?
- Kaunsi model file kis experiment ki hai?

Agar tumne sirf model files save ki hain, toh in questions ka answer find karna difficult ho sakta hai.

**Solution = Experiment Tracking.**

### Definition

Experiment tracking is the process of recording parameters, metrics, artifacts and trained models for every machine learning training run.

Easy: Har experiment ka scorecard maintain karna.

---

## 2. Run vs Experiment

| Run | Experiment |
|---|---|
| One training attempt | Collection of related runs |
| Stores details of one attempt | Organises multiple attempts |
| Example: RF with 50 trees | Example: Delivery-time prediction experiments |

Easy analogy:

- Run = Ek match ka scorecard.
- Experiment = Puri tournament ki scorebook.

---

## 3. Four Things Stored in MLflow

Remember: **P-M-A-M**

| Component | Meaning | Example |
|---|---|---|
| Parameters | Input settings | `max_depth=8` |
| Metrics | Performance scores | `MAE=2.4` |
| Artifacts | Supporting files | Plots, YAML, reports |
| Model | Trained ML model | Random Forest model |

Easy way:

- Parameters = Humne kya set kiya?
- Metrics = Model ne kaisa perform kiya?
- Artifacts = Supporting files kya hain?
- Model = Trained model itself.

### Important MLflow Functions

| Function | Purpose |
|---|---|
| `mlflow.log_param()` | Stores parameters |
| `mlflow.log_metric()` | Stores performance metrics |
| `mlflow.log_artifact()` | Stores supporting files |
| `mlflow.sklearn.log_model()` | Stores trained model |

### Most Important Confusion

MAE is a metric, not a parameter.

Wrong:

```python
mlflow.log_param("mae", 2.4)
```

Correct:

```python
mlflow.log_metric("mae", 2.4)
```

Why? MAE model ka performance score hai, training setting nahi.

---

## 4. MLflow Code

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

### Code ka Simple Flow

1. `set_tracking_uri()` — MLflow tracking data ki location set karta hai.
2. `set_experiment()` — Experiment select ya create karta hai.
3. `start_run()` — New training run start karta hai.
4. `log_param()` — Settings store karta hai.
5. `model.fit()` — Model train hota hai.
6. `log_metric()` — Performance score store hota hai.
7. `log_model()` — Trained model store hota hai.
8. `log_artifact()` — Supporting file store hoti hai.

`with` block complete hone par run automatically close ho jata hai.

---

## 5. MLflow Run Comparison

Lecture example:

| Run | Parameters | MAE |
|---|---|---:|
| rf-n50-d4 | 50 trees, depth 4 | 3.529 |
| rf-n150-d8 | 150 trees, depth 8 | 2.427 |
| rf-n300-d12 | 300 trees, depth 12 | 2.379 |

### Which model is best?

Lower MAE = Better.

So, lowest MAE is 2.379, which belongs to `rf-n300-d12`.

But wait!

150 trees model ki MAE 2.427 hai, aur 300 trees model ki MAE 2.379 hai.

Difference:

`2.427 - 2.379 = 0.048`

Matlab 300 trees model ka improvement sirf 0.048 minute hai.

Lekin uski complexity zyada hai.

Isliye model choose karte time sirf MAE nahi, balki ye bhi dekhna chahiye:

- Model complexity.
- Prediction speed.
- Resource consumption.
- Quality requirements.
- Team approval.
- Improvement meaningful hai ya nahi.

**Important:** Lowest MAE wala model automatically best production choice ho, zaroori nahi.

### Fair Model Comparison

All experiments should use:

- Same dataset.
- Same train-test split.
- Same evaluation metric.

Agar har model ko different test data par evaluate karoge, toh comparison fair nahi hoga.

Agar ek experiment mein two parameters simultaneously change kar diye, toh improvement kis parameter ki wajah se aaya, confidently identify karna difficult hoga.

---

## 6. MLflow UI

MLflow UI ek visual dashboard hai jahan experiments ko inspect aur compare kar sakte hain.

It provides:

- Run comparison.
- Parameter comparison.
- Metric comparison.
- Artifact inspection.
- Model details.
- Parallel coordinates visualization.

**Important:** MLflow UI mein one row generally represents one run.

---

## 7. Tracking URI vs Backend Store URI

Ye dono confusing lagte hain, simple way mein samjho.

### Tracking URI

Training code ko batata hai ki MLflow tracking data kahan store/access karna hai.

Example:

```python
mlflow.set_tracking_uri("sqlite:///mlflow.db")
```

### Backend Store URI

MLflow server ko batata hai ki tracking information kis database/location mein read aur write karni hai.

Example:

```bash
mlflow server --backend-store-uri sqlite:///mlflow.db --port 5000
```

### Dono ka relation

Training code aur MLflow server ko same tracking database use karna chahiye.

Agar dono different databases point kar rahe hain, toh UI mein empty ya different runs dikh sakte hain.

### Important Ports

| Port | Purpose |
|---|---|
| 5000 | MLflow tracking UI/server |
| 5001 | MLflow model serving |
| 8000 | FastAPI application |

### Localhost vs 0.0.0.0

| 127.0.0.1 | 0.0.0.0 |
|---|---|
| Loopback address | Listen on all network interfaces |
| Accessible through same machine | Other machines may access through host IP |
| Local testing | Network-accessible server binding |

Important: `0.0.0.0` par bind karne se server network interfaces par listen karta hai. Actual external access ke liye firewall aur network permissions bhi required hain.

### Lecture 11 — Exam-Ready Answer

**Question: Why do we use MLflow?**

MLflow provides systematic experiment tracking by recording parameters, metrics, artifacts and trained models for every run. It improves reproducibility, enables comparison between experiments and helps identify the model configuration responsible for a particular result.

### Lecture 11 Quick Recall

- Run = One training attempt.
- Experiment = Collection of runs.
- Parameters = Settings.
- Metrics = Performance scores.
- Artifacts = Supporting files.
- Model = Trained object.
- `log_param()` = Settings.
- `log_metric()` = Scores.
- `log_artifact()` = Files.
- Tracking URI = Tracking data location.
- 5000 = Tracking server.

---

# LECTURE 12 — MODEL REGISTRY: WHICH MODEL SHOULD SHIP?

Lecture 11 mein humne experiments ka record maintain kiya.

Ab question hai: **Jo model best perform kar raha hai, usko officially identify kaise karenge?**

Solution = Model Registry.

## 1. What is Model Registry?

**Definition:** A Model Registry is a central system used to manage registered machine learning models, their versions and their lifecycle.

Easy explanation:

MLflow Tracking experiments ka record rakhta hai.

Model Registry trained models ko official name aur version provide karti hai, jisse unhe organise aur identify karna easy hota hai.

### Simple Analogy

- Run = Scorecard.
- Registered Model = Official team/player name.
- Version = Numbered release.
- Alias = Movable label.

### Important Terms

| Term | Meaning |
|---|---|
| Run | One training attempt |
| Registered Model | Common official model name |
| Version | Specific numbered model release |
| Alias | Movable reference to a model version |

Example:

Registered Model:

`delivery-time-model`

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

### Is code ka meaning

- `runs:/` = Source model ek MLflow run mein stored hai.
- `run_id` = Specific training run ki identity.
- `model` = Logged model artifact ka path.
- `delivery-time-model` = Registered model ka official name.

First registration generally Version 1 create karti hai.

Same registered model name ke under next registration Version 2, phir Version 3 create kar sakti hai.

**Important:** Version number registry mein model release ki identity hai. Actual model artifact apni storage location/run se linked rehta hai.

---

## 3. Registry is NOT Backup

Ye important conceptual question ho sakta hai.

Registry model ko organise aur identify karti hai.

Lekin registry actual model artifact storage ya backup ka replacement nahi hai.

Agar source run/artifact delete ho gaya ya unavailable ho gaya, toh registered model load karna fail ho sakta hai.

**Remember:**

Registry = Model identity + Version management.

Registry ≠ Model backup.

---

## 4. Choosing the Best Model

Lecture results:

| Run | MAE |
|---|---:|
| rf-n50-d4 | 3.529 |
| rf-n150-d8 | 2.426 |
| rf-n300-d12 | 2.377 |

Lowest MAE `rf-n300-d12` ki hai.

Lekin model select karne ke liye ye bhi consider karte hain:

1. Quality gate pass hua ya nahi.
2. Model complexity.
3. Prediction speed.
4. Resource consumption.
5. Team approval.
6. Improvement meaningful hai ya nahi.

**Exam point:** Model selection should consider both predictive performance and operational requirements.

---

## 5. Champion and Challenger

Ye concept easy hai.

Suppose:

- Version 1 abhi production mein use ho raha hai.
- Version 2 ek new candidate hai, jise evaluate karna hai.

Then:

### Champion

Champion is the currently selected model for serving.

Easy: Jo model abhi officially selected hai.

### Challenger

Challenger is a candidate model that is being evaluated against the current champion.

Easy: Jo new model champion ko replace karne ke liye test ho raha hai.

| Champion | Challenger |
|---|---|
| Currently selected model | Candidate model |
| Used for serving | Under evaluation |
| Approved choice | Possible replacement |

---

## 6. Staging/Production vs Aliases

Older MLflow workflows used stages:

- Staging.
- Production.
- Archived.

Modern MLflow workflows use aliases and tags instead of the old stage-based approach.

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

Meaning: Version 2 ko `champion` alias assign kar diya.

### Load Champion Model

```python
model = mlflow.pyfunc.load_model(
    "models:/delivery-time-model@champion"
)
```

Ab model use kar sakte hain:

```python
model.predict(order)
```

---

## 7. Why are Aliases Important?

Ye lecture ka most important concept hai.

Suppose serving code directly Version 2 load kar raha hai:

```text
models:/delivery-time-model/2
```

Ab Version 3 approve ho gaya.

Agar code fixed Version 2 use karta hai, toh Version 3 use karne ke liye application code change karna padega.

Instead, use:

```text
models:/delivery-time-model@champion
```

Ab hum sirf alias ko Version 3 par move kar denge.

Serving code same rahega.

### Easy Analogy

Socho tumne kisi contact ka number save kiya hai.

Agar actual number change ho gaya, toh har jagah number update karna padega.

Lekin agar tum ek stable contact name use kar rahe ho, toh sirf us contact ke number ko update karna enough hai.

Similarly:

**Alias = Movable pointer to a model version.**

### Promotion Requirements

New model ko champion banane se pehle:

1. Same test dataset par evaluation.
2. Quality gate pass.
3. Improvement meaningful.
4. Team review and approval.
5. Operational requirements satisfy.

---

## 8. Registration vs Deployment

Very important difference.

### Registration

Registration means adding a model to the Model Registry with an official name and version.

### Deployment

Deployment means making the model available to applications through a running service.

| Registration | Deployment |
|---|---|
| Adds model to registry | Makes model accessible to users/apps |
| Gives name and version | Provides a running service/endpoint |
| Model management step | Production availability step |

**Important:** Registration does NOT automatically deploy the model.

### Lecture 12 — Exam-Ready Answer

**Question: Why are model aliases useful?**

Model aliases provide a stable reference to a registered model version. A serving application can load a model using an alias such as `@champion`. When a new model version is approved, the alias can be moved to that version without changing application code.

### Lecture 12 Quick Recall

- Registry = Model catalogue.
- Version = Numbered model release.
- Alias = Movable pointer.
- Champion = Current selected model.
- Challenger = Candidate model.
- Registration ≠ Deployment.
- Registry ≠ Backup.

---

# LECTURE 13 — MODEL SERVING: GIVING THE MODEL AN ADDRESS

## 1. Why Does a Model Need an HTTP Address?

Suppose humne Python mein ML model train kiya.

Ab ek Android application Kotlin mein bani hai aur website JavaScript mein.

Kya ye applications directly Python model file import kar sakti hain?

Normally, nahi.

Solution: Model ko HTTP endpoint ke through expose kar do.

### Model Serving Definition

Model serving is the process of exposing a trained machine learning model through an endpoint so that applications can send input data and receive predictions over a network.

### Easy Flow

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

Client input bhejta hai → Server model ko input deta hai → Model prediction karta hai → Server result return karta hai.

**Main benefit:** Different programming languages wali applications bhi same model use kar sakti hain.

---

## 2. REST and Statelessness

### What is REST?

REST stands for Representational State Transfer.

REST is an architectural style for designing network APIs using resources, URLs and standard HTTP methods.

Easy: REST API ek standard way provide karti hai jisse different applications network ke through communicate kar sakti hain.

### What is Statelessness?

**Definition:** Statelessness means every request contains all the information required to process it, and the server does not need to remember previous requests.

### Easy Example

Suppose ek user delivery prediction request bhejta hai.

Request mein saari required information present hai:

- Distance.
- Preparation time.
- Traffic.
- Rain.

Server ko previous request yaad rakhne ki zaroorat nahi.

Har request independently process ho sakti hai.

### Benefits of Statelessness

1. Easier horizontal scaling.
2. Any available server can process a request.
3. Server restart does not require previous request state.
4. Requests can be handled independently.

### Stateful Server ki Problem

Agar Server A ko previous order yaad hai, aur next request Server B ko mil gayi, toh Server B ke paas previous information nahi ho sakti.

Server restart hone par stored state bhi lose ho sakti hai.

**Remember:** Stateless = Every request carries its own required information.

---

## 3. JSON Request Format

JSON stands for JavaScript Object Notation.

It is a lightweight data format commonly used for communication between clients and servers.

MLflow native serving mein `dataframe_split` format use kiya gaya hai.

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

### Isko samjho

- `columns` = Feature names.
- `data` = Feature values.
- One row = One input example/order.

Example row:

`[4.2, 15, 2, 1]`

Means:

- Distance = 4.2 km.
- Preparation = 15 minutes.
- Traffic = 2.
- Rain = 1.

**Important:** Valid JSON strings must use double quotes. Python-style single-quoted dictionaries are not valid JSON.

---

## 4. HTTP Methods — GET vs POST

| GET | POST |
|---|---|
| Used to retrieve information | Used to submit data |
| Read-oriented | Used for processing/submission |
| Commonly used for health checks | Commonly used for predictions |
| Usually no request body dependency | Data sent in request body |

### Easy Example

GET `/ping` = Server alive hai ya nahi check karo.

POST `/invocations` = Prediction ke liye input data bhejo.

**Why POST for prediction?**

Because client sends input features in the request body and asks the server to process them.

**Why GET for health check?**

Because it simply retrieves service status.

### Content-Type Header

```text
Content-Type: application/json
```

Meaning: Request body JSON format mein hai.

---

## 5. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK — Request successful |
| 400 | Bad Request |
| 404 | Endpoint not found |
| 500 | Internal Server Error |

Easy memory:

- 200 = Success.
- 400 = Request galat.
- 404 = Endpoint nahi mila.
- 500 = Server ke andar unexpected error.

---

## 6. MLflow Native Model Serving

Ab model ko actual HTTP endpoint provide karte hain.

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

### Command ka meaning

| Part | Meaning |
|---|---|
| `mlflow models serve` | Model serving start karta hai |
| `-m` | Model URI |
| `models:/...@champion` | Champion model load karta hai |
| `--port 5001` | Server port |
| `--env-manager local` | Current environment use karta hai |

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

Explanation:

- `curl` = HTTP request bhejne ka command-line tool.
- `-X POST` = POST method use karo.
- URL = Model serving endpoint.
- `-H` = Request header.
- `-d @order.json` = File se request body bhejo.

---

## 7. Localhost vs 0.0.0.0

### 127.0.0.1

- Loopback address.
- Same machine se accessible.
- Local testing ke liye useful.

### 0.0.0.0

- Server ko all network interfaces par listen karne ke liye bind karta hai.
- Other machines host machine ke network IP se access kar sakti hain.
- Firewall aur network permissions allow honi chahiye.

**Remember:**

127.0.0.1 = Local machine.

0.0.0.0 = Listen on all interfaces.

### Lecture 13 — Exam-Ready Answer

**Question: Why is HTTP serving required for ML models?**

HTTP serving exposes a trained ML model through a network endpoint. Applications written in different programming languages can send JSON requests and receive predictions without importing the Python model directly. Stateless communication also makes the service easier to scale and maintain.

### Lecture 13 Quick Recall

- Model Serving = Exposing model through endpoint.
- REST = API architectural style.
- Stateless = Every request is independent.
- JSON = Communication format.
- GET = Retrieve/check.
- POST = Submit/process.
- `/ping` = Health.
- `/invocations` = Prediction.
- 127.0.0.1 = Local machine.
- 0.0.0.0 = All interfaces.
- 5001 = MLflow model serving.

---

# LECTURE 14 — FASTAPI: BUILDING A PROPER ML API

Lecture 13 mein humne MLflow native serving use ki.

Lekin production applications mein kabhi-kabhi humein additional features chahiye:

- Custom validation.
- Custom response format.
- API documentation.
- Application-specific endpoints.

Solution = FastAPI.

## 1. What is an API?

API stands for Application Programming Interface.

**Definition:** An API is an interface that allows two software systems to communicate through predefined endpoints, request formats and response formats.

Easy example:

Mobile application `/predict` endpoint ko input bhejti hai aur server prediction return karta hai.

### FastAPI Endpoints

- GET `/health` → Service health check.
- POST `/predict` → Input accept karke prediction return.

---

## 2. Flask vs FastAPI

| Flask | FastAPI |
|---|---|
| Older lightweight framework | Modern API-focused framework |
| Manual validation often needed | Pydantic validation |
| Documentation usually configured separately | Automatic interactive documentation |
| Traditional synchronous style | Supports synchronous and asynchronous code |

### Why FastAPI?

1. Type hints and Pydantic provide request validation.
2. Automatic API documentation at `/docs`.
3. Suitable for building modern APIs.

**Exam point:** FastAPI simplifies API development through validation and automatic documentation.

---

## 3. Pydantic Schema and Validation

Ye concept important hai.

### What is Pydantic?

Pydantic is a Python library used to define data schemas and validate data using Python type annotations.

Easy example:

Suppose prediction ke liye distance, preparation time, traffic aur rain chahiye.

Lekin user ne distance `-5` bhej diya.

Negative distance valid nahi hai.

Pydantic schema rules define karta hai aur invalid input ko reject karne mein help karta hai.

### Example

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
| `gt` | Greater than (>) |
| `ge` | Greater than or equal (>=) |
| `lt` | Less than (<) |
| `le` | Less than or equal (<=) |
| `...` | Required field |

Examples:

- `gt=0` → Distance 0 se greater honi chahiye.
- `le=50` → Distance maximum 50 ho sakti hai.
- `ge=1, le=3` → Traffic level 1 se 3 ke beech hona chahiye.
- `...` → Field required hai.

### Runtime Validation

Jab client invalid input bhejta hai, FastAPI endpoint function ko call karne se pehle request validate karta hai.

Invalid input ML model tak pahunchne se pehle reject ho sakta hai.

**Benefit:** Invalid inputs se nonsensical predictions generate hone ka risk kam hota hai.

---

## 4. Response Model

Request model batata hai ki client se kya input expected hai.

Response model batata hai ki API client ko kya output degi.

Example:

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

Ye illustrative response hai.

### Benefits

1. Predictable response structure.
2. Client ko pata hota hai kaunse fields milenge.
3. Model version communicate kiya ja sakta hai.

**Remember:**

Request schema = Client se kya lena hai.

Response schema = Client ko kya dena hai.

---

## 5. FastAPI Application — Complete Code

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

| Code | Meaning |
|---|---|
| `app = FastAPI()` | Creates FastAPI application |
| `@app.get("/health")` | Creates GET endpoint |
| `@app.post("/predict")` | Creates POST endpoint |
| `order: Order` | Validates request using Order schema |
| `response_model=Prediction` | Defines expected response structure |
| `_model.predict(row)` | Generates prediction |
| `float()` | Converts NumPy value to Python float |
| `round(minutes, 1)` | Rounds prediction to one decimal |
| `model_version` | Identifies model version |

### Why use float()?

ML libraries can return NumPy numerical values.

Normal Python `float` JSON serialization ke liye suitable hota hai.

Isliye:

```python
minutes = float(_model.predict(row)[0])
```

---

## 6. Why Load Model Once at Startup?

Two approaches samjho.

### Wrong Approach

Har `/predict` request par model load karna.

Problems:

1. Repeated disk operations.
2. Increased latency.
3. Extra resource usage.
4. Poor performance under high traffic.

### Correct Approach

Application start hone par model ek baar load karo aur har request mein same loaded model reuse karo.

**Easy analogy:**

Har customer ke aane par restaurant ka kitchen dobara build nahi karte. Kitchen ek baar ready hota hai aur multiple orders handle karta hai.

**Exam answer:**

The model should be loaded once at application startup and reused for incoming requests. This avoids repeated disk operations, reduces latency and improves application performance.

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

`model_loaded` should reflect actual model state, not be blindly hardcoded.

**Remember:**

Health endpoint checks service status.

Prediction endpoint performs actual model prediction.

---

## 8. Running FastAPI

Command:

```bash
python -m uvicorn app:app --host 0.0.0.0 --port 8000
```

### Command Explanation

- `uvicorn` = ASGI server.
- First `app` = Python file name `app.py`.
- Second `app` = FastAPI application object.
- `0.0.0.0` = Listen on all network interfaces.
- `8000` = Port number.

### What is Uvicorn?

Uvicorn is an ASGI server used to run FastAPI applications.

Easy: FastAPI application likhte hain, Uvicorn us application ko server ke through run karta hai.

---

## 9. Automatic API Documentation

FastAPI automatically interactive API documentation generate karta hai.

URL:

```text
http://127.0.0.1:8000/docs
```

Documentation is generated using:

- Route decorators.
- Type hints.
- Pydantic schemas.

### Benefits

1. Developers can inspect available endpoints.
2. Request and response structures are visible.
3. APIs can be tested interactively.
4. Documentation remains linked to code schemas, reducing mismatch.

**Remember:** `/docs` = Interactive API documentation.

---

## 10. 422 Unprocessable Entity

FastAPI commonly returns 422 when the request can be parsed, but its data violates schema validation rules.

### Examples

- `distance_km = -5`, while `gt=0`.
- `traffic_level = 9`, while allowed range is 1–3.
- Required field is missing.

Meaning:

Request ka format parse ho gaya, lekin data validation rules satisfy nahi kar raha.

**Important:** 422 ka matlab server crash hona zaroori nahi. Ye expected validation response ho sakta hai.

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

### Lecture 14 — Exam-Ready Answer

**Question: Why is FastAPI suitable for ML APIs?**

FastAPI is suitable for ML APIs because it supports type-hint-based request validation through Pydantic and automatically generates interactive API documentation. A POST `/predict` endpoint accepts validated input and returns a structured prediction, while a GET `/health` endpoint checks service availability.

### Lecture 14 Quick Recall

- FastAPI = API framework.
- Pydantic = Request schema and validation.
- `/health` = GET.
- `/predict` = POST.
- `/docs` = Automatic documentation.
- 422 = Validation error.
- Model = Load once at startup.
- `float()` = NumPy scalar to Python float.
- Uvicorn = ASGI server.
- 8000 = FastAPI port.

---

# MOST IMPORTANT DIFFERENCES — MODULE 2

## 1. Notebook vs Python Package

| Notebook | Python Package |
|---|---|
| Experimentation | Reusable code |
| Cells | Functions/modules |
| Hidden state possible | Clear execution flow |
| Difficult testing | Easier testing |

## 2. Function vs Class

| Function | Class |
|---|---|
| Performs a specific task | Combines data and methods |
| Input → Output | Maintains object state |
| Simple reusable operation | Useful when state persists |

## 3. Configuration vs Source Code

| Configuration | Source Code |
|---|---|
| Stores changeable settings | Contains program logic |
| Example: YAML | Example: Python |
| Can change settings without editing logic | Defines how the program works |

## 4. Print vs Assert

| Print | Assert |
|---|---|
| Displays output | Checks expected condition |
| Used for display/debugging | Used for testing |
| Does not automatically fail on wrong output | Fails when condition is false |

## 5. log_param vs log_metric vs log_artifact

| Function | Stores |
|---|---|
| `log_param()` | Hyperparameters/settings |
| `log_metric()` | Performance scores |
| `log_artifact()` | Supporting files |
| `log_model()` | Trained model |

## 6. Run vs Experiment vs Registry

| Term | Meaning |
|---|---|
| Run | One training attempt |
| Experiment | Collection of related runs |
| Registry | Catalogue of registered models |

## 7. Version vs Alias

| Version | Alias |
|---|---|
| Numbered model release | Movable pointer |
| Identifies a specific version | Points to a selected version |
| Example: Version 2 | Example: `@champion` |

## 8. Champion vs Challenger

| Champion | Challenger |
|---|---|
| Currently selected model | Candidate model |
| Used for serving | Under evaluation |
| Approved choice | Possible replacement |

## 9. Registration vs Deployment

| Registration | Deployment |
|---|---|
| Adds model to registry | Makes model available through service |
| Assigns name/version | Provides running endpoint |
| Model management | Production availability |

## 10. MLflow Native Serving vs FastAPI

| MLflow Native Serving | FastAPI |
|---|---|
| Serves logged ML model | Builds custom API |
| Common prediction endpoint: `/invocations` | Custom endpoint: `/predict` |
| Quick model serving | Custom validation and response |
| MLflow-managed serving | Pydantic and automatic docs |

**Easy explanation:**

MLflow native serving = Model ko quickly API ke through serve karna.

FastAPI = Apni requirements ke according proper API banana.

## 11. GET vs POST

| GET | POST |
|---|---|
| Retrieve/check information | Submit/process data |
| Health check | Prediction |
| Example: `/health` | Example: `/predict` |

## 12. 400 vs 422 vs 500

| Code | Meaning |
|---|---|
| 400 | Bad request |
| 422 | Validation failed |
| 500 | Internal server error |

---

# IMPORTANT COMMAND BANK

## Lecture 9 — Editable Installation

```bash
pip install -e .
```

## Lecture 10 — Load YAML

```python
import yaml

with open("params.yaml") as file:
    params = yaml.safe_load(file)
```

## Lecture 10 — Run Tests

```bash
python -m pytest -q
```

## Lecture 11 — MLflow Tracking

```python
mlflow.set_tracking_uri("sqlite:///mlflow.db")

mlflow.set_experiment("delivery-time-prediction")

with mlflow.start_run():
    mlflow.log_param("max_depth", 8)
    mlflow.log_metric("mae", 2.4)
    mlflow.sklearn.log_model(model, name="model")
    mlflow.log_artifact("params.yaml")
```

## Lecture 11 — Start Tracking Server

```bash
mlflow server --backend-store-uri sqlite:///mlflow.db --port 5000
```

## Lecture 12 — Register Model

```python
mlflow.register_model(
    f"runs:/{run_id}/model",
    "delivery-time-model"
)
```

## Lecture 12 — Set Champion Alias

```python
client.set_registered_model_alias(
    "delivery-time-model",
    "champion",
    version=2
)
```

## Lecture 12 — Load Champion

```python
model = mlflow.pyfunc.load_model(
    "models:/delivery-time-model@champion"
)
```

## Lecture 13 — Serve Champion

```bash
mlflow models serve \
  -m "models:/delivery-time-model@champion" \
  --port 5001 --env-manager local
```

## Lecture 13 — Send Prediction Request

```bash
curl -X POST http://127.0.0.1:5001/invocations \
  -H "Content-Type: application/json" \
  -d @order.json
```

## Lecture 14 — Run FastAPI

```bash
python -m uvicorn app:app --host 0.0.0.0 --port 8000
```

---

# HOW TO WRITE ANSWERS IN THE EXAM

## For 2 Marks

- Write direct definition.
- Add 1–2 important points.
- Give one example if possible.

Example: What is a Model Registry?

A Model Registry is a central system used to manage registered ML models and their versions. It provides model identification and version management.

## For 6 Marks

- Definition and purpose.
- Explanation in 3–4 points.
- Working/steps.
- Small diagram, code or comparison table.
- Benefits and important point.

## For 8 Marks

- Explain the problem.
- Give definition.
- Draw architecture/flow diagram.
- Explain components.
- Write working steps.
- Add relevant code/commands.
- Mention benefits and limitations.
- Finish with a conclusion.

---

# MOST IMPORTANT CONCEPTUAL TRAPS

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
16. Registration does not automatically mean deployment.
17. Registry is not a backup.
18. Load the model once at startup, not for every request.
19. 422 is a validation response, not necessarily a server crash.
20. `127.0.0.1` is local; `0.0.0.0` binds to all interfaces.

---

# FINAL MODULE 2 MEMORY STORY

| Lecture | One-line Recall |
|---|---|
| L9 | Notebook code ko reusable Python package banao |
| L10 | Settings separate rakho aur automated testing karo |
| L11 | Har experiment ka record MLflow mein rakho |
| L12 | Best model ko registry mein version aur alias do |
| L13 | Model ko HTTP endpoint ke through accessible banao |
| L14 | FastAPI se validated aur documented API banao |

## MODULE 2 IN ONE LINE

We convert experimental ML code into a tested, tracked, versioned and accessible production service.

**Final flow:**

```text
NOTEBOOK
   |
   v
PYTHON PACKAGE
   |
   v
CONFIG + TESTS
   |
   v
MLFLOW TRACKING
   |
   v
MODEL REGISTRY
   |
   v
MODEL SERVING
   |
   v
FASTAPI
   |
   v
CLIENT APPLICATIONS
```

**MODULE 2 COMPLETE — LECTURES 9–14.**
