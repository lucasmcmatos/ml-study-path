# ml-study-path

My public study path to becoming a machine learning engineer: notes, use cases and short implementations covering math, statistics, data, machine learning, deep learning, computer vision and any other topic that catches my interest along the way, using Python, PyTorch, TensorFlow, Keras and any other language or library the path requires.

This is a personal study repository and a work in progress. It is not a portfolio or a software system: each portfolio project lives in its own repository.

**Contents:** [Levels](#levels) · [How to use this repository](#how-to-use-this-repository) · [How I study](#how-i-study) · [Foundations](#level-1-foundations) · [Using AI](#using-ai) · [Repository structure](#repository-structure)

## Levels

| Level | Folder | Focus | Status |
| --- | --- | --- | --- |
| 1. Foundations | [`01-foundations/`](01-foundations/) | Math, statistics, Python, data with pandas, SQL and classic machine learning | In progress |
| 2 and beyond | Not created yet | Topics such as deep learning and computer vision | Starts when the foundations are solid |

## How to use this repository

- **To follow the path**, go through the notebooks in the [block order](#level-1-foundations) below. Inside each notebook the topics come in sequence, each with its concept, a use case and a short implementation.
- **To check what is solid**, read the `main` branch. It holds only what I consider firm; `develop` is where I study.
- **To run the code**, open the notebooks locally with Jupyter. I work on Ubuntu under WSL.
- **To see what I keep looking up**, open [`notes/lookups.md`](notes/lookups.md).

## How I study

One block at a time, until it is firm. Math and statistics are studied on their own, not pulled into the machine learning block. There are no deadlines or time estimates per topic.

### The cycle for each topic

1. **Theory.** Study it from the source.
2. **Notes.** Write it by hand in my own words and do an exercise to fix it.
3. **Test without looking anything up.** Pass the three checks below. If I fail, I go back to the theory.
4. **Notebook.** Write the concept, a use case and a short implementation, run it locally and push it.

### When a topic is firm

1. **Explain** it out loud: what it is, what it is for and when not to use it.
2. **Apply** it: give an example of my own or a small numeric one, say how I would use it in a concrete case and how I would adapt it to another.
3. **Implement** it in Python with NumPy, pandas or scikit-learn, and justify the approach.

In math and statistics, implementing means code that computes and shows the idea (a derivative, a normal distribution), not solving by hand or building a library.

### Keeping it

- **Recall first.** Before opening the documentation or asking an AI, I try to write it from memory, even if I get it wrong.
- **Lookup log.** Anything I look up repeatedly gets one line in [`notes/lookups.md`](notes/lookups.md). What repeats is what I need to memorize.
- **Weekly review.** Revisit the week's theory, explain it out loud and do a mock interview.
- **Monthly review.** Go over everything from the month and do another mock interview.

### Three levels of knowing

| Level | What it means | Examples |
| --- | --- | --- |
| A | Do it without looking | The basic tabular ML flow (load, inspect, clean, check balance, EDA) and what to verify (leakage, split before preprocessing) |
| B | Know it exists, check the detail quickly | Function arguments, chart types, hyperparameters |
| C | Research it when the data calls for it | Specific normalizations, anomalies, advanced techniques |

## Level 1: Foundations

The goal is a strong base: understand what I am doing, apply it and write it in code. The topic list is the ceiling; anything beyond it waits for a later level.

| Order | Block | Notebook |
| --- | --- | --- |
| 1 | Mathematics | [`math.ipynb`](01-foundations/math.ipynb) |
| 2 | Statistics and probability | [`statistics.ipynb`](01-foundations/statistics.ipynb) |
| 3 | Python | [`python.ipynb`](01-foundations/python.ipynb) |
| 4 | Data with pandas | [`data-pandas.ipynb`](01-foundations/data-pandas.ipynb) |
| 5 | SQL | [`sql.ipynb`](01-foundations/sql.ipynb) |
| 6 | Machine learning | [`machine-learning.ipynb`](01-foundations/machine-learning.ipynb) |

### 1. Mathematics

**Linear algebra**

- Vectors and their operations; linear combinations, span and basis
- Matrices as linear transformations; matrix multiplication
- Dot product; transpose and linear prediction
- Determinant, inverse, eigenvalues and eigenvectors (concept only)

**Calculus**

- Derivatives and the chain rule
- Partial derivatives and the gradient
- Loss function (MSE)
- Gradient descent and learning rate

**Sources:** [3Blue1Brown, Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [The Matrix Calculus You Need for Deep Learning](https://arxiv.org/pdf/1802.01528) · [StatQuest](https://www.youtube.com/@statquest/playlists)

**Left out for now:** cross product, Cramer's rule, change of basis, abstract vector spaces, Jacobians, vector chain rule, formal limits, continuity and integrals.

### 2. Statistics and probability

- Histograms and distributions; the normal distribution
- Mean, median, quantiles and boxplots; variance and standard deviation
- Covariance, correlation and causation
- Population, sample and parameters
- Central limit theorem, standard error and confidence intervals
- Hypothesis tests and p-values; p-hacking and statistical power (concept only)
- Least squares line and R²
- Basic and conditional probability; Bayes' theorem

**Sources:** [StatQuest, Statistics Fundamentals](https://www.youtube.com/@statquest/playlists) · [3Blue1Brown, Bayes' theorem](https://3blue1brown.com/lessons/bayes-theorem) · [Dr Nic, Basics of Probability](https://classcentral.com/course/youtube-basics-of-probability-91322)

**Left out for now:** maximum likelihood, odds and log-odds (they come with logistic regression), binomial test, QQ plots, quantile normalization and power analysis.

### 3. Python

- Language fundamentals; functions, scope and error handling
- Lists, tuples, sets, dictionaries and mutability
- Comprehensions, generators, decorators, `*args` and `**kwargs`, context managers
- Basic object-oriented programming
- NumPy arrays, shapes and broadcasting
- Git and GitHub; testing with pytest
- Data structures and complexity

**Left out for now:** concurrency and async, metaclasses, library packaging and performance tuning.

### 4. Data with pandas

- Data sources: CSV, Excel, JSON and simple APIs
- Loading and inspecting
- Cleaning and type conversion; outliers
- Group by, merge and the exploratory data analysis (EDA) flow
- Visualization with Matplotlib and Seaborn
- Feature engineering: encoding, scaling and `ColumnTransformer`

EDA is one of the main focuses of this level: take a new dataset, treat it properly, pick the right techniques and charts, and understand the data.

**Left out for now:** data engineering (Spark, Airflow, pipelines), NoSQL databases and web scraping.

### 5. SQL

The queries run from Python, with `sqlite3` or `pandas.read_sql`.

- Querying and filtering, including `NULL`
- Aggregation with `GROUP BY` and `HAVING`
- Joins
- Subqueries and CTEs
- Window functions (basics)

**Left out for now:** database administration, indexes and query optimization, stored procedures and advanced modeling.

### 6. Machine learning

**Workflow and evaluation**

- Supervised and unsupervised learning; regression and classification
- Train, validation and test splits; cross-validation and data leakage
- Overfitting, underfitting and the bias-variance tradeoff
- Baselines and scikit-learn pipelines
- Imbalanced data
- Classification metrics (confusion matrix, precision, recall, F1, ROC-AUC) and regression metrics
- Hyperparameter tuning

**Algorithms**

- Linear and logistic regression; L1 and L2 regularization
- Decision trees, random forests and gradient boosting
- K-means, PCA and the curse of dimensionality
- KNN, SVM and Naive Bayes (concept only)
- Time series basics

**Neural networks**

- Neurons, activation functions and backpropagation
- A PyTorch training loop with validation and early stopping
- Dropout
- Embeddings, transfer learning and attention (concept only)

**From scratch**

Three algorithms are written in NumPy and checked against scikit-learn, in [`from-scratch/`](01-foundations/from-scratch/):

| Algorithm | What I write | Checked against |
| --- | --- | --- |
| Linear regression | Prediction, MSE loss and gradient descent updates | `LinearRegression` |
| K-means | Centroid assignment, update and stopping rule | `KMeans` |
| Decision tree | Best split by impurity and recursion with a maximum depth | `DecisionTreeClassifier` |

**Sources:** [Coursera ML roadmap](https://www.coursera.org/resources/ml-learning-roadmap) · [Masai ML engineer roadmap](https://www.masaischool.com/resources/machine-learning-engineer-roadmap) · [Kylie Ying, Machine Learning for Beginners](https://youtube.com/playlist?list=PLkWv3oO4kHnu095L52vLCVK8YN33yRrd_) · GeeksforGeeks ML roadmap · pirknn's 12-week ML roadmap · *Hands-On Machine Learning* (Géron), as support

**Left out for now:** CNNs, RNNs, transformer architecture, NLP, computer vision, LLMs, RAG and agents, MLOps, model hosting, ML system design, recommender systems, distributed training, explainability and ethics.

## Using AI

The code and the reasoning are mine. AI has three roles:

- **Teacher:** explains, without handing me the answer.
- **Reviewer:** points out what a senior engineer would criticize, without rewriting it for me.
- **Intern:** does only repetitive work that I can check.

AI-generated code only gets in if I have run and tested it and can answer: Can I explain every line? Could I debug it without AI? Do I know why this solution and not another? Would I put my name on it if it broke in production?

No real company, customer or research participant data goes into a public AI tool.

## Repository structure

```
ml-study-path/
├── README.md
├── notes/
├── 01-foundations/
│   ├── math.ipynb
│   ├── statistics.ipynb
│   ├── python.ipynb
│   ├── data-pandas.ipynb
│   ├── sql.ipynb
│   ├── machine-learning.ipynb
│   └── from-scratch/
└── 02-.../            next levels, created only when the time comes (e.g. deep learning, computer vision)
```

A notebook that grows too large can become a folder of notebooks.

## License

[MIT](LICENSE)
