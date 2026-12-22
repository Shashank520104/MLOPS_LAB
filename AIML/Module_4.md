

# CSET312 – NLP Revision Notes
## Text Preprocessing, Word Embeddings, Language Models & RNN

# 1. Text Preprocessing

### Text Preprocessing kya hota hai?

Text Preprocessing ka matlab hai raw text ko clean aur organised format mein convert karna, taaki machine learning model usse easily process kar sake.

**Example:**

Raw Text:

`"The students are studying Machine Learning!"`

Computer directly human language understand nahi karta. Isliye hum text ko chhote aur useful parts mein divide aur clean karte hain.

### Text Preprocessing ke main steps:

1. Tokenization
2. Stop-word Removal
3. Stemming
4. Lemmatization

**Yaad rakho:** Text Preprocessing = Raw text ko model ke liye ready karna.

---

# 2. Tokenization

### Tokenization kya hota hai?

Tokenization ka matlab hai ek sentence ya paragraph ko chhote parts mein divide karna. In chhote parts ko **Tokens** kehte hain.

**Example:**

Input:

`I love Machine Learning`

Output:

`["I", "love", "Machine", "Learning"]`

Yaani ek sentence ko individual words mein tod diya.

### Types of Tokenization

**1. Word Tokenization**

Sentence ko individual words mein divide karna.

Example:

`I love AI` → `I`, `love`, `AI`

**2. Sentence Tokenization**

Paragraph ko individual sentences mein divide karna.

Example:

`I love AI. AI is interesting.`

Output:
- I love AI.
- AI is interesting.

### Advantages

- Text ko process karna easy ho jata hai.
- Words ko separately analyse kar sakte hain.
- Vocabulary create karne mein help milti hai.

**Exam Trick:** Tokenization = Sentence ko small units (tokens) mein todna.

---

# 3. Stop-word Removal

### Stop-word Removal kya hota hai?

Stop words aise commonly used words hote hain jo kisi particular NLP task mein generally limited useful information dete hain.

Examples:

`is, am, are, the, a, an, in, of, and`

**Example:**

Original Sentence:

`I am learning the concepts of AI`

After Stop-word Removal:

`learning concepts AI`

Yaani unnecessary words remove kar diye.

### Iska use kyun hota hai?

1. Text ka size reduce hota hai.
2. Unnecessary words remove hote hain.
3. Processing efficient ho sakti hai.

### Important Point

Har situation mein stop words remove nahi karne chahiye.

Example:

`This movie is not good.`

Agar hum `not` remove kar denge toh sentence ka meaning change ho jayega.

**Exam Trick:** Stop-word Removal = Common aur task ke liye less useful words ko remove karna.

---

# 4. Stemming vs Lemmatization

Dono ka kaam words ko unke base form mein convert karna hai.

Lekin dono ka method different hai.

## A. Stemming

Stemming mein word ke beginning ya ending se extra characters (prefixes/suffixes) remove karke root-like form banaya jata hai.

**Examples:**

- Playing → Play
- Connected → Connect
- Studies → Studi
- Running → Run

Notice karo:

`Studies → Studi`

Ye proper English word nahi hai.

### Advantages

- Fast hota hai.
- Computational cost kam hoti hai.

### Disadvantage

Kabhi-kabhi invalid ya meaningless words generate kar deta hai.

## B. Lemmatization

Lemmatization mein word ko uske actual dictionary base form mein convert kiya jata hai.

Ye word ke grammar aur linguistic context ko consider kar sakta hai.

**Examples:**

- Playing → Play
- Studies → Study
- Running → Run
- Better → Good

### Advantages

- Meaningful base word deta hai.
- Generally more accurate hota hai.

### Disadvantage

Stemming ke comparison mein computationally expensive ho sakta hai.

## Difference Table

| Stemming | Lemmatization |
|---|---|
| Word ko cut karta hai | Meaningful base form find karta hai |
| Invalid word de sakta hai | Dictionary word deta hai |
| Usually faster | Usually slower |
| Studies → Studi | Studies → Study |
| Better → Bet (possible stem) | Better → Good |

**Exam Trick:**

- Stemming = Word ko cut karna.
- Lemmatization = Word ka actual base form find karna.

---

# 5. Word Embeddings / Text Representation

### Problem kya hai?

Computer words ko directly understand nahi kar sakta. Computer numerical values ke through information process karta hai.

Isliye words ko numbers ya vectors mein convert karna padta hai.

Is process ko **Text Representation** kehte hain.

### Word Embeddings kya hote hain?

Word Embeddings ek technique hai jisme words ko numerical vectors mein represent kiya jata hai.

Example:

`King, Queen, Man, Woman`

In words ko numerical vectors mein convert kiya ja sakta hai.

Similar meaning ya context wale words ke vectors generally ek doosre ke closer ho sakte hain.

### Main Techniques

1. Bag of Words (BoW)
2. TF-IDF
3. Word2Vec
4. GloVe

---

# 6. Bag of Words (BoW)

### Bag of Words kya hota hai?

BoW ek text representation technique hai jo sentence mein har word kitni baar aaya hai, uska count store karti hai.

Ismein word order aur context generally consider nahi kiya jata.

### Example

Do sentences hain:

- S1: I love AI
- S2: I love ML

**Step 1: Vocabulary banao**

`[I, love, AI, ML]`

**Step 2: Word frequency count karo**

| Sentence | I | love | AI | ML |
|---|---:|---:|---:|---:|
| S1 | 1 | 1 | 1 | 0 |
| S2 | 1 | 1 | 0 | 1 |

Ab har sentence numerical vector ban gaya.

S1 = `[1, 1, 1, 0]`

S2 = `[1, 1, 0, 1]`

### Advantages

1. Simple aur easy to implement.
2. Text ko numbers mein convert karta hai.
3. Basic text classification mein useful hai.

### Disadvantages

1. Word order ignore karta hai.
2. Word ka actual meaning understand nahi karta.
3. Vocabulary badi hone par vectors bahut large aur sparse ho sakte hain.

**Important Example:**

`Dog bites man`

`Man bites dog`

Dono sentences ka BoW representation same ho sakta hai, kyunki words same hain.

Lekin dono ka meaning different hai.

**Exam Trick:** BoW = Vocabulary + Word Counts.

---

# 7. TF-IDF

### Full Form

Term Frequency – Inverse Document Frequency.

### TF-IDF kya hota hai?

TF-IDF ek technique hai jo calculate karti hai ki koi particular word ek document ke liye kitna important hai, poore document collection ke comparison mein.

Simple example:

Maan lo tumhare paas 100 documents hain.

Word `the` almost har document mein aata hai. Isliye ye kisi particular document ko identify karne mein zyada useful nahi hai.

Lekin word `neural` sirf kuch documents mein aata hai. Ye relatively more informative ho sakta hai.

TF-IDF isi importance ko calculate karta hai.

## Two Components

### 1. TF – Term Frequency

TF batata hai ki ek particular document mein word kitni baar aaya hai.

Formula:

\[
TF(t,d)=\frac{\text{Word count}}{\text{Total words in document}}
\]

Example:

Document: `AI is useful and AI is interesting`

Total words = 6

AI appears = 2 times.

\[
TF(AI)=\frac{2}{6}=0.333
\]

### 2. IDF – Inverse Document Frequency

IDF batata hai ki koi word total documents mein kitna common ya rare hai.

Formula:

\[
IDF(t)=\log\left(\frac{N}{DF(t)}\right)
\]

Where:

- N = Total number of documents.
- DF = Number of documents containing that word.

Agar word almost sabhi documents mein hai toh IDF low hoga.

Agar word bahut kam documents mein hai toh IDF high hoga.

### Final TF-IDF Formula

\[
TF\text{-}IDF=TF\times IDF
\]

### Advantages

1. Important words identify karta hai.
2. Common words ko lower importance deta hai.
3. Document classification mein useful hai.
4. Search engines mein useful ho sakta hai.

### Disadvantages

1. Word ka actual meaning understand nahi karta.
2. Word order ignore karta hai.
3. Contextual meaning properly capture nahi karta.

**Exam Trick:**

- TF = Ek document mein word kitni baar aaya?
- IDF = Total documents mein word kitna rare hai?
- TF-IDF = Word ki overall importance.

---

# 8. Word2Vec

### Word2Vec kya hota hai?

Word2Vec ek neural-network-based technique hai jo words ko dense numerical vectors mein convert karti hai.

Ye surrounding words (context) ko dekhkar word representations learn karta hai.

Simple example:

`King, Queen, Man, Woman`

Word2Vec aise words ke semantic relationships learn kar sakta hai jo similar context mein use hote hain.

### Word2Vec ke 2 types hote hain:

## A. CBOW (Continuous Bag of Words)

CBOW surrounding/context words ki help se centre word predict karta hai.

Example:

`I am learning ___ today`

Model surrounding words ko dekhkar missing word predict karega.

Yaani:

**Context → Centre Word**

## B. Skip-gram

Skip-gram centre word ki help se surrounding/context words predict karta hai.

Example:

Given word:

`Learning`

Model predict karega ki iske aas-paas kaun se words aa sakte hain, jaise `am`, `today`.

Yaani:

**Centre Word → Context**

### Difference

| CBOW | Skip-gram |
|---|---|
| Context se centre word predict karta hai | Centre word se context predict karta hai |
| Context → Centre | Centre → Context |
| Frequently occurring words ke liye efficient ho sakta hai | Rare words ke liye useful ho sakta hai |

### Advantages

1. Dense word vectors generate karta hai.
2. Semantic relationships learn kar sakta hai.
3. Similar context wale words ki similarity capture karta hai.
4. NLP tasks mein useful hai.

### Disadvantages

1. Usually ek word ka ek static vector learn karta hai.
2. Different meanings of same word ko properly distinguish nahi kar pata.
3. Good representations ke liye sufficient training data chahiye.

**Exam Trick:**

- CBOW = Context se Centre.
- Skip-gram = Centre se Context.

---

# 9. GloVe

### Full Form

Global Vectors for Word Representation.

### GloVe kya hota hai?

GloVe ek word embedding technique hai jo large text corpus mein words ke co-occurrence statistics ko analyse karke word vectors learn karti hai.

Simple language mein:

GloVe check karta hai ki kaun se words ek doosre ke saath kitni baar appear hote hain.

Example:

- Doctor ke saath Hospital, Patient, Medicine.
- Teacher ke saath School, Student, Classroom.

GloVe in relationships ko use karke words ki numerical representations learn karta hai.

### Advantages

1. Dense word vectors create karta hai.
2. Global word co-occurrence information use karta hai.
3. Semantic relationships capture kar sakta hai.
4. NLP applications mein useful hai.

### Disadvantage

Ye generally static word vectors generate karta hai, isliye ek word ke multiple meanings ko context ke according separately represent nahi kar pata.

---

# 10. Word2Vec vs GloVe

| Word2Vec | GloVe |
|---|---|
| Predictive approach | Global statistical approach |
| Local context window use karta hai | Global co-occurrence statistics use karta hai |
| CBOW aur Skip-gram architectures | Co-occurrence matrix-based learning |
| Dense vectors generate karta hai | Dense vectors generate karta hai |

**Simple Difference:**

- Word2Vec = Nearby words ko dekhkar learn karta hai.
- GloVe = Large corpus mein words ke co-occurrence patterns ko dekhkar learn karta hai.

---

# 11. BoW vs TF-IDF vs Word2Vec vs GloVe

| Technique | Simple Meaning | Representation |
|---|---|---|
| BoW | Word count karta hai | Sparse vector |
| TF-IDF | Word importance calculate karta hai | Sparse weighted vector |
| Word2Vec | Context se learn karta hai | Dense vector |
| GloVe | Global co-occurrence se learn karta hai | Dense vector |

**Ek line mein yaad karo:**

- BoW = Count.
- TF-IDF = Importance.
- Word2Vec = Context.
- GloVe = Co-occurrence.

---

# 12. Sequential Models

### Sequential Models kya hote hain?

Sequential models aise models hote hain jo data ko sequence/order ke according process karte hain.

Yaani data ka order important hota hai.

### Examples

1. Sentences and text.
2. Speech.
3. Time-series data.
4. Video sequences.

### Order important kyun hai?

Example:

`Dog bites man`

`Man bites dog`

Dono sentences mein same words hain, lekin order change hone se meaning change ho gaya.

Isliye sequential models data ke order ko consider karte hain.

---

# 13. Language Models

### Language Model kya hota hai?

Language Model ek model hai jo language ke patterns learn karta hai aur words ya sentences ki probability estimate kar sakta hai.

Ye next word predict karne mein bhi use hota hai.

Example:

`I am going to the ____`

Model context ke basis par `market` predict kar sakta hai.

### Applications

1. Text generation.
2. Next-word prediction.
3. Machine translation.
4. Speech recognition.
5. Chatbots.

---

# 14. RNN – Recurrent Neural Network

### RNN kya hota hai?

RNN ka full form hai Recurrent Neural Network.

Ye ek neural network architecture hai jo sequential data ko process karta hai aur previous information ko hidden state ke through remember karta hai.

### Simple Example

Maan lo tum ye sentence padh rahe ho:

`I love Machine Learning`

Tum jab `Learning` word padhte ho toh tumhe previous words ka context yaad hota hai.

RNN bhi kuch aisa hi karta hai.

Ye previous information ko next time step tak carry forward karta hai.

### RNN ka Working

1. First word input hota hai.
2. RNN us word ko process karke hidden state generate karta hai.
3. Second word input hota hai.
4. Second word ke saath previous hidden state bhi use hoti hai.
5. Ye process har next word ke liye repeat hota hai.

Example:

- I → H1
- love + H1 → H2
- Machine + H2 → H3
- Learning + H3 → H4

Yaani RNN previous information use karke current input process karta hai.

### RNN Architecture ke Components

**1. Input (xₜ)**

Current time step par jo input receive hota hai.

**2. Hidden State (hₜ)**

Previous aur current input se information store karta hai.

**3. Previous Hidden State (hₜ₋₁)**

Previous time step ki information carry karta hai.

**4. Output**

Model ka prediction ya output.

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

1. Sequential data process kar sakta hai.
2. Previous information remember karne mein help karta hai.
3. Text aur speech processing mein useful hai.
4. Time-series prediction mein use hota hai.
5. Language modelling mein useful hai.

### Applications

- Text generation.
- Sentiment analysis.
- Speech recognition.
- Language modelling.
- Time-series forecasting.

---

# 15. Limitations of RNN

### 1. Vanishing Gradient Problem

Jab backpropagation ke time gradients bahut small ho jaate hain, toh model ko previous time steps ki information learn karne mein difficulty hoti hai.

**Simple Example:**

Sentence ke starting mein important information hai, lekin sentence bahut long hai.

Basic RNN us starting information ko properly learn nahi kar pata.

**Solutions:**

- LSTM.
- GRU.
- Suitable weight initialization.
- Appropriate activation functions.

### 2. Exploding Gradient Problem

Jab backpropagation ke time gradients bahut large ho jaate hain, toh model ke weight updates excessively large ho sakte hain.

Isse training unstable ho jaati hai.

**Solution:**

- Gradient Clipping.
- Suitable weight initialization.
- Proper learning rate.

### Difference

| Vanishing Gradient | Exploding Gradient |
|---|---|
| Gradient bahut small ho jata hai | Gradient bahut large ho jata hai |
| Learning slow ho sakti hai | Training unstable ho sakti hai |
| Long-term dependencies learn karna difficult | Weight updates excessively large |
| LSTM/GRU help kar sakte hain | Gradient Clipping useful hai |

---

# 16. Important Exam Differences

## Tokenization vs Stop-word Removal

| Tokenization | Stop-word Removal |
|---|---|
| Text ko tokens mein divide karta hai | Selected common words remove karta hai |
| Individual words/sentences banata hai | Unnecessary words reduce karta hai |
| I love AI → I, love, AI | I am learning AI → learning, AI |

## Stemming vs Lemmatization

| Stemming | Lemmatization |
|---|---|
| Word ko cut karta hai | Actual base form find karta hai |
| Invalid words possible | Meaningful words |
| Faster | Relatively slower |

## BoW vs TF-IDF

| BoW | TF-IDF |
|---|---|
| Word count use karta hai | Word importance calculate karta hai |
| Simple frequency | Frequency + document rarity |
| Meaning capture nahi karta | Meaning capture nahi karta |

## RNN vs Feedforward Neural Network

| RNN | Feedforward Network |
|---|---|
| Sequential data ke liye | General fixed-size inputs ke liye |
| Hidden state maintain karta hai | Recurrent hidden state nahi hoti |
| Previous information use karta hai | Recurrent memory nahi hoti |
| Text aur time series mein useful | Classification aur regression mein useful |

---

# 17. One-Line Revision – Exam se pehle

1. **Text Preprocessing:** Raw text ko clean aur structured banana.
2. **Tokenization:** Text ko small units mein divide karna.
3. **Stop-word Removal:** Common aur task ke liye less useful words remove karna.
4. **Stemming:** Word ke prefixes/suffixes remove karke root-like form banana.
5. **Lemmatization:** Word ko meaningful dictionary base form mein convert karna.
6. **Word Embeddings:** Words ko numerical vectors mein represent karna.
7. **BoW:** Words ki frequency count karna.
8. **TF-IDF:** Word ki document mein importance calculate karna.
9. **Word2Vec:** Context ke basis par word vectors learn karna.
10. **GloVe:** Global co-occurrence statistics se word vectors learn karna.
11. **CBOW:** Context words se centre word predict karna.
12. **Skip-gram:** Centre word se context words predict karna.
13. **Sequential Model:** Data ka order consider karna.
14. **Language Model:** Language patterns learn karke word sequence ki probability/prediction karna.
15. **RNN:** Previous information ko hidden state mein carry forward karna.
16. **Hidden State:** Previous information ki memory-like representation.
17. **Vanishing Gradient:** Gradient bahut small ho jana.
18. **Exploding Gradient:** Gradient bahut large ho jana.

---

# 18. Exam Important Points

- Stemming vs Lemmatization mein `Studies → Studi` vs `Studies → Study` example zaroor likhna.
- BoW mein mention karna ki word order ignore hota hai.
- TF-IDF mein TF aur IDF dono formulas likhna.
- Word2Vec mein CBOW aur Skip-gram explain karna.
- GloVe mein global co-occurrence statistics mention karna.
- RNN ke answer mein architecture diagram aur hidden state explain karna.
- Vanishing Gradient mein long-term dependencies ki problem likhna.
- Exploding Gradient mein Gradient Clipping solution likhna.

## Complete Flow

Raw Text

↓

Text Preprocessing

↓

Tokenization → Stop-word Removal → Stemming / Lemmatization

↓

Numerical Representation

↓

BoW / TF-IDF / Word2Vec / GloVe

↓

Sequential Model (RNN)

↓

Prediction / Output

