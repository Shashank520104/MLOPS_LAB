# Prompt Engineering — Module 2 Revision Notes

**Course:** Prompt Engineering  
**Module:** 2  
**Purpose:** MCQ Exam Preparation

---

## 1. Chain-of-Thought (CoT) Prompting

**Meaning:** Chain-of-Thought prompting mein hum LLM ko problem solve karte waqt intermediate reasoning steps consider karne ke liye guide karte hain, instead of directly jumping to the answer.

Simple words mein: AI ko problem ek-ek step mein solve karne ko bolna.

### Example

Without CoT:

```text
Q: 4 floors hain, har floor par 18 rooms.
3 rooms per floor repair mein hain.
Har available room mein 2 students reh sakte hain.
Total students?
```

With CoT:

```text
Step 1: Available rooms per floor = 18 - 3 = 15
Step 2: Total available rooms = 4 × 15 = 60
Step 3: Total students = 60 × 2 = 120
Answer: 120
```

### Types of CoT

**A. Few-shot CoT**

- Prompt mein examples diye jaate hain.
- Har example mein question ke saath reasoning steps bhi diye jaate hain.
- Model same reasoning pattern follow karta hai.

**B. Zero-shot CoT**

- Koi example nahi dete.
- Sirf reasoning trigger instruction dete hain.

Example:

```text
Let's think step by step.
```

### Important Researchers

| Researcher | Year | Contribution |
|---|---|---|
| Wei et al. | 2022 | Few-shot Chain-of-Thought |
| Kojima et al. | 2022 | Zero-shot CoT |

### Related Reasoning Techniques

| Technique | Meaning |
|---|---|
| Least-to-most | Complex problem ko smaller sub-problems mein todkar solve karna |
| Plan-and-Solve | Pehle plan banana, phir execute karna |
| PAL (Program-Aided Language Models) | AI reasoning ke liye code/program use karta hai |
| Self-verification | Apne answer ko dobara check karna |

**Important MCQ Points:**

- CoT = Intermediate reasoning steps.
- Zero-shot CoT = "Let's think step by step."
- Few-shot CoT = Reasoning wale examples.
- CoT complex reasoning tasks mein useful ho sakta hai.

---

## 2. Self-Consistency and Tree of Thoughts

### A. Self-Consistency

Normal CoT mein model ek reasoning path follow karta hai.

Self-consistency mein model multiple reasoning paths generate karta hai aur final answers mein **majority voting** karta hai.

### Example

```text
Run 1 → 120
Run 2 → 120
Run 3 → 144
Run 4 → 120
Run 5 → 116

Majority Answer = 120
```

**Important Points:**

- Multiple reasoning paths generate hote hain.
- Majority answer select kiya jaata hai.
- Temperature greater than 0 outputs mein variation la sakta hai.
- Multiple samples ka matlab more token cost.
- Agreement zyada hone par confidence signal mil sakta hai.

**Researcher:** Wang et al. (2022).

### B. Tree of Thoughts (ToT)

ToT mein AI ek hi reasoning path follow nahi karta. Woh multiple possible paths explore karta hai, unko evaluate karta hai aur weak paths ko discard/backtrack karta hai.

**Example:** Puzzle solve karne ke liye:

- Possible move A explore karo.
- Possible move B explore karo.
- Dono evaluate karo.
- Better path continue karo.
- Dead end aaye toh backtrack karo.

**Researcher:** Yao et al. (2023).

### Difference: CoT vs Self-Consistency vs ToT

| Technique | Main Idea |
|---|---|
| CoT | One reasoning chain |
| Self-Consistency | Multiple chains + majority vote |
| Tree of Thoughts | Branching search + evaluation + backtracking |

### When Reasoning Helps and Hurts

**Helps:**
- Multi-step maths
- Logical problems
- Planning and scheduling
- Code debugging

**May Hurt or Waste Resources:**
- Simple classification
- Simple lookups
- Latency-sensitive applications
- High-volume tasks where extra token cost matters

**MCQ Trick:** Self-consistency = Voting; ToT = Search and Backtracking.

---

## 3. Contextual, Dynamic, Adaptive and Conditional Prompts

### A. Static vs Dynamic Prompt

| Static Prompt | Dynamic Prompt |
|---|---|
| Same prompt every time | Prompt changes at runtime |
| Fixed text | Uses changing data |
| No automatic personalization | Can personalize responses |

**Static Prompt Example:**

```text
You are a study assistant.
Explain the topic.
```

**Dynamic Prompt Example:**

```text
You are a study assistant for {course}.
Student: {name}
Semester: {semester}
Language: {language}
Question: {question}
```

### B. Contextual Prompt

A contextual prompt mein current situation ki relevant information include hoti hai.

**Context Sources:**

1. User profile — level, language, preferences.
2. Session state — previous conversation and current task.
3. Environment — date, time, location, device.
4. Retrieved data — documents, database records.
5. Tool results — search, calculator, API output.

**Example:** Timetable bot se poocha "What's my next class?"

Correct answer ke liye current date, time aur student's section chahiye.

**Context Engineering:** Model ko correct aur relevant information dena, unnecessary information avoid karna.

### C. Adaptive Prompt

Adaptive prompt user ke level, performance ya feedback ke according change hota hai.

Example:

Agar student 2 questions wrong karta hai, next prompt:

```text
Explain using a simpler example
and smaller steps.
```

Agar student answers correctly karta hai, prompt difficulty increase kar sakta hai.

### D. Conditional Prompt

Conditional prompt mein `if-else` type rules hote hain.

Example:

```text
If question is about fees:
    Answer from fee policy.

If question is about exams:
    Answer from exam rules.

Otherwise:
    Direct user to help desk.
```

**Conditions Implement Karne Ke 2 Ways:**

- Inside prompt: Model khud conditions follow karta hai.
- In code: Program decide karta hai kaunsa prompt use karna hai.

**Router:** Ek small LLM call input classify karta hai aur code uske according appropriate prompt select karta hai.

### MCQ Trick

| Keyword | Prompt Type |
|---|---|
| Same every time | Static |
| User/situation information | Contextual |
| Changes based on performance | Adaptive |
| If-else rules | Conditional |
| Code chooses a prompt | Router |

---

## 4. System Prompts, User Prompts and Multi-turn Conversation

### A. Message Roles

Chat APIs mein conversation messages different roles ke saath aate hain.

| Role | Meaning |
|---|---|
| System | App/developer ke rules, identity, scope aur tone |
| User | User ki request aur input |
| Assistant | Model ka previous response |
| Tool | External tool/API ka result |

**System Prompt Example:**

```text
You are a university help bot.
Answer only using official university documents.
Keep answers short and clear.
```

**User Prompt Example:**

```text
What is the attendance requirement?
```

### B. System Prompt vs User Prompt

| System Prompt | User Prompt |
|---|---|
| Overall behaviour define karta hai | Specific task batata hai |
| Developer set karta hai | User provide karta hai |
| Scope, rules, safety, tone | Questions and input data |

System prompts usually higher priority par hote hain, but they are not necessarily secret.

### C. Stateless Model

**Stateless ka matlab:** Model automatically previous conversations ko permanently remember nahi karta.

Toh agar AI ko previous message yaad hai, generally application ne conversation history dobara model ko send ki hoti hai.

Example:

```text
Message 1: My name is Rahul.
Message 2: I am a B.Tech student.
Message 3: What is my name?
```

App previous messages context ke saath send karega, tab model Rahul answer kar sakta hai.

### D. Memory Strategies

Long conversation mein context window fill ho sakta hai. Isliye applications memory manage karti hain.

- **Full history:** Previous messages send karna.
- **Summary memory:** Old conversation ka short summary maintain karna.
- **Structured memory:** Important details ko structured fields mein store karna.
- **Retrieval memory:** Required information ko database/vector store se retrieve karna.

### E. Slot Filling

Slot filling ka matlab required information ko one-by-one collect karna.

Example: Flight Booking

```text
Destination: Delhi
Date: Missing
Passengers: 2
```

Bot user se missing date poochega.

### F. Good Multi-turn Conversation Design

- Missing information par clarification maango.
- Required slots fill karo.
- Important action se pehle details confirm karo.
- Sensitive/complex cases mein human hand-off karo.
- Guardrails maintain karo.

**Important MCQ Trick:**

- Model stateless hota hai.
- App conversation history resend karta hai.
- System prompt mein database password/API secrets kabhi nahi rakhne chahiye.
- Booking/action se pehle confirmation misunderstandings prevent karta hai.

---

## 5. Prompt Chaining and Task Decomposition

### A. Task Decomposition

Complex task ko multiple smaller tasks mein divide karna = **Task Decomposition**.

Example:

Ek hi prompt mein:

- 10-page document read karo.
- Deadlines extract karo.
- Summary banao.
- Quiz questions banao.
- Hindi mein translate karo.

Itna sab ek prompt mein karne se output quality gir sakti hai.

Better: Task ko smaller steps mein divide karo.

### B. Prompt Chaining

Jab multiple prompts ko sequence mein execute karte hain aur ek step ka output next step ka input banta hai, use **Prompt Chaining** kehte hain.

**Example: Placement Eligibility Checker**

1. Prompt 1: Placement notice se company, role, CGPA, deadline extract karo.
2. Code: Student ki eligibility check karo.
3. Prompt 2: Student ke liye result message draft karo.

Important: Chain mein LLM ke saath normal code, database queries aur tools bhi use ho sakte hain.

### Benefits

- Accuracy improve hoti hai.
- Har step ka output inspect kar sakte hain.
- Debugging easy hoti hai.
- Complex task manageable ban jaata hai.

### Types of Prompt Chains

| Type | Meaning |
|---|---|
| Sequential | Step 1 → Step 2 → Step 3 |
| Parallel | Independent tasks simultaneously execute |
| Conditional | Condition ke according next step |
| Loop | Same steps repeat until condition met |

### Important Best Practices

1. Har prompt ka single clear purpose rakho.
2. Steps ke beech fixed output format rakho.
3. Intermediate outputs validate karo.
4. Delimiters use karke data separate karo.
5. Agar chain fail ho, first failing step identify karo.

**MCQ Trick:** Prompt chaining = Output of one step becomes input of next step.

---

## 6. ReAct Pattern, Tool Use and Function Calling

### A. ReAct Pattern

ReAct = **Reasoning + Acting**

Is pattern mein model reasoning karta hai, action select karta hai, tool use karta hai aur tool ka observation receive karke next step decide karta hai.

**ReAct ke 3 Important Components:**

1. Thought
2. Action
3. Observation

**Example:**

User: What is the weather in Delhi?

- Thought: Current weather information chahiye.
- Action: Weather API call.
- Observation: API returns 22°C.
- Final answer: Delhi mein temperature 22°C hai.

**Researcher:** Yao et al. (2022).

### B. Tool Use

Tool use ka matlab LLM external tools ya services use kar sakta hai.

Examples:

- Calculator
- Web search
- Database
- Weather API
- Code execution

Important: LLM generally tool ko khud execute nahi karta. Application/tool runtime actual function execute karta hai aur result model ko return karta hai.

### C. Function Calling

Function calling mein model decide karta hai ki kaunsa function call karna hai aur required arguments provide karta hai.

Example:

```json
{
  "function": "get_weather",
  "arguments": {
    "city": "Delhi"
  }
}
```

Application `get_weather` function execute karegi aur result model ko degi.

### D. MCP (Model Context Protocol)

MCP ek standard protocol hai jo AI applications ko external tools aur data sources se connect karne mein help karta hai.

Example:

- AI assistant ↔ MCP server ↔ Database
- AI assistant ↔ MCP server ↔ File system

### MCQ Trick

| Term | Remember |
|---|---|
| ReAct | Thought → Action → Observation |
| Function Calling | Function name + arguments |
| Tool Execution | Application/runtime executes tool |
| MCP | Standard connection to tools and data |

---

## 7. Evaluation and Iteration

**Meaning:** LLM ka output kitna correct, useful aur reliable hai, usko systematically measure karna = Evaluation.

Sirf prompt likhkar output dekhna enough nahi hai.

### A. Evaluation Metrics

#### 1. Precision

Model ne jitne positive predictions kiye, unmein se kitne actually positive the?

\[
Precision = \frac{TP}{TP+FP}
\]

**Example:**

Spam filter ne 100 emails ko spam mark kiya. 80 actually spam the.

Precision = 80/100 = 0.80 = 80%.

#### 2. Recall

Actually positive cases mein se model ne kitne correctly identify kiye?

\[
Recall = \frac{TP}{TP+FN}
\]

Example:

Actually 100 spam emails the. Model ne 80 identify kiye.

Recall = 80/100 = 80%.

#### 3. F1 Score

Precision aur Recall ka harmonic mean.

\[
F1 = \frac{2 \times P \times R}{P+R}
\]

Jab precision aur recall dono important hon, F1 useful hota hai.

### TP, FP, FN, TN

| Term | Meaning |
|---|---|
| TP | Correctly predicted Positive |
| FP | Predicted Positive but actually Negative |
| FN | Predicted Negative but actually Positive |
| TN | Correctly predicted Negative |

**Trick:**

- Precision → Predicted Positive mein se kitne correct?
- Recall → Actual Positive mein se kitne found?

### B. BLEU vs ROUGE

| BLEU | ROUGE |
|---|---|
| Precision-oriented | Recall-oriented |
| Machine Translation | Text Summarisation |
| Generated text mein reference ke matching n-grams | Reference text mein generated summary ke matching n-grams |

**MCQ Trick:** BLEU = Translation; ROUGE = Summarisation.

### C. LLM-as-a-Judge

Ismein ek LLM doosre LLM ke output ko evaluate karta hai.

Example: Do answers compare karke better answer select karna.

**Common Biases:**

1. **Position Bias:** First answer ko prefer karna.
2. **Verbosity Bias:** Longer answer ko better samajhna.
3. **Self-enhancement Bias:** Apne jaise model ke output ko prefer karna.

Position bias fix: Answers ka order swap karke dono judgements combine karo.

### D. A/B Testing

Do prompt versions compare karna:

- Prompt A = Old version
- Prompt B = Improved version

Dono ko same test dataset par run karke performance compare karte hain.

### E. Regression Testing

New prompt improve karne ke baad check karna ki previously working cases break toh nahi hue.

Example:

- Prompt V1: 10 test cases pass.
- Prompt V2: 3 failed cases fix kiye, but 2 previously passed cases fail ho gaye.
- Full test set par dobara testing = Regression Testing.

### F. Automated Prompt Refinement

| Technique | Meaning |
|---|---|
| APE | Automatic Prompt Engineering; prompts automatically generate/improve karna |
| OPRO | Optimization by PROmpting; LLM optimization process mein candidate prompts improve karta hai |
| DSPy | Programming framework for building and optimizing LM pipelines |

Important: In methods ko optimize karne ke liye evaluation metric aur examples/test dataset chahiye.

**MCQ Trick:** No evaluation metric = No meaningful automatic optimization.

---

## 8. Quick Revision Sheet — Module 2

| Concept | Remember for MCQ |
|---|---|
| Chain-of-Thought | Intermediate reasoning steps |
| Few-shot CoT | Reasoning examples provided |
| Zero-shot CoT | "Let's think step by step" |
| PAL | Program-Aided Language Models |
| Least-to-most | Smaller sub-problems in sequence |
| Plan-and-Solve | Plan first, solve afterwards |
| Self-Consistency | Multiple reasoning paths + majority vote |
| Self-Consistency Temperature | Greater than 0 for varied samples |
| Tree of Thoughts | Branching search + backtracking |
| Static Prompt | Same prompt every time |
| Dynamic Prompt | Changes at runtime |
| Contextual Prompt | Uses situation-related information |
| Adaptive Prompt | Changes based on user/performance |
| Conditional Prompt | If-else based response |
| Router | Selects appropriate prompt/branch |
| System Prompt | Overall rules and behaviour |
| User Prompt | User's specific request |
| Stateless Model | App resends conversation history |
| Slot Filling | Collect missing required information |
| Task Decomposition | Break complex task into smaller tasks |
| Prompt Chaining | Output of one step becomes next input |
| Sequential Chain | Step 1 → Step 2 → Step 3 |
| Parallel Chain | Independent tasks simultaneously execute |
| ReAct | Thought → Action → Observation |
| Function Calling | Function name + arguments |
| MCP | Connects AI applications to tools/data |
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| F1 | Harmonic mean of Precision and Recall |
| BLEU | Translation, precision-oriented |
| ROUGE | Summarisation, recall-oriented |
| LLM-as-Judge | LLM evaluates another output |
| Position Bias | Prefers first answer |
| Verbosity Bias | Prefers longer answer |
| A/B Testing | Compare prompt versions |
| Regression Testing | Check old cases after changes |
| APE | Automatic Prompt Engineering |
| OPRO | Optimization by Prompting |
| DSPy | Framework for optimizing LM pipelines |

---

## 9. Important Researchers and Years

| Year | Researcher / Work | Contribution |
|---|---|---|
| 2022 | Wei et al. | Chain-of-Thought |
| 2022 | Kojima et al. | Zero-shot CoT |
| 2022 | Wang et al. | Self-Consistency |
| 2022 | Yao et al. | ReAct |
| 2022 | Zhou et al. | Least-to-most |
| 2022 | Yao et al. | Plan-and-Solve |
| 2023 | Yao et al. | Tree of Thoughts |
| 2023 | Shinn et al. | Reflexion |
| 2022 | Zhou et al. | APE |
| 2023 | OPRO | Optimization by Prompting |
| 2023 onward | DSPy | LM pipeline programming and optimization |

---

## 10. Most Important Differences for MCQs

| Pair | Difference |
|---|---|
| CoT vs Self-Consistency | One reasoning chain vs multiple chains + voting |
| Self-Consistency vs ToT | Independent samples + vote vs branching search |
| Static vs Dynamic | Fixed text vs runtime-changing text |
| Adaptive vs Conditional | Changes based on user/performance vs follows defined conditions |
| System vs User | Overall instructions vs specific request |
| Chaining vs Agents | Developer fixes steps vs model/agent can decide next actions |
| ReAct vs Function Calling | Reasoning-action-observation pattern vs structured function request |
| Precision vs Recall | Correct among predicted positives vs found among actual positives |
| BLEU vs ROUGE | Translation vs summarisation |
| A/B vs Regression | Compare versions vs ensure old cases still work |

---

## 11. Formulas to Memorise

### Precision

\[
Precision = \frac{TP}{TP+FP}
\]

### Recall

\[
Recall = \frac{TP}{TP+FN}
\]

### F1 Score

\[
F1 = \frac{2 \times Precision \times Recall}{Precision+Recall}
\]

### Self-Consistency Agreement Rate

\[
Agreement = \frac{\text{Matching samples}}{\text{Total samples}}
\]

---

## 12. Final Revision Checklist

- [ ] Chain-of-Thought and its types
- [ ] Least-to-most, Plan-and-Solve and PAL
- [ ] Self-Consistency and majority voting
- [ ] Tree of Thoughts and backtracking
- [ ] Static, Dynamic, Contextual prompts
- [ ] Adaptive and Conditional prompts
- [ ] System, User, Assistant and Tool roles
- [ ] Stateless models and memory strategies
- [ ] Slot filling and multi-turn design
- [ ] Task decomposition and prompt chaining
- [ ] Sequential, Parallel, Conditional and Loop chains
- [ ] ReAct and Thought-Action-Observation
- [ ] Function calling and MCP
- [ ] Precision, Recall and F1 numericals
- [ ] BLEU vs ROUGE
- [ ] LLM-as-a-Judge and its biases
- [ ] A/B testing and Regression testing
- [ ] APE, OPRO and DSPy

---

**Exam Tip:** Module 2 mein sabse zyada attention CoT vs Self-Consistency vs ToT, prompt types, System vs User, Chaining vs ReAct, aur Evaluation numericals par dena. Baaki topics bhi revise karna.

**Target:** Concepts clear karo, differences yaad rakho aur formulas practice karo.
