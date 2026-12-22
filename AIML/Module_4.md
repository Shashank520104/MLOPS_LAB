

# CSET312 – NLP Revision Notes
## Text Preprocessing, Word Embeddings and RNN

---

# 1. Text Preprocessing

### Definition

Text preprocessing is the process of cleaning and transforming raw text into a structured format so that machine learning and NLP models can process it effectively.

### Why is it important?

1. Removes unnecessary information.
2. Reduces text complexity.
3. Improves consistency.
4. Helps models extract meaningful features.
5. Improves the efficiency of NLP tasks.

### Main Steps

1. Tokenization
2. Stop-word Removal
3. Stemming
4. Lemmatization

---

# 2. Tokenization

### Definition

Tokenization is the process of splitting text into smaller units called tokens, such as words or sentences.

**Example:**

Input: `I love Machine Learning`

Output: `["I", "love", "Machine", "Learning"]`

### Types

**1. Word Tokenization:** Splits sentences into individual words.

**2. Sentence Tokenization:** Splits paragraphs into individual sentences.

### Advantages

- Makes text easier to process.
- Helps in vocabulary creation.
- Useful for feature extraction.

**Remember:** Tokenization = Breaking text into smaller units.

---

# 3. Stop-word Removal

### Definition

Stop-word removal is the process of removing commonly occurring words that may provide limited useful information for a particular NLP task.

**Examples:** is, am, are, the, a, an, in, of.

**Example:**

Input: `I am learning the concepts of AI`

Output: `learning concepts AI`

### Advantages

1. Reduces text size.
2. Removes unnecessary words.
3. Can improve processing efficiency.

### Limitation

Stop words should not always be removed.

Example: `This movie is not good.`

Removing "not" changes the meaning.

---

# 4. Stemming vs Lemmatization

Both techniques convert words into their base or root forms.

### A. Stemming

Stemming removes prefixes or suffixes from words to produce a root-like form.

Examples:

- Playing → Play
- Connected → Connect
- Studies → Studi

Advantages:
- Fast.
- Computationally inexpensive.

Disadvantage:
- May generate invalid words.

### B. Lemmatization

Lemmatization converts words into their meaningful dictionary base form using linguistic knowledge.

Examples:

- Playing → Play
- Studies → Study
- Better → Good
- Running → Run

Advantages:
- Produces meaningful base words.
- Usually more linguistically accurate.

Disadvantage:
- More computationally expensive than simple stemming.

### Difference Table

| Stemming | Lemmatization |
|---|---|
| Removes word endings | Finds dictionary base form |
| May generate invalid words | Produces meaningful words |
| Usually faster | Usually slower |
| Studies → Studi | Studies → Study |
| Better → Bet (possible stem) | Better → Good |

**Exam Trick:** Stemming cuts words; Lemmatization understands the meaningful base form.

---

# 5. Word Embeddings / Text Representation

### Definition

Word representation is the process of converting text or words into numerical representations so that machine learning models can process them.

Word embeddings represent words as dense numerical vectors.

### Why are they used?

1. Computers process numerical values.
2. Help represent words mathematically.
3. Can capture semantic relationships.
4. Help NLP models process textual information.

### Main Techniques

1. Bag of Words
2. TF-IDF
3. Word2Vec
4. GloVe

---

# 6. Bag of Words (BoW)

### Definition

Bag of Words is a text representation technique that represents documents using the frequency or count of words in a vocabulary.

### Example

Sentences:

- S1: I love AI
- S2: I love ML

Vocabulary:

`[I, love, AI, ML]`

| Sentence | I | love | AI | ML |
|---|---:|---:|---:|---:|
| S1 | 1 | 1 | 1 | 0 |
| S2 | 1 | 1 | 0 | 1 |

### Advantages

1. Simple to implement.
2. Easy to understand.
3. Useful for basic text classification.
4. Converts text into numerical features.

### Disadvantages

1. Ignores word order.
2. Does not capture semantic meaning.
3. Can produce high-dimensional sparse vectors.

**Important:** BoW = Vocabulary + Word Frequency.

---

# 7. TF-IDF

### Full Form

Term Frequency – Inverse Document Frequency.

### Definition

TF-IDF is a text representation technique that measures the importance of a word in a document relative to a collection of documents.

It gives higher importance to words that are frequent in a particular document but relatively rare across the document collection.

### Components

**1. Term Frequency (TF)**

Measures how frequently a term appears in a document.

\[
TF(t,d)=\frac{\text{Count of term }t}{\text{Total terms in document}}
\]

**2. Inverse Document Frequency (IDF)**

Measures how rare or informative a term is across documents.

\[
IDF(t)=\log\left(\frac{N}{DF(t)}\right)
\]

Where:

- N = Total number of documents.
- DF(t) = Number of documents containing term t.

### Final Formula

\[
TF\text{-}IDF=TF\times IDF
\]

### Example

If a word appears frequently in one document but rarely in the entire collection, its TF-IDF score may be high.

If a word appears in almost every document, its IDF becomes low.

### Advantages

- Identifies important words.
- Reduces the importance of common words.
- Useful for document classification and information retrieval.

### Disadvantages

- Does not understand word meaning.
- Generally ignores word order.
- Does not capture semantic similarity effectively.

---

# 8. Word2Vec

### Definition

Word2Vec is a neural-network-based word embedding technique that learns dense vector representations of words based on their surrounding context.

Words appearing in similar contexts tend to have similar vector representations.

### Two Architectures

**1. CBOW (Continuous Bag of Words)**

Predicts the target or centre word using surrounding context words.

Example:

`I am learning ___ today`

The model predicts the missing word using surrounding words.

**2. Skip-gram**

Predicts surrounding context words using the target or centre word.

Example:

Given: `learning`

Predicts surrounding words such as `am` and `today`.

### Advantages

1. Learns dense word vectors.
2. Captures semantic relationships.
3. Represents similarity between words.
4. Useful in NLP applications.

### Disadvantages

1. Usually learns one static vector per word.
2. May struggle with words having multiple meanings.
3. Requires training data to learn useful representations.

**Remember:**

- CBOW = Context → Centre word.
- Skip-gram = Centre word → Context.

---

# 9. GloVe

### Full Form

Global Vectors for Word Representation.

### Definition

GloVe is a word embedding technique that learns dense word vectors using global word co-occurrence statistics from a text corpus.

It analyses how frequently words appear together across a large collection of documents.

### Example

- Doctor commonly appears with hospital, patient and medicine.
- Teacher commonly appears with school, student and classroom.

GloVe uses such co-occurrence information to learn word representations.

### Advantages

1. Captures semantic relationships.
2. Uses global co-occurrence information.
3. Generates dense word vectors.
4. Useful for NLP tasks.

### Disadvantage

It generally learns static word representations and may not capture different meanings of a word in different contexts.

---

# 10. Word2Vec vs GloVe

| Word2Vec | GloVe |
|---|---|
| Predictive approach | Global statistical approach |
| Uses local context windows | Uses global co-occurrence statistics |
| CBOW and Skip-gram | Co-occurrence matrix-based learning |
| Learns dense word vectors | Learns dense word vectors |

**Important:** Both techniques generate dense word embeddings and can capture semantic relationships.

---

# 11. Comparison: BoW, TF-IDF, Word2Vec and GloVe

| Technique | Main Idea | Representation |
|---|---|---|
| BoW | Counts word occurrences | Sparse vector |
| TF-IDF | Measures word importance | Sparse weighted vector |
| Word2Vec | Learns from surrounding context | Dense vector |
| GloVe | Learns from global co-occurrence statistics | Dense vector |

### Quick Memory Trick

- BoW = Count words.
- TF-IDF = Calculate word importance.
- Word2Vec = Learn from context.
- GloVe = Learn from global co-occurrence.

---

# 12. Sequential Models

### Definition

Sequential models are machine learning models designed to process data where the order of elements is important.

### Examples

1. Text and sentences.
2. Speech signals.
3. Time-series data.
4. Video sequences.

### Why are sequential models required?

In language, the order of words affects meaning.

Example:

- Dog bites man.
- Man bites dog.

Both contain the same words, but their meanings are different.

Sequential models consider the order of input elements.

---

# 13. Language Models

### Definition

A language model is a model that learns patterns in language and estimates the probability of a sequence of words or predicts the next word.

Example:

`I am going to the ____`

A language model may predict `market` based on the learned context.

### Applications

- Text generation.
- Next-word prediction.
- Machine translation.
- Speech recognition.
- Chatbots.

---

# 14. Recurrent Neural Network (RNN)

### Definition

A Recurrent Neural Network (RNN) is a neural network architecture designed to process sequential data by maintaining information from previous time steps through a hidden state.

### How does RNN work?

Example:

Sentence: `I love machine learning`

1. Processes the first word and creates hidden state H1.
2. Processes the second word using current input and previous hidden state H1.
3. Generates H2.
4. Continues processing the remaining words.
5. Uses previous information to understand the sequence.

### RNN Components

**1. Input (xₜ):** Current input at time step t.

**2. Hidden State (hₜ):** Stores information learned from previous inputs and current input.

**3. Previous Hidden State (hₜ₋₁):** Carries information from the previous time step.

**4. Output:** Prediction generated at a particular time step.

### RNN Formula

\[
h_t=f(W_{xh}x_t+W_{hh}h_{t-1}+b)
\]

Where:

- xₜ = Current input.
- hₜ = Current hidden state.
- hₜ₋₁ = Previous hidden state.
- Wₓₕ = Input-to-hidden weights.
- Wₕₕ = Hidden-to-hidden weights.
- b = Bias.
- f = Activation function.

### Advantages of RNN

1. Processes sequential data.
2. Maintains information from previous time steps.
3. Shares weights across time steps.
4. Useful for language modelling and sequence prediction.

### Limitations of RNN

1. Vanishing gradient problem.
2. Exploding gradient problem.
3. Difficulty learning long-term dependencies.
4. Sequential computation makes parallelization difficult.

### Applications

- Language modelling.
- Text generation.
- Sentiment analysis.
- Speech recognition.
- Time-series prediction.

---

# 15. Vanishing and Exploding Gradients in RNN

### A. Vanishing Gradient

When gradients become extremely small during backpropagation through many time steps, the model struggles to learn long-term dependencies.

**Effect:** Earlier information may not be learned effectively.

**Solutions:**
- LSTM.
- GRU.
- Suitable weight initialization.
- Appropriate activation functions.

### B. Exploding Gradient

When gradients become extremely large during backpropagation, training can become unstable.

**Effects:**
- Very large weight updates.
- Unstable training.
- Loss may become extremely large.

**Solution:** Gradient Clipping, suitable initialization and proper learning rate.

### Difference

| Vanishing Gradient | Exploding Gradient |
|---|---|
| Gradients become very small | Gradients become very large |
| Learning becomes slow or stops | Training becomes unstable |
| Long-term dependencies are difficult to learn | Weight updates become excessively large |
| LSTM/GRU can help | Gradient clipping can help |

---

# 16. Important Exam Differences

### Tokenization vs Stop-word Removal

| Tokenization | Stop-word Removal |
|---|---|
| Splits text into tokens | Removes selected common words |
| Creates individual words or sentences | Reduces unnecessary tokens |
| Example: I love AI → I, love, AI | I, am learning AI → learning, AI |

### Stemming vs Lemmatization

| Stemming | Lemmatization |
|---|---|
| Removes word endings | Finds meaningful dictionary base form |
| May produce invalid words | Produces meaningful words |
| Usually faster | Usually slower |

### BoW vs TF-IDF

| BoW | TF-IDF |
|---|---|
| Uses word counts | Uses weighted word importance |
| Frequent words get higher counts | Common words across documents get lower IDF |
| Ignores semantic meaning | Ignores semantic meaning |

### RNN vs Traditional Feedforward Network

| RNN | Feedforward Network |
|---|---|
| Designed for sequential data | Designed for ordinary fixed-size input |
| Maintains hidden state | No recurrent hidden state |
| Uses previous information | Processes input without recurrent memory |
| Useful for language and time series | Useful for classification and regression |

---

# 17. Most Important One-Line Revision

1. **Tokenization:** Breaking text into smaller units called tokens.
2. **Stop-word Removal:** Removing selected commonly occurring words.
3. **Stemming:** Removing prefixes or suffixes to obtain a root-like form.
4. **Lemmatization:** Converting a word into its meaningful dictionary base form.
5. **Bag of Words:** Represents text using word counts.
6. **TF-IDF:** Measures the importance of a word in a document.
7. **Word2Vec:** Learns word vectors using surrounding context.
8. **GloVe:** Learns word vectors using global co-occurrence statistics.
9. **CBOW:** Predicts a target word from context words.
10. **Skip-gram:** Predicts context words from a target word.
11. **Sequential Model:** Processes data where order matters.
12. **Language Model:** Learns language patterns and predicts word sequences.
13. **RNN:** Processes sequential data using hidden states.
14. **Hidden State:** Carries information from previous time steps.
15. **Vanishing Gradient:** Gradients become very small.
16. **Exploding Gradient:** Gradients become very large.

---

# 18. Important Exam Tips

- If asked to compare Stemming and Lemmatization, write `Studies → Studi` vs `Studies → Study`.
- If asked about BoW, always mention that it ignores word order.
- If asked about TF-IDF, write both TF and IDF formulas.
- If asked about Word2Vec, explain CBOW and Skip-gram.
- If asked about GloVe, mention global word co-occurrence statistics.
- If asked about RNN, draw an unrolled RNN diagram and explain hidden states.
- If asked about Vanishing Gradient, mention difficulty in learning long-term dependencies.
- If asked about Exploding Gradient, mention Gradient Clipping as a solution.

**Final Concept Flow:**

Raw Text → Text Preprocessing → Numerical Representation / Word Embeddings → Sequential Model (RNN) → Prediction

