# Prompt Engineering – Module I Revision Notes
**SCSE4041 | MCQ Exam Revision**

## 1. What is Prompt Engineering?

- **Prompt:** Input/instruction/question/data given to a Generative AI model.
- **Prompt Engineering:** Designing, testing and improving prompts to get accurate, useful and consistent output in the required format.

### Why is it important?
1. **Quality:** Clear prompt = better output.
2. **Reliability:** Same task par consistent results.
3. **Risk control:** Reduces irrelevant and made-up answers.
4. **Cost-effective:** Prompt improve karna model retrain karne se cheaper hai.

### Evolution – Important Years
- Before 2018: Rule-based chatbots, task-specific NLP.
- 2018–19: Pre-trained Transformers – BERT, GPT-2.
- **2020: GPT-3 → In-context learning.**
- 2022: InstructGPT, ChatGPT → Better instruction following.
- 2022–23: Chain-of-Thought, ReAct, RAG.
- 2024 onwards: Multimodal models, reasoning models, agents, context engineering.

**In-context learning:** Model prompt mein diye instructions/examples se task perform karta hai, bina model weights change kiye.

### Industry Applications
- Customer support – Chatbots.
- Software development – Code generation/debugging.
- Data work – Invoice/resume se data extraction.
- Education – Tutoring and question generation.
- Healthcare/legal/finance – Document summarisation (human review required).

**MCQ Trap:** Prompt engineering ≠ model training or fine-tuning.

---

## 2. How Language Models Process Prompts

### Prediction-based Behaviour
LLM ka basic kaam hai **next token predict karna**.

Flow:
1. Text ko tokens mein split karta hai.
2. Attention mechanism se tokens ko process karta hai.
3. Next token ki probabilities calculate karta hai.
4. Ek token select karta hai.
5. Ye process repeat hota hai.

**Remember:** LLM normally answer generate karta hai; har answer ke liye database search nahi karta.

### Tokens
Token = Text ka chunk. Ye complete word, word ka part, punctuation ya space ho sakta hai.

- 1 token ≈ 4 characters ≈ ¾ English word.
- 100 tokens ≈ 75 words.
- 400 tokens ≈ 300 words.

Tokens matter because:
- Cost – API pricing.
- Limits – Context window.
- Speed – More tokens = more generation time.
- Energy – More tokens = more computation.
- Odd errors – Letter counting/reversing mein mistakes.

Numbers, code aur Hindi jaise non-English languages mein same meaning ke liye more tokens lag sakte hain.

### Model Settings

| Setting | Meaning | Remember |
|---|---|---|
| Temperature | Randomness control | Low = focused, High = creative |
| Top-p | Tokens ka probability-based selection | Lower p = focused |
| Max output tokens | Response ki maximum length | Hard limit |
| Stop sequence | Specific text milne par generation stop | Fixed format |

**Temperature:**
- 0–0.3: Facts, extraction, code.
- 0.7–1: Brainstorming, creative writing.

Usually temperature ya top-p mein se ek adjust karte hain, dono ko nahi.

### Hallucination
Model confidently false information generate kare = **Hallucination**.

Examples:
- Fake references.
- Wrong dates.
- Invented statistics.
- Non-existing code functions.

**Why?** Model likely text predict karta hai, automatically facts verify nahi karta.

**Important:** Persona dene se hallucination completely remove nahi hoti. Facts, numbers, citations and code verify karne chahiye.

---

## 3. Anatomy of a Prompt

A good prompt usually has 5 parts:

| Part | Meaning | Example |
|---|---|---|
| Role | Model kaun ban kar answer kare? | You are a placement trainer |
| Context | Background information | Student is applying for internships |
| Task | Kya karna hai? | Find 3 resume weaknesses |
| Examples | Desired answer ka sample | Weakness → Fix |
| Output Format | Answer kis form mein chahiye? | Table under 120 words |

### Frameworks
- **RTF:** Role, Task, Format.
- **CO-STAR:** Context, Objective, Style, Tone, Audience, Response format.

**MCQ Trick:** "You are an experienced teacher" = Role, not Context or Task.

---

## 4. Crafting Effective Prompts

### A. Clarity
Instruction simple and direct honi chahiye.

- Vague: Make this email better.
- Clear: Rewrite this email politely in under 100 words.

### B. Specificity
Exact details provide karo:
- Length – 3 bullet points.
- Audience – Class 10 student.
- Scope – Only Python 3.
- Criteria – Rank by cost, cheapest first.

**Remember:** Numbers and criteria > vague adjectives.

### C. Delimiters
Delimiters instructions aur data ko separate karte hain.

Examples:
- Triple quotes: `"""text"""`
- Triple backticks: ` ```text``` `
- XML tags: `<article>...</article>`
- Headings: `### Instructions`, `### Text`

Purpose: Model ko batana ki instruction kya hai aur process karne wala data kya hai.

Delimiters prompt injection se **partial protection** de sakte hain, complete protection nahi.

### D. Personas / Role Prompting
Model ko role dena:
- You are a senior Python developer.
- You are a strict examiner.

Benefits: Vocabulary, tone, depth and focus change ho sakte hain.

Limitation: Persona model ko extra knowledge nahi deta. "You are a doctor" bolne se answer automatically reliable nahi ho jaata.

### E. Zero-shot, One-shot, Few-shot

| Type | Meaning |
|---|---|
| Zero-shot | No example, only instruction |
| One-shot | One example |
| Few-shot | 2–5 or more examples |

**When to use:**
- Zero-shot: Simple/common task.
- One-shot: Format ek baar show karna ho.
- Few-shot: Custom labels, unusual format, specific style, edge cases.

Few-shot best practices:
1. Examples varied rakho.
2. Same format maintain karo.
3. Labels balanced rakho.
4. Examples ka style output ko influence karta hai.

**MCQ Trap:** Few-shot prompting mein model weights change nahi hote. It is NOT fine-tuning.

---

## 5. Structured Output

Model se predictable format mein answer lena = Structured Output.

### Common Formats
- Lists
- Tables
- JSON

### JSON
JSON = JavaScript Object Notation. Programs ke beech data exchange ke liye use hota hai.

Good JSON prompt mein:
1. Every field ka naam specify karo.
2. Field ka type and format batao.
3. Missing value ka rule do.
4. "Return only valid JSON" likho.
5. Expected structure ka example do.

Example missing-value rule:
`If a field is not present in the text, set it to null.`

**Important:** Prompt mein "only valid JSON" bolne se 100% guarantee nahi milti. Code mein JSON parse and validate karna chahiye (e.g. Python `json.loads`).

---

## 6. Ambiguity, Consistency and Limits

### A. Ambiguity
Prompt ke multiple meanings ho sakte hain.

Example: "List the top programming languages."

Problem: Top by what? Jobs, salary, popularity or speed?

**Fix:**
- Criteria define karo.
- Audience and length mention karo.
- Unclear ho toh model ko question ask karne do.

### B. Consistency
Same prompt se different answers aa sakte hain because generation involves sampling.

Consistency improve karne ke ways:
- Lower temperature.
- Fixed output format.
- Examples provide karo.
- System prompt mein fixed rules.
- Saved prompt templates.
- Important tasks par multiple outputs compare karo.

### C. Context Window
Context window = Maximum tokens a model can handle at once.

It includes:
- System prompt.
- Conversation.
- Documents.
- Model response.

Long conversation mein early instructions cut off, summarise ya less attention receive kar sakti hain.

**Lost in the Middle Effect:** Long input ke beech mein information hone par model us par kam attention de sakta hai.

**Fixes:**
- Important instructions start mein rakho.
- Key constraints end mein repeat karo.
- Sirf relevant document bhejo.
- Long documents ko chunks mein divide karo.
- New task ke liye fresh conversation start karo.

---

## 7. Iteration and Refinement

Prompt first attempt mein perfect hona zaroori nahi.

### Prompt Engineering Loop
1. First prompt likho.
2. Multiple test inputs par run karo.
3. Output check karo – accuracy, format, length, tone.
4. Problem identify karo.
5. Ek time par one change karo.
6. Same inputs par re-test and compare.

### Problem → Fix

| Problem | Fix |
|---|---|
| Too long/short | Exact length limit |
| Wrong format | Format specify + example |
| Too generic | Context and audience add |
| Made-up facts | Source text provide; "Not found in text" allow |
| Inconsistent | Lower temperature, examples, template |
| Ignores a rule | Rule start/system prompt mein rakho; positively state karo |

**Important:** Prompt versions and results ka record maintain karo.

---

## 8. Introduction to Multimodal Inputs

Multimodal model multiple input types handle kar sakta hai:

- Text
- Images
- Audio
- Video
- Documents/PDFs

Some models images and audio generate bhi kar sakte hain.

### Applications
- Image to text – Receipt read karna, chart explain karna.
- Document understanding – PDF se questions answer karna.
- Audio – Lecture transcription, meeting summary.
- Text to image/video – Description se image/video generate karna.

### Prompting with Images
Bad prompt: "What is this?"

Better prompt: "Read the total amount and date from this receipt."

Best practices:
- Exactly batao kya dekhna hai.
- Required output format specify karo.
- Unreadable value ke liye "unclear" likhne ko bolo.
- Perfect accuracy assume mat karo; small text misread ho sakta hai.

### Image Generation Prompt
Good image prompt mein mention karo:
1. Subject
2. Setting
3. Style
4. Lighting
5. Composition
6. Colours
7. What to avoid

---

# Last-Minute MCQ Memory Sheet

| Keyword in Question | Correct Concept |
|---|---|
| Next token prediction | LLM working |
| 400 tokens | ≈ 300 English words |
| Repeatable extraction | Low temperature |
| Confident but false answer | Hallucination |
| "You are an expert..." | Role |
| Separate instruction and data | Delimiters |
| Multiple labelled examples | Few-shot |
| All examples same label | Label bias |
| Missing JSON field | Set null |
| "Top languages" | Ambiguity |
| Early instruction ignored | Context limit / Lost in the Middle |
| Generic summary | Add audience and purpose |
| Letter counting error | Tokenisation |
| Receipt specific fields | Structured image prompt |
| JSON output | Parse and validate |
| GPT-3 (2020) | In-context learning |

**Most important distinctions:**
- Prompting ≠ Fine-tuning.
- Role ≠ Context.
- Zero-shot = 0 examples; Few-shot = multiple examples.
- Temperature ≠ Top-p.
- Fluent ≠ Correct.
- Delimiters ≠ JSON formatting.
- Prompt instruction ≠ Guaranteed valid JSON.
- Multimodal ≠ Text-only.
