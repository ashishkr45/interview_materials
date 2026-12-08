- **What is ML* *, It is a field of study in artificial intelligence concerned with development and study of statistical algo that can learn form data and generalize to unseen data and thus perform tasks without explicit instructions.
###### The Classical ML is having two types:
1. **Supervised Learning** it's trained on **pre-categorized data(labeled data)** to perform a specific, predefined objective hence it **task driven**.
2. **Unsupervised Learning** it trained on **raw data** and itself **reveals hidden patterns**, grouping, or structures without any predefined labels or target answers telling it what to look for hence it's **Data driven**. 
3.  **Data set**: where we know the true values for the output variable also called labels that we can train out algo on to later predict the output variable for new unknown data.
## Supervised Learning
- it's when we have a data set with any number of independent variables also called features or input variables and and a dependent variable also called target or output variable that is suppose to be predicted.
### Regression
- Predict a continuous numeric target variable for a given input variable.
- Predicting the price of the house with the given features of the house.
### Classification
- Predict a Discrete categorical variable also called a class to a datapoint.
- we can want assign the able span and no span based on it content, sender etc.
## Unsupervised Learning
- any learning problem which is not supervised so no truth bout the data is known

### MSE(Mean Square Error)
- the difference (model's predicted result and actual result from the test data) and then the difference is squared.
- this is done for all the test data and then average it out.
- they are squared so that the negative difference don't cancel out the positive ones
$$\large J(\theta) = \frac{1}{2m} \sum_{i=1}^{m} \left( h_{\theta}(x^{(i)}) - y^{(i)} \right)^{2}$$
- J(Q) is the model score the lower the better
### Confusion Matrix
- the rows in confusion matrix are what model predicted 
- the columns are the known truth.

|                         |                 **Predicted Positive (1)**                 |                 **Predicted Negative (0)**                 |
| :---------------------- | :--------------------------------------------------------: | :--------------------------------------------------------: |
| **Actual Positive (1)** | **True Positive (TP)**<br>*(Correctly predicted positive)* |        **False Positive (FP)**<br>*(Type I Error)*         |
| **Actual Negative (0)** |        **False Negative (FN)**<br>*(Type II Error)*        | **True Negative (TN)**<br>*(Correctly predicted negative)* |

## 1. What is a token?

- A **token** is the basic piece of data a model reads and generates: a whole word, part of a word, punctuation, or a space.
- In English, 1 token is about **4 characters**, or about **¾ of a word**.
- Before processing, the model splits text into tokens and maps each one to a **number ID**.
- **Input tokens** are what you send in: the prompt, instructions and context.
- **Output tokens** are what the model generates, one at a time.
- **Reasoning tokens** are the internal "thinking" tokens. They count toward **output** usage.
- Tokens are the main unit of **compute, cost and rate limits**.
- Heavy tasks like coding and large documents use tokens much faster than casual chat.

## 2. What adds up to total token usage?

- **Input side:**
    - System instructions and tool definitions (hidden background rules).
    - Your prompt, plus any attached files or chat history.
    - Tool results (code files, search results, database rows). These go back into the model as new input.
- **Output side:**
    - Internal thinking.
    - Tool calls (the text or code the model writes to trigger a tool).
    - The final answer.
- Everything in both lists counts toward your limit.

## 3. Why AI agents burn through tokens

- A chatbot answers in one exchange. An agent **plans, calls tools, reads results and checks its work** across many steps.
- Models have **no built-in memory**, so the whole history is re-sent at every step. This is the "snowball" effect.

|Step|Input tokens (sent in)|Output tokens (comes out)|
|---|---|---|
|Step 1|System rules + tool list + your prompt|Thinking + tool call #1|
|Step 2|Everything from step 1 + result of tool #1|Thinking + tool call #2|
|Step 3|Everything from steps 1 and 2 + result of tool #2|Thinking + final answer|

- Retries and sub-agents multiply the count, often to several times a single chatbot reply.
- **Prompt caching** discounts the cost of the repeated input, but those tokens still count toward the **context window**.

## 4. Reading the status line

- Example: `Build · DeepSeek V4.1 Flash Free · 18.9s · 52.9 tok/s`
- **Build** is the mode or stage the agent is in.
- **DeepSeek V4.1 Flash Free** is the model and tier.
- **18.9s** is the total time for the step.
- **52.9 tok/s** is **tokens per second**, the speed of **output generation**. It does not measure how fast the model reads input.
- 52.9 tok/s is roughly 40 words per second, which is faster than a human can read.
- Tokens generated in the step = time × speed:

$$18.9\,\text{s} \times 52.9\,\tfrac{\text{tok}}{\text{s}} \approx 1{,}000 \text{ output tokens}$$

- This includes hidden thinking and tool calls.

## 5. Flow from prompt to output ("hello world")

### Step 1: Tokenization (text → IDs)

- You press Enter, and the app sends your prompt plus hidden system instructions.
- The tokenizer splits it into `["hello", " world"]`. The leading space usually attaches to the next word.
- Each chunk is looked up in a fixed vocabulary (about 50k to 150k+ entries) and becomes an ID, e.g. `[15339, 1917]`.

### Step 2: Embedding and position (IDs → meaning + order)

- Each ID becomes an **embedding vector**.
    - It is a list of **decimal (floating-point) numbers**, not integers.
    - It is often thousands of numbers long.
    - Similar words ("hi" and "hello") get similar vectors.
- **Positional information** is added, because the transformer reads all tokens at once. This tells "dog bites man" apart from "man bites dog".

### Step 3: Transformer layers (understanding context)

- The vectors pass through dozens of stacked layers. Each layer has two jobs.
- **Self-attention:** every token looks at all the others to get context. " world" sees "hello" and recognizes a greeting.
- **Feed-forward network:** a mini neural network that applies facts, grammar and patterns learned in training.

### Step 4: Prediction (next token)

- The final layer's vector for the **last token** is used to **score every token in the vocabulary**.
- **Softmax** turns the scores $z_i$ into probabilities:

$$P(\text{token}_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}$$

- Example: "!" 45%, "," 30%, "." 10%.
- The model **samples** one token, converts its ID back to text, and shows it on screen.

### Step 5: Autoregressive loop (one token at a time)

- The model feeds "hello world!" back in and predicts the next token (maybe " How"), then " can", and so on.
- This loop is what **tok/s** measures.
- It stops when the model predicts the special **`<EOS>` (end of sequence)** token.
- The **KV cache** stores earlier calculations so "hello world" isn't recomputed on every loop.
