# SCSE3040 — MLOps
# MODULE 4 — COMPLETE EASY HINGLISH REVISION
### Lectures 24–29 | Exam-Oriented Notes

---

# LECTURE 24 — CI/CD FOR MACHINE LEARNING

## 1. CI/CD ki zarurat kyun hai?

Imagine karo tum aur tumhare friends ek ML application bana rahe ho. Sab apna code change karke GitHub par push karte hain.

Kabhi kisi ka change application break kar deta hai. Agar har baar manually testing karoge toh:
- Testing miss ho sakti hai.
- Broken code production mein ja sakta hai.
- Deployment slow ho sakta hai.
- Har developer alag tareeke se test karega.

**CI/CD testing aur delivery ko automate karta hai**, taaki code automatically check hone ke baad hi aage jaaye.

## 2. CI vs CD

### Continuous Integration (CI)

**Meaning:** Jab developer shared repository mein code push karta hai, toh code automatically build aur test hota hai.

Simple: Har code change automatically check hota hai.

### Continuous Delivery

Code test hone ke baad automatically release ke liye ready ho jaata hai, lekin production mein bhejne ke liye human approval lag sakta hai.

### Continuous Deployment

Code test pass karta hai toh automatically production mein deploy ho jaata hai. Final human approval ki zarurat nahi hoti.

**Yaad rakho:**
- CI = Code check karna.
- Continuous Delivery = Release ke liye ready karna.
- Continuous Deployment = Automatically production mein release karna.

## 3. CI/CD Pipeline

Pipeline matlab automated steps ka sequence.

```text
Developer pushes code
        |
        v
       TEST
        |
    Pass / Fail
      /     \
    Pass    Fail
     |       |
     v       v
   BUILD    STOP
     |
     v
   DEPLOY
     |
     v
 SMOKE TEST
```

- **Test:** Code, data schema aur model behaviour check.
- **Build:** Application ko package karna, commonly Docker image banana.
- **Deploy:** Application ko target environment mein run karna.
- **Smoke Test:** Deployment ke baad quick check ki application respond kar rahi hai ya nahi.

Agar koi stage fail ho jaaye toh next stages stop honi chahiye.

## 4. Runner

**Runner** woh machine/environment hai jahan CI/CD jobs execute hoti hain.

Flow:
1. Runner start hota hai.
2. Repository ka code download/checkout karta hai.
3. Dependencies install karta hai.
4. Tests aur build commands run karta hai.
5. Job complete hoti hai.

**Analogy:** Runner ek temporary exam room hai jahan code ko clean environment mein test kiya jaata hai.

Fresh runner ka benefit:
- Developer ke laptop par dependency nahi rehti.
- Purani files/packages ka interference kam hota hai.
- Testing repeatable hoti hai.

## 5. ML Project Mein Kya Test Karte Hain?

ML application mein sirf normal code testing enough nahi hoti.

### A. Code Tests
Check karte hain ki functions aur application logic correctly kaam kar rahe hain ya nahi.

Example: Average calculate karne wala function correct answer de raha hai ya nahi.

### B. Data/Schema Tests
Check karte hain ki incoming data expected format mein hai ya nahi.

Example: Model expects:
- `age` — numeric
- `income` — numeric
- `city` — text

Agar `age` missing hai ya `income` mein invalid text hai, toh test fail hona chahiye.

### C. Model Tests
Check karte hain:
- Input shape correct hai?
- Prediction valid range mein hai?
- Model quality minimum threshold se above hai?

**Important:** ML model ko generally ek exact prediction dene ke liye test nahi karte. Output shape, valid range aur quality threshold check karte hain.

## 6. Fail Fast

**Fail Fast:** Pehle cheap aur quick checks run karo, phir expensive operations.

Example:

```text
Data Schema Check
       ↓
Code Tests
       ↓
Model Tests
       ↓
Model Training
       ↓
Docker Build
       ↓
Deployment
```

Agar data schema hi wrong hai toh model training par time aur resources waste kyun karna?

## 7. ML Assets Kahan Store Hote Hain?

| Asset | Tool | Purpose |
|---|---|---|
| Code/configuration | Git | Code versions track karna |
| Dataset/data versions | DVC | Data versions track karna |
| Trained models | MLflow Model Registry | Model versions manage karna |

Large datasets aur model binaries ko unnecessarily Git mein commit nahi karna chahiye.

Model Registry mein `@champion` jaise alias se approved production model identify kar sakte hain.

## 8. Same Commit Test, Build Aur Deploy Hona Chahiye

Suppose:
- Commit A test hua.
- Uske baad code change karke Commit B bana.
- Pipeline ne B deploy kar diya bina B ko test kiye.

Ye dangerous hai.

Correct flow:

```text
Test Commit A
      ↓
Build Commit A
      ↓
Deploy Commit A
```

**Rule:** Jis exact code commit ko test kiya hai, usi ko build aur deploy karo.

### Versioned Docker Tags

Example:

```text
delivery-api:a1b2c3d
```

Unique tag use karne ke benefits:
- Exact build identify hota hai.
- Deployment trace kar sakte hain.
- Rollback easy hota hai.

Sirf `latest` use karne se exact version identify karna difficult ho sakta hai.

## 9. Smoke Test vs Rollback

**Smoke Test:** Deployment ke baad quick basic test.

Example:
- `/health` endpoint call karna.
- Sample request bhejkar valid response check karna.

**Rollback:** New deployment fail ho jaaye toh previous working version par wapas jaana.

Example:

```text
Current Version = v2
       ↓
Problem detected
       ↓
Rollback to v1
```

Versioned Docker images rollback easy banati hain.

### L24 Quick Revision

- CI = Automatic code testing.
- CD = Tested code ko release ke liye prepare/deploy karna.
- Runner = Job execute karne wali machine.
- Fail Fast = Cheap checks first.
- ML tests = Code + Data Schema + Model.
- Git = Code, DVC = Data, MLflow Registry = Models.
- Same commit test, build aur deploy hona chahiye.
- Smoke test = Deployment health check.
- Rollback = Previous working version par return.

---

# LECTURE 25 — GITHUB ACTIONS

## 1. GitHub Actions Kya Hai?

GitHub Actions GitHub ka built-in automation aur CI/CD platform hai.

Example: Jaise hi developer GitHub par code push karta hai, GitHub Actions automatically:
1. Code download karta hai.
2. Dependencies install karta hai.
3. Tests run karta hai.
4. Docker image build karta hai.
5. Tests pass hone par deploy kar sakta hai.

**Analogy:** GitHub Actions ek automatic assistant hai jo repository par hone wale events ko observe karke assigned tasks perform karta hai.

## 2. Workflow File Kahan Store Hoti Hai?

GitHub Actions ki YAML workflow file yahan hoti hai:

```text
.github/
   workflows/
      ci.yml
```

Important: Workflow file `.github/workflows/` ke andar honi chahiye.

## 3. Important Terminology

| Term | Meaning |
|---|---|
| Workflow | Complete automation process |
| Event/Trigger | Workflow start hone ka reason |
| Job | Steps ka group |
| Step | Ek individual command/action |
| Runner | Machine jahan job execute hoti hai |
| Action | Reusable automation unit |

Example: Restaurant analogy:
- Workflow = Complete restaurant process.
- Event = Customer order deta hai.
- Job = Kitchen ka assigned work.
- Step = Individual cooking instruction.
- Runner = Kitchen/workstation.
- Action = Ready-made helper/tool.

## 4. `uses:` vs `run:`

- `uses:` = Existing reusable GitHub Action call karta hai.
- `run:` = Shell command execute karta hai.

Example:

```yaml
steps:
  - uses: actions/checkout@v6
  - run: python -m pytest -q
```

- `actions/checkout` repository ka code checkout karta hai.
- `python -m pytest -q` tests execute karta hai.

## 5. Basic GitHub Actions Workflow

```yaml
name: delivery-ci

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
      - run: python -m pytest -q
```

Iska meaning:

| Code | Meaning |
|---|---|
| `name` | Workflow ka naam |
| `on: push` | Push event par workflow start |
| `jobs` | Jobs define karta hai |
| `test` | Job ka naam |
| `runs-on` | Runner environment |
| `steps` | Individual tasks |
| `uses` | Existing action use karna |
| `run` | Command execute karna |

**Important:** YAML mein indentation matter karti hai. Tabs ke bajaye spaces use karo.

## 6. `needs:` — Job Dependency

By default, independent jobs parallel run ho sakti hain.

`needs:` batata hai ki ek job ko doosri job successfully complete hone ke baad hi run karna hai.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing"

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying"
```

Flow:

```text
TEST → BUILD → DEPLOY
```

Agar test fail hua toh dependent build aur deploy jobs normally execute nahi hongi.

**Yaad rakho:** `needs: test` means current job depends on test job.

## 7. Practical ML CI/CD Workflow

### Test Job
- Code checkout.
- Python setup.
- Dependencies install.
- Code, schema aur model tests.

### Build Job
- Test pass hone ke baad run.
- Docker image build.
- Unique tag, jaise Git commit SHA.
- Image container registry mein push.

### Deploy Job
- Build successful hone ke baad run.
- Application deploy.
- Smoke test execute.

Example:

```bash
curl --fail http://localhost:8000/health
```

`curl --fail` HTTP error response par failure status return karne mein help karta hai.

## 8. Secrets

Secret = Sensitive information, jaise:
- Docker password/token.
- Cloud access key.
- Deployment credentials.

Passwords ko directly workflow YAML ya source code mein hardcode nahi karna chahiye.

GitHub mein store karo:

**Settings → Secrets and variables → Actions**

Access:

```yaml
${{ secrets.DOCKERHUB_TOKEN }}
```

**Analogy:** Password ko public notice board par likhne ke bajaye secure locker mein rakhna.

## 9. Agar Workflow Step Fail Ho Jaaye?

- Failed step red show hota hai.
- Dependent later steps/jobs execute nahi hote.
- Logs se failure location pata chalti hai.
- Developer issue fix karta hai.

Important: CI run fail hone ka matlab ye nahi ki already running live application automatically band ho gayi.

## 10. Other CI/CD Tools

| Tool | Important File / Purpose |
|---|---|
| GitHub Actions | `.github/workflows/` |
| GitLab CI/CD | `.gitlab-ci.yml` |
| Jenkins | `Jenkinsfile` |
| Argo CD | GitOps continuous delivery |

### Push-Based vs Pull-Based Deployment

**Push-Based:**
- CI/CD system deployment change ko target environment tak push karta hai.

**Pull-Based (Argo CD):**
- Argo CD Git repository ko watch karta hai.
- Git mein desired configuration aur actual Kubernetes cluster compare karta hai.
- Cluster ko Git ke desired state ke according maintain karta hai.

**Important:** Argo CD CI testing replace nahi karta. Testing/building ke liye CI tool still required hai.

### L25 Quick Revision

- GitHub Actions = GitHub automation/CI/CD platform.
- Workflow file = `.github/workflows/`.
- Event = Trigger.
- Job = Steps ka group.
- Runner = Job execute karne wali machine.
- `uses:` = Reusable action.
- `run:` = Shell command.
- `needs:` = Job dependency.
- Secrets = Secure credentials.
- Argo CD = Pull-based GitOps delivery tool.

---

# LECTURE 26 — AIRFLOW AND KAFKA

Is lecture mein do different concepts hain:

1. Airflow = Scheduled workflows manage karna.
2. Kafka = Events ko continuously process karna.

## PART A — AIRFLOW

## 1. Workflow Orchestration Ki Zarurat

CI/CD usually tab start hota hai jab code push hota hai.

Lekin ML projects mein kuch tasks time ke according bhi chalne chahiye.

Example:
- Har Sunday model retrain karna.
- Har month data validate karna.
- Multiple tasks ko correct order mein execute karna.

Iske liye **Workflow Orchestration** use hoti hai.

Analogy:
- CI/CD = Code change aane par kaam karne wala assistant.
- Orchestrator = Manager jo timetable, task order, retries aur progress manage karta hai.

## 2. Cron vs Workflow Orchestrator

### Cron

Cron ek time-based scheduler hai jo specified time par command run karta hai.

Example: Har Sunday 2 AM script run karna.

Cron ki limitations:
- Workflow history ki limited visibility.
- Complex task dependencies manage karna difficult.
- Retries aur failure handling ke liye extra scripting.
- Alerts/monitoring ka extra setup.
- Missed historical runs manage karna difficult.

### Workflow Orchestrator

Multiple related tasks ko schedule aur manage karta hai.

Features:
1. Scheduling — Kab run karna hai.
2. Dependencies — Kis task ke baad kaunsa task.
3. Retries — Failure par dobara attempt.
4. Monitoring — Status aur logs.
5. Backfill — Missed historical intervals ko run karna.

**Difference:** Cron command schedule karta hai; orchestrator complete workflow manage karta hai.

## 3. CI/CD vs Orchestration

Example:

Model ko har Sunday retrain karna hai.

Sunday ko koi developer code push nahi karega, phir bhi retraining honi chahiye.

- CI/CD = Code changes par testing/build/deployment.
- Orchestration = Time-based ya dependent ML workflows.

Dono ek hi ML system mein saath use ho sakte hain.

## 4. Apache Airflow

**Definition:** Apache Airflow ek open-source workflow orchestration platform hai jo workflows ko schedule, execute, monitor aur manage karta hai.

Example:

```text
Validate Data
      ↓
  Train Model
      ↓
 Evaluate Model
      ↓
 Register Model
```

Airflow workflow manage karta hai. Heavy model training kisi separate script, container ya compute environment mein execute ho sakti hai.

## 5. DAG — Directed Acyclic Graph

DAG ka full form:

**Directed Acyclic Graph**

- Directed = Arrows execution direction show karte hain.
- Acyclic = Circular path nahi hona chahiye.
- Graph = Tasks nodes hote hain aur dependencies arrows.

Example:

```text
A → B → C → D
```

Cycle nahi honi chahiye, kyunki task indirectly khud par depend nahi kar sakta.

Analogy: Recipe mein pehle vegetables wash, phir cut, phir cook. Cooking ko cutting ka wait karna aur cutting ko cooking ka wait karna circular dependency create karega.

## 6. Airflow DAG Code

```python
import pendulum
from airflow.sdk import dag, task

@dag(
    schedule="0 2 * * SUN",
    start_date=pendulum.datetime(
        2026, 8, 2, tz="Asia/Kolkata"
    ),
    catchup=False
)
def retrain_weekly():

    @task(retries=2)
    def validate():
        print("Validating data")

    @task(retries=2)
    def train():
        print("Training model")

    @task(retries=2)
    def evaluate():
        print("Evaluating model")

    @task(retries=2)
    def register():
        print("Registering model")

    v = validate()
    t = train()
    e = evaluate()
    r = register()

    v >> t >> e >> r

retrain_weekly()
```

Important code ka meaning:

| Code | Meaning |
|---|---|
| `@dag` | Workflow define karta hai |
| `@task` | Task define karta hai |
| `schedule` | Workflow kab run hoga |
| `start_date` | Scheduling kab se begin hogi |
| `catchup` | Missed historical runs schedule karne hain ya nahi |
| `retries=2` | Initial attempt ke baad 2 retries |
| `>>` | Task dependency/order |
| `retrain_weekly()` | DAG instantiate karta hai |

`v >> t >> e >> r` ka meaning:

```text
Validate → Train → Evaluate → Register
```

Agar evaluation fail hota hai toh Airflow configured retries kar sakta hai. Pehle successfully completed tasks ko har baar repeat karna zaroori nahi.

## 7. Airflow Schedule / Cron Expressions

| Expression | Meaning |
|---|---|
| `@daily` | Daily ek baar |
| `@weekly` | Weekly ek baar |
| `0 2 * * SUN` | Har Sunday 2 AM |
| `0 * * * *` | Har hour ke minute 0 par |

`0 2 * * SUN`:

- First `0` = Minute.
- Second `2` = Hour.
- Third `*` = Every day of month.
- Fourth `*` = Every month.
- `SUN` = Sunday.

## 8. `start_date` vs `catchup`

### start_date

Airflow ko batata hai ki DAG ki scheduling kab se begin honi chahiye.

Ye simply Python file create karne ka time nahi hai.

### catchup

Start date aur current time ke beech missed schedule intervals ko schedule karna hai ya nahi.

- `catchup=True` = Missed historical intervals ke runs schedule ho sakte hain.
- `catchup=False` = Purane missed runs ka backlog create nahi hota.

Example: Ek weekly workflow ki start date ek saal purani hai aur aaj enable kiya.

Agar catchup enabled hai toh Airflow multiple historical weekly runs create kar sakta hai.

Normal new weekly retraining ke liye:

```python
catchup=False
```

Agar historical processing required ho toh backfill intentionally use kar sakte hain.

## 9. Airflow UI

Airflow web UI se:
- DAGs aur schedules dekh sakte hain.
- Workflow/task history dekh sakte hain.
- Successful/failed status dekh sakte hain.
- Task logs dekh sakte hain.
- Failure location identify kar sakte hain.

---

## PART B — KAFKA

## 10. Event Streaming Kya Hai?

**Event Streaming:** Events ko continuously capture, store aur process karna.

Event = Koi cheez jo happen hui ho.

Example: Customer ne order place kiya.

Ek event mein generally:
- Key = Order ID.
- Value = Order details.
- Timestamp = Event kab hua.

Batch processing mein data groups mein process hota hai; streaming mein events continuously process ho sakte hain.

## 11. Apache Kafka

**Definition:** Apache Kafka ek event-streaming platform hai jo events ko publish, store aur consume karne ke liye use hota hai.

Kafka ke 4 important terms:

### A. Producer

Producer event create/publish karta hai.

Example: Order service customer ka order place hone par event publish karti hai.

### B. Topic

Topic ek named, ordered aur retained event stream/log hota hai.

Example: `orders` topic mein order-related events store hote hain.

### C. Consumer

Consumer topic se events read aur process karta hai.

Example: ETA service order events read karke delivery estimate calculate karti hai.

### D. Event

Kuch happen hone ka record.

Example: `OrderPlaced`.

## 12. Kafka Ki Simple Analogy

Dabbawala/tiffin system imagine karo:

- Producer = Kitchen jo tiffin/event bhejti hai.
- Topic = Jahan event records rakhe jaate hain.
- Consumer = Different services jo records read karti hain.

Main benefit: Producer ko har consumer ka wait nahi karna padta.

Isse **Decoupling** kehte hain.

Matlab producer aur consumers independently kaam kar sakte hain.

## 13. Kafka Flow

```text
       Order Service
         Producer
             |
             v
        Kafka Topic
           orders
             |
       +-----+------+
       |            |
       v            v
  ETA Consumer  Drift Consumer
       |            |
   Live ETA      Monitoring
```

Ek producer event publish kar sakta hai aur multiple consumers same topic se events read kar sakte hain.

## 14. Kya Kafka Event Read Hone Ke Baad Delete Ho Jaata Hai?

**Nahi.**

Kafka events ko configured retention settings ke according store karta hai.

Important:
- Ek consumer ke read karne se event sabhi consumers ke liye delete nahi hota.
- Multiple consumers independently same topic read kar sakte hain.
- Retention period ke andar old events dobara read kiye ja sakte hain.

### Replay

Replay = Previously stored events ko dobara read/process karna.

Example: Aaj new monitoring system add kiya. Woh purane order events ko dobara process karke new metrics calculate kar sakta hai, agar events abhi retained hain.

## 15. Batch Processing vs Stream Processing

| Batch Processing | Stream Processing |
|---|---|
| Data groups mein process hota hai | Events continuously process hote hain |
| Often scheduled | Often event-driven |
| Periodic work ke liye useful | Low-latency response ke liye useful |
| Monthly model retraining | Seconds mein fraud alert |

Which tool?

- Monthly model retraining = Batch + Airflow.
- Fraud alert within seconds = Streaming + Kafka.

**Important:** Streaming data ka matlab continuous model training nahi hai. Kafka live events process kar sakta hai, jabki model Airflow se monthly retrain ho sakta hai.

## 16. Kafka Kab Use Karna Chahiye?

Kafka useful hai jab:
- Multiple producers events publish karte hain.
- Multiple consumers same events chahte hain.
- Continuous event processing required hai.
- Historical replay useful hai.
- Systems ko decoupled rakhna hai.

Small application mein Kafka unnecessary bhi ho sakta hai.

Example: Agar application mein sirf 600 orders/day hain aur daily report chahiye, toh CSV + Cron/Airflow enough ho sakta hai.

## 17. Consumer Lag

**Consumer Lag:** Jab consumer incoming events ko producer ki speed se process nahi kar paata aur peeche reh jaata hai.

Example:
- Producer ne 1000 events add kiye.
- Consumer ne 700 process kiye.
- Remaining events consumer ka pending backlog show karte hain.

Consumer lag monitor kyun karna hai?
- Processing delay ho sakti hai.
- Real-time alerts late aa sakte hain.
- Consumer unhealthy ya under-capacity ho sakta hai.

**Important:** Kafka running ho sakta hai, phir bhi consumer lag high ho sakta hai.

### L26 Quick Revision

- Cron = Time-based command scheduler.
- Orchestrator = Multi-step workflow manager.
- Airflow = Workflow orchestration platform.
- DAG = Directed Acyclic Graph, no cycle.
- `@dag` = Workflow, `@task` = Task.
- `>>` = Dependency/order.
- `retries=2` = Initial attempt + 2 retries.
- `schedule` = Run timing.
- `start_date` = Scheduling start.
- `catchup=False` = Old missed runs ka backlog avoid.
- Kafka = Event streaming platform.
- Producer = Publishes.
- Topic = Stores event stream.
- Consumer = Reads.
- Replay = Old retained events dobara process.
- Consumer lag = Consumer incoming events se peeche.

---

# LECTURE 27 — THE MODEL WAS FINE YESTERDAY (MODEL MONITORING)

## 1. Silent Model Failure

Normal software fail hota hai toh error aa jaata hai.

Example:
- Server crash.
- API 500 error.
- Application band.

Lekin ML mein ek different problem hai.

**Silent Model Failure:** Jab model technically chal raha hota hai aur API response bhi deti hai, lekin predictions galat hone lagti hain.

Example:

August mein delivery model banaya:
- MAE = 2.01 minutes.

October mein:
- Monsoon aa gaya.
- Traffic change ho gaya.
- New delivery areas add ho gaye.

Ab model 40 minutes predict karta hai, actual delivery 60 minutes mein hoti hai.

API phir bhi HTTP 200 return kar rahi hai.

**Exam line:** HTTP 200 confirms successful request processing, not prediction correctness.

## 2. Logging Aur Testing Silent Failure Kyun Nahi Pakadte?

### Logging

Logging batati hai:
- Request aayi ya nahi.
- API response aaya ya nahi.
- Error aaya ya nahi.

Lekin automatically nahi pata lagta ki prediction correct thi ya wrong.

### Testing

Testing deployment ke time available test data par hoti hai.

Problem: Deployment ke baad real-world conditions change ho sakti hain aur purane test cases new situations cover nahi karte.

Isliye production mein model quality continuously monitor karni padti hai.

## 3. Infrastructure Monitoring vs Model Monitoring

| Infrastructure Monitoring | Model Monitoring |
|---|---|
| Server/application alive hai? | Model accurate prediction kar raha hai? |
| Latency, errors, restarts | Drift, MAE, prediction quality |
| `/health` check | Actual prediction quality check |

**Important:** Healthy service ka matlab healthy model nahi hota.

## 4. Actual Values Aur Prediction Error

Model prediction deta hai, lekin actual result baad mein pata chalta hai.

Example:
- Predicted delivery = 40 min.
- Actual delivery = 50 min.

### Absolute Error

```text
Absolute Error = |Actual - Predicted|
```

Example:

```text
|50 - 40| = 10 minutes
```

### MAE — Mean Absolute Error

Sabhi predictions ke absolute errors ka average.

```text
MAE = Total Absolute Error / Number of Predictions
```

MAE jitna kam, generally predictions utni accurate.

### Prediction Record Mein Kya Store Karein?

1. Order ID.
2. Predicted value.
3. Prediction timestamp.
4. Input features.
5. Model version.
6. Actual value.
7. Actual delivery timestamp.

Actual value delivery complete hone ke baad available hoti hai.

Tools:
- DVC = Dataset version/origin track.
- MLflow = Model runs, metrics, versions track.
- Database = Predictions aur actual values store.

## 5. Reference Data vs Current Data

### Reference Data
Original training data, jisse model ne learn kiya.

### Current Data
Production mein abhi jo latest data aa raha hai.

Example:
- Reference = August training orders.
- Current = October production orders.

Dono compare karke pata chalta hai ki real-world input change hua ya nahi.

## 6. Data Drift

**Definition:** Jab production input data ka distribution training data se change ho jaata hai, use Data Drift kehte hain.

Simple: Model ko ab pehle se different type ka input mil raha hai.

Example:

| Feature | Training Data | Current Data |
|---|---:|---:|
| Rainy orders | 26% | 56% |
| Maximum distance | 11.99 km | 15.83 km |

Input distribution change hua. Ye Data Drift hai.

**Important:** Data drift detect karne ke liye actual result ka wait zaroori nahi. Input features compare kar sakte hain.

## 7. Concept Drift

**Definition:** Jab input features aur target/output ke beech relationship time ke saath change ho jaata hai, use Concept Drift kehte hain.

Example:

August:
- 8 km rainy delivery = 35 min.

October:
- Same 8 km rainy delivery = 55 min.

Input similar hai, lekin input-output relationship change ho gaya.

Ye Concept Drift hai.

Generally concept drift confirm karne ke liye actual outcomes/labels chahiye.

### Data Drift vs Concept Drift

| Data Drift | Concept Drift |
|---|---|
| Input distribution changes | Input-output relationship changes |
| Input badal gaya | Same input ka outcome relation badal gaya |
| Labels ke bina detect ho sakta hai | Generally actual outcomes chahiye |
| Rainy orders 26% se 56% | Same rainy order ab longer time leta hai |

Shortcut:
- Data Drift = Input badal gaya.
- Concept Drift = Input aur output ka relation badal gaya.

## 8. Evidently AI

**Evidently** ek open-source Python framework hai jo ML data aur models evaluate/monitor karne mein help karta hai.

Lecture mein Data Drift detect karne ke liye use hua.

```python
import pandas as pd
from evidently import Report
from evidently.presets import DataDriftPreset

ref = pd.read_csv("reference.csv")
cur = pd.read_csv("current.csv")

report = Report([DataDriftPreset()])

result = report.run(
    current_data=cur,
    reference_data=ref
)

result.save_html("drift_report.html")
```

Easy explanation:
1. Reference aur current data load.
2. `Report` monitoring report banata hai.
3. `DataDriftPreset()` drift checking set karta hai.
4. `run()` dono datasets compare karta hai.
5. `save_html()` report save karta hai.

### Drift Share

Suppose:
- Total columns = 5.
- Drifted columns = 4.

```text
Drift Share = 4 / 5 = 0.8
```

Example threshold = 0.5.

0.8 greater than 0.5, toh significant drift flag hota hai.

**Exam point:** Overall drift share ke saath individual columns bhi check karo. 0.5 universal threshold nahi, example threshold hai.

## 9. Model Monitoring Ke Two Signals

### Signal 1: Input Drift
- Input data change hua?
- Early warning deta hai.
- Actual labels ki zarurat nahi.

### Signal 2: Model Quality (MAE)
- Predictions aur actual results ka difference.
- Actual labels chahiye.
- Model actually kharab perform kar raha hai ya nahi batata hai.

Example:
- Drift share = 0.8.
- Current MAE = 5.99.
- Required MAE = less than 5.0.

Dono signals concern show kar rahe hain.

## 10. Drift Ke Baad Kya Karna Chahiye?

Har drift par automatically retraining nahi karni.

| Drift | Model Quality / MAE | Action |
|---|---|---|
| Detected | Poor | Recent valid data par retrain |
| Detected | Good | Closely monitor |
| Not detected | Poor | Concept drift/other issue investigate |
| Severe failure | Unreliable | Pehle rollback |

Examples:

**Case 1:** Drift 0.7, MAE 2.1.  
Model accurate hai. Monitoring increase karo.

**Case 2:** Drift 0.1, MAE 7.4.  
Drift nahi, phir bhi performance poor. Concept drift ya other issue investigate karo.

**Case 3:** Drift 0.8, MAE 5.99.  
Drift aur poor MAE dono hain. Retraining consider karo.

**Case 4:** Model completely unreasonable prediction de raha hai.  
Pehle old reliable model par rollback karo.

## 11. Retraining

Model performance degrade ho toh recent aur valid data se model dobara train karte hain.

Steps:
1. Recent data collect.
2. Data validate.
3. New model train.
4. Model evaluate.
5. Segment audit.
6. Human approval ke baad promote.

**Important:**
- Bad data par retraining karne se problem solve nahi hogi.
- Pipeline new model suggest kar sakti hai.
- Named human owner `@champion` alias move karega.

### L27 Quick Revision

- Silent failure = API works, predictions wrong.
- HTTP 200 ≠ Correct prediction.
- `/health` ≠ Model accuracy.
- MAE = Average absolute prediction error.
- Reference data = Original training data.
- Current data = Latest production data.
- Data Drift = Input distribution change.
- Concept Drift = Input-output relationship change.
- Evidently = Drift monitoring.
- Drift detected ≠ Automatically retrain.
- Poor quality par investigate/retrain/rollback according to situation.

---

# LECTURE 28 — ONE PANE OF GLASS: CLOSING THE MONITORING LOOP

## 1. Problem: Monitoring Data Alag-Alag Jagah

Imagine:
- Drift report HTML file mein.
- Current MAE notebook mein.
- Training history MLflow mein.

Engineer ko teen different places check karni padengi.

Solution: Important monitoring metrics MLflow mein log karo.

Isse training aur monitoring ka common timeline ban jaata hai.

## 2. One Pane of Glass

**Definition:** Important monitoring aur model information ko ek central place par available karna.

Ismein dekh sakte hain:
- Training history.
- Current MAE.
- Drift share.
- Retraining results.
- Model versions.

Important line:

**If a check is not logged, there is no reliable evidence that the check happened.**

Matlab monitoring result record hi nahi kiya toh baad mein verify karna difficult hoga.

## 3. Monitoring As A Pipeline Step

Monitoring ko manually kabhi-kabhi karne ke bajaye scheduled process banana chahiye.

Example — Har week:

1. Reference aur current data compare.
2. Drift share calculate.
3. Current MAE calculate.
4. Metrics MLflow mein save.
5. Next scheduled check repeat.

Har monitoring run ka meaningful naam rakho:
- `sep-check`
- `oct-check`
- `nov-check`

Isse monitoring timeline maintain hota hai.

## 4. MLflow Mein Monitoring Metrics Log Karna

```python
result = Report([DataDriftPreset()]).run(
    current_data=cur,
    reference_data=ref
)

drift_share = result.dict()["metrics"][0]["value"]["share"]

mae_current = mean_absolute_error(
    cur["delivery_min"],
    model.predict(cur[F])
)

mlflow.set_experiment("delivery-time-prediction")

with mlflow.start_run(run_name="sep-check"):
    mlflow.log_metric("drift_share", drift_share)
    mlflow.log_metric("mae_current", round(mae_current, 2))
```

Easy explanation:
1. Evidently current aur reference data compare karta hai.
2. Drift share calculate hota hai.
3. Model current data par predictions deta hai.
4. Actual values se MAE calculate hota hai.
5. MLflow experiment select hota hai.
6. `sep-check` naam ka run start hota hai.
7. Drift aur MAE metrics save hote hain.

Benefit: Future mein monitoring results compare karna easy.

## 5. Recent Data Se Retraining

Agar model ka MAE poor ho gaya, toh recent data se new model train karenge.

```python
cur = pd.read_csv("current.csv")

train, test = train_test_split(
    cur,
    test_size=50,
    random_state=42
)

new_model = LinearRegression().fit(
    train[F],
    train["delivery_min"]
)

with mlflow.start_run(run_name="sep-retrain"):
    mlflow.log_param("window", "sep-monsoon-200")
    mlflow.log_metric("mae_minutes", round(mae_new, 2))

    mlflow.sklearn.log_model(
        new_model,
        name="model"
    )
```

Explanation:
- Current production data load.
- Training aur testing data mein split.
- Training data se new model.
- Test data par performance check.
- Training window aur MAE MLflow mein save.
- New model MLflow mein log.

## 6. Held-Out Test Set

**Held-out test set:** Aisa data jo model ne training ke time nahi dekha.

Iska purpose model ki generalization performance check karna hai.

**Old aur new model ko same held-out test data par compare karna chahiye.**

Kyun? Fair comparison ke liye.

Example — Same 50 unseen monsoon orders:

- Old model MAE = 6.16.
- New model MAE = 2.25.

New model better hai.

Training data par model evaluate mat karo, kyunki model us data ko pehle dekh chuka hota hai. Performance artificially good lag sakti hai.

## 7. New Model Promote Karne Ki Two Conditions

Production mein promote karne se pehle:

### Condition 1: Quality Bar Pass

New model ka MAE required threshold se kam ho.

```text
New MAE < 5.0
```

### Condition 2: Old Model Se Better

Same held-out test data par new model old model se better ho.

```text
New MAE < Old MAE
```

Example:
- Old MAE = 6.16.
- New MAE = 2.25.

Dono conditions pass.

**Extra:** Promotion se pehle segment audit bhi run karna hai.

## 8. MLflow Model Registry And Alias

MLflow Model Registry models ki versions manage karta hai.

Example:
- v1 = Old model.
- v2 = New model.

`@champion` alias current approved production model ko point karta hai.

Initially:

```text
@champion → v1
```

New model approve hone par:

```text
@champion → v2
```

Serving application `@champion` se current model load karti hai. Har baar model update hone par application code change karna zaroori nahi.

### Rollback

Agar v2 mein problem aa jaaye:

```text
@champion → v1
```

Alias old version par move kar denge.

**Important:** Old model delete nahi karna chahiye, emergency rollback mein kaam aa sakta hai.

## 9. MLflow Timeline

| Run | Purpose | Result |
|---|---|---|
| aug-champion | Original model | MAE 2.01, v1 |
| sep-check | Monitoring | Drift 0.8, MAE 5.99 |
| sep-retrain | Retraining | MAE 2.25, v2 |

Timeline se pata chalta hai:
- Drift kab start hua.
- Performance kab kharab hui.
- Retraining kab hui.
- New model improve hua ya nahi.

## 10. Grafana

**Grafana** ek dashboard platform hai jo different sources se metrics lekar visually display karta hai.

Ismein:
- API latency.
- Error rates.
- Model performance.
- Drift metrics.
- Infrastructure health.

### MLflow vs Grafana

| MLflow | Grafana |
|---|---|
| ML experiments track karta hai | Monitoring dashboards banata hai |
| Parameters/metrics store karta hai | Metrics visually show karta hai |
| Model versions manage karta hai | Alerts generate kar sakta hai |
| Runs aur model history | Dashboard aur monitoring view |

**Prometheus** commonly Grafana ko metrics provide karta hai.

Important:
- Grafana metrics display karta hai.
- Alerts generate kar sakta hai.
- Khud model retrain nahi karta.
- Retraining pipeline ya human action se hoti hai.

### L28 Quick Revision

- One Pane of Glass = Central place for monitoring/model information.
- Monitoring ko scheduled pipeline banana chahiye.
- Drift aur MAE MLflow mein log karo.
- Held-out data = Unseen test data.
- Old/new model same test data par compare.
- Promotion: Quality bar pass + old model se better.
- `@champion` = Approved production model.
- Rollback = Alias ko old version par move karna.
- Grafana = Dashboard/visual monitoring.
- Grafana model retrain nahi karta.

---

# LECTURE 29 — RESPONSIBLE MLOPS AND FAIRNESS

## 1. Overall MAE Enough Kyun Nahi?

Suppose model ka overall MAE = 2.01 minutes.

Dekhne mein model accurate hai.

Lekin kya model har group ke liye equally accurate hai?

Ho sakta hai:
- Short-distance delivery accurate ho.
- Long-distance delivery inaccurate ho.
- Rainy conditions mein errors zyada hon.

Isliye overall MAE alone enough nahi.

Different groups ke liye performance separately check karni chahiye.

Isse **Segment Audit** kehte hain.

## 2. Segment Audit

**Definition:** Model ki performance different groups/categories ke liye separately evaluate karna.

Example:

| Segment | Orders | MAE |
|---|---:|---:|
| Under 5 km | 234 | 2.16 |
| 5–12 km | 366 | 1.92 |
| Raining | 157 | 1.93 |
| Heavy traffic | 195 | 2.01 |
| Beyond 12 km | 0 | — |

### Important Observation

Beyond 12 km ke liye zero orders hain.

Matlab is group ki accuracy measure hi nahi kar sakte.

Iska matlab zero error nahi hai.

**Absence is also bias.**

Agar training data mein koi group present hi nahi tha toh humein pata nahi model us group ke liye accurate hai ya nahi.

## 3. Extrapolation Problem

Training data mein maximum distance 11.99 km thi.

Lekin API 25 km tak input accept kar rahi thi.

Customer ne 22 km input diya.

Model ne predict kiya:

```text
97.5 minutes
```

Problem: Model ne training mein 22 km jaisi delivery examples properly dekhi hi nahi thi.

Model training range ke bahar prediction kar raha hai.

Isko **Extrapolation** kehte hain.

Prediction aa sakti hai, lekin uske accurate hone ka evidence nahi hota.

## 4. Proxy Attributes

**Definition:** Proxy attribute aisa feature hai jo indirectly kisi doosri characteristic/group ko represent karta hai.

Example:
- Distance indirectly neighbourhood/area represent kar sakti hai.
- Delivery area.
- Order time.
- Location-related features.

Sensitive attribute directly use nahi kar rahe, iska matlab ye nahi ki bias nahi ho sakta.

Koi doosra feature indirectly us group ko represent kar sakta hai.

**Important:** Proxy column ko blindly delete mat karo. Pehle uska impact audit karo.

## 5. 22 km Problem Ke Two Solutions

### Solution 1: API-Level Validation

API unsupported input ko reject kare ya warning de.

```python
if distance_km > 12:
    raise ValueError(
        "Distance is outside the supported prediction range"
    )
```

Benefits:
- Unsupported prediction avoid.
- Customer ko limitation clear.
- Misleading result se protection.

### Solution 2: Data Pipeline-Level Fix

Long-distance deliveries ka representative data collect karo.

Steps:
1. Long-distance data collect.
2. Data validate.
3. Dataset version karo.
4. Valid data training dataset mein add.
5. Model retrain.
6. Model evaluate.
7. Segment audit dobara run.

Bad data blindly training mein add nahi karna.

## 6. Fairness

**Fairness:** Model different groups ke liye appropriately perform kare aur uski mistakes kisi particular group ko unfairly harm na karein.

Example:

Overall MAE = 2.01.

Lekin long-distance deliveries ka error bahut high ho sakta hai.

Isliye overall average se fairness prove nahi hoti.

### Fairlearn

Fairlearn ek open-source framework hai jo ML models ki fairness assess aur improve karne mein help karta hai.

**Important:** Fairness sirf coding issue nahi; social aur organisational responsibility bhi hai.

## 7. Four Ethical Questions

ML model deploy karne se pehle 4 questions poochne chahiye.

### Question 1: Whose Data Is This?

- Data kahan se aaya?
- Kya users ne data use karne ki permission di?
- Kya data ka use appropriate hai?

### Question 2: Can We Explain the Prediction?

- Model ne prediction kyun di?
- Kya prediction explain kar sakte hain?
- Kya model version aur parameters tracked hain?

Example: Model ne 97.5 minutes hi kyun predict kiye?

### Question 3: What Happens When The Model Is Wrong?

Model galat hua toh kisko impact padega?

Example:
- Rider ko rush karna pad sakta hai.
- Restaurant ko blame kiya ja sakta hai.
- Customer mislead ho sakta hai.

### Question 4: Who Owns The Mistake?

Model ki mistake ki responsibility kisi named human ke paas honi chahiye.

Sirf "model ne galat kiya" bolkar responsibility avoid nahi kar sakte.

## 8. PII — Personally Identifiable Information

**PII:** Aisi information jo kisi person ki identity identify kar sake.

Examples:
- Phone number.
- Personal email.
- Home address.

### Logs Mein Phone Number Kyun Nahi Store Karna Chahiye?

- Logs multiple systems mein copy ho sakte hain.
- Long time tak store ho sakte hain.
- Multiple people ko access ho sakta hai.
- Privacy/security risk create hota hai.

### Better Approach

Logs mein store karo:
- Order ID.
- Prediction.
- Model version.
- Timestamp.
- Error/monitoring information.

Customer contact details authorised database mein proper access control ke saath rakho.

**Exam line:** Never log customer phone numbers or unnecessary PII, even temporarily.

## 9. Ethics Ko MLOps Tools Se Kaise Connect Karte Hain?

| Ethical Question | MLOps Practice |
|---|---|
| Whose data is this? | DVC data origin/version track karta hai |
| Can we explain the number? | MLflow runs, parameters aur versions track karta hai |
| What happens when model is wrong? | Monitoring, auditing aur privacy-safe logging |
| Who owns the mistake? | Named human owner `@champion` approve karta hai |

## 10. Production-Readiness Audit Card

Model production mein bhejne se pehle 8 checks:

| No. | Check | Related Lecture |
|---|---|---|
| 1 | Data versioned aur arrival par gated hai | L06–07 |
| 2 | Har push par tests run hote hain | L10, L24 |
| 3 | Runs tracked aur model registered hai | L11–12 |
| 4 | Docker image pinned aur registry par hai | L18 |
| 5 | Application stack committed file mein defined hai | L20 |
| 6 | Logs stdout par hain aur PII nahi hai | L21 |
| 7 | Drift monitoring aur retraining path available hai | L27–28 |
| 8 | Bias audit hua hai aur owner assigned hai | L29 |

### Evidence Kya Hota Hai?

Har completed check ka proof hona chahiye.

Examples:
- Command output.
- MLflow run ID.
- Test result.
- Drift report.
- Screenshot.
- File/report link.

Sirf checkbox tick kar dena enough nahi.

### Production-Ready Ka Matlab Perfect Hai?

Nahi.

Production-ready ka matlab:
- Important checks complete.
- Known limitations documented.
- Risks understood.
- Monitoring available.
- Responsible owner assigned.

Ek successful demo prediction ka matlab ye nahi ki model har situation mein correct hoga.

## 11. Segment Audit Dobara Kyun Karna Chahiye?

Retraining ke baad model ka behaviour change ho sakta hai.

Production mein new groups bhi aa sakte hain.

Isliye:
- Har retraining ke baad audit.
- New segments aane par audit.
- Small aur empty groups bhi check.
- Insufficient data ho toh performance unknown mention karo.

**Important:** Empty segment = Unknown performance, not zero error.

### L29 Quick Revision

- Overall MAE alone enough nahi.
- Segment Audit = Group-wise model performance.
- Empty segment = Unknown performance.
- Extrapolation = Training range ke bahar prediction.
- Proxy attribute = Indirectly another group represent karne wala feature.
- Fairness = Different groups ke liye appropriate performance.
- Fairlearn = Fairness assessment/improvement.
- PII = Personally Identifiable Information.
- Logs mein unnecessary PII nahi store karni.
- Production readiness = Checks + Evidence + Monitoring + Owner.

---

# COMPLETE MODULE 4 CONNECTION

Ab saare 6 lectures ko ek story mein connect karo.

```text
           DEVELOPER PUSHES CODE
                    |
                    v
             GITHUB ACTIONS
                    |
                    v
              TEST → BUILD
                    |
                    v
                 DEPLOY
                    |
                    v
              ML APPLICATION
                    |
          +---------+---------+
          |                   |
          v                   v
     SCHEDULED WORK       LIVE EVENTS
          |                   |
          v                   v
        AIRFLOW              KAFKA
          |                   |
          v                   v
    VALIDATE / TRAIN       PRODUCER
    EVALUATE / REGISTER       |
                              v
                            TOPIC
                              |
                              v
                          CONSUMERS

                    |
                    v
              MODEL MONITORING
                    |
             +------+------+
             |             |
             v             v
          DATA DRIFT     CURRENT MAE
             |             |
             +------+------+
                    |
                    v
              RETRAIN OR MONITOR
                    |
                    v
              NEW MODEL TRAINING
                    |
                    v
          SAME HELD-OUT TEST DATA
                    |
                    v
              QUALITY BAR CHECK
                    |
                    v
               SEGMENT AUDIT
                    |
                    v
              HUMAN APPROVAL
                    |
                    v
           @CHAMPION → NEW VERSION
                    |
                    v
            KEEP OLD FOR ROLLBACK
                    |
                    v
             CONTINUE MONITORING
```

---

# MOST IMPORTANT COMPARISONS — EXAM

## 1. CI/CD vs Airflow vs Kafka

| Tool | Main Purpose | Example |
|---|---|---|
| CI/CD | Test, build and deliver code | Git push ke baad tests |
| Airflow | Schedule/manage workflows | Sunday model retraining |
| Kafka | Stream events | Live order events |

## 2. Data Drift vs Concept Drift

| Data Drift | Concept Drift |
|---|---|
| Input distribution changes | Input-output relationship changes |
| Input data badal gaya | Same input ka outcome relation badal gaya |
| Labels ke bina detect ho sakta hai | Generally actual outcomes required |

## 3. MLflow vs Grafana

| MLflow | Grafana |
|---|---|
| Experiment tracking | Monitoring dashboards |
| Parameters/metrics store | Metrics display |
| Model versions manage | Alerts generate |

## 4. Batch vs Streaming

| Batch | Streaming |
|---|---|
| Data groups mein process | Events continuously process |
| Periodic work | Near real-time work |
| Airflow | Kafka |
| Monthly retraining | Live fraud alert |

## 5. Continuous Delivery vs Continuous Deployment

| Continuous Delivery | Continuous Deployment |
|---|---|
| Release ready automatically | Production deployment automatically |
| Final human approval possible | Final human approval not required |

## 6. Smoke Test vs Model Monitoring

| Smoke Test | Model Monitoring |
|---|---|
| Application respond kar rahi hai? | Predictions accurate hain? |
| Basic health check | Model quality/drift check |
| `/health` endpoint | MAE, drift metrics |

---

# IMPORTANT DEFINITIONS — 2 MARK QUESTIONS

1. **CI:** Automatically building and testing code changes to detect errors early.
2. **CD:** Automating the preparation or release of changes that pass CI.
3. **Runner:** A machine/environment that executes CI/CD jobs.
4. **Smoke Test:** A quick post-deployment test to verify basic application health.
5. **Rollback:** Returning to a previously working application version.
6. **GitHub Actions:** GitHub's automation platform for running workflows on repository events.
7. **Workflow:** A YAML-defined automation process containing jobs and steps.
8. **DAG:** A Directed Acyclic Graph with no circular dependencies.
9. **Airflow:** An open-source platform for scheduling, executing and monitoring workflows.
10. **Kafka:** An event-streaming platform used to publish, store and consume events.
11. **Producer:** A component that publishes events to a Kafka topic.
12. **Consumer:** A component that reads and processes events from a Kafka topic.
13. **Topic:** A named, ordered and retained stream of events in Kafka.
14. **Consumer Lag:** The amount by which a consumer is behind the incoming events.
15. **Data Drift:** A change in the distribution of production input data compared with reference/training data.
16. **Concept Drift:** A change over time in the relationship between input features and target output.
17. **MAE:** Mean Absolute Error, the average of absolute differences between actual and predicted values.
18. **Segment Audit:** Evaluating model performance separately across different groups.
19. **Extrapolation:** Making predictions outside the range of training data.
20. **Proxy Attribute:** A feature that indirectly represents another characteristic or group.
21. **PII:** Personally Identifiable Information that can identify an individual.
22. **Fairness:** Ensuring model performance and errors do not unfairly harm particular groups.
23. **One Pane of Glass:** A central place to view important monitoring and model information.
24. **Held-Out Test Set:** Data not used during model training, used to evaluate generalization.
25. **Evidently:** An open-source framework for evaluating and monitoring ML data/models.

---

# LAST-MINUTE EXAM TRAPS

1. CI checks code; CD delivers/releases it.
2. Continuous Delivery ≠ Continuous Deployment.
3. Runner executes jobs; it is not the workflow itself.
4. `uses:` invokes an action; `run:` executes a command.
5. `needs:` defines job dependency.
6. Workflow YAML must be inside `.github/workflows/`.
7. Secrets should never be hardcoded.
8. Argo CD does not replace CI testing.
9. Cron schedules a command; Airflow manages workflows.
10. DAG must not contain a cycle.
11. `retries=2` means two retries after the initial attempt.
12. `catchup=False` avoids scheduling old missed runs.
13. Kafka event does not disappear for every consumer after one consumer reads it.
14. Kafka supports replay subject to retention.
15. Streaming data does not automatically mean streaming model training.
16. Kafka running ≠ consumer lag is zero.
17. HTTP 200 ≠ Correct prediction.
18. `/health` ≠ Model accuracy.
19. Data Drift ≠ Concept Drift.
20. Drift detected ≠ Automatically retrain.
21. No drift ≠ Model is accurate.
22. MAE needs actual values/labels.
23. Old and new model must be compared on the same held-out data.
24. Training data par hi model evaluate mat karo.
25. New model must pass the quality bar and beat the old model.
26. Keep old model for rollback.
27. `@champion` points to the approved production model.
28. Grafana displays metrics; it does not retrain models.
29. Overall MAE alone does not prove fairness.
30. Empty segment means unknown performance, not zero error.
31. Sensitive column absent hone ka matlab bias absent nahi.
32. Proxy attributes can indirectly represent groups.
33. Never log unnecessary PII.
34. Segment audit should be repeated after retraining.
35. Production-ready does not mean perfect; evidence, monitoring and ownership are required.

---

# IMPORTANT NUMBERS FROM THE LECTURES

| Concept | Value |
|---|---:|
| Original MAE | 2.01 minutes |
| Reference rainy orders | 26% |
| Current rainy orders | 56% |
| Maximum training distance | 11.99 km |
| Current maximum distance | 15.83 km |
| Current MAE | 5.99 |
| Required MAE | Less than 5.0 |
| Drifted columns | 4 out of 5 |
| Drift share | 0.8 |
| Example drift threshold | 0.5 |
| Old model MAE | 6.16 |
| New model MAE | 2.25 |
| Held-out orders | 50 |
| Unsupported distance example | 22 km |
| Prediction at 22 km | 97.5 minutes |
| API allowed distance | 25 km |

**Numbers ko concept ke saath yaad rakhna:** 0.8 drift + 5.99 MAE = monitoring concern; 6.16 old MAE vs 2.25 new MAE = new model improvement on same held-out data.

---

# FINAL MEMORY MAP

```text
CI/CD        = Code changes ko test aur deliver karo
GITHUB       = Automation kaise execute hoti hai
AIRFLOW      = Scheduled workflows manage karo
KAFKA        = Live events process karo
MONITORING   = Model abhi bhi sahi hai ya nahi
MLFLOW       = Training + monitoring history track karo
GRAFANA      = Metrics dashboard par dekho
FAIRNESS     = Model sab groups ke liye appropriately kaam kare
```

**Module 4 ka central idea:** ML model deploy karna final step nahi hai. Usko continuously test, monitor, evaluate, improve aur responsibly manage karna hi MLOps hai.
