# SCSE3040 — Machine Learning Operations
# Revision Notes: Lectures 24, 25 & 26

> **Goal:** Understand every concept in simple Hinglish, remember the logic, and write clear answers in the exam.  
> **Big picture:** Lecture 24 = CI/CD for ML, Lecture 25 = GitHub Actions, Lecture 26 = Airflow + Kafka.

---

# Lecture 24 — CI/CD for Machine Learning

## 1. Why do we need CI/CD?

Imagine you are building an ML application with your friends. Everyone changes code, pushes updates, and sometimes a small change breaks the application.

If we test everything manually:
- Testing may be forgotten.
- Different developers may test in different ways.
- A broken version may reach production.
- Deployment becomes slow and error-prone.

**CI/CD automates testing and delivery**, so every change passes through a standard process before reaching users.

## 2. CI and CD

### Continuous Integration (CI)

**Definition:** CI is the practice of automatically building and testing code whenever a developer pushes changes to a shared repository.

Simple meaning: Every code change is automatically checked.

**Analogy:** Before a student submits an assignment, it is automatically checked for spelling and missing pages. CI is that automatic checking process for code.

### Continuous Delivery / Deployment (CD)

CD takes the code that has passed CI and prepares or releases it.

- **Continuous Delivery:** The application is automatically prepared and kept ready to release. A person may approve the final production release.
- **Continuous Deployment:** Every change that passes the pipeline is automatically deployed to production.

**Remember:** CI checks the change; CD delivers the approved change.

## 3. CI/CD pipeline

A pipeline is a sequence of automated stages.

```text
Developer pushes code
        |
        v
      TEST
        |
   Pass? | Fail?
     |      |
     v      v
    BUILD  STOP
     |
     v
   DEPLOY
     |
     v
  SMOKE TEST
```

- **Test:** Check code, data schema, and model behaviour.
- **Build:** Package the tested application, commonly into a Docker image.
- **Deploy:** Run the packaged version in the target environment.
- **Smoke test:** Perform a quick check to confirm that the deployed application is responding correctly.

A failed stage should stop later stages. This prevents a known-broken version from being deployed.

## 4. Runner

A **runner** is the machine/compute environment on which CI/CD jobs execute.

Typical flow:
1. Runner starts.
2. It checks out (clones/downloads) the repository.
3. It installs dependencies.
4. It runs tests/build/deployment commands.
5. The job finishes.

**Analogy:** Runner is a temporary examination room where the code is tested in a clean environment.

**Why use a fresh runner?**
- It avoids dependence on a developer's laptop.
- It reduces problems caused by leftover files or previously installed packages.
- It makes the process more repeatable.

## 5. What should we test in an ML project?

Normal software tests are not enough because ML applications also depend on data and model behaviour.

### A. Code tests
Check whether functions and application logic work correctly.

Example: A function that calculates an average should return the correct result.

### B. Data/schema tests
Check whether incoming data follows the expected structure.

Example, a model expects:
- `age` — numeric
- `income` — numeric
- `city` — text

If `age` is missing or `income` contains invalid text, the pipeline should detect it.

### C. Model tests
Check whether the model accepts input and returns reasonable output.

Examples:
- Input shape is correct.
- Prediction is within a valid range.
- Model quality is above a minimum threshold.

**Important:** Do not usually test an ML model by asserting one exact prediction. Model output may vary because of data, versions, or numerical differences. Test valid ranges, output shape, and quality thresholds instead.

## 6. Fail fast

**Fail fast** means running quick and inexpensive checks before slow and expensive steps.

Example order:
1. Check data schema.
2. Run code tests.
3. Run model tests.
4. Train the model.
5. Build the Docker image.
6. Deploy.

If the schema is invalid, stop immediately. There is no reason to spend time training a model on invalid data.

**Analogy:** Check whether the ingredients are usable before spending two hours cooking.

## 7. Three homes of ML project assets

Different assets should be stored in the right place.

| Asset | Where it belongs | Purpose |
|---|---|---|
| Code and configuration | Git | Tracks code changes and versions |
| Dataset / data versions | DVC | Tracks large datasets and their versions |
| Trained models | Model Registry (e.g. MLflow Model Registry) | Stores and manages model versions |

Do not commit large datasets or model files directly into Git in a typical ML workflow.

A model registry can identify a model version or alias such as `@champion`. The build/deployment process can fetch the selected approved model from the registry.

## 8. Build and deploy the correct version

The pipeline must build the **same code commit that was tested**.

Correct idea:

```text
Test commit A
    |
Build commit A
    |
Deploy commit A
```

Incorrect idea:

```text
Test commit A
    |
Someone changes code to commit B
    |
Build/deploy commit B without testing it
```

This is dangerous because the deployed code was never tested by that pipeline run.

### Versioned Docker image tags

Use a unique tag, such as a Git commit SHA:

```text
delivery-api:a1b2c3d
```

Avoid relying on `latest` because it does not clearly identify which exact build is running.

**Why versioned tags?**
- Identify the exact build.
- Make deployments traceable.
- Make rollback easier.

## 9. Smoke test and rollback

### Smoke test
A smoke test is a quick basic test after deployment to check whether the application is alive and responding.

Examples:
- Call `/health`.
- Send a known sample request and check that a valid response comes back.

### Rollback
Rollback means returning to a previously working version if the new deployment fails.

Example:
- Current deployment: `delivery-api:v2`
- Problem occurs.
- Deploy the previous working image: `delivery-api:v1`

**Remember:** Versioned images make rollback easier.

## 10. Common mistakes in ML CI/CD

- Testing one commit but deploying another.
- Building from uncommitted laptop changes.
- Storing large datasets or model binaries in Git unnecessarily.
- Skipping schema/model tests.
- Deploying without a smoke test.
- Using only `latest` instead of traceable image tags.
- Having no rollback plan.

### Lecture 24 — Quick revision

- CI = automatically test every code change.
- CD = prepare/release changes that pass CI.
- Runner = machine that executes pipeline jobs.
- Fail fast = cheap checks first.
- ML tests = code + schema/data + model behaviour.
- Git stores code; DVC tracks data; Model Registry manages models.
- Build the same commit that passed tests.
- Smoke test checks basic health after deployment.
- Rollback returns to a previous working version.

---

# Lecture 25 — GitHub Actions

## 1. What is GitHub Actions?

**GitHub Actions** is GitHub's built-in automation and CI/CD platform. It runs workflows when configured events happen in a repository.

Example: Whenever a developer pushes code, GitHub Actions can automatically:
1. Download the repository code.
2. Install dependencies.
3. Run tests.
4. Build a Docker image.
5. Deploy the application if earlier stages pass.

**Analogy:** GitHub Actions is an automatic assistant that watches your GitHub repository and performs assigned work when a specified event occurs.

## 2. Where is a workflow stored?

Workflow YAML files are stored inside:

```text
.github/workflows/
```

Example:

```text
.github/
  workflows/
    ci.yml
```

If the file is placed somewhere else, GitHub Actions will not discover it as a repository workflow.

## 3. Important terminology

| Term | Simple meaning |
|---|---|
| Workflow | Complete automation process, defined in a YAML file |
| Event / Trigger | What starts the workflow, e.g. `push` |
| Job | A group of steps executed on a runner |
| Step | One command or action inside a job |
| Runner | Machine on which the job runs |
| Action | Reusable unit of automation, invoked using `uses:` |

**Analogy — Restaurant:**
- Workflow = complete restaurant process.
- Event = customer places an order.
- Job = kitchen's assigned work.
- Step = individual cooking instructions.
- Runner = kitchen/workstation.
- Action = a ready-made tool or helper.

## 4. `uses:` vs `run:`

- `uses:` calls a reusable GitHub Action.
- `run:` executes a shell command.

Example:

```yaml
steps:
  - uses: actions/checkout@v6
  - run: python -m pytest -q
```

- `actions/checkout` downloads/checks out repository code.
- `python -m pytest -q` runs Python tests.

## 5. Basic GitHub Actions workflow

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

Understand each part:

- `name`: workflow name.
- `on: push`: run when a push event occurs.
- `jobs`: defines the jobs.
- `test`: job name.
- `runs-on: ubuntu-latest`: use an Ubuntu runner.
- `steps`: list of tasks.
- `actions/checkout`: checks out repository code.
- `actions/setup-python`: sets up Python.
- `run`: executes a shell command.

The YAML indentation matters. Use spaces, not tabs.

## 6. Job dependencies — `needs:`

Jobs may run in parallel unless a dependency is specified.

`needs:` tells GitHub Actions that one job must finish successfully before another job starts.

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

If `test` fails, `build` and therefore `deploy` will not proceed normally.

**Remember:** `needs: test` means this job depends on the `test` job.

## 7. A practical ML CI/CD workflow

A common pipeline can have three jobs:

```text
PUSH
  |
  v
TEST
  |
  v
BUILD
  |
  v
DEPLOY
```

### Test job
- Check out code.
- Set up Python.
- Install dependencies from `requirements.txt`.
- Run code, schema, and model tests.

### Build job
- Runs after test succeeds.
- Builds a Docker image.
- Tags it with a unique version, such as the Git commit SHA.
- Pushes it to a container registry.

### Deploy job
- Runs after build succeeds.
- Deploys the image, for example using Docker Compose.
- Runs a smoke test such as:

```bash
curl --fail http://localhost:8000/health
```

`curl --fail` makes the command return a failure status for an HTTP error response, helping the pipeline detect an unsuccessful health check.

## 8. Secrets

A secret is sensitive information such as:
- Docker registry password/token.
- Cloud access key.
- Deployment credential.

Never hardcode secrets directly in workflow YAML or source code.

Store them in GitHub repository settings under **Secrets and variables → Actions** and access them like this:

```yaml
${{ secrets.DOCKERHUB_TOKEN }}
```

**Analogy:** A secret is like a locker password. You allow the workflow to access it securely instead of writing the password on a public notice board.

## 9. What happens when a step fails?

- The failed step is marked red.
- Later dependent steps/jobs do not run.
- The pipeline shows where the failure happened.
- The developer can inspect logs and fix the issue.

If a CI run fails, it does not automatically mean the already-running live service has stopped. A failed pipeline generally prevents that run from progressing to deployment; it does not by itself shut down the existing deployment.

## 10. Other CI/CD tools

| Tool | Configuration / important idea |
|---|---|
| GitHub Actions | Workflow YAML in `.github/workflows/` |
| GitLab CI/CD | `.gitlab-ci.yml` |
| Jenkins | `Jenkinsfile` |
| Argo CD | GitOps continuous delivery tool, commonly for Kubernetes |

### Push-based vs pull-based deployment

**Push-based approach:**
- CI/CD system builds and then pushes the deployment change to the target environment.
- Example: a pipeline deploys an image or updates a service.

**Pull-based approach (Argo CD):**
- Argo CD watches the Git repository for the desired configuration.
- It compares the desired state in Git with the actual Kubernetes cluster.
- It works to bring the cluster in line with Git.

**Important:** Argo CD is mainly a GitOps delivery/reconciliation tool. It does not replace CI testing. A CI tool is still needed to run tests and build artifacts.

## 11. Common mistakes

- Keeping workflow YAML outside `.github/workflows/`.
- Using tabs or incorrect YAML indentation.
- Forgetting `needs:` and accidentally allowing jobs to run in parallel.
- Hardcoding passwords/tokens.
- Deploying without tests or a smoke test.
- Confusing Argo CD with a tool that runs all CI tests.

### Lecture 25 — Quick revision

- GitHub Actions = GitHub's automation/CI/CD platform.
- Workflow file = YAML inside `.github/workflows/`.
- Event triggers a workflow.
- Job contains steps; a job runs on a runner.
- `uses:` invokes an action; `run:` executes a command.
- `needs:` defines job dependency.
- Secrets are stored securely and referenced using `${{ secrets.NAME }}`.
- A failed test should stop dependent build/deploy jobs.
- Argo CD uses a pull-based GitOps approach and does not replace CI testing.

---

# Lecture 26 — Airflow and Kafka

## 1. Why do we need orchestration?

CI/CD usually starts because a repository event occurs, such as a developer pushing code.

But ML systems also have work that must happen because:
- It is Sunday.
- A monthly retraining date has arrived.
- A regular data validation is due.
- A workflow has multiple dependent steps.

For this, we need **workflow orchestration**.

**Analogy:**
- CI/CD = assistant who starts working when someone submits a change.
- Orchestrator = manager who follows a timetable, assigns tasks in order, retries failures, and tracks progress.

## 2. Cron vs workflow orchestrator

### Cron

Cron is a time-based scheduler that runs a command at a specified time.

Example: Run a script every Sunday at 2 AM.

Limitations of using cron alone:
- Limited visibility into workflow history.
- No natural way to describe complex task dependencies.
- Failure handling and retries need extra scripting.
- Alerts and monitoring need extra setup.
- Missed historical runs are not automatically managed as a complete workflow.

### Workflow orchestrator

A workflow orchestrator schedules and manages a sequence of related tasks.

It provides:
1. **Scheduling:** Run work at a specified time.
2. **Dependencies:** Run tasks in the correct order.
3. **Retries:** Retry failed tasks according to policy.
4. **Monitoring/history:** See task status and logs.
5. **Backfill:** Run missed historical intervals when required.

**Remember:** Cron schedules a command; an orchestrator manages a workflow.

## 3. Why CI/CD is not enough

CI/CD generally responds to repository events, such as code pushes or pull requests.

Scheduled ML work may need to run even when nobody pushes code.

Example:
- A model must be retrained every Sunday.
- No developer needs to push code on Sunday.
- An orchestrator can still start the retraining workflow according to its schedule.

Therefore, CI/CD and orchestration solve related but different problems. Both may be used in the same ML system.

## 4. Apache Airflow

**Definition:** Apache Airflow is an open-source workflow orchestration platform used to schedule, execute, monitor, and manage workflows and their task dependencies.

It is useful when a process contains multiple tasks that must run in a particular order and need scheduling, retries, and monitoring.

Example ML workflow:

```text
Validate Data
      |
      v
 Train Model
      |
      v
 Evaluate Model
      |
      v
 Register Model
```

Airflow manages the workflow. Heavy model-training work can be performed by a separate script, container, or compute environment invoked by a task.

## 5. DAG — Directed Acyclic Graph

A **DAG** is a Directed Acyclic Graph.

- **Directed:** Arrows show the direction/order of execution.
- **Acyclic:** The graph has no circular path.
- **Graph:** Tasks are represented as nodes and dependencies as arrows.

Example:

```text
A → B → C → D
```

Why must it be acyclic?
- It avoids circular dependencies.
- A task should not indirectly depend on itself.
- The workflow can have a valid execution order.

**Analogy:** A cooking recipe has steps: wash vegetables → cut vegetables → cook vegetables. You cannot make the cutting step wait for cooking if cooking itself waits for cutting. That would create a circular dependency.

## 6. Airflow DAG code structure

Lecture example (Airflow 3 style):

```python
import pendulum
from airflow.sdk import dag, task

@dag(
    schedule="0 2 * * SUN",
    start_date=pendulum.datetime(2026, 8, 2, tz="Asia/Kolkata"),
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

Understand the important parts:

- `@dag`: defines a workflow/DAG.
- `@task`: defines a task inside the DAG.
- `schedule`: tells Airflow when the DAG should run.
- `start_date`: tells Airflow when scheduling should begin.
- `catchup`: controls whether missed historical schedule intervals should be scheduled.
- `retries=2`: retry a failed task up to two times after its first attempt.
- `>>`: defines task dependency/order.
- `retrain_weekly()`: creates/instantiates the DAG.

`v >> t >> e >> r` means:

```text
validate → train → evaluate → register
```

If `evaluate` fails, Airflow can retry that task. Successfully completed upstream tasks do not necessarily need to be repeated just because a later task failed.

## 7. Airflow schedule / cron expressions

A schedule defines when a DAG should run.

Examples:

| Expression | Meaning |
|---|---|
| `@daily` | Once per day |
| `@weekly` | Once per week |
| `0 2 * * SUN` | Every Sunday at 2:00 AM |
| `0 * * * *` | At minute 0 of every hour |

For `0 2 * * SUN`:
- `0` = minute
- `2` = hour
- `*` = every day of month
- `*` = every month
- `SUN` = Sunday

## 8. `start_date` and `catchup`

### `start_date`

It tells Airflow when the DAG's scheduling should begin. It is not simply the time when someone created the Python file.

### `catchup`

It controls whether Airflow should schedule historical intervals between the start date and the present.

- `catchup=True`: Airflow may schedule missed historical intervals.
- `catchup=False`: Airflow does not create that backlog of old scheduled runs; it focuses on the current/future schedule.

**Example:** A weekly DAG has a start date from one year ago and is enabled today. If catchup is enabled, Airflow may create many historical weekly runs.

This can unexpectedly start a large backlog of work.

For a normal new weekly retraining workflow where old runs are not needed, use:

```python
catchup=False
```

If historical processing is genuinely required, backfill can be intentional.

## 9. Airflow UI

Airflow provides a web UI to monitor workflows.

It helps us see:
- DAGs and their schedules.
- Workflow/task run history.
- Successful and failed task statuses.
- Task logs.
- Where a workflow failed.

This makes failures easier to identify than a hidden script running through cron.

## 10. Common Airflow mistakes

- Copying an Airflow 2 tutorial while using Airflow 3 APIs.
- Forgetting `catchup=False` when old runs are not wanted.
- Putting all heavy ML training logic directly inside the orchestrator.
- Creating circular task dependencies.
- Assuming `retries=2` means two attempts total. It means two retries after the initial attempt.

---

## 11. What is event streaming?

**Event streaming** means continuously capturing, storing, and processing events as they happen.

An **event** is a record that something happened.

Example: A customer placed an order.

An event commonly contains:
- Key — identifies the event/entity, such as order ID.
- Value — the event data, such as order details.
- Timestamp — when it happened.

Instead of waiting for a large batch of data, a system can process events continuously or near real time.

## 12. Apache Kafka

**Definition:** Apache Kafka is an event-streaming platform used to publish, store, and consume streams of events.

Kafka's four important terms:

### A. Producer
A producer creates/publishes events to a Kafka topic.

Example: An order service publishes an event whenever a customer places an order.

### B. Topic
A topic is a named, ordered, retained stream/log of events.

Example: `orders` topic stores order-related events.

### C. Consumer
A consumer reads and processes events from a topic.

Example: An ETA service reads order events and calculates delivery estimates.

### D. Event
A record describing something that happened, such as `OrderPlaced`.

## 13. Kafka using a simple analogy

Imagine a dabbawala/tiffin delivery system:

- **Producer:** Kitchen prepares and sends a tiffin/event.
- **Topic:** A named collection/stream where tiffin records are placed.
- **Consumer:** Different delivery/application services read and process those records.

Main idea: The producer can publish an event without waiting for every consumer to finish processing it.

This is called **decoupling**: producer and consumers can work independently.

## 14. Kafka flow

```text
Order Service
  (Producer)
      |
      | publishes OrderPlaced event
      v
  Kafka Topic
     orders
      |
      +--------------------+
      |                    |
      v                    v
 ETA Consumer         Drift Consumer
 Live ETA             Monitor model/data
```

One producer can publish events to a topic, and multiple consumers can read those events for different purposes.

## 15. Does Kafka delete an event after it is read?

No. Kafka topics retain events according to configured retention settings.

This is an important difference from a simple queue mental model.

- Multiple consumers can read the same topic independently.
- A consumer reading an event does not normally remove it for all other consumers.
- A new consumer can read older events again if those events are still retained.

### Replay

**Replay** means reading previously stored events again.

Why is replay useful?

Suppose you add a new monitoring system today and want to calculate a new metric using old order events. If those events are still retained, the new consumer can process historical events without asking the order service to generate the events again.

## 16. Example: Orders topic

An order event may look conceptually like:

```json
{
  "key": "order-101",
  "value": {
    "distance": 4.5,
    "traffic": "high",
    "rain": true
  },
  "timestamp": "2026-12-20T10:30:00"
}
```

- **Key:** `order-101` — identifies the order.
- **Value:** distance, traffic, rain, etc.
- **Timestamp:** when the event occurred.

Two consumers can use the same event stream:

1. **ETA consumer:** Updates the estimated delivery time.
2. **Drift-monitor consumer:** Monitors whether incoming data/model behaviour is changing.

## 17. Batch processing vs streaming

| Batch processing | Stream processing |
|---|---|
| Processes data in groups | Processes events continuously/as they arrive |
| Often scheduled | Often event-driven/continuous |
| Suitable for periodic work | Suitable for low-latency reactions |
| Example: monthly model retraining | Example: fraud alert within seconds |

### Which tool should we use?

- **Monthly model retraining:** Batch processing with Airflow.
- **Fraud alert within seconds:** Event streaming with Kafka.

Important: Streaming data does not mean model training must also be continuous. A system can use Kafka for live events/monitoring and still retrain its model monthly using a batch workflow.

## 18. When do we need Kafka?

Kafka is useful when:
- Many producers publish events.
- Many consumers need the same event stream.
- Events need to be processed continuously.
- Historical replay is useful.
- Systems should be decoupled.

Kafka may be unnecessary for a small application with low data volume.

Example: If a small application receives around 600 orders per day and only needs a daily report, a CSV plus cron/Airflow may be sufficient. Do not add Kafka just because it is popular.

## 19. Consumer lag

**Consumer lag** means a consumer is falling behind the events being produced to a topic.

Example:
- Producers are adding 1,000 events.
- Consumer has processed only 700.
- The remaining events represent work the consumer is behind on.

Why monitor it?
- Processing may be delayed.
- Real-time alerts may arrive late.
- A consumer may not have enough capacity or may be unhealthy.

**Remember:** Kafka can be running while a consumer is still falling behind. Monitor consumer lag.

## 20. Common Kafka mistakes

- Thinking an event disappears for everyone after one consumer reads it.
- Ignoring topic retention and replay.
- Using Kafka for a very small, simple workload without need.
- Ignoring consumer lag.
- Assuming streaming data automatically means streaming model training.

### Lecture 26 — Quick revision

- Cron = time-based command scheduler.
- Orchestrator = schedules and manages a multi-step workflow.
- Airflow = workflow orchestration platform.
- DAG = Directed Acyclic Graph; tasks + dependencies, no cycles.
- `@dag` defines workflow; `@task` defines task.
- `>>` defines task order.
- `retries=2` = two retries after initial attempt.
- `schedule` = when to run; `start_date` = when scheduling begins.
- `catchup=False` avoids creating old missed scheduled runs.
- Kafka = event-streaming platform.
- Producer publishes; topic stores stream; consumer reads; event records something that happened.
- Kafka supports independent consumers and replay (subject to retention).
- Batch/Airflow = periodic work; streaming/Kafka = near-real-time events.
- Consumer lag = consumer is behind the incoming stream.

---

# Final Combined Comparison

## CI/CD vs Airflow vs Kafka

| Technology / idea | Main purpose | Example |
|---|---|---|
| CI/CD | Test, build, and deliver software changes | Run tests after a Git push |
| Airflow | Schedule and manage multi-step workflows | Retrain a model every Sunday |
| Kafka | Stream events between systems | Process order events for live ETA |

## One complete ML system picture

```text
                 DEVELOPER PUSH
                       |
                       v
                GitHub Actions
                 (CI/CD pipeline)
                       |
             Test → Build → Deploy
                       |
                       v
                ML Application
                       |
          +------------+------------+
          |                         |
          v                         v
    Scheduled work             Live events
          |                         |
          v                         v
       Airflow                    Kafka
          |                         |
 Validate → Train → Evaluate    Producers → Topic
          |                         |
          v                    Consumers
    Model Registry             ETA / Monitoring
```

## Exam-ready one-line definitions

1. **CI:** Automatic building and testing of code changes to detect errors early.
2. **CD:** Automating the preparation or release of changes that pass CI.
3. **Runner:** A machine/environment that executes CI/CD jobs.
4. **Smoke test:** A quick post-deployment test to verify basic application health.
5. **Rollback:** Returning to a previously working application version.
6. **GitHub Actions:** GitHub's automation platform for running workflows on repository events.
7. **Workflow:** A YAML-defined automation process containing jobs and steps.
8. **DAG:** A directed graph with no cycles, used to represent task dependencies.
9. **Airflow:** An open-source platform for scheduling, executing, and monitoring workflows.
10. **Catchup:** A setting that controls whether missed historical schedule intervals are run.
11. **Event:** A record that describes something that happened.
12. **Producer:** A component that publishes events to a Kafka topic.
13. **Topic:** A named, retained stream/log of events in Kafka.
14. **Consumer:** A component that reads and processes events from a topic.
15. **Consumer lag:** The amount of event-processing work by which a consumer is behind the incoming stream.

---

# Last-Minute Memory Map

- **Lecture 24:** Push code → CI tests → CD builds/deploys → smoke test → rollback if needed.
- **Lecture 25:** GitHub Actions YAML → event → workflow → job → steps → runner; `needs` controls order; secrets stay secret.
- **Lecture 26:** Clock-based multi-step work → Airflow/DAG; continuous events → Kafka/topic/producer/consumer; monitor lag and use replay when needed.

**Golden rule:** Use the simplest tool that solves the problem. Do not use Kafka for a tiny daily batch, do not use cron alone for a complex monitored workflow, and do not deploy code that the pipeline did not test.
