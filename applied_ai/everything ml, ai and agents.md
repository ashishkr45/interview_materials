# PART A: CLASSIC MACHINE LEARNING

## 1. Big Picture

- **Machine Learning (ML)** = teaching a computer to find patterns in data so it can predict on **new, unseen data** without explicit rules.
- Two main branches: **Supervised** and **Unsupervised** learning.
- **Features** (input / independent variables) = the information you feed in.
- **Target** (label / output / dependent variable) = what you want to predict.
- **Training data** = data where the correct answers are known. The model learns from it.
- **Generalization** = doing well on data the model has never seen. This is the real goal.
- Most recent AI progress (ChatGPT, image generation) is driven by **neural networks**.

## 2. Supervised vs Unsupervised

### Supervised learning

- Data **with** correct answers (labels).
- Like showing a kid labelled pictures of cats and dogs, then asking "what is this new picture?"
- **Regression**: predict a **number** (price, temperature).
- **Classification**: predict a **category** (spam / not spam).
- Example (regression): predict house price from square footage, location, year built.
- Example (classification): label an email as Primary, Social, Promotions or Updates.

### Unsupervised learning

- Data **without** answers. The algorithm finds structure on its own.
- Like giving a kid a pile of animal pictures and saying "group similar ones".
- Example: group customers into segments by buying behaviour, with no predefined segments.

## 3. Linear Regression (Regression)

- Finds the **best straight line** through the data.
- Model with many features (**multiple linear regression**):

$$\hat{y} = w_1 x_1 + w_2 x_2 + \dots + w_n x_n + b$$

- $w_i$ = **weight** (how much feature $x_i$ matters), $b$ = **bias / intercept**.
- "Best" = smallest **sum of squared errors** (**least squares**):

$$\text{SSE} = \sum_{i=1}^{m} \left( y_i - \hat{y}_i \right)^2$$

- Why squared? Positive and negative errors don't cancel, and big mistakes are punished more.
- Example: house price. Each extra 100 sq ft adds a fixed amount; house age has almost no effect.
- Example: each +1 shoe size means about +2 inches in height on average.
- Interview point: many fancy models, including neural networks, are **extensions of this idea**.
- Weakness: only **linear** relationships, sensitive to outliers.

## 4. Logistic Regression (Classification)

- Despite the name, it is **classification**, the most basic one.
- Fits an **S-shaped curve** (**sigmoid**) instead of a line:

$$\sigma(z) = \frac{1}{1 + e^{-z}}, \qquad z = w_1x_1 + \dots + w_nx_n + b$$

- Output is a **probability** between 0 and 1:

$$P(y=1 \mid x) = \sigma(w^\top x + b)$$

- Pick a **threshold** (usually 0.5): above = class 1, below = class 0.
- Loss used for training (**binary cross-entropy**):

$$L = -\frac{1}{m}\sum_{i=1}^{m}\left[ y_i \log \hat{p}_i + (1-y_i)\log(1-\hat{p}_i) \right]$$

- Example: email spam detector says 92% spam, so it is flagged.
- Example: predict if a customer will leave (churn).
- Strength: simple, fast, explainable. Weakness: straight-line boundary only.

## 5. K-Nearest Neighbors (KNN)

- Works for **regression and classification**.
- **Non-parametric**: learns **no equation**, it just stores the data.
- For a new point:
    1. Find the **K closest** training points using a distance, usually Euclidean:

$$d(x, x') = \sqrt{\sum_{j=1}^{n} \left( x_j - x'_j \right)^2}$$

2. **Classification**: majority vote. **Regression**: average of their values.

- Example (classification): to guess apple vs orange, look at the 5 most similar fruits by weight and colour. If 4 are apples, predict apple.
- Example (regression): estimate house price as the average of the 3 most similar nearby houses.
- **K is a hyperparameter**:
    - K too small (1 or 2): memorizes training data. **Overfitting**.
    - K too large (1000): too blurry. **Underfitting**.
    - Pick K with **cross-validation**.
- Weakness: slow on big data, needs **feature scaling**.

## 6. Support Vector Machine (SVM)

- Mainly **classification**, can do regression.
- Draws a **decision boundary** (a **hyperplane** in high dimensions):

$$w^\top x + b = 0$$

- Chooses the boundary with the **largest margin** (widest gap between classes):

$$\text{margin} = \frac{2}{\lVert w \rVert}$$

- So SVM minimizes $\tfrac{1}{2}\lVert w\rVert^2$ subject to every point being on the correct side.
- **Support vectors** = the few points on the edge of the margin. Only they define the boundary, so it is memory efficient.
- Strong when **features are many compared to data points**.
- **Kernel functions** allow curved boundaries (see deep-dive 14.3). Common: linear, polynomial, **RBF**, sigmoid.
- Example: separate cats from elephants using weight and nose length.
- Example: classify cancer vs healthy cells from thousands of gene features with few samples.

## 7. Naive Bayes (Classification)

- Based on **Bayes' theorem**:

$$P(C \mid x) = \frac{P(x \mid C), P(C)}{P(x)}$$

- **Naive** assumption: all features are independent given the class:

$$P(C \mid x_1, \dots, x_n) ;\propto; P(C) \prod_{i=1}^{n} P(x_i \mid C)$$

- Very **fast and cheap**.
- Example (spam filter):
    1. Count word frequencies in spam and non-spam emails.
    2. For a new email, multiply the word probabilities per class.
    3. Pick the class with the higher score. "Lottery" and "winner" push it to spam.
- Best for: text classification, sentiment analysis.

## 8. Decision Trees

- A flowchart of **yes/no questions** that splits data step by step. End boxes = **leaf nodes**.
- Goal: make each leaf **pure** (mostly one class).
- Example: heart attack risk. Age over 60? Yes. Blood pressure high? Yes. So high risk.
- Strength: easy to **explain and visualize**.
- Weakness: one deep tree **overfits** easily, so we use ensembles.
- How splits are chosen: see deep-dive 14.4.

## 9. Ensemble Methods

- **Ensemble** = combine many simple models into a stronger one (wisdom of the crowd).

| Style        | How it works                                                         | Example                              |
| ------------ | -------------------------------------------------------------------- | ------------------------------------ |
| **Bagging**  | Many models trained **in parallel** on random subsets, then vote     | Random Forest                        |
| **Boosting** | Models trained **in sequence**, each fixes the previous one's errors | AdaBoost, Gradient Boosting, XGBoost |

### Bagging and Random Forest

- **Bootstrap** = random sample of the training data **with replacement**.
- Each tree uses a different subset of rows **and** a random subset of features, so trees are **less correlated**.
- Final answer: majority vote (classification) or average (regression):

$$\hat{y} = \frac{1}{T}\sum_{t=1}^{T} f_t(x)$$

- Example: loan default prediction with 200 trees. If 150 say "default", the forest says default.

### Boosting

- Start with a **weak learner** (slightly better than guessing).
- Each new model focuses on the **errors** of the previous ones; the final model is a sum:

$$F_m(x) = F_{m-1}(x) + \eta , h_m(x)$$

- $\eta$ = **learning rate**, $h_m$ = the new small tree.
- Usually more accurate than random forest, but **slower** and **more prone to overfitting**.
- Example: fraud detection. Model 1 misses some frauds, model 2 focuses on those, and so on.

## 10. Neural Networks and Deep Learning

- Start from logistic regression, then add **hidden layers**.
- **Problem solved**: raw inputs (pixels) are not directly useful, and hand-designing features is painful (**manual feature engineering**).
- Neural nets **learn features automatically** (**implicit feature engineering**).
- Layers: **input** (raw data), **hidden** (learned features), **output** (prediction).
- One neuron:

$$a = \phi!\left( \sum_{i} w_i x_i + b \right)$$

- **Single-layer perceptron** = basically multi-feature regression. **Deep learning** = many hidden layers.
- Example (digits): layer 1 finds edges, layer 2 finds loops and strokes, output decides "1" or "8".
- Example (faces): edges, then eyes and noses, then a whole face.
- We usually **don't know** what hidden features mean, only that predictions are good.
- Weakness: needs lots of data and compute, hard to interpret.
- Foundation of **LLMs, image models and AI agents**.

## 11. Clustering (Unsupervised)

- **Clustering is not classification**: classification has known labels, clustering has none.
- Example: group customers into segments, or news articles by topic.

### K-Means

- **K** = number of clusters (hyperparameter).
- Steps:
    1. Randomly place **K centers**.
    2. Assign each point to its **nearest** center.
    3. **Move each center** to the mean of its points.
    4. Repeat 2 and 3 until centers stop moving.
- It minimizes:

$$J = \sum_{k=1}^{K} \sum_{x \in C_k} \lVert x - \mu_k \rVert^2$$

- Example: e-commerce splits customers into budget shoppers, regular buyers, big spenders.
- Weakness: must choose K, best for round similar-sized clusters.
- Other algorithms: **hierarchical** and **DBSCAN** (14.6, 14.7).

## 12. Dimensionality Reduction

- **Reduce the number of features** while keeping most information.
- Benefits: faster, less noise, less overfitting, easier visualization.
- Can be a **pre-processing step** before supervised learning.
- Example: you don't need full-resolution pixels to recognize an airplane.

### PCA (Principal Component Analysis)

- Finds new axes (**principal components**) capturing the **most variance**.
- PC1 captures the most, PC2 is perpendicular and captures the next most, and so on. Drop weak ones.
- Example: fish dataset where length and height are correlated. Merge them into one "body size" feature.
- Example: shrink 1000 features to 50 before training.

## 13. How to Pick an Algorithm (Cheat Sheet)

|Your problem|Try first|
|---|---|
|Predict a number|Linear Regression, Random Forest, Gradient Boosting|
|Predict a category|Logistic Regression, Random Forest, SVM|
|Text classification|Naive Bayes, Logistic Regression|
|Small data, many features|SVM|
|Tabular data, top accuracy|Gradient Boosting (XGBoost)|
|Images, audio, language|Neural Networks / Deep Learning|
|Need explainability|Linear/Logistic Regression, Decision Tree|
|No labels, find groups|K-Means, DBSCAN|
|Too many features|PCA|

- Tip: start with a **simple baseline**, then try complex models.

## 14. Deep-Dives: Topics the Video Called "Out of Scope"

### 14.1 Overfitting, Underfitting, Bias-Variance

- **Overfitting**: great on training data, poor on new data. **High variance**.
- **Underfitting**: poor on both. **High bias**.
- Expected error splits into three parts:

$$\text{Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible noise}$$

- Fixes for overfitting: more data, simpler model, **regularization**, early stopping, dropout, pruning, ensembling.
- Fixes for underfitting: more complex model, better features, train longer.
- **Regularization** adds a penalty on large weights:

$$\text{Ridge (L2): } L + \lambda \sum_j w_j^2 \qquad\qquad \text{Lasso (L1): } L + \lambda \sum_j |w_j|$$

- L1 can push weights to exactly zero (feature selection). L2 shrinks them smoothly.
- Interview line: "A big gap between training and validation error means overfitting; both high means underfitting."

### 14.2 Hyperparameters and Cross-Validation

- **Parameters** are learned (weights). **Hyperparameters** are set by you (K, tree depth, learning rate).
- **k-fold cross-validation**:
    1. Split data into $k$ folds (e.g. 5).
    2. Train on $k-1$, test on the remaining fold.
    3. Repeat so each fold is the test set once.
    4. Average the scores:

$$\text{CV score} = \frac{1}{k}\sum_{i=1}^{k} \text{score}_i$$

- Example: choose K for KNN by running 5-fold CV for K = 1 to 30.
- **Tuning methods**: **grid search** (all combinations), **random search** (random combinations, often as good and faster), **Bayesian optimization** (e.g. Optuna).
- Keep a final **test set** untouched. Standard split: train / validation / test.

### 14.3 The Kernel Trick (SVM)

- Problem: some data can't be split by a straight line.
- Idea: **map data to a higher dimension** where a flat plane can separate it.
- Example: 1D points with class A in the middle and class B on both sides. Add $x^2$ as a feature and a straight line now separates them in 2D.
- The **trick**: a kernel computes similarity as if in the higher space **without computing the new coordinates**:

$$K(x, x') = \phi(x)^\top \phi(x')$$

- **RBF kernel** (most popular): **radial basis function (RBF) kernel** is ==a machine learning kernel function that measures the similarity between two data points based on their distance==

$$K(x, x') = \exp!\left( -\gamma \lVert x - x' \rVert^2 \right)$$

- **gamma** = how far a point's influence reaches. **C** = penalty for mistakes (large C = strict, risk of overfitting).
- Interview line: "The kernel trick lets SVM learn nonlinear boundaries efficiently using an implicit higher-dimensional space."

### 14.4 How Decision Trees Choose Splits

- **Gini impurity** (0 = perfectly pure):

$$G = 1 - \sum_{k=1}^{C} p_k^2$$

- **Entropy** (disorder): Entropy measures how mixed or uncertain the class labels are in a node

$$H = -\sum_{k=1}^{C} p_k \log_2 p_k$$

- **Information gain** = entropy before split minus weighted entropy after. The tree picks the highest gain:

$$IG = H(\text{parent}) - \sum_{j} \frac{n_j}{n} H(\text{child}_j)$$

- Example: a node with 50 spam and 50 not-spam is very impure. Splitting on "contains 'free'" giving 45 spam / 5 not-spam is a good split.
- Control overfitting with **max depth**, **min samples per leaf**, **pruning**.
- Regression trees split to reduce **variance** and predict the **average** in each leaf.

### 14.5 Boosting Algorithms in Detail

- **AdaBoost**: tiny trees (**stumps**) in sequence, **increase weight on misclassified points**, final answer is a **weighted vote**.
- **Gradient Boosting**: each new tree predicts the **residuals** (errors) of the ensemble:

$$r_i = y_i - F_{m-1}(x_i)$$

- It is gradient descent in function space. Small learning rate + many trees = better but slower.
- Example: truth is 350k, current prediction 300k, so the next tree learns the +50k error.
- **XGBoost**: optimized gradient boosting with **L1/L2 regularization**, missing-value handling, parallelism. Very popular on tabular data. Similar: **LightGBM** (fast), **CatBoost** (categorical features).
- **Bagging vs boosting**: bagging reduces **variance**, boosting reduces **bias**.

### 14.6 Hierarchical Clustering

- Builds a **tree of clusters** (**dendrogram**), **no K needed upfront**.
- **Agglomerative** (bottom-up): every point starts alone, repeatedly **merge the two closest clusters**.
- Choose the number of clusters afterwards by **cutting the dendrogram**.
- Example: grouping species by genetic similarity.
- Weakness: slow on large data.

### 14.7 DBSCAN

- **Density-Based Spatial Clustering of Applications with Noise**.
- Clusters = **dense regions** separated by sparse regions.
- Parameters: **eps** (radius) and **min_samples** (points needed to be dense).
- Point types: **core**, **border**, **noise (outlier)**.
- Strengths: no K needed, **arbitrary shapes**, **detects outliers**.
- Example: crime hotspots on a map, or fraud as noise points.
- Weakness: struggles with clusters of very different densities.

### 14.8 Choosing K in K-Means

- **Elbow method**: plot inertia vs K and pick where improvement slows.
- **Silhouette score** (higher = better separated), where $a$ = average distance to own cluster, $b$ = average distance to nearest other cluster:

$$s = \frac{b - a}{\max(a, b)}$$

- Domain knowledge matters (e.g. the business wants 3 customer tiers).

### 14.9 More on PCA

- Steps: standardize data, compute the covariance matrix $\Sigma$, find **eigenvectors** (directions) and **eigenvalues** (variance explained):

$$\Sigma v = \lambda v$$

- **Explained variance ratio** of component $i$:

$$\text{EVR}_i = \frac{\lambda_i}{\sum_j \lambda_j}$$

- Often keep enough components to reach 90 to 95% total.
- Downside: new features are **harder to interpret**.
- Related: **t-SNE**, **UMAP** (visualization), **autoencoders**.

### 14.10 How Neural Networks Actually Learn

- **Activation functions** add nonlinearity:

$$\text{ReLU}(z) = \max(0, z) \qquad\qquad \text{softmax}(z_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}$$

- Without nonlinear activations, many layers collapse into one linear model.
- **Training loop**:
    1. **Forward pass**: compute predictions.
    2. **Loss**: measure error (e.g. cross-entropy):

$$L = -\sum_{i} y_i \log \hat{y}_i$$

3. **Backpropagation**: find each weight's contribution to the error (chain rule).
4. **Gradient descent**: nudge weights downhill:

$$w \leftarrow w - \eta , \frac{\partial L}{\partial w}$$

5. Repeat for many **epochs**. Optimizers: SGD, **Adam**.

- Key terms: epoch, batch size, learning rate, dropout.
- Architectures: **CNN** (images), **RNN/LSTM** (sequences), **Transformer** (language, LLMs, agents).

## 15. Evaluation Metrics

- **Regression**:

$$\text{MAE} = \frac{1}{m}\sum_i |y_i - \hat{y}_i| \qquad \text{MSE} = \frac{1}{m}\sum_i (y_i - \hat{y}_i)^2 \qquad R^2 = 1 - \frac{\sum_i (y_i-\hat{y}_i)^2}{\sum_i (y_i-\bar{y})^2}$$

- **Classification** (TP, FP, TN, FN from the **confusion matrix**):

$$\text{Accuracy} = \frac{TP+TN}{TP+TN+FP+FN} \qquad \text{Precision} = \frac{TP}{TP+FP} \qquad \text{Recall} = \frac{TP}{TP+FN}$$

$$F_1 = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$

- Accuracy misleads on imbalanced data (99% non-fraud).
- **ROC-AUC**: how well the model separates classes across all thresholds.
- Example: cancer detection needs **high recall** (don't miss cases). Spam filter needs **high precision** (don't block real email).
- **Clustering**: silhouette score.

## 16. Quick Interview Questions (Classic ML)

- **Supervised vs unsupervised?** Labelled data to predict vs finding structure in unlabelled data.
- **Regression vs classification?** Number vs category.
- **Why is logistic regression called regression?** It models a probability with a regression-style equation passed through a sigmoid, then thresholds it.
- **Overfitting and prevention?** Memorizing noise. More data, regularization, cross-validation, simpler model, ensembling.
- **Random forest vs gradient boosting?** Forest = parallel, lowers variance, robust. Boosting = sequential, lowers bias, often more accurate but slower and easier to overfit.
- **Why is Naive Bayes naive?** Assumes features are independent.
- **What are support vectors?** Points closest to the boundary that define the margin.
- **KNN vs K-Means?** KNN is supervised, K-Means is unsupervised.
- **Curse of dimensionality?** Too many features make data sparse and distances meaningless. Fix with feature selection or PCA.
- **Imbalanced data?** Use precision/recall/F1, resample (SMOTE), or class weights.
- **Why activation functions?** Nonlinearity so deep nets can learn complex patterns.

---

# PART B: LLM FUNDAMENTALS, RAG, COST AND FAILURE MODES

## 17. LLM Fundamentals: Tokens and Tokenization

### 17.1 What is a token?

- A **token** = a chunk of text the model reads as one unit. It can be a whole word, part of a word, a punctuation mark, or a single character.
- Rule of thumb for English: **1 token is about 4 characters, or about $\tfrac{3}{4}$ of a word**, so:

$$\text{words} \approx 0.75 \times \text{tokens} \qquad\qquad \text{tokens} \approx 1.3 \times \text{words}$$

- Example: "Hello world" = 2 tokens. "Tokenization is easy" = about 4 tokens. "tokenization" may split into `token` + `iz` + `ation`.
- Models never see raw text. They see **integer IDs**, which are then turned into **embedding vectors**.

### 17.2 The text-to-vector pipeline

- Order of steps:
    1. **Raw text**: `"I love ice cream"`
    2. **Tokenizer** splits it into tokens: `["I", " love", " ice", " cream"]`
    3. Each token becomes an **ID** from a fixed vocabulary: `[40, 3021, 4663, 8071]` (made-up numbers)
    4. Each ID is looked up in an **embedding table** to get a vector: `[0.1, 0.95, 0.3, ...]`
    5. The **transformer** processes these vectors and outputs probabilities for the **next token**.
- The embedding table is a matrix of size (vocabulary size) x (embedding dimension):

$$E \in \mathbb{R}^{V \times d}$$

- Embeddings are **learned during training**, not random. Similar tokens end up near each other in vector space.
- Tokenization and embeddings are **the input layer of the model**, not just preprocessing.

### 17.3 Why not use words or characters?

|Level|Problem|
|---|---|
|**Character-level**|Sequences become very long ("unbelievable" = 12 tokens), so it is slow and expensive|
|**Word-level**|Huge vocabulary, can't handle new/misspelled/rare words (out-of-vocabulary), "run" and "running" are unrelated|
|**Subword (BPE)**|**Best balance**: common words = 1 token, rare words split into pieces, never "unknown"|

### 17.4 Byte-Pair Encoding (BPE)

- Originally a **data compression** technique (1994), adapted for NLP (2015/2016). Used by GPT models, LLaMA and most modern LLMs.
- **Training the tokenizer** (building the vocabulary):
    1. Start with the **256 possible byte values** as the base vocabulary (byte-level BPE, so any language or emoji works).
    2. Count every pair of **adjacent tokens** in the training text.
    3. **Merge the most frequent pair** into one new token.
    4. Repeat until the vocabulary reaches the target size (e.g. 50k to 200k+).
- The output is an **ordered merge table**. This table _is_ the tokenizer.
- **Worked example** on the words `low, low, lower, lowest`:
    - Start: `l o w`, `l o w e r`, `l o w e s t`
    - Most frequent pair is `(l, o)` -> merge to `lo`
    - Next most frequent is `(lo, w)` -> merge to `low`
    - Now `low` is one token and `er`, `est` can form later
    - Result: `low`, `low`, `low`+`er`, `low`+`est`
- **Encoding new text**: the tokenizer **replays the saved merges in their original order**. It does _not_ re-learn merges from the new text.
- Interview traps:
    - "Does the tokenizer learn from my prompt?" No. The merge table is fixed after training.
    - "Why do LLMs struggle with counting letters in a word?" The model sees tokens, not characters.
- **Tokenization tax**: languages under-represented in training data split into **more tokens** for the same meaning, so they cost more and fill the context faster. Example: an English greeting might be 1 token but 3 to 4 in a low-resource language.
- **Vocabulary size trade-off**:
    - Larger vocab: shorter sequences, but a bigger embedding table (more memory), and rare tokens get poorly trained embeddings.
    - Smaller vocab: longer sequences, more compute per text.
- Variants to name: **WordPiece** (BERT), **SentencePiece** (LLaMA, T5, treats input as a raw stream), **Unigram**.

### 17.5 How the model uses tokens (quick transformer recap)

- **Attention** lets each token look at every other token and decide what matters:

$$\text{Attention}(Q, K, V) = \text{softmax}!\left( \frac{Q K^\top}{\sqrt{d_k}} \right) V$$

- $Q$ = queries, $K$ = keys, $V$ = values, $d_k$ = key dimension (the division keeps numbers stable).
- Every token compares with every other token, so cost grows **quadratically** with sequence length $n$:

$$\text{Attention cost} ;\propto; O(n^2)$$

- This is **why long contexts are slow and expensive**.
- **Positional encodings** tell the model the order of tokens, since attention alone ignores order.
- **Generation** is autoregressive: predict one token, append it, repeat. Pick the next token from probabilities, shaped by **temperature**:

$$P(t_i) = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}$$

- Low $T$ = predictable. High $T$ = creative/random.
- **KV cache**: the model stores each token's keys and values so it doesn't recompute them every step. Its memory grows linearly with context length:

$$\text{KV memory} \approx 2 \times n_{\text{layers}} \times n_{\text{tokens}} \times n_{\text{kv heads}} \times d_{\text{head}} \times \text{bytes per value}$$

- Example: a longer context means a bigger KV cache, so GPU memory (not just compute) limits how long a context can be.

### 17.6 Quick interview answers (tokens)

- **What is a token?** A subword chunk of text, about 3/4 of an English word.
- **How does BPE work?** Start from bytes, repeatedly merge the most frequent adjacent pair until the vocabulary is full, then replay those merges on new text.
- **Why subwords?** They handle rare/new words with a manageable vocabulary and sequence length.
- **Token vs embedding?** A token is an ID for a text chunk. An embedding is the learned vector that ID maps to.

## 18. Context Window and RAG (Handling Large Data)

### 18.1 What is the context window?

- The **context window** = the maximum number of tokens the model can handle **at once**, covering **both your input and its generated output**:

$$n_{\text{input}} + n_{\text{output}} ;\le; N_{\text{context}}$$

- What counts as input: **system prompt + conversation history + retrieved documents + your question + tool results**.
- Example: with a 128k window, a 120k-token document leaves only about 8k tokens for instructions plus the answer.
- Bigger windows cost more (quadratic attention, big KV cache), are slower, and often use information **less reliably** (see section 20).
- The model is **stateless**: it has no memory between calls. Chat apps re-send the history every turn.

### 18.2 Document bigger than the context window: options

|Approach|Idea|Trade-off|
|---|---|---|
|**Truncate**|Cut the document to fit|Loses information|
|**Summarize / map-reduce**|Summarize pieces, then summarize the summaries|Loses detail, multiple LLM calls|
|**RAG**|Retrieve only the relevant pieces for each question|Needs a retrieval pipeline, retrieval can miss|
|**Long-context model**|Just paste everything|Expensive, slower, lost-in-the-middle risk|
|**Agentic / iterative**|Model searches, reads, searches again|More calls and latency, but flexible|

### 18.3 RAG (Retrieval-Augmented Generation)

- **Idea**: don't give the model the whole library. **Fetch only the relevant pieces** and put them in the prompt.
- Benefits: works on private/fresh data, fewer **hallucinations**, cheaper than stuffing everything, easy to cite sources.
- **Two phases**:
    - **Indexing (offline)**: load documents -> **chunk** -> **embed** each chunk -> store in a **vector database**.
    - **Querying (online)**: embed the question -> **search** for similar chunks -> (optionally **rerank**) -> put top chunks + question into the prompt -> LLM answers.
- Example: a company has a 500-page HR policy PDF. User asks "How many sick days do I get?" RAG finds the 3 relevant paragraphs and the LLM answers from those only.

### 18.4 Chunking

- **Why chunk?** The document won't fit, and one embedding per big document blurs many topics together.
- **Core trade-off**:
    - Chunks **too small**: lose context, fragments the model can't reason over.
    - Chunks **too big**: vector gets diluted across topics, retrieval is imprecise, and you waste tokens.
- Common starting point: **about 512 tokens with 50 to 100 token overlap**. Validate with real queries.
- **Number of chunks** for a document of $L$ tokens, chunk size $c$ and overlap $o$:

$$N_{\text{chunks}} = \left\lceil \frac{L - o}{c - o} \right\rceil$$

- Example: $L = 10{,}000$, $c = 512$, $o = 64$ gives $\lceil 9936 / 448 \rceil = 23$ chunks.
- **Strategies**:
    - **Fixed-size**: every N tokens. Simple but can cut sentences or code in half.
    - **Recursive**: split by paragraph, then sentence, then word until it fits. Good default.
    - **Structure-aware**: split on headings, markdown sections, code blocks, tables.
    - **Semantic chunking**: embed sentences and start a new chunk when similarity between neighbours drops (topic change).
    - **Sentence-window**: embed single sentences for precision, but return the **surrounding window** to the LLM.
    - **Parent-child (small-to-big)**: search small chunks (about 150 tokens), return the larger parent (about 1000 tokens).
    - **Contextual chunking**: prepend a short generated description of where the chunk sits in the document before embedding.
- **Overlap** prevents cutting an idea at a boundary, but costs extra storage and duplicates.
- **Metadata** (source, date, section, access rights) enables **filtering** before or during search.

### 18.5 Embeddings and vector search

- An **embedding model** turns text into a vector (e.g. 384, 768 or 1536 numbers). **Similar meaning = nearby vectors**.
- Similarity is usually **cosine similarity**:

$$\cos(\mathbf{a}, \mathbf{b}) = \frac{\mathbf{a} \cdot \mathbf{b}}{\lVert \mathbf{a} \rVert , \lVert \mathbf{b} \rVert} = \frac{\sum_i a_i b_i}{\sqrt{\sum_i a_i^2},\sqrt{\sum_i b_i^2}}$$

- Range is -1 to 1. Closer to 1 = more similar direction/meaning.
- Other measures: **dot product**, **Euclidean (L2) distance**.
- Example: "refund for digital purchase" and "can I return an online product?" have very different words but similar vectors, so they match. Keyword search would miss this.
- **Retrieval** = find the **top-k** chunks:

$$\text{top-}k = \underset{c \in \text{chunks}}{\operatorname{arg,top}k} ; \cos\big(\text{embed}(q),, \text{embed}(c)\big)$$

- **Vector databases** (Pinecone, Weaviate, Qdrant, Chroma, pgvector, FAISS) use **ANN (approximate nearest neighbour)** indexes such as **HNSW** or **IVF** so search stays fast on millions of vectors, trading a little accuracy for big speed.
- **Static vs contextual embeddings**: static (Word2Vec) gives one vector per word. Contextual (BERT, modern models) gives a vector that depends on the surrounding sentence ("bank" of a river vs a bank for money).
- **Sparse vs dense**: sparse (BM25, TF-IDF) matches **exact keywords**. Dense matches **meaning**.

### 18.6 Improving retrieval quality

- **Hybrid search**: combine keyword (BM25) and vector search, merge with **Reciprocal Rank Fusion**:

$$\text{RRF}(d) = \sum_{r \in \text{rankers}} \frac{1}{k + \text{rank}_r(d)}$$

- $k$ is a constant (commonly 60). A document ranked high by **both** methods wins. Often gives a notable recall boost.
- **Reranking**: retrieve a wide set (say top 50), then use a **cross-encoder** to score each (query, chunk) pair accurately and keep the best 3 to 5.
    - **Bi-encoder** (embedding search): encodes query and chunk **separately**. Fast, scalable, less precise.
    - **Cross-encoder**: reads query and chunk **together**. Slow, more precise, so use it only on a shortlist.
- **Query rewriting / expansion**: rewrite vague questions, split multi-part ones, or generate a hypothetical answer and search with it (**HyDE**).
- **Metadata filters**: restrict by user permissions, date, document type.
- **Evaluating RAG**: separate **retrieval** metrics from **generation** metrics:
    - Retrieval: **Recall@k** (did the right chunk appear in top k?), **MRR**, **precision@k**.
    - Generation: **faithfulness** (is the answer supported by the context?), **answer relevance**.

$$\text{Recall@}k = \frac{\text{relevant chunks in top } k}{\text{total relevant chunks}}$$

- **Common RAG failures**: wrong chunks retrieved (fix chunking, hybrid search, rerank), right chunk exists but model ignores it (lost in the middle), stale data (index lifecycle), model answers beyond the context (tell it to say "I don't know").

### 18.7 RAG vs long context vs fine-tuning

|Need|Best choice|
|---|---|
|Fresh or private knowledge, citations|**RAG**|
|One-off question on one moderate document|**Long context** (just paste it)|
|Change the model's **style or behaviour**|**Fine-tuning**|
|Teach new facts reliably|Usually RAG, not fine-tuning|

### 18.8 Quick interview answers (RAG)

- **How do you handle a document larger than the context window?** Chunk it, embed chunks into a vector store, retrieve the top relevant chunks per question (hybrid search + rerank), and pass only those to the LLM. For whole-document tasks, use map-reduce summarization.
- **How do you choose chunk size?** Balance precision vs context. Start near 512 tokens with overlap, then measure recall@k on real queries.
- **Why embeddings over keyword search?** They match meaning, not exact words. Use hybrid to get both.
- **What if the retrieved context is wrong?** Improve chunking, add reranking and filters, and instruct the model to say it doesn't know.

## 19. System Design and Cost Optimization

### 19.1 How LLM cost works

- You pay **per input token and per output token**, and output tokens usually cost **more** per token:

$$\text{Cost} = n_{\text{in}} \cdot p_{\text{in}} + n_{\text{out}} \cdot p_{\text{out}}$$

- **The hidden multiplier**: chat apps and agents **re-send the whole history every turn**, so total input tokens over $T$ turns grow roughly **quadratically**:

$$\text{Total input tokens} \approx \sum_{t=1}^{T} \left( S + t \cdot m \right) = T,S + m,\frac{T(T+1)}{2}$$

- $S$ = system prompt tokens, $m$ = average tokens added per turn.
- Example: 2,000-token system prompt, 100 tokens per turn, 50 turns. Input total is $50 \times 2000 + 100 \times 1275 = 227{,}500$ tokens, far more than the 5,000 tokens of actual new content.
- Longer context also means **higher latency** (more tokens to process before the first output token).
- Most bills are dominated by **repetition and volume**, not clever wording: the same system prompt re-sent every call, the same documents re-read, a 200-message chat carried forward, a flagship model doing easy tasks.

### 19.2 Technique 1: Prompt caching

- **Idea**: the provider **stores the processed (KV) representation of a repeated prompt prefix**, so the next call reuses it instead of recomputing it. Cached input tokens are billed at a **steep discount** (often around 90% cheaper) and respond faster.
- **Rule**: caching works on an **exact matching prefix**. So put **stable content first** (system prompt, tool definitions, few-shot examples, big reference docs) and **changing content last** (the user's new question).
- A prompt that mixes dynamic variables (timestamps, user names) near the top **breaks the cache** every call.
- Caches **expire** after a short time (minutes) if unused, and writing to the cache can cost slightly more than a normal read. Check the provider's current rules.
- **Worked example** (illustrative prices): 2,000-token system prompt x 10,000 requests/day = 20M tokens/day on a model at $3.00 per 1M input tokens, cached reads at $0.30 per 1M.

$$\text{Without cache: } 20 \times 3.00 = $60.00/\text{day}$$

$$\text{With cache: } 2 \times 3.00 + 18 \times 0.30 = $11.40/\text{day}$$

- Saving: about **81%** on that part of the bill (assuming one uncached write per 10 requests in this example; real hit rates and write premiums vary).
- Good for: chatbots with long system prompts, document Q&A (same doc, many questions), agents with large tool lists.

### 19.3 Technique 2: Conversation summarization and trimming

- **Last-N trimming**: keep only the most recent N turns plus the system prompt. Zero dependencies, often the highest-leverage fix.
- **Rolling summarization**: when history passes a limit, ask a (cheap) model to summarize older turns, then keep **summary + recent turns**.
- **Memory store / retrieval**: save important facts in a database and retrieve them only when relevant (RAG for chat history).
- Example: a support chat at turn 40. Replace turns 1 to 30 (6,000 tokens) with a 300-token summary, keeping turns 31 to 40 verbatim.
- Reported savings in chatbots are commonly 20 to 40% of tokens.
- Risk: summaries **lose detail**. Keep critical facts (names, IDs, decisions, user preferences) in a separate structured "pinned" section.

### 19.4 Technique 3: Prompt compression

- **Remove tokens that carry no signal**: filler words, repeated instructions, verbose JSON keys, long boilerplate, duplicate retrieved chunks.
- Practical steps: shorter instructions, abbreviations in tool output, strip HTML/whitespace, send only needed fields, ask for **concise output** and a **max output length**, use structured/short output formats.
- **Learned compression**: tools like **LLMLingua** use a small model to drop low-information tokens, achieving large compression (up to several times) with small accuracy loss. **LongLLMLingua** targets long RAG prompts and can even improve answers by keeping the most question-relevant parts.
- **Compression ratio**:

$$\text{ratio} = \frac{n_{\text{original}}}{n_{\text{compressed}}}$$

- Warning: aggressive compression can strip context the model needs, causing re-asks and **costing more overall**. Always measure quality after compressing.

### 19.5 More levers (good to mention in interviews)

- **Model routing / tiering**: cheap small model for easy tasks (classification, extraction), flagship model only for hard reasoning. Example: 70% small, 20% medium, 10% large cut a daily bill by more than half in one reported example.
- **Semantic caching**: store query embeddings with their answers. If a new query is **very similar** (cosine above a threshold), return the cached answer with **no LLM call**. "What's the weather today?" and "How's the weather right now?" hit the same entry. Risk: wrong matches, so tune the threshold.
- **Exact-match caching**: identical prompt gives identical stored answer (works only for repeated identical inputs).
- **Batch APIs**: non-urgent jobs (nightly summaries, evaluations) run asynchronously at a discount.
- **Limit output tokens**: set `max_tokens`, ask for brief answers, use stop sequences. Output tokens are the expensive and slow ones.
- **Retrieve fewer, better chunks**: rerank and send top 3 instead of top 10.
- **Streaming**: doesn't reduce cost but improves **perceived latency**.
- **Smaller / quantized / distilled models** for self-hosting.
- **Observability**: log tokens **per feature, per prompt version, per user**. You can't optimize what you can't measure.

### 19.6 Summary table

|Technique|What it saves|Main risk|
|---|---|---|
|Prompt caching|Input cost and latency on repeated prefixes|Cache misses if prefix changes, expiry|
|History trimming / summarization|Input tokens in long chats|Lost details|
|Prompt compression|Input tokens|Accuracy drop|
|Model routing|Cost per request|Misrouted hard questions|
|Semantic caching|Whole LLM calls|Wrong cache hits|
|Output limits|Output cost and latency|Truncated answers|
|Batch API|Price for async jobs|Delayed results|

### 19.7 Quick interview answers (cost)

- **How would you reduce LLM costs for a chatbot with a long system prompt?** Enable prompt caching with the static prefix first, trim/summarize history, route easy questions to a smaller model, cap output length, and monitor tokens per request.
- **Why does cost grow with conversation length?** The full history is re-sent each turn, so input grows quadratically over the conversation.
- **Caching vs semantic caching?** Prompt caching reuses the computed prefix (still calls the model). Semantic caching skips the model call entirely for similar questions.

## 20. Failure Modes: "Lost in the Middle"

### 20.1 What it is

- From the 2023 paper **"Lost in the Middle: How Language Models Use Long Contexts"** (Liu et al., Stanford and UC Berkeley).
- **Finding**: models use information placed at the **beginning or end** of a long prompt much better than information in the **middle**.
- Plotting accuracy against position gives a **U-shaped curve**:
    - **Primacy bias**: strong at the start.
    - **Recency bias**: strong at the end.
    - **Weak middle**.
- Example: you retrieve 20 documents and the answer is in document 10. The model is far more likely to miss it than if it were document 1 or document 20.
- Even at moderate lengths (the original study used about 16k tokens), accuracy dropped when the relevant document was in the middle. Newer models improved, but studies still show the effect, so **bigger window does not mean uniform attention**.
- **More context can reduce accuracy**: adding extra chunks may push the right one deeper into the weak middle and add distracting noise.
- Related term: **context rot**, the general degradation of quality as prompts get long.
- Likely causes: attention patterns learned in training favour the edges, and positional encodings plus the structure of training data reinforce primacy and recency.
- **Needle in a haystack test**: hide one fact in a long text at different depths and check if the model finds it. It is the standard way to measure this.

### 20.2 How to avoid it: prompt structure

- **Put the most important content at the start or the end**, never buried in the middle.
- **Place long documents at the top and the question/instructions at the end** (so the question is the freshest thing the model reads).
- **Repeat the query before and after the context** (query-aware contextualization, "sandwich" prompting).
- **Repeat or restate critical instructions at the end** of a long prompt.
- **Label and structure** the context: XML-style tags or headers per document (`<doc id="3">`), so the model can locate information.
- **Ask the model to quote the relevant parts first**, then answer. Pulling out quotes forces it to find the right passage and cuts noise.
- **Explicitly instruct**: "Read all documents carefully before answering." This gives a partial improvement only.

### 20.3 How to avoid it: retrieval and reranking

- **Rerank** retrieved chunks with a **cross-encoder**, then **reorder** so the best chunks sit at the **edges**:
    - Place the **most relevant** chunk **first**.
    - Place the **second most relevant** chunk **last**.
    - Fill the middle with the rest, in decreasing relevance towards the center.
- Example with relevance ranks 1 to 6: order them as `1, 3, 5, 6, 4, 2`. The strongest are at both ends and the weakest in the middle.
- **Retrieve fewer, higher-precision chunks** (top 3 to 5 after reranking). Less middle means less to lose.
- **Drop low-scoring chunks** using a relevance threshold instead of always filling the window.
- **Compress or summarize** long chunks before inserting them (LongLLMLingua style).
- **Split a big task into smaller calls**: map-reduce, or ask sub-questions on separate chunks, then combine.
- **Agentic / iterative retrieval**: let the model decompose the question, retrieve several times with small contexts, and assemble the answer instead of one giant prompt.
- **Choose models tested for long context** and run your own needle-in-a-haystack test on your real data, since results depend on model and task.

### 20.4 Other long-context failure modes to know

- **Context rot / distraction**: irrelevant text in the prompt lowers accuracy.
- **Context poisoning / injection**: malicious text inside retrieved documents tries to give the model instructions (**prompt injection**). Treat retrieved content as untrusted data.
- **Conflicting information**: two chunks disagree and the model picks wrongly. Add dates/versions in metadata and tell the model how to resolve conflicts.
- **Hallucination despite context**: answering from memory instead of the documents. Instruct "answer only from the context, otherwise say you don't know" and require citations.
- **Truncation**: input silently cut off at the window limit. Count tokens before sending.

### 20.5 Quick interview answers (lost in the middle)

- **What is "lost in the middle"?** Models recall info at the start and end of long prompts better than the middle (U-shaped accuracy curve).
- **How do you fix it in RAG?** Retrieve more, **rerank**, keep only the top few, and **place the best chunks at the start and end**. Put the question last or repeat it.
- **Does a bigger context window solve it?** No. It reduces severity but doesn't remove positional bias, and costs more.
- **How would you test for it?** Needle-in-a-haystack tests at varying positions and context lengths on your own data.

## 21. Mock Interview Questions (Part B)

- **What is a token and how are tokens produced?** (17.1 to 17.4)
- **Explain BPE step by step with a small example.** (17.4)
- **Why do non-English languages cost more tokens?** Tokenization tax: less frequent byte sequences merge less.
- **What is a context window and what counts toward it?** Input + output, including history, retrieved docs and system prompt. (18.1)
- **Design a Q&A system over 10,000 PDFs.** Parse and chunk (structure-aware, about 512 tokens), embed, store in a vector DB with metadata, hybrid search, cross-encoder rerank, build prompt with top chunks (best at the edges), generate with citations, evaluate recall@k and faithfulness, refresh the index on updates.
- **Your chatbot bill doubled. What do you check first?** Tokens per request and per feature, system prompt size, history growth, cache hit rate, model choice and output length. Then caching, trimming, routing.
- **Your RAG answers are wrong but the right chunk was retrieved. Why?** Lost in the middle, noisy extra chunks, or conflicting chunks. Rerank, reduce chunks, reorder, require quotes.
- **RAG or fine-tuning for adding company knowledge?** RAG for facts (fresh, citable, updatable). Fine-tuning for style and behaviour.
- **How do you evaluate a RAG system?** Retrieval (recall@k, MRR) and generation (faithfulness, relevance) evaluated separately on a labelled question set.

## 22. One-Week Revision Plan

- **Day 1**: Part A sections 1 to 4, overfitting and cross-validation (14.1, 14.2).
- **Day 2**: KNN, SVM, Naive Bayes, kernel trick (5 to 7, 14.3).
- **Day 3**: Decision trees, bagging, random forest, boosting (8, 9, 14.4, 14.5).
- **Day 4**: Neural networks, clustering, PCA (10 to 12, 14.6 to 14.10) and metrics (15).
- **Day 5**: Part B tokens, BPE, embeddings, attention basics (section 17).
- **Day 6**: Context window, RAG, chunking, hybrid search, reranking (section 18).
- **Day 7**: Cost optimization, lost in the middle, mock questions (19 to 21). Practise answering each aloud in 30 seconds with an example.
- Optional hands-on: build a tiny RAG app (chunk a PDF, embed with an open model, store in FAISS or Chroma, rerank, answer), and test the same question with the relevant chunk placed first, middle and last.

**Interview tip**: for every topic, be ready to say what it is, one real example, one strength, one weakness, and when you would use it.

---

## Sources Consulted (for further reading)

- Tokenization and BPE: Imad Dabbura "Byte Pair Encoding from Scratch"; PyShine "LLM Tokenization: How Text Becomes Numbers"; Educative "Tokenization and Embeddings" (AI Interview Crash Course); Towards AI "How LLMs Turn Words Into Numbers".
- RAG and chunking: Daily Dose of Data Science "5 Chunking Strategies For RAG"; Machine Learning Mastery "7 Chunking Strategies That Decide Whether Your RAG Works"; Superlinked "What is a Chunking Strategy for RAG"; DEV Community "RAG Chunking Strategies (2026)".
- Cost optimization: DZone "Reduce LLM API Costs"; Cloudchipr "Prompt Cost Engineering"; Adaline "LLM Cost Optimization"; Finout "20 LLM Token Optimization Tips"; DEV Community "Token Optimization for Production LLMs" (LLMLingua, LongLLMLingua); The New Stack "AI Pipeline Token Optimization".
- Lost in the middle: Liu et al. 2023/2024 "Lost in the Middle: How Language Models Use Long Contexts" (TACL); arXiv 2511.13900 and 2403.05004 (mitigation studies); Qyrus and memx.app explainers on reranking and ordering.
- Prices and cache discounts in the cost examples are illustrative; check each provider's current pricing page before quoting exact numbers.