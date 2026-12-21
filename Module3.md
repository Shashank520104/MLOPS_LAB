# SCSE3040 — MLOps
# MODULE 3 — COMPLETE EXAM REVISION (HINGLISH)

## Module 3 ka overall idea

Pichhle module mein humne model train kiya, MLflow se track kiya aur FastAPI se prediction endpoint banaya.

Ab problem ye hai:

- Application ko online kaise rakhein?
- Same application doosre computer par kaise chalayein?
- Multiple containers ko connect kaise karein?
- Data ko container delete hone ke baad bhi kaise bachayein?
- Puri application ko ek command se kaise start karein?
- Application ko automatically manage kaise karein?

Module 3 inhi problems ko solve karta hai.

**Complete journey:**

Cloud → Docker → Image → Container → Networking → Volumes → Docker Compose → Pipelines → Logging → Kubernetes

---

# LECTURE 15 — CLOUD DEPLOYMENT

## 1. Cloud ki zarurat kyun hai?

Abhi tak humari FastAPI application laptop par chal rahi thi.

Socho:
- Tumhara laptop API chala raha hai.
- Koi doosra person API use karna chahta hai.
- Tum laptop band kar dete ho.
- API unavailable ho jaati hai.

Real application ko 3 cheezein chahiye:

1. **Uptime:** Application available rehni chahiye.
2. **Public Address:** Doosre users bhi application access kar sakein.
3. **Reliability:** Application tumhare personal laptop par dependent nahi honi chahiye.

## 2. Cloud Computing kya hai?

**Cloud computing means using computing resources hosted and maintained by another provider instead of managing our own physical computer.**

Easy example: Apna computer khareedne aur maintain karne ke bajaye kisi provider ka computer rent par lena.

Cloud = Somebody else's professionally maintained computer.

## 3. Three levels of Cloud Services

Ye bahut important comparison hai.

### A. Machine / Virtual Machine (IaaS)

Provider tumhe ek virtual computer deta hai. Baaki setup tumhe khud karna hota hai.

Tum manage karoge:
- Operating System
- Python and dependencies
- Application code
- Server configuration
- Updates and maintenance

**Advantage:** Maximum control.

**Disadvantage:** Maximum setup aur maintenance work.

### B. Platform (PaaS)

Tum application code provide karte ho. Platform application ko build aur run karta hai.

Generally tum provide karte ho:
- Git repository
- requirements.txt
- Start command

Platform server infrastructure ka major part manage karta hai.

**Advantage:** Less setup and server maintenance.

**Disadvantage:** VM se less control.

Example: Render.

### C. Model Service

Tum trained model provide karte ho aur provider model serving manage karta hai.

**Advantage:** Least infrastructure work.

**Disadvantage:** Least control and greater provider dependency.

### Comparison — Exam mein likhna

| Machine / VM | Platform / PaaS | Model Service |
|---|---|---|
| Machine configuration and code | Application code | Trained model |
| Highest setup work | Medium/low setup | Lowest setup |
| Highest control | Medium control | Lowest control |
| Mostly you manage | Shared responsibility | Mostly provider manages |

**Memory trick:** Machine → Platform → Model Service jaate hue provider zyada work karta hai, lekin tumhara control kam hota hai.

## 4. Cloud ke benefits

### A. Uptime

Provider infrastructure maintain karta hai, jisse service available reh sakti hai.

### B. Elasticity

Demand ke according resources increase ya decrease ho sakte hain.

Example:
- High traffic: 10 machines ki zarurat.
- Low traffic: Sirf 1 machine sufficient.

### C. No hardware ownership

Tumhe physical servers khareedne, cool karne ya repair karne ki zarurat nahi.

### Cloud Cost Trap

Cloud automatically cheaper nahi hota.

Example: Tumne project ke liye VM rent ki aur holidays mein band karna bhool gaye. Machine use nahi ho rahi, lekin charges generate ho sakte hain.

**Exam point:** Cloud is easy to start with, but unused running resources can increase cost.

Common mistakes:
- Cloud ko always cheap samajhna.
- Unused machines running chhod dena.
- Simple project ke liye unnecessarily VM lena.
- API keys/passwords code mein hard-code karna.

## 5. Student Deployment Options

Lecture mein do options diye gaye hain:

### Hugging Face Spaces
- Application repository push karo.
- Hugging Face application host karta hai.
- Public address milta hai.

### Render
- Git repository connect karo.
- Render application build karta hai.
- Application host aur run karta hai.

Free-tier limits change ho sakti hain.

## 6. Deployment ka actual process

```text
Push code to Git
       ↓
Host builds application
       ↓
Host starts service
       ↓
Public web address generated
```

Host ko mainly 2 cheezein chahiye:

### A. requirements.txt

Isme required Python packages hote hain.

```text
fastapi
uvicorn
scikit-learn
```

### B. Start Command

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

| Part | Meaning |
|---|---|
| uvicorn | Starts ASGI server |
| app:app | app.py file, app FastAPI object |
| 0.0.0.0 | Listen on all network interfaces |
| $PORT | Port assigned by hosting provider |

### 127.0.0.1 vs 0.0.0.0

- `127.0.0.1`: Service sirf local loopback interface par listen karti hai.
- `0.0.0.0`: Service all available network interfaces par listen karti hai.

Hosted application ke liye generally `0.0.0.0` use karte hain, taaki host service tak pahunch sake.

### $PORT kyun?

Provider apni taraf se port assign kar sakta hai. Isliye hard-code 8000 nahi karna chahiye.

```bash
--port $PORT
```

## 7. Four-item Pre-deployment Checklist

Deploy karne se pehle check karo:

1. requirements.txt mein saari required dependencies hain.
2. Application `0.0.0.0` par bind karti hai aur host ka port use karti hai.
3. Secrets environment variables se read ho rahe hain.
4. `/health` endpoint successfully respond karta hai.

### Common errors

| Mistake | Problem |
|---|---|
| Hard-coded port 8000 | Host different port assign kar sakta hai |
| 127.0.0.1 | External requests service tak nahi pahunchengi |
| Large model file | Hosting file-size limits |
| Free service sleeping | First request slow ho sakti hai |

**Cold Start:** Free service idle hone par sleep kar sakti hai. Wake up hone ke baad first request ko extra time lag sakta hai.

## 8. Managed ML Services

Large cloud providers complete ML platforms provide karte hain.

| Provider | Service |
|---|---|
| Google Cloud | Vertex AI |
| AWS | SageMaker |
| Microsoft Azure | Azure Machine Learning |

Ye services provide kar sakti hain:
- Model training
- Model registry
- Model endpoints
- Monitoring
- Access control

### Advantages vs Disadvantages

| Advantages | Disadvantages |
|---|---|
| Infrastructure support | Less internal control |
| Scaling | Provider dependency |
| Audit trails | Portability issues |
| Access control | Vendor lock-in |
| Engineering time saved | Some platform-specific code |

## 9. Vendor Lock-in

**Vendor lock-in means becoming dependent on one cloud provider's proprietary services, making it difficult and expensive to move to another provider.**

Example:

Company ne apna complete ML pipeline ek provider ke special APIs par banaya. Ab doosre provider par move karna hai, toh kaafi code rewrite karna padega.

### How to reduce vendor lock-in?

1. Standard model formats use karo.
2. Training code normal machine par bhi runnable rakho.
3. Containers use karo.
4. Completely provider-specific APIs par dependent mat raho.

**Why open-source tools first?**

MLflow, FastAPI aur Docker samajhne se pata chalta hai ki managed services internally kya kaam kar rahi hain.

### L15 — 2-mark quick revision

- Cloud: Computing resources rented from a provider.
- Uptime: Service availability.
- Elasticity: Resources adjust according to demand.
- IaaS: Rent machine, manage most setup yourself.
- PaaS: Provide code, platform manages infrastructure.
- Model Service: Provider manages model serving.
- Vendor lock-in: Difficulty moving from one provider to another.
- Cold start: First request takes longer after sleeping service wakes up.

---

# LECTURE 17 — DOCKER FUNDAMENTALS

## 1. Docker ki zarurat kyun hai?

Imagine tumne apne laptop par ML application banayi.

Tumhare system par:
- Python 3.11
- scikit-learn 1.9
- FastAPI
- Uvicorn

Application perfectly chalti hai.

Ab friend ko code diya. Uske laptop par Python 3.9 aur different library versions hain.

Application crash kar sakti hai.

Is problem ko kehte hain:

**"It works on my machine" problem.**

## 2. Docker kya hai?

**Docker is a platform used to package and run applications inside containers.**

Container ke andar application ke saath required environment bhi package hota hai:

- Application code
- Libraries
- Dependencies
- Configuration
- Runtime environment

Isse application different machines par consistently run kar sakti hai.

### Tiffin analogy

Ghar par tiffin pack karke college le jaate ho. College ki kitchen mein dobara food prepare karne ki zarurat nahi.

Similarly Docker container application aur required environment saath lekar chalta hai.

## 3. Container vs Virtual Machine

Dono isolation provide karte hain, lekin architecture different hai.

### Virtual Machine

VM apna complete guest operating system run karti hai.

```text
Physical Hardware
       ↓
Host OS
       ↓
Hypervisor
       ↓
Guest OS
       ↓
Application + Libraries
```

### Container

Container host operating system ka kernel share karta hai.

```text
Physical Hardware
       ↓
Host OS
       ↓
Docker Engine
       ↓
Container 1     Container 2
   App             App
 Libraries       Libraries
```

### Comparison

| VM | Container |
|---|---|
| Separate guest OS | Shares host kernel |
| Generally larger | Generally lightweight |
| Usually slower startup | Usually faster startup |
| Higher overhead | Lower overhead |
| Virtualized machine isolation | Process/container isolation |

**Exam line:** A container is not a complete mini-VM because it shares the host operating system kernel.

## 4. Docker Architecture

Docker ke 3 main components:

### A. Docker Client

User Docker commands deta hai.

```bash
docker build
docker run
docker pull
```

Client commands Docker daemon ko send karta hai.

### B. Docker Daemon

Actual Docker operations perform karta hai.

Manages:
- Images
- Containers
- Networks
- Volumes

### C. Docker Registry

Docker images store aur distribute karta hai.

Example: Docker Hub.

**Memory trick:**
- Client = Commands deta hai.
- Daemon = Operations karta hai.
- Registry = Images store karti hai.

## 5. Image vs Container

### Docker Image

**An image is a saved, read-only template used to create containers.**

### Docker Container

**A container is a running instance of a Docker image.**

Analogy:
- Image = Recipe
- Container = Recipe se bana hua meal

One image se multiple containers create ho sakte hain.

| Image | Container |
|---|---|
| Template | Running instance |
| Read-only layers | Has writable layer |
| Creates containers | Runs application |
| Stored in registry | Runs on Docker Engine |

## 6. Docker Image Layers and Caching

Docker image multiple layers se milkar banti hai.

Example Dockerfile:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

Conceptual layers:

```text
Python base image
       ↓
Working directory
       ↓
requirements.txt
       ↓
Installed dependencies
       ↓
Application code
```

### Docker Layer Caching

Docker unchanged layers ko reuse kar sakta hai.

Example:
1. First build mein dependencies install hui.
2. Tum sirf app.py change karte ho.
3. Dobara image build karte ho.
4. Docker dependency layer reuse kar leta hai.
5. Sirf changed application-code layer process hoti hai.

Time save hota hai.

### Best practice

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

Dependencies pehle copy/install karo, application code baad mein.

Reason: Dependencies generally kam frequently change hoti hain.

## 7. Dockerfile

**A Dockerfile is a text file containing instructions to build a Docker image.**

Important instructions:

| Instruction | Meaning |
|---|---|
| FROM | Select base image |
| WORKDIR | Set working directory |
| COPY | Copy files |
| RUN | Execute command during image build |
| EXPOSE | Document intended container port |
| CMD | Default startup command |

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

Easy explanation:

- `FROM`: Python base image select.
- `WORKDIR`: Container ke andar `/app` directory.
- `COPY`: Files image mein copy.
- `RUN`: Build time par dependencies install.
- `EXPOSE`: Application ka intended port document.
- `CMD`: Container start hone par application run.

**Important difference:**
- RUN = Image build ke time execute.
- CMD = Container start hone par default command.

### EXPOSE vs -p

- `EXPOSE 8000`: Intended container port document karta hai.
- `-p 8000:8000`: Host port ko container port se map/publish karta hai.

EXPOSE alone port ko host par publish nahi karta.

## 8. Docker Build Command

```bash
docker build -t delivery-api:v1 .
```

| Part | Meaning |
|---|---|
| docker build | Build image |
| -t | Assign image name/tag |
| delivery-api | Image name |
| v1 | Image tag |
| . | Current directory = build context |

**Build Context:** Files/directories ka set jise Docker image build karte time access kar sakta hai.

### .dockerignore

Ye batata hai ki build context se kaunse files exclude karne hain.

```text
.venv/
__pycache__/
.git/
*.ipynb
data/
```

Benefits:
- Unnecessary files avoid.
- Build context smaller.
- Build faster.
- Sensitive/unnecessary files include hone ka risk kam.

### L17 — 2-mark quick revision

- Docker: Packages and runs applications in containers.
- Image: Read-only template.
- Container: Running instance of image.
- Dockerfile: Image build instructions.
- Docker daemon: Performs Docker operations.
- Registry: Stores and distributes images.
- Build context: Files accessible during build.
- Layer caching: Reuses unchanged layers.
- Container vs VM: Container shares host kernel; VM has guest OS.

---

# LECTURE 18 — BUILD, RUN, PUSH

Lecture 17 mein Docker concepts samjhe. Ab actual delivery prediction application ko Docker mein package karenge.

## 1. Project Structure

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

| File | Purpose |
|---|---|
| app.py | FastAPI application |
| model.joblib | Trained ML model |
| requirements.txt | Required libraries |
| Dockerfile | Image build instructions |
| .dockerignore | Excluded files |
| data/ | Training data |

**Important:** Prediction ke liye trained model chahiye, complete training dataset usually nahi.

## 2. Dependency Pinning

Suppose model scikit-learn 1.9.0 se train hua tha.

Lekin Docker image mein scikit-learn 1.6.1 install ho gaya.

Model load karte time compatibility warning/error aa sakta hai.

### Solution: Pin versions

```text
fastapi==0.116.1
uvicorn==0.35.0
scikit-learn==1.9.0
joblib==1.5.1
```

**Dependency pinning means specifying exact package versions so that the environment can be reproduced consistently.**

Benefits:
- Version mismatch kam hota hai.
- Reproducible builds.
- Compatibility problems reduce.

## 3. Dockerfile for Delivery API

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Same order important hai:

1. Requirements copy.
2. Dependencies install.
3. Application code copy.

Agar sirf app.py change hua toh dependency layer cache se reuse ho sakti hai.

## 4. .dockerignore

```text
data/
__pycache__/
*.pyc
.venv/
.git/
mlruns/
*.ipynb
```

Why?
- Training data serving ke liye generally unnecessary.
- Python cache unnecessary.
- Local virtual environment unnecessary.
- Git history unnecessary.
- MLflow local experiment files unnecessary.
- Notebooks unnecessary.

**model.joblib ko include karna hai**, kyunki API prediction ke liye use karegi.

## 5. Build Docker Image

```bash
docker build -t delivery-api:0.1 .
```

Build ke time:
1. Base Python image use hoti hai.
2. Working directory set hoti hai.
3. Requirements copy hote hain.
4. Dependencies install hoti hain.
5. Application files copy hoti hain.

First build slow ho sakta hai because dependencies download/install hoti hain.

Next build mein unchanged layers cache se reuse ho sakti hain.

## 6. Run Docker Container

```bash
docker run -d -p 8000:8000 --name delivery-api delivery-api:0.1
```

| Flag | Meaning |
|---|---|
| docker run | Create and start container |
| -d | Background/detached mode |
| -p 8000:8000 | Host-to-container port mapping |
| --name | Container name |
| delivery-api:0.1 | Image used |

### Port Mapping

Format:

```text
-p HOST_PORT:CONTAINER_PORT
```

Example:

```bash
-p 8000:8000
```

Host port 8000 ka traffic container port 8000 par forward hoga.

**EXPOSE vs -p:**
- EXPOSE documents intended port.
- -p actually publishes/maps port.

## 7. Container Testing

### Health endpoint

```bash
curl http://localhost:8000/health
```

Example:

```json
{
  "status": "ok",
  "model_loaded": true
}
```

### Prediction endpoint

Prediction ke liye POST request:

```bash
curl -X POST http://localhost:8000/predict \
-H "Content-Type: application/json" \
-d '{"distance_km":4.2,"prep_time_min":15,"traffic_level":2,"rain":0}'
```

Example response:

```json
{
  "delivery_min": 35.4,
  "model_version": "1.0.0"
}
```

**Common mistake:** Browser mein `/predict` directly open karne par GET request jaati hai, jabki endpoint POST expect karta hai.

Use curl POST or FastAPI `/docs`.

## 8. Docker Image Naming and Tags

Format:

```text
registry/username/repository:tag
```

Example:

```text
docker.io/username/delivery-api:0.1
```

- docker.io = Registry
- username = Docker Hub username
- delivery-api = Repository/image name
- 0.1 = Version tag

### Tag kya hai?

Tag image ka named version identify karta hai.

```text
delivery-api:0.1
delivery-api:0.2
delivery-api:1.0
```

Tag command:

```bash
docker tag delivery-api:0.1 username/delivery-api:0.1
```

**Important:** Tagging new image copy create nahi karta. Same image ID ko ek aur name/reference milta hai.

## 9. Docker Hub Push and Pull

### Step 1: Login

```bash
docker login
```

### Step 2: Push

```bash
docker push username/delivery-api:0.1
```

Image registry par upload ho jaati hai. Docker image layers upload karta hai; existing layers reuse ho sakti hain.

### Step 3: Another machine par pull

```bash
docker pull username/delivery-api:0.1
```

### Step 4: Run

```bash
docker run -d -p 8000:8000 username/delivery-api:0.1
```

Same packaged application doosri machine par run ho sakti hai.

### Complete workflow

```text
Dockerfile + Application
          ↓
        BUILD
          ↓
      Docker Image
          ↓
         RUN
          ↓
      Test Container
          ↓
         TAG
          ↓
        LOGIN
          ↓
         PUSH
          ↓
       Docker Hub
          ↓
         PULL
          ↓
    Another Machine
```

**Remember:** Push and pull images, not containers.

## 10. Image ke andar kya hona chahiye?

### Inside image
- Application code
- Required libraries
- Trained model
- Runtime files
- Start command

### Outside image
- Training dataset
- Passwords and secrets
- Machine-specific settings
- Temporary logs and outputs

**Memory trick: Ship the model, not the textbook.**

### Secrets Dockerfile mein kyun nahi?

Bad:

```dockerfile
ENV DB_PASSWORD=secret123
```

Image layers inspect ki ja sakti hain aur secret expose ho sakta hai.

Better: Runtime par environment variable pass karo.

```bash
docker run -d \
-p 8000:8000 \
-e DB_PASSWORD="your_password" \
delivery-api:0.1
```

Production mein proper secret manager use karna better hai.

## 11. Important Docker Commands

| Command | Purpose |
|---|---|
| docker build -t name:tag . | Build image |
| docker images | List images |
| docker run -d -p 8000:8000 image | Run container |
| docker ps | Running containers |
| docker logs name | Container logs |
| docker exec name ls /app | Run command inside container |
| docker tag old new | Add image tag/name |
| docker login | Login to registry |
| docker push image | Upload image |
| docker pull image | Download image |
| docker rm -f name | Force remove container |
| docker rmi image:tag | Remove image |

### Common errors

- Docker daemon not running → Start Docker Engine/Desktop.
- Port already allocated → Use another host port or stop old container.
- Container exits → Check `docker logs`.
- `/predict` fails in browser → Browser sends GET; use POST.
- Push denied → Check login and image username.
- Image too large → Use `.dockerignore`.
- Dependency warning → Pin compatible versions.

### L18 — 2-mark quick revision

- Dependency pinning: Exact library versions specify karna.
- docker build: Image create karta hai.
- docker run: Container create/start karta hai.
- -d: Background mode.
- -p: Port mapping.
- docker tag: Adds another image reference.
- docker push: Upload image.
- docker pull: Download image.
- .dockerignore: Excludes unnecessary build-context files.

---

# LECTURE 19 — NETWORKS, VOLUMES AND LIFECYCLE

Ab humare paas multiple containers hain. Unhe communicate bhi karna hai aur data preserve bhi karna hai.

## 1. Docker Networking

**A Docker network is a private network that allows connected containers to communicate with each other.**

Example:

```text
API Container
      |
      | communicates
      ↓
MLflow Container
```

API ko MLflow se baat karni hai.

Address:

```text
http://mlflow:5000
```

### Container name kaise work karta hai?

Docker network ke andar DNS functionality provide karta hai.

DNS hostname ko IP address mein resolve karta hai.

```text
API requests http://mlflow:5000
              ↓
Docker DNS resolves "mlflow"
              ↓
Correct container IP found
              ↓
Connection established
```

### IP address ke bajaye name kyun?

Container restart hone par IP change ho sakta hai. Container name use karne se IP hard-code nahi karna padta.

## 2. localhost inside a Container

Ye exam ka bahut important trap hai.

Suppose API container ko MLflow access karna hai.

Wrong:

```text
http://localhost:5000
```

Correct:

```text
http://mlflow:5000
```

Why?

**localhost always refers to the current container when the request is made from inside that container.**

| Request location | localhost means |
|---|---|
| API container | API container |
| MLflow container | MLflow container |
| Host machine | Host machine |

Memory trick: **localhost = myself.**

Dusre container ko access karne ke liye uska container name use karo.

## 3. Create Docker Network

Step 1:

```bash
docker network create delivery-net
```

Step 2: MLflow container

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

Step 3: API container

```bash
docker run -d \
--name api \
--network delivery-net \
-p 8000:8000 \
gtiiitl/delivery-api:0.1
```

Dono same network par hain, isliye API MLflow ko `http://mlflow:5000` se access kar sakti hai.

Important flags:
- `--name`: Container name.
- `--network`: Network attach.
- `-p`: Port mapping.
- `-d`: Background mode.

**Security:** Unnecessary ports publish mat karo. Database port ko publicly expose karne ki zarurat usually nahi hoti.

## 4. Docker Volume — Persistent Storage

### Problem

Suppose:
1. MLflow container starts.
2. Experiment run log hota hai.
3. Data container ke writable filesystem layer mein store hota hai.
4. Container delete kar diya.
5. New container create kar diya.

Old data kya hoga?

**Container ke writable layer mein stored data container delete hone par lost ho jaata hai.**

### Docker Volume kya hai?

**A Docker volume is storage managed by Docker that exists independently of a container.**

Container delete ho sakta hai, lekin volume ka data survive kar sakta hai.

Analogy:
- Container = Gas stove.
- Volume = Gas cylinder.
- Stove replace ho sakta hai, cylinder reuse kar sakte ho.

```text
Container 1
     ↓
Docker Volume
     ↓
Container deleted
     ↓
Container 2
     ↓
Same existing data
```

## 5. Volume vs Bind Mount

### Docker Volume

Docker-managed storage.

```bash
-v mlflow-data:/data
```

- `mlflow-data` = Volume name.
- `/data` = Path inside container.

Use: Database files, MLflow tracking data, persistent application data.

### Bind Mount

Host machine ka specific folder container mein map hota hai.

```bash
-v ./app:/app
```

- `./app` = Host folder.
- `/app` = Container folder.

Use: Development, local code editing.

### Comparison

| Volume | Bind Mount |
|---|---|
| Managed by Docker | Uses host folder/path |
| Docker manages location | User specifies host path |
| Good for persistent application data | Good for development/code editing |
| mlflow-data:/data | ./app:/app |

**Memory trick:**
- Real application data → Volume.
- Development code editing → Bind mount.

## 6. Create and Attach Volume

Step 1:

```bash
docker volume create mlflow-data
```

Step 2:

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

Important:

```bash
-v mlflow-data:/data
```

MLflow database `/data/mlflow.db` par store hogi, aur `/data` named volume se connected hai.

### Four slashes in sqlite URI

```text
sqlite:////data/mlflow.db
```

Ye SQLite URI mein absolute path `/data/mlflow.db` represent karta hai.

## 7. Volume vs Backup

Volume container delete hone par data preserve karta hai.

Lekin volume generally same machine par hota hai.

Agar machine/disk fail ho gayi toh volume bhi lost ho sakta hai.

**Volume is not a backup.**

Backup separately store karna chahiye.

Common mistakes:
- Important data sirf container mein rakhna.
- Bind mount se application files hide kar dena.
- Unused volumes clean na karna.
- Volume ko backup samajhna.

## 8. Container Lifecycle

### A. docker ps

```bash
docker ps
```

Only running containers.

### B. docker ps -a

```bash
docker ps -a
```

Running + stopped containers.

**Exam trap:** Crashed container `docker ps` mein nahi dikhega, lekin `docker ps -a` mein dikhega.

### C. docker stop

```bash
docker stop api
```

Container stop hota hai, delete nahi.

### D. docker start

```bash
docker start api
```

Same existing stopped container start hota hai.

**stop vs start:** Stop stops; start starts the same existing container. Dono delete nahi karte.

### E. Exited (0) vs Exited (1)

| Exit Code | Meaning |
|---|---|
| Exited (0) | Successful/clean exit |
| Exited (1) | Error/unsuccessful exit |

### F. docker logs

```bash
docker logs api
```

Container ke output/error messages show karta hai.

Example:

```text
ModuleNotFoundError: No module named 'fastapi'
```

Isse pata chalta hai dependency missing hai.

Logs = Container ki diary.

### G. docker exec

```bash
docker exec api ls /app
```

Running container ke andar command execute karta hai.

Interactive shell:

```bash
docker exec -it api sh
```

Uses:
- Files inspect.
- Debugging.
- Database location check.
- Container ke andar commands run.

### H. docker rm

```bash
docker rm api
```

Stopped container delete karta hai.

Forcefully:

```bash
docker rm -f api
```

Container ke writable layer ka data delete ho sakta hai. Separately attached named volume survive karta hai, jab tak volume separately remove na ho.

### I. docker system df

```bash
docker system df
```

Docker images, containers, volumes aur build cache ka disk usage show karta hai.

### J. docker container prune

```bash
docker container prune
```

All stopped containers remove karta hai.

```bash
docker container prune -f
```

Confirmation prompt skip karta hai.

**Warning:** Shared machine par teammates ke stopped containers bhi delete ho sakte hain.

## 9. Crashed Container ko Debug kaise karein?

Suppose container:

```text
Exited (1)
```

Teammate directly `docker rm -f api` run karna chahta hai.

Ye first step nahi hona chahiye.

Correct process:

### Step 1: Logs check karo

```bash
docker logs api
```

Look for:
- Missing dependencies.
- Invalid configuration.
- Application exceptions.
- Port/startup errors.

### Step 2: Status check karo

```bash
docker ps -a
```

Container name, exit status aur exit code check karo.

### Step 3: Root cause fix karo

Error fix karne ke baad container recreate/rebuild karo.

**Exam line:** Always inspect logs before removing or rebuilding a failed container.

### Important lifecycle differences

| Command | Meaning |
|---|---|
| stop | Stops one container, keeps it |
| start | Starts existing stopped container |
| rm | Deletes container |
| prune | Deletes all stopped containers |
| logs | Reads output/errors |
| exec | Runs command inside container |
| ps | Running containers |
| ps -a | All containers |

### L19 — 2-mark quick revision

- Docker Network: Container communication.
- localhost: Current container.
- Container name: Used to access another container.
- Volume: Persistent Docker-managed storage.
- Bind mount: Host folder mapped into container.
- docker ps: Running containers.
- docker ps -a: All containers.
- docker logs: Debugging output.
- docker exec: Command inside running container.
- Exited (0): Successful exit.
- Exited (1): Error exit.
- Volume is not backup.

---

# LECTURE 20 — DOCKER COMPOSE

## 1. Docker Compose kya hai?

Abhi tak hum manually individual containers run kar rahe the.

Real application mein multiple services ho sakti hain:

1. FastAPI — Prediction API.
2. MLflow — Experiment tracking.

Har container ko manually start/configure karna inconvenient hai.

**Docker Compose allows us to define and manage multiple containers, networks and volumes using a single YAML file.**

Main file:

```text
compose.yaml
```

Analogy: Restaurant mein kitchen aur billing counter ko individually start karne ke bajaye manager ek instruction deta hai: "Start the restaurant."

## 2. Compose File ke Components

### A. Services

Service application component ko represent karti hai.

```yaml
services:
  api:
    image: delivery-api:0.1

  mlflow:
    image: ghcr.io/mlflow/mlflow:v3.15.1
```

Yahan api aur mlflow two services hain.

**Important:** Service name automatically Compose network ke andar hostname ban jaata hai.

API MLflow ko access kar sakti hai:

```text
http://mlflow:5000
```

### B. image vs build

| image | build |
|---|---|
| Existing image use karta hai | Dockerfile se image build karta hai |
| Local ya registry image | Source/build context required |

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

```yaml
ports:
  - "8000:8000"
```

Format: `HOST_PORT:CONTAINER_PORT`

### D. Volumes

```yaml
volumes:
  - mlflow-data:/data
```

Persistent storage provide karta hai.

## 3. Important Compose Commands

| Command | Purpose |
|---|---|
| docker compose up -d | Complete stack background mein start |
| docker compose ps | Service/container status |
| docker compose logs | Service logs |
| docker compose exec api bash | API container ke andar command |
| docker compose down | Containers and network remove |
| docker compose down -v | Named volumes bhi remove |

**Most important exam trap:**

- `docker compose down` → Named volumes normally survive.
- `docker compose down -v` → Named volumes bhi delete ho jaate hain.

## 4. Compose Networking

Compose automatically services ke liye shared network create karta hai.

API access karegi:

```text
http://mlflow:5000
```

`localhost` use nahi karna because localhost current container ko refer karta hai.

Containers same network par service names use karke communicate kar sakte hain. Host par port publish karna zaroori nahi, agar service sirf internal communication ke liye hai.

**Security:** Sirf required ports publish karo.

## 5. Started vs Ready

Suppose API ko MLflow ki zarurat hai.

MLflow container start ho gaya, lekin application database load kar rahi hai.

API immediately request bhejti hai toh fail ho sakti hai.

Difference:

- **Started:** Container process start ho gaya.
- **Ready/Healthy:** Application request handle karne ke liye ready hai.

### Health Check

Health check periodically verify karta hai ki application healthy hai.

Example:

```yaml
depends_on:
  mlflow:
    condition: service_healthy
```

API ko MLflow healthy hone tak wait karna chahiye.

**Important:** `depends_on` alone generally startup order control karta hai. Readiness verify karne ke liye health check chahiye.

## 6. Environment Variables and Secrets

Passwords/API keys ko compose.yaml mein hard-code nahi karna.

Example:

```yaml
services:
  api:
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
```

Value `.env` file mein rakho.

Important:
- `.env` ko `.gitignore` mein add karo.
- Password/API key GitHub par commit mat karo.
- Secrets public Docker images mein bake mat karo.
- Production mein secret manager use karo.

## 7. Compose Limitations

Docker Compose mainly one machine par application stack manage karne ke liye suitable hai.

It does not provide complete multi-machine orchestration, cluster-wide scaling and high availability.

Large production orchestration ke liye Kubernetes use hota hai.

### L20 — 2-mark quick revision

- Docker Compose: Multiple containers managed through YAML.
- Service: Application component.
- image: Existing image.
- build: Build using Dockerfile.
- ports: Host-container port mapping.
- volumes: Persistent data.
- Service name: Internal hostname.
- Health check: Application readiness.
- down: Named volumes preserved.
- down -v: Named volumes deleted.

---

# LECTURE 21 — PIPELINES AND LOGGING

Is lecture mein two major concepts hain:
1. Pipelines.
2. Logging.

## 1. Pipeline kya hota hai?

**A pipeline is a named, ordered sequence of steps written in code so that the process can be rerun and audited.**

Analogy: Cooking recipe.

1. Ingredients collect.
2. Clean.
3. Prepare.
4. Cook.
5. Serve.

Agar recipe written hai, toh same process dobara follow kar sakte hain.

Similarly ML pipeline ML workflow ke steps define karti hai.

### Two major benefits

**A. Reproducibility:** Same process dobara execute kar sakte hain.

**B. Auditability:** Check kar sakte hain kya run hua, kab hua aur kis configuration/data ke saath.

Notebook mein manually cells run karna proper pipeline nahi hai. Steps code mein defined hone chahiye.

## 2. Three Pipelines of ML Project

Ye exam ke liye very important hai.

### A. Data Pipeline

```text
Collect → Validate → Version
```

1. Fresh data collect.
2. Schema, types, ranges and columns validate.
3. DVC se dataset version.

Output: Validated and versioned dataset.

Example: Expected columns `distance_km`, `traffic_level`, `delivery_time`. Agar required column missing hai, validation fail honi chahiye.

### B. Model Pipeline

```text
Train → Track → Register
```

1. Model train.
2. MLflow se experiments track.
3. Winning model register.

MLflow records:
- Parameters.
- Metrics like MAE.
- Artifacts.

Champion alias registry mein selected preferred model ko identify kar sakta hai.

Output: Registered and versioned model.

### C. Deploy Pipeline

```text
Build → Compose Up → Smoke Test
```

1. Docker image build.
2. Image registry mein push.
3. Docker Compose se services start.
4. `/health` test.
5. Known prediction test.

Output: Running and verified application.

### Tool Mapping — Must Remember

| Tool | Pipeline |
|---|---|
| DVC | Data |
| Schema validation | Data |
| MLflow Tracking | Model |
| Model Registry | Model |
| Docker Build | Deploy |
| Docker Compose | Deploy |
| Smoke Test | Deploy |

## 3. Three Pipelines Separate kyun?

Suppose new data se model retrain karna hai.

Humein unnecessary MLflow infrastructure ya unrelated services ko rebuild/restart nahi karna chahiye.

Separate pipelines se:
- Responsibilities clear hoti hain.
- Debugging easy.
- Reproducibility better.
- Independent execution possible.
- Automation easy.

Training ko unnecessarily API container ke andar mix nahi karna chahiye.

## 4. Logging kya hai?

**Logging is the process of recording application events, errors and operational information for debugging and monitoring.**

Analogy: Application ki diary.

Diary mein record hota hai kya hua, kab hua aur kis wajah se hua.

## 5. Four Components of Log Record

| Component | Meaning |
|---|---|
| Timestamp | Kab hua? |
| Log Level | Kitna serious tha? |
| Logger/Module | Kahan hua? |
| Message/Details | Kya hua? |

Example:

```text
2026-12-20 INFO delivery.api
prediction served: distance_km=4.2 duration_ms=11 model=1.0.0
```

## 6. Five Logging Levels

| Level | Meaning | Example |
|---|---|---|
| DEBUG | Detailed developer information | Feature row created |
| INFO | Normal operation | Prediction served |
| WARNING | Unusual situation, service continues | Traffic near limit |
| ERROR | Operation failed | Invalid request |
| CRITICAL | Serious failure | Model missing at startup |

Severity order:

```text
DEBUG → INFO → WARNING → ERROR → CRITICAL
```

Production mein generally INFO and above record kiya jaata hai.

## 7. print() vs Logging

`print()` simple output deta hai, lekin production monitoring ke liye sufficient nahi.

Problems:
1. Proper severity levels nahi.
2. Structured timestamps nahi.
3. Logger/module information nahi.
4. Search and monitoring difficult.

Python logging:

```python
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Prediction served")
logging.warning("Traffic near limit")
logging.error("Invalid request")
```

### Never Ignore Errors

Wrong:

```python
try:
    predict()
except:
    pass
```

Ye error silently hide kar deta hai.

Correct approach: Exception ko log karo aur properly handle karo.

**Security:** Passwords, API keys, customer phone numbers ya addresses logs mein nahi likhne chahiye.

## 8. Logging in Containers

Containers ko generally logs stdout/stderr par send karne chahiye, sirf internal file mein nahi.

Why?

Container delete hone par writable layer aur internal log file disappear ho sakti hai.

- stdout = Standard Output.
- stderr = Standard Error.

Docker in outputs ko capture kar sakta hai.

Command:

```bash
docker compose logs api
```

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

Central logging system logs ko search/analyse karne deta hai.

### Alerts

Har log par alert nahi banana chahiye.

Example: Agar 5 minutes mein ERROR logs 1% se zyada ho jaayein toh alert generate ho sakta hai.

Too many alerts = Noise.

Too few alerts = Important failures miss ho sakti hain.

### L21 — 2-mark quick revision

- Pipeline: Written, ordered and repeatable steps.
- Reproducibility: Same process repeat karna.
- Auditability: Process history check karna.
- Data: Collect → Validate → Version.
- Model: Train → Track → Register.
- Deploy: Build → Compose Up → Smoke Test.
- Log: Timestamp + Level + Logger + Message.
- Levels: DEBUG → INFO → WARNING → ERROR → CRITICAL.
- Containers: stdout/stderr.
- View logs: `docker compose logs api`.

---

# LECTURE 22 — KUBERNETES

## 1. Kubernetes ki zarurat kyun hai?

Suppose delivery prediction application running hai.

Suddenly:
- Traffic 3 times increase ho gaya.
- One container crash ho gaya.
- Machine maintenance mein chali gayi.

Ab manually containers restart, new copies create aur workloads distribute karne padenge.

Ye difficult hai.

**Kubernetes is a container orchestration platform that automatically manages containers across multiple machines.**

Analogy: Restaurant manager.

- Worker absent → Replacement arrange.
- Counter busy → Extra workers assign.
- Work distribute → Different stations.

Kubernetes containers ke saath similar management karta hai.

## 2. Orchestration kya hai?

**Orchestration means automatically starting, restarting, replacing and managing containers according to the desired configuration.**

### Desired State vs Actual State

Suppose:

```text
Desired State = 3 Pods
Actual State  = 2 Pods
```

Kubernetes difference detect karke desired state restore karne ki koshish karta hai.

- Desired State = Jo chahiye.
- Actual State = Jo currently running hai.
- Reconciliation = Difference detect/fix karna.

### Declarative vs Imperative

| Imperative | Declarative |
|---|---|
| How to do it batata hai | Final state batata hai |
| Start one container | Maintain 3 replicas |
| Individual actions | Desired outcome |

Kubernetes primarily declarative approach follow karta hai.

## 3. Docker Compose vs Kubernetes

| Docker Compose | Kubernetes |
|---|---|
| Mainly one machine | Multiple machines |
| Small application stacks | Cluster orchestration |
| Simple management | Advanced management |
| Scaling generally configured manually | Supports automated scaling |
| Development/small projects | Production-oriented orchestration |

Important:
- Compose small projects/development ke liye suitable.
- Kubernetes large-scale orchestration ke liye useful.
- Kubernetes slow ML model ko automatically faster nahi banata.
- Kubernetes Docker image build karne ko replace nahi karta.

## 4. Kubernetes Cluster

**A cluster is a group of machines managed together by Kubernetes.**

Two main parts:

### A. Control Plane

Kubernetes ka brain/management office.

Cluster manage karta hai aur decisions leta hai.

### B. Worker Nodes

Machines jahan application workloads actually run hote hain.

Memory trick:
- Control Plane = Makes decisions.
- Worker Node = Runs workloads.

## 5. Control Plane Components

### A. API Server

Kubernetes ka front desk.

Requests/instructions API Server se pass hote hain.

### B. etcd

Cluster state and configuration store karta hai.

Analogy: Kubernetes ki notebook/database.

**Important:** etcd ka backup zaroori hai. Backup ke bina etcd lost ho gaya toh stored cluster state lost ho sakti hai.

Running containers necessarily immediately stop nahi honge, lekin cluster management/recovery seriously affect ho sakti hai.

### C. Scheduler

Decide karta hai ki newly created Pod kis worker node par run hoga.

Example:
- Node 1 ke paas sufficient resources.
- Node 2 ke paas insufficient resources.

Scheduler suitable node select karega.

### D. Controller Manager

Controllers desired state aur actual state monitor karte hain aur difference correct karte hain.

Example:
- Desired Pods = 3.
- Running Pods = 2.
- Controller mechanism replacement create karne ki koshish karega.

### Control Plane Table

| Component | Work | Analogy |
|---|---|---|
| API Server | Receives requests | Front desk |
| etcd | Stores cluster state | Notebook |
| Scheduler | Selects node | Allocator |
| Controller Manager | Maintains desired state | Manager |

## 6. Worker Node Components

### A. kubelet

Control Plane ke saath communicate karta hai aur ensure karta hai ki node par Pods run karein.

### B. kube-proxy

Network traffic ko appropriate Pods tak pahunchane mein help karta hai.

### C. Container Runtime

Actually containers run karta hai.

Example: containerd.

| Component | Work |
|---|---|
| kubelet | Ensures Pods run |
| kube-proxy | Helps networking |
| Container Runtime | Runs containers |

**Most important line:** Control Plane decides; kubelet on each node does.

## 7. Pod kya hai?

**A Pod is the smallest deployable and schedulable unit in Kubernetes. It contains one or more containers that share networking and storage resources and run together on the same node.**

Analogy: Lunch tray.
- Tray = Pod.
- Food items = Containers.

Important:
1. Pod can contain one or more containers.
2. Usually one Pod contains one application container.
3. Same Pod ke containers network namespace share karte hain.
4. Same Pod ke containers localhost se communicate kar sakte hain.
5. Containers storage share kar sakte hain.
6. Entire Pod same node par run hota hai.

### Same Pod mein localhost kyun?

Because containers share the same network namespace.

Different Pods ke separate network namespaces hote hain.

## 8. Pods are Disposable

Suppose API Pod crash ho gaya.

Agar Deployment manage kar raha hai toh Kubernetes replacement Pod create kar sakta hai.

Important:
- New Pod old Pod nahi hota.
- Pod IP change ho sakta hai.
- Pod ke andar only stored data lost ho sakta hai.
- Important data persistent storage mein store karo.

### Cattle, Not Pets

Pods ko permanent machines ki tarah treat mat karo.

Old Pod ko repair karne ke bajaye Kubernetes replacement Pod create kar sakta hai.

## 9. API and Database Same Pod mein kyun nahi?

Suppose one Pod contains:
- API container.
- Database container.

Problems:

1. API ko 5 replicas chahiye, database ko 1. Same Pod mein rakhne se dono together scale honge.
2. Pod replace hone par dono containers ka lifecycle affect hoga.

**Correct approach:** API aur database ko separate Pods mein rakho taaki independently scale/restart ho sakein.

## 10. Pod vs Deployment

| Pod | Deployment |
|---|---|
| Runs one or more containers | Manages Pods |
| Smallest schedulable unit | Maintains desired replica count |
| Can be disposable | Creates replacement Pods |
| Actual workload unit | Pod manager |

Example: Tumhe 3 API Pods chahiye. Deployment ensure karta hai ki desired number of Pods running rahe.

Standalone Pods generally normal application workloads ke liye avoid kiye jaate hain because unhe Deployment replacement manage nahi karta.

### L22 — 2-mark quick revision

- Kubernetes: Container orchestration platform.
- Orchestration: Automatic container management.
- Cluster: Group of machines.
- Control Plane: Brain/decision maker.
- Worker Node: Runs workloads.
- API Server: Receives instructions.
- etcd: Stores cluster state.
- Scheduler: Selects node.
- Controller Manager: Maintains desired state.
- kubelet: Ensures Pods run.
- kube-proxy: Helps networking.
- Pod: Smallest schedulable unit.
- Deployment: Manages Pods.
- Cattle, not pets: Pods are disposable.

---

# LECTURE 23 — COMPLETE MODULE 3 CONNECTION

Lecture 23 mainly consolidates Lectures 17–22. Ismein naye concepts se zyada complete journey connect karni hai.

## 1. Complete Module Journey

| Lecture | Main achievement |
|---|---|
| L15 | Cloud deployment |
| L17 | Docker fundamentals |
| L18 | Build, run, tag, push |
| L19 | Networks and volumes |
| L20 | Docker Compose |
| L21 | Pipelines and logging |
| L22 | Kubernetes orchestration |
| L23 | Complete journey consolidation |

## 2. Docker Recap

- Docker application package karta hai.
- Image = Read-only template.
- Container = Running instance.
- Dockerfile = Build instructions.
- Layers = Build process ko efficient banate hain.

**Layer caching rule:** Less frequently changing files pehle, frequently changing files baad mein.

Agar sirf app.py change hua, dependency layer reuse ho sakti hai.

Agar requirements.txt change hua, dependency installation layer rebuild karni pad sakti hai.

## 3. Build, Run, Tag, Push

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

Another machine:

```bash
docker pull username/delivery-api:0.1
```

Image ke andar application code, libraries aur trained model rakho.

Training dataset, passwords, API keys, unnecessary notebooks aur local virtual environment exclude karo.

Secrets runtime par inject karo.

## 4. Networking and Volumes

### Networking

Same Docker network par containers names se communicate kar sakte hain.

```text
http://mlflow:5000
```

`localhost` = Current container.

### Volumes

Volume container ke writable layer ke bahar data store karta hai.

Container replacement ke baad bhi data survive kar sakta hai.

**Remember:** Container disposable hai, volume persistent storage hai.

## 5. Docker Compose

Compose services, networks aur volumes ko YAML file mein define karta hai.

```text
compose.yaml
```

Important:

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

- up -d = Stack start.
- ps = Status.
- logs = Logs.
- down = Containers and network remove; named volumes preserved.

## 6. Three MLOps Pipelines

| Pipeline | Steps | Output |
|---|---|---|
| Data | Collect → Validate → Version | Versioned dataset |
| Model | Train → Track → Register | Registered model |
| Deploy | Build → Compose Up → Smoke Test | Running application |

Har course tool in 3 lanes mein se kisi ek mein belong karta hai.

## 7. Logging

Good log record:

`Timestamp + Level + Logger + Message`

Containers stdout/stderr par logs send karte hain.

```bash
docker compose logs api
```

Docker captured output ko view/collect karne deta hai.

## 8. Kubernetes

Kubernetes cluster mein Pods manage karta hai.

Important concepts:
- Desired state.
- Actual state.
- Control Plane.
- Worker Nodes.
- Scheduler.
- kubelet.
- Pods.
- Deployments.

Compose application stack manage karta hai, Kubernetes cluster-level orchestration provide karta hai.

## 9. Module 3 ke baad humara project

Application ab:
1. Docker image mein package ho sakti hai.
2. Container registry se share ho sakti hai.
3. Networking se other containers se communicate kar sakti hai.
4. Volumes se data preserve kar sakti hai.
5. Docker Compose se start ho sakti hai.
6. Three pipelines mein organised ho sakti hai.
7. Logs se observe/debug ho sakti hai.
8. Kubernetes concepts se orchestrate ho sakti hai.

**Abhi human process start karta hai. Module 4 mein CI/CD is process ko automate karega.**

---

# MOST IMPORTANT EXAM DIFFERENCES

| Comparison | Correct distinction |
|---|---|
| Machine vs Platform | Machine requires more manual setup; platform manages much of it |
| Platform vs Model Service | Platform runs application code; model service manages model serving |
| Container vs VM | Container shares host kernel; VM has guest OS |
| Image vs Container | Image is template; container is running instance |
| RUN vs CMD | RUN executes during build; CMD runs when container starts |
| EXPOSE vs -p | EXPOSE documents port; -p publishes port |
| Build vs Run | Build creates image; run creates/starts container |
| Tag vs Push | Tag adds image reference; push uploads image |
| Volume vs Bind Mount | Docker-managed storage vs host-folder mapping |
| localhost vs Container Name | Current container vs another container |
| stop vs rm | Stop keeps container; rm deletes container |
| ps vs ps -a | Running only vs all containers |
| logs vs exec | Logs inspect output; exec runs command inside container |
| Volume vs Backup | Volume persists locally; backup should be stored separately |
| Compose vs Kubernetes | Single-machine stack management vs cluster orchestration |
| image vs build | Existing image vs build using Dockerfile |
| down vs down -v | Preserves named volumes vs removes named volumes |
| Started vs Ready | Process started vs application healthy |
| Pipeline vs Notebook | Written repeatable steps vs manual cell execution |
| Data vs Model Pipeline | Data preparation vs model training and registration |
| Model vs Deploy Pipeline | Model lifecycle vs application deployment |
| print vs logging | Simple output vs structured event recording |
| stdout vs internal log file | Captured container output vs file inside container |
| Control Plane vs Node | Makes decisions vs runs workloads |
| Scheduler vs kubelet | Selects node vs ensures Pod runs |
| Pod vs Node | Workload unit vs machine |
| Pod vs Deployment | Workload unit vs Pod manager |

---

# EXAM PATTERN BASED REVISION

Paper pattern: 6 × 2 marks, 3 × 6 marks (attempt 2), 2 × 8 marks.

## A. 2-Mark Questions — Definitions

In questions ke answers 2–3 lines mein prepare karo:

1. What is cloud computing?
2. Define uptime and elasticity.
3. What is vendor lock-in?
4. Differentiate IaaS and PaaS.
5. What is Docker?
6. Define Docker image and container.
7. What is Dockerfile?
8. What is Docker layer caching?
9. What is dependency pinning?
10. What is Docker build context?
11. What is a Docker network?
12. Why is localhost wrong for accessing another container?
13. What is a Docker volume?
14. Differentiate volume and bind mount.
15. What is Docker Compose?
16. What is a health check?
17. What is a pipeline?
18. Define reproducibility and auditability.
19. What is logging?
20. Name the five logging levels.
21. What is Kubernetes orchestration?
22. What is a Kubernetes cluster?
23. What is a Pod?
24. What is a Deployment?
25. What is etcd?

## B. 6-Mark Questions — Understand and Explain

### Q1. Explain Docker architecture and differentiate image and container.

Answer structure:
1. Docker definition.
2. Docker Client.
3. Docker Daemon.
4. Docker Registry.
5. Image definition.
6. Container definition and comparison.

### Q2. Explain Dockerfile and important instructions with an example.

Answer structure:
1. Dockerfile definition.
2. FROM, WORKDIR, COPY.
3. RUN, EXPOSE, CMD.
4. Example Dockerfile.
5. Explain layer caching.

### Q3. Explain Docker networking and volumes.

Answer structure:
1. Docker network definition.
2. Container name-based communication.
3. localhost meaning.
4. Volume definition.
5. Volume vs bind mount.
6. Why persistent storage is required.

### Q4. Explain Docker Compose and its important commands.

Answer structure:
1. Definition.
2. Services.
3. image vs build.
4. Ports and volumes.
5. Networking and health checks.
6. up, down and down -v.

### Q5. Explain three pipelines of an ML project.

Answer structure:
1. Pipeline definition.
2. Data: Collect → Validate → Version.
3. Model: Train → Track → Register.
4. Deploy: Build → Compose Up → Smoke Test.
5. Tool mapping.
6. Benefits: reproducibility and auditability.

### Q6. Explain logging and its importance in containers.

Answer structure:
1. Logging definition.
2. Four log record components.
3. Five logging levels.
4. print vs logging.
5. stdout/stderr.
6. Central logging and alerts.

### Q7. Explain Kubernetes architecture.

Answer structure:
1. Kubernetes definition.
2. Cluster.
3. Control Plane.
4. API Server, etcd, Scheduler, Controller Manager.
5. Worker Node.
6. kubelet, kube-proxy, Container Runtime.

## C. 8-Mark Questions — Scenario/Architecture

### Q1. A company wants to package its FastAPI ML application and run it on another machine. Explain the complete Docker workflow.

Write in this order:

1. Prepare application, model and requirements.
2. Pin dependency versions.
3. Write Dockerfile.
4. Create .dockerignore.
5. Build image using `docker build`.
6. Run container using `docker run -d -p`.
7. Test `/health` and `/predict`.
8. Tag and push image to Docker Hub.
9. Pull and run image on another machine.

### Q2. API and MLflow are running in separate containers. API cannot access MLflow and experiment data disappears after container replacement. Explain the solution.

Write in this order:

1. Create a Docker network.
2. Attach API and MLflow to the same network.
3. Use `http://mlflow:5000` instead of localhost.
4. Create named Docker volume.
5. Mount volume at `/data`.
6. Store MLflow database inside `/data`.
7. Explain why volume survives container deletion.
8. Mention that volume is not a backup.

### Q3. Explain how Docker Compose manages an ML application stack.

Write:
1. Compose definition.
2. Services for API and MLflow.
3. Image/build configuration.
4. Ports.
5. Volumes.
6. Service-name networking.
7. Health check/readiness.
8. Commands: up, ps, logs, down and down -v.

### Q4. Explain Kubernetes architecture and how it maintains desired state.

Write:
1. Kubernetes definition.
2. Desired state vs actual state.
3. Declarative approach.
4. Control Plane components.
5. Worker Node components.
6. Pod definition.
7. Deployment and replicas.
8. Reconciliation and replacement of failed Pods.

---

# LAST-MINUTE MEMORY SHEET

## L15 — Cloud
- Cloud = Somebody else's computer.
- IaaS = Rent machine.
- PaaS = Provide code.
- Model Service = Provide trained model.
- Uptime = Availability.
- Elasticity = Adjust resources.
- 0.0.0.0 = All interfaces.
- $PORT = Host-assigned port.
- Vendor lock-in = Provider dependency.

## L17 — Docker Fundamentals
- Docker = Consistent application packaging.
- Image = Template.
- Container = Running instance.
- VM = Own guest OS.
- Container = Shared host kernel.
- Client = Sends commands.
- Daemon = Performs operations.
- Registry = Stores images.
- Dockerfile = Build instructions.
- RUN = Build time.
- CMD = Container startup.
- EXPOSE = Documents port.
- -p = Publishes port.
- Cache = Reuse unchanged layers.

## L18 — Build, Run, Push
- Pin dependencies.
- .dockerignore excludes files.
- Build → Run → Test → Tag → Login → Push → Pull.
- -d = Background.
- -p = Port mapping.
- Push/pull images, not containers.
- Ship model, not training dataset.
- Never bake secrets into image.

## L19 — Networking and Volumes
- Same network = Communication by name.
- localhost = Current container.
- Volume = Persistent data.
- Bind mount = Host folder mapping.
- ps = Running.
- ps -a = All.
- logs = Debug.
- exec = Command inside.
- stop = Stop but keep.
- start = Start existing.
- rm = Delete.
- prune = Remove all stopped containers.
- Exited (0) = Success.
- Exited (1) = Error.

## L20 — Docker Compose
- Multiple services in YAML.
- Service name = Hostname.
- image = Existing image.
- build = Build image.
- up -d = Start stack.
- down = Remove containers/network.
- down -v = Also delete named volumes.
- Started ≠ Ready.
- Health check = Readiness.

## L21 — Pipelines and Logging
- Data = Collect → Validate → Version.
- Model = Train → Track → Register.
- Deploy = Build → Compose Up → Smoke Test.
- Log = Timestamp + Level + Logger + Message.
- DEBUG → INFO → WARNING → ERROR → CRITICAL.
- Containers use stdout/stderr.
- Never silently ignore errors.
- Never log secrets.

## L22 — Kubernetes
- Kubernetes = Container orchestration.
- Control Plane = Brain.
- Worker Node = Runs workloads.
- API Server = Receives requests.
- etcd = Stores state.
- Scheduler = Selects node.
- Controller Manager = Maintains desired state.
- kubelet = Ensures Pods run.
- kube-proxy = Networking.
- Pod = Smallest schedulable unit.
- Deployment = Manages Pods.
- Pods are disposable.

## L23 — Complete Connection
- Docker image ships application.
- Layers make builds efficient.
- Names connect containers.
- Volumes preserve data.
- Compose manages stack.
- Pipelines organise workflow.
- Logging records events.
- Kubernetes orchestrates Pods.

---

# FINAL MEMORY TRICK

```text
Cloud
  ↓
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
CI/CD (Module 4)
```

**Module 3 ka ultimate objective:** ML application ko reproducible, portable, connected, persistent, observable aur automated deployment ke liye ready banana.
