# Module IV – Prompt Engineering Tools, Platforms and Agents
**Course:** SCSE4041 Prompt Engineering  
**Course Outcome:** CO4 – Utilise industry-standard tools, platforms and agentic workflows.

---

# 1. Overview of AI Platforms

Different AI platforms provide different models, APIs and tools. Exam mein mainly platform aur uske use cases identify karne hain.

## 1.1 OpenAI
- Company behind GPT models and ChatGPT.
- Provides text, reasoning, image, speech and embedding models.
- Provides API with function calling and structured outputs.
- Playground is used to test prompts before coding.

**Typical use:** General-purpose applications, chatbots and coding tools.

## 1.2 Anthropic
- Company behind Claude models.
- Provides Claude models in different sizes.
- Messages API for developers.
- Console / Workbench for testing prompts.
- Strong focus on AI safety.
- Introduced Model Context Protocol (MCP).

**Typical use:** Long-document analysis, coding, agents and enterprise assistants.

## 1.3 Hugging Face
- Open platform and community for machine learning.
- Known as the **GitHub of Machine Learning**.
- Model Hub contains open models like Llama, Mistral, Gemma and Qwen.
- Transformers library for using pretrained models.
- Spaces for hosting and sharing ML demos.
- Inference Endpoints for deploying models.

**Typical use:** Running, fine-tuning and self-hosting open models.

## 1.4 Cohere
- Enterprise-focused AI company.
- Command models: Text generation.
- Embed models: Generate embeddings.
- Rerank models: Re-order retrieved documents based on relevance.
- Focuses on RAG and enterprise search.

**Typical use:** Enterprise search and RAG systems.

## 1.5 Google AI Studio
- Google's web platform for Gemini models.
- Used to test prompts and model settings.
- Supports temperature, top-p and system instructions.
- Shows token counts.
- Helps generate API keys for Gemini API.

**Typical use:** Quick prototyping and multimodal applications.

### Important Platform Revision

| Platform | Remember this |
|---|---|
| OpenAI | GPT, ChatGPT, Playground, API |
| Anthropic | Claude, Console, MCP |
| Hugging Face | Open Model Hub, Transformers, Spaces |
| Cohere | Command, Embed, Rerank |
| Google AI Studio | Gemini, prompt testing |

**MCQ Trick:**
- Open models and datasets → Hugging Face
- Reranking documents → Cohere
- Claude → Anthropic
- Gemini → Google AI Studio
- GPT → OpenAI

## 1.6 Closed vs Open-Weight Models

### Closed / Proprietary Models
Examples: GPT, Claude and Gemini.

- Access through provider's API or application.
- Model weights are not freely downloadable.
- Pay for API usage, commonly per token.
- Less control over model infrastructure.
- Provider handles model hosting.

### Open-Weight Models
Examples: Llama, Mistral, Gemma and Qwen.

- Model weights can be downloaded.
- Can run on your own hardware or servers.
- More control over customisation and deployment.
- Can be fine-tuned.
- Hosting and hardware costs are your responsibility.

| Basis | Closed Models | Open-Weight Models |
|---|---|---|
| Access | API / App | Download weights |
| Control | Limited | More control |
| Hosting | Provider | Own server / hardware |
| Privacy | Provider's terms apply | Can keep data on own servers |
| Customisation | Provider-dependent | More flexibility |

**Remember:** Open-weight does not automatically mean completely open-source.

---

# 2. APIs and Playgrounds

## 2.1 What is a Playground?

A Playground is a web interface where developers can test prompts and model settings without writing code.

**Examples:**
- OpenAI Playground
- Anthropic Console / Workbench
- Google AI Studio
- Hugging Face Spaces

### What can we do in a Playground?
1. Write system and user prompts separately.
2. Change model and temperature.
3. Adjust top-p and max tokens.
4. See token counts and responses.
5. Compare different prompt versions.
6. Export working setup as API code.

**Remember:** Playground = Testing prompts before implementation.

## 2.2 What is an API?

API stands for **Application Programming Interface**.

It allows our application to communicate with an AI model.

### Basic API Workflow

1. Create an account and generate an API key.
2. Send a request containing model name, messages and settings.
3. AI model processes the request.
4. Receive generated response and token usage.
5. Pay according to API usage.

**Important:** API keys are secret. Never upload them to public GitHub repositories.

## 2.3 Common API Concepts

### Rate Limits
Maximum number of requests or tokens allowed within a specific time.

- If we exceed the limit, API may return HTTP 429.
- Solution: Wait and retry, preferably with exponential backoff.

### Streaming
Response is received token by token instead of waiting for the complete answer.

**Benefit:** User sees the response sooner.

### Latency
Time taken by the API to generate a response.

- Larger models and longer outputs generally increase latency.
- Smaller models are generally faster.

### Model Choice
Choose the smallest and cheapest model that successfully passes your evaluation tests.

### Batch Processing
Sending multiple requests together when instant responses are not required.

**Benefit:** Can reduce processing cost.

### Caching
Storing or reusing results for repeated requests or prompt prefixes.

**Benefit:** Can reduce cost and improve efficiency.

### Quick Revision

| Concept | Meaning |
|---|---|
| Rate limit | Maximum allowed requests/tokens |
| HTTP 429 | Too many requests |
| Streaming | Token-by-token response |
| Latency | Response time |
| Batch processing | Processing multiple requests together |
| Caching | Reusing stored results |

---

# 3. Structured Output and Schema-Constrained Generation

## 3.1 Structured Output

Structured output means asking an AI model to return data in a fixed format, such as JSON.

Example:

```json
{
  "student_name": "Rahul",
  "course_code": "SCSE4041",
  "issue_type": "attendance",
  "urgent": true
}
```

It is useful when AI output is consumed by another application or program.

## 3.2 Schema-Constrained Generation

In schema-constrained generation, we provide a JSON Schema that defines:
- Which fields are required.
- Data types of fields.
- Allowed values.
- Expected output structure.

The model's output is constrained to match the given schema.

### Example

```json
{
  "type": "object",
  "properties": {
    "student_name": {"type": "string"},
    "urgent": {"type": "boolean"},
    "issue_type": {
      "type": "string",
      "enum": ["attendance", "marks", "fees", "other"]
    }
  },
  "required": ["student_name", "urgent", "issue_type"]
}
```

### Important Terms

**Enum:** Restricts a field to predefined values.

Example:

```json
"enum": ["low", "medium", "high"]
```

The field must contain exactly one of these three values.

**Required:** Specifies fields that must be present in the output.

**Type:** Specifies whether a value should be a string, number, boolean, object, etc.

## 3.3 Levels of Structure Control

Weakest to strongest:

1. Plain language instruction – "Return JSON."
2. Few-shot example – Show an example of the required format.
3. JSON mode – Ensures valid JSON syntax, but fields may not follow your exact schema.
4. Schema-constrained output – Ensures the defined structure and types.
5. Function / Tool Calling – Arguments follow the tool's defined schema.

## 3.4 Important Limitation

Schema guarantees **output structure, not factual correctness**.

Example:
- Schema requires student_name as a string.
- Model returns "Rahul".
- Format is correct, but Rahul may not be the actual student's name.

### Libraries
- Pydantic: Python library for defining and validating data structures.
- Instructor: Helps obtain structured outputs from LLMs using schemas.

**MCQ Trick:** If the question asks what schema-constrained generation guarantees → Structure and data types, NOT factual accuracy.

---

# 4. Prompt Templates and Libraries

## 4.1 Prompt Template

A prompt template is a reusable prompt containing placeholders that are filled with data at runtime.

Example:

```text
You are a {role}.
Summarise the following {document_type}
for {audience} in {n} bullet points.

{ text }
```

Here, role, document_type, audience, n and text are placeholders.

### Advantages
1. Consistency – Same tested prompt can be reused.
2. Reusability – One template can handle many inputs.
3. Version Control – Prompts can be stored and updated like code.
4. Separation – Developers manage templates while user data is inserted separately.

## 4.2 Prompt Library

A prompt library is a collection of tested prompts and templates for common tasks.

**Examples:**
- Anthropic Prompt Library
- OpenAI example prompts
- LangChain Hub
- Company-internal prompt libraries

### What should a good prompt library entry contain?
- Prompt
- Purpose
- Required inputs
- Example output
- Model on which it was tested
- Known limitations

## 4.3 Prompt Template vs Prompt Library

| Prompt Template | Prompt Library |
|---|---|
| One reusable prompt with placeholders | Collection of tested prompts |
| Used for repeated tasks | Used to organise and share prompts |
| Contains variables | Contains multiple prompts/templates |

### Related Tools
- LangChain PromptTemplate
- LlamaIndex
- DSPy

**MCQ Trick:** Reusable prompt with placeholders → Prompt Template.

---

# 5. Prompt vs RAG vs Fine-Tuning

There are different ways to improve an AI model's output.

## 5.1 Better Prompting
Improve instructions, examples and output format.

Use when:
- Tone is incorrect.
- Format is incorrect.
- Instructions are unclear.

## 5.2 RAG (Retrieval-Augmented Generation)
Retrieves relevant information from external documents and adds it to the prompt.

Use when:
- Model needs private or recent knowledge.
- Documents change frequently.
- Answers require citations.

## 5.3 Fine-Tuning
Further trains a pretrained model on task-specific examples and changes its weights.

Use when:
- Need consistent specialised behaviour.
- Need a particular style or format at scale.
- Have many high-quality labelled examples.

## 5.4 Training from Scratch
Training a completely new model using large amounts of data.

- Very expensive.
- Requires huge computational resources.
- Rarely needed for ordinary applications.

### Correct Order

**Prompting → RAG → Fine-Tuning → Training from Scratch**

Always start with the simplest and cheapest approach.

### Decision Table

| Situation | Best Choice |
|---|---|
| Wrong output format or tone | Prompting |
| Missing private or recent knowledge | RAG |
| Knowledge changes frequently | RAG |
| Need citations | RAG |
| Need consistent style across many requests | Fine-tuning |
| Specialised task with many labelled examples | Fine-tuning |
| Only a few examples available | Few-shot prompting |
| Want smaller model to perform like larger model on a narrow task | Fine-tuning / Distillation |

**Most Important Difference:**

- RAG adds knowledge to the prompt without changing model weights.
- Fine-tuning changes model weights to improve behaviour or task performance.

**MCQ Trick:** Changing facts frequently → RAG. Changing behaviour/style → Fine-tuning.

---

# 6. Introduction to Fine-Tuning

## 6.1 What is Fine-Tuning?

Fine-tuning means taking a pretrained model and training it further on a smaller, task-specific dataset.

It changes model weights so that the model performs better on a particular task.

### Training Data Example

```json
{
  "messages": [
    {"role": "system", "content": "Classify the ticket."},
    {"role": "user", "content": "My fee receipt is not generated."},
    {"role": "assistant", "content": "fees"}
  ]
}
```

Here, the model learns to classify support tickets.

## 6.2 Types of Fine-Tuning

### 1. Full Fine-Tuning
- Updates all original model weights.
- Powerful but expensive.
- Requires high GPU memory and storage.

### 2. PEFT (Parameter-Efficient Fine-Tuning)
- Updates only a small number of parameters.
- More efficient and cheaper than full fine-tuning.

### 3. LoRA (Low-Rank Adaptation)
- A type of PEFT.
- Original model weights are frozen.
- Small adapter matrices are trained.
- Adapters require less storage and can be swapped.

**Remember:** LoRA = Frozen base weights + Trainable adapters.

### 4. QLoRA
- Combines quantisation with LoRA.
- Base model weights are quantised to 4-bit.
- Reduces memory requirements.
- Makes fine-tuning large models possible with less GPU memory.

**Remember:** QLoRA = LoRA + 4-bit quantised base model.

### 5. Instruction Tuning
- Fine-tuning on instruction-response pairs.
- Helps the model follow human instructions better.

### 6. Preference Tuning
Trains a model using human preferences between different answers.

Examples:
- RLHF: Reinforcement Learning from Human Feedback.
- DPO: Direct Preference Optimisation.

**Goal:** Make responses more helpful and safe according to preferences.

## 6.3 Fine-Tuning Workflow

1. Define task and success metric.
2. Collect and clean training examples.
3. Split data into training and validation/test sets.
4. Fine-tune the model.
5. Evaluate against the base model and good prompt.
6. Deploy and monitor.

## 6.4 Risks of Fine-Tuning

### Overfitting
Model performs very well on training examples but poorly on new inputs.

### Catastrophic Forgetting
Model loses some of its previously learned general abilities after fine-tuning.

### Biased Data
Bad or biased training data can produce biased model outputs.

### Cost
Data preparation and repeated training can be expensive.

### Quick Comparison

| Method | What Changes? |
|---|---|
| Full fine-tuning | All model weights |
| PEFT | Small number of parameters |
| LoRA | Adapter matrices; base weights frozen |
| QLoRA | LoRA on 4-bit quantised base model |
| Instruction tuning | Instruction-following behaviour |
| Preference tuning | Preferences between outputs |

---

# 7. Agents and Agentic Patterns

## 7.1 What is an AI Agent?

An AI agent is a system in which an LLM decides its own steps to achieve a goal.

It can:
- Plan steps.
- Use external tools.
- Observe results.
- Modify its plan.
- Continue until the task is completed or a stopping condition is reached.

Example: An AI travel agent that searches flights, compares prices and prepares a booking.

## 7.2 Workflow vs Agent

### Workflow (Chain)
- Steps are fixed by the developer in code.
- Predictable.
- Best for repeatable tasks.

### Agent
- Model chooses the next step at runtime.
- More flexible.
- Best for open-ended tasks.

| Workflow | Agent |
|---|---|
| Fixed steps | Dynamic steps |
| Developer decides flow | Model decides next action |
| High predictability | Lower predictability |
| Repeatable tasks | Open-ended tasks |

**Remember:** Use the simplest design that works:

Single Prompt → Chain → Agent

## 7.3 Parts of an Agent

### 1. LLM (Brain)
Reasons and decides the next action.

### 2. Tools
External functions the agent can use.

Examples:
- Search
- Code execution
- Database
- Email
- Calendar
- Browser

### 3. Memory
Stores information.

- Short-term memory: Current conversation.
- Long-term memory: Saved facts or vector-store information.

### 4. Planning
Breaks a goal into smaller steps.

### 5. Loop / Control
Controls the repeated execution cycle.

Basic cycle:

**Thought → Action → Observation → Repeat**

## 7.4 Agentic Patterns

### 1. Planning
Agent creates a plan before execution.

Example:
1. Search flights.
2. Compare prices.
3. Select suitable flight.

### 2. Tool Invocation
Agent calls external tools using function calling.

Example: Agent calls a search API to find information.

### 3. Reflection
Agent reviews its own output, identifies mistakes and improves it.

### 4. Multi-Agent System
Multiple agents with different roles collaborate on one task.

### 5. Manager–Worker / Orchestrator Pattern
A lead agent divides the main task and assigns subtasks to worker agents.

Example:
- Manager agent divides research work.
- Search agent collects information.
- Writing agent prepares the report.

### 6. Specialist Roles
Different agents have specific responsibilities.

Example:
- Researcher
- Writer
- Reviewer

### 7. Debate / Critique
Multiple agents evaluate and challenge each other's answers to improve quality.

## 7.5 Agent Frameworks

- LangGraph
- CrewAI
- AutoGen
- OpenAI Agents SDK
- Claude Agent SDK
- n8n (No-code automation platform)

## 7.6 Model Context Protocol (MCP)

MCP is an **open standard for connecting AI applications to external tools and data sources.**

It was introduced by Anthropic in late 2024.

### Easy Analogy
Think of MCP like USB-C.

USB-C provides one standard connector for different devices.

Similarly, MCP provides a common standard through which AI applications can connect to different tools and data sources.

**MCQ Trick:** Standard protocol for connecting AI apps with tools/data → MCP.

## 7.7 Risks of Agents

### Error Compounding
Small mistakes in early steps can grow into bigger mistakes over multiple steps.

### Loops and Cost
Agent may repeat actions and consume too many tokens.

Solution: Set step limits and budget limits.

### Security
External content may contain indirect prompt injections that hijack the agent.

### Unsafe Actions
Agents may perform sensitive actions such as payments, deleting files or sending emails.

Solution: Require human approval for irreversible or sensitive actions.

---

# 8. Debugging Prompts and Evaluation Tools

## 8.1 Prompt Debugging Process

Follow these steps:

1. **Reproduce:** Repeat the issue with a specific input and save it as a test case.
2. **Isolate:** Identify whether the problem is in the prompt, retrieved context, tool, model or settings.
3. **Read actual input:** Check the complete prompt actually received by the model.
4. **Change one thing:** Modify one factor and test again.
5. **Add test case:** Add the solved issue to the test set to prevent future regression.

## 8.2 Common Problems and Fixes

| Problem | Possible Cause | Fix |
|---|---|---|
| Ignores instruction | Instruction buried in long prompt | Move instruction higher / system prompt |
| Different answers every run | High temperature or vague prompt | Lower temperature and add examples |
| Made-up facts | Missing source or no fallback | Use RAG and allow "not found" |
| Broken JSON | Only asked for JSON in words | Schema-constrained output |
| Wrong tool chosen | Unclear tool description | Improve tool names and descriptions |
| Too slow or costly | Large model or long context | Smaller model and shorter context |

## 8.3 Evaluation Tools

### 1. Promptfoo
- Open-source prompt evaluation tool.
- Tests prompts against test cases.
- Compares models.
- Supports red-teaming.

### 2. OpenAI Evals
- Framework for writing and running model evaluations.

### 3. LangSmith
- Used for tracing chains and agents.
- Supports datasets and evaluations.
- Helps debug LangChain applications.

### 4. Ragas
- Mainly used to evaluate RAG systems.
- Provides metrics such as:
  - Faithfulness
  - Answer relevance
  - Context precision
  - Context recall

### 5. DeepEval
- Evaluation framework for LLM applications.

### 6. TruLens
- Helps evaluate and monitor LLM applications.

### 7. Arize Phoenix
- Tracing, evaluation and observability for AI applications.

### 8. Langfuse
- Helps trace, evaluate and monitor LLM applications.

### Quick Revision

| Tool | Main Use |
|---|---|
| Promptfoo | Prompt testing and comparison |
| OpenAI Evals | Model evaluation |
| LangSmith | Tracing chains and agents |
| Ragas | RAG evaluation |
| DeepEval | LLM evaluation |
| TruLens | Evaluation and monitoring |
| Arize Phoenix | Tracing and observability |
| Langfuse | Tracing and monitoring |

## 8.4 Tracing

Tracing means recording every step performed by an AI application.

It can include:
- Prompts sent to the model.
- Retrieved document chunks.
- Tool calls.
- Model outputs.
- Token usage.
- Execution time.

**Why is it useful?**

It helps identify exactly where a failure occurred.

Example: In a RAG application, tracing can show whether the wrong chunk was retrieved or the model generated an incorrect answer despite receiving the correct chunk.

**MCQ Trick:** Need to inspect retrieval vs generation failure → Tracing.

---

# 9. Emerging Trends and Direction of the Field

## 9.1 Reasoning Models
Models that spend additional computation before producing an answer.

This is called **Test-Time Compute**.

- Useful for maths, coding and planning.
- Focus is increasingly on specifying the goal rather than manually giving every reasoning step.

## 9.2 Prompt Engineering → Context Engineering
Earlier focus: Writing a good prompt.

New focus: Designing the complete context given to the model.

Context includes:
- Instructions
- Retrieved documents
- Tools
- Memory
- Conversation history

## 9.3 Agents and Computer Use
Models can operate browsers, applications and computers to complete multi-step tasks.

## 9.4 Standard Connectors (MCP)
Common protocol to connect AI applications with external tools and data sources.

## 9.5 Multimodal AI
Models can process and generate different types of data.

Examples:
- Text
- Images
- Audio
- Video

## 9.6 Long Context and Memory
Models support larger context windows and can retain useful user preferences across sessions.

## 9.7 Small and On-Device Models
Compact models run directly on phones and laptops.

Advantages:
- Better privacy potential.
- Lower latency.
- Lower cost.

## 9.8 Open-Weight Models Catching Up
Open models are improving and making self-hosting and fine-tuning more practical.

## 9.9 Evals as a Core Skill
Systematic testing and evaluation are becoming essential when building AI products.

## 9.10 Regulation and Safety
Growing focus on:
- AI safety.
- Guardrails.
- Transparency.
- AI content labelling.
- Regulations such as EU AI Act and India's DPDP Act.

## 9.11 Efficiency and Sustainability
Reducing:
- Token usage.
- Energy consumption.
- Computational cost.
- Carbon footprint.

Choosing the smallest suitable model improves efficiency.

---

# 10. Most Important MCQ Differences and Tricks

| Concept | Key Point |
|---|---|
| Hugging Face | Hub for open models and datasets |
| Cohere Rerank | Re-orders retrieved documents |
| HTTP 429 | Rate limit exceeded |
| Streaming | Token-by-token response |
| Latency | Response time |
| Schema-constrained output | Guarantees structure, not truth |
| Enum | Only predefined values allowed |
| Prompt Template | Reusable prompt with placeholders |
| Prompt Library | Collection of tested prompts |
| RAG | Adds external knowledge |
| Fine-tuning | Changes model weights |
| LoRA | Frozen base weights + adapters |
| QLoRA | LoRA + 4-bit quantisation |
| Overfitting | Good training performance, poor new-input performance |
| Workflow | Fixed steps |
| Agent | Chooses steps dynamically |
| Manager–Worker | Lead agent assigns subtasks |
| MCP | Connects AI apps to tools and data |
| Reflection | Agent reviews and improves output |
| Ragas | RAG evaluation |
| LangSmith | Tracing chains and agents |
| Promptfoo | Prompt testing and comparison |
| Test-Time Compute | Extra reasoning computation at inference time |
| Context Engineering | Designing complete context, not only prompt wording |

---

# 11. Final Exam Revision Checklist

Before the MCQ exam, make sure you can answer these:

- [ ] Identify all five AI platforms and their main offerings.
- [ ] Differentiate closed and open-weight models.
- [ ] Understand Playground vs API.
- [ ] Know API key security and HTTP 429.
- [ ] Understand streaming, latency, batch processing and caching.
- [ ] Understand structured output, JSON mode, schema and enum.
- [ ] Remember schema guarantees structure, not truth.
- [ ] Differentiate prompt templates and prompt libraries.
- [ ] Know when to use prompting, RAG and fine-tuning.
- [ ] Understand full fine-tuning, PEFT, LoRA and QLoRA.
- [ ] Know overfitting and catastrophic forgetting.
- [ ] Differentiate workflow and agent.
- [ ] Understand agent components and agentic patterns.
- [ ] Understand MCP.
- [ ] Know risks of agents and human approval.
- [ ] Remember the five prompt-debugging steps.
- [ ] Identify Promptfoo, OpenAI Evals, LangSmith and Ragas.
- [ ] Understand tracing.
- [ ] Know emerging trends, especially test-time compute and context engineering.

**Final Golden Rules:**

1. Open model hub → Hugging Face.
2. Reranking → Cohere.
3. HTTP 429 → Rate limit.
4. Schema → Structure, not factual truth.
5. Frequently changing knowledge → RAG.
6. Changing behaviour/style → Fine-tuning.
7. LoRA → Frozen weights + adapters.
8. QLoRA → 4-bit quantisation + LoRA.
9. Fixed steps → Workflow.
10. Dynamic steps → Agent.
11. Agent-to-tool/data standard → MCP.
12. RAG evaluation → Ragas.
13. Chain/agent tracing → LangSmith.
14. Prompt testing → Promptfoo.
15. Extra reasoning computation → Test-Time Compute.
