# AI Engineer / Data Scientist Syllabus

A 56-week plan, about 5 hours per week (roughly 13 months), or about 10 hours per week for roughly 7 months.

Each week has **Learn**, **Do**, and **Checkpoint**, and some weeks have a **Stand out** upgrade. Tick the box when you can pass the checkpoint from memory, not just when you have read the material.

## Routine

- Weekly rhythm: learn, practice, build, review.
- Keep notes in `weekNN_notes.md` files: concepts, commands, mistakes and fixes, checkpoint result, recall practice.
- After each topic, do a mock interview, find what you missed, and fix it before moving on.
- Keep a cheat sheet and an error log. Commit weekly.

## Contents

- **Phase 0: Setup and Data Foundations** (Weeks 1-6)
- **Phase 1: Python and Software Craft** (Weeks 7-16)
- **Phase 2: Math, Statistics, and Experimentation** (Weeks 17-23)
- **Phase 3: Classical Machine Learning** (Weeks 24-33)
- **Phase 4: Deep Learning and Transformers** (Weeks 34-39)
- **Phase 5: LLM and AI Engineering** (Weeks 40-45)
- **Phase 6: Production, Data Engineering, and MLOps** (Weeks 46-50)
- **Phase 7: Portfolio, Presence, and Job Search** (Weeks 51-56)

---

## Phase 0: Setup and Data Foundations (Weeks 1-6)

**Goal:** Learn how data is organized and become genuinely strong at SQL, the one skill every data and AI role tests.

### Week 1: Setup, learning system, and how data is organized

- [x] Checkpoint passed from memory

**Learn:** Data lives in tables: rows are records, columns are fields, and each column has a type (number, text, date). A primary key uniquely identifies a row; a foreign key points to a row in another table. Data is split across tables (normalization) so facts are stored once. Learn how to learn: active recall (quiz yourself instead of rereading), spaced repetition, and keeping an error log of every mistake and its fix.

**Do:** Create a GitHub account, install VS Code, and open Google Colab. Learn 10 Git commands (init, add, commit, push, pull, status, log, diff, branch, merge) and create a repo called ds-journey for weekly notes. Take an Excel file you know and label its types and keys, then rebuild a pivot table. Draw an entity-relationship diagram (ERD) for a store: customers, orders, products.

**Checkpoint:** Explain primary vs foreign key from memory and sketch the store ERD without looking.

**Stand out:** Start a public learning log (README or blog). Visible consistency over months is a real hiring signal.

### Week 2: SQL basics

- [x] Checkpoint passed from memory

**Learn:** SQL is declarative: you say what you want, not how to get it. Learn SELECT, FROM, WHERE, AND/OR/IN/BETWEEN/LIKE, ORDER BY, LIMIT, DISTINCT, aliases, CASE WHEN, and NULL handling (NULL means unknown, not zero; test it with IS NULL). Understand logical order of execution: FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT.

**Do:** Work through SQLBolt lessons 1-12. Install DuckDB or SQLite and load a CSV you care about. Write 30 queries of increasing difficulty.

**Checkpoint:** Write a query with filters, CASE WHEN, and sorting without notes.

### Week 3: Aggregation

- [ ] Checkpoint passed from memory

**Learn:** Collapse many rows into summaries with COUNT, SUM, AVG, MIN, MAX. GROUP BY computes them per category. WHERE filters rows before grouping; HAVING filters groups after. Know the difference between COUNT(*), COUNT(column), and COUNT(DISTINCT column).

**Do:** Mode's SQL tutorial (intermediate section). Answer 20 questions such as revenue per region per month, top 10 customers, and average order size by segment.

**Checkpoint:** Explain WHERE vs HAVING with an example and say what happens to NULLs in AVG.

### Week 4: Joins

- [ ] Checkpoint passed from memory

**Learn:** Data is split across tables; a join stitches it back together using a shared key. Learn INNER, LEFT, RIGHT, FULL, CROSS, and self-joins. The biggest source of wrong numbers in analytics is fan-out: joining one row to many rows silently multiplies your totals. Also learn the anti-join (LEFT JOIN, then keep rows where the right key IS NULL) to find things that did not happen.

**Do:** Use the Chinook or Northwind practice databases. Join 2, then 3, then 4 tables. Before running each query, predict the row count; after running it, check.

**Checkpoint:** Find customers who never ordered. Predict the row count of a one-to-many join before executing it.

**Stand out:** Check counts before and after every join. Interviewers notice this habit immediately.

### Week 5: Advanced SQL

- [ ] Checkpoint passed from memory

**Learn:** Subqueries and CTEs (WITH) break a big question into readable steps. Window functions calculate across related rows without collapsing them: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, running SUM OVER, PARTITION BY, ORDER BY inside OVER. Also learn UNION, INTERSECT, EXCEPT, and date functions.

**Do:** Do 20 medium problems on LeetCode SQL, DataLemur, or StrataScratch. Examples: top 3 products per category, month-over-month growth with LAG, second-highest salary.

**Checkpoint:** Compute a 7-day moving average and a per-group ranking using window functions without help.

### Week 6: Analytics SQL and database thinking

- [ ] Checkpoint passed from memory

**Learn:** Real analytics patterns: cohort retention, funnels, running totals, deduplication, gaps and islands, sessionization. Database concepts: indexes and why queries are slow (read EXPLAIN plans), transactions, OLTP vs OLAP, star schemas, and cloud warehouses (BigQuery, Snowflake, Redshift).

**Do:** Build a retention table and a funnel in SQL on a public dataset. Read an EXPLAIN plan for a slow query and fix it with an index or a rewrite. Save everything as a SQL case-study notebook in your repo.

**Checkpoint:** Describe an index in one sentence and explain why SELECT * on huge tables is costly.

**Stand out:** A clean SQL case study with commentary is more impressive than a certificate.

**Phase milestone:** You can answer a business question from a multi-table database using joins, CTEs, and window functions, and explain every row count.

---

## Phase 1: Python and Software Craft (Weeks 7-16)

**Goal:** Go from zero to writing clean, tested Python and wrangling real data with NumPy and pandas.

### Week 7: Python first steps

- [ ] Checkpoint passed from memory

**Learn:** Code is instructions executed top to bottom. A variable is a labeled box holding a value. Learn numbers, strings, booleans, operators, f-strings, input and output. Critically, learn to read error messages: the last line tells you what went wrong and the lines above tell you where.

**Do:** Use Google Colab. Follow Python for Everybody (Dr. Chuck) or Automate the Boring Stuff chapters 1-3. Write 20 tiny scripts.

**Checkpoint:** Write a tip calculator and explain every line aloud.

### Week 8: Control flow

- [ ] Checkpoint passed from memory

**Learn:** if/elif/else lets code choose; for and while loops repeat work; range, break, and continue control loops. Learn boolean logic and how to trace code by hand. Learn print debugging, then the real debugger.

**Do:** FizzBuzz, a number-guessing game, a prime checker, a text quiz. Solve 10 easy problems on Exercism or Codewars.

**Checkpoint:** Solve 10 easy problems without hints and trace a loop by hand on paper.

### Week 9: Functions and collections

- [ ] Checkpoint passed from memory

**Learn:** A function is a reusable named recipe (parameters in, return value out; learn scope). Lists hold ordered items, tuples are fixed, sets are unique, and dictionaries map keys to values (a mini table). Learn slicing, comprehensions, and sorting with a key.

**Do:** Build a contact book as a list of dictionaries. Write a word-frequency counter. Rewrite loops as comprehensions.

**Checkpoint:** Explain when to use a list vs dict vs set, and why dictionary lookups are fast.

### Week 10: Files, errors, modules, and environments

- [ ] Checkpoint passed from memory

**Learn:** Read and write text, CSV, and JSON. Handle failure with try/except. Import modules and install packages with pip inside a virtual environment (venv) so projects do not collide. Learn command-line basics (cd, ls, grep, pipes) and how to call a REST API with the requests library.

**Do:** Write a script that reads a CSV, summarizes it, and writes JSON. Pull data from a public API. Create a clean project folder with requirements.txt.

**Checkpoint:** Someone else can clone your folder, install requirements, and run your script.

### Week 11: Writing professional code

- [ ] Checkpoint passed from memory

**Learn:** Functions that do one thing, meaningful names, docstrings, type hints, small classes (OOP basics: class vs instance, attributes, methods), unit tests with pytest, logging instead of print, automatic formatting and linting (black, ruff). Know when to use notebooks (exploration) versus scripts and modules (anything reused).

**Do:** Refactor an earlier script into a module with a main function and at least 5 pytest tests.

**Checkpoint:** All tests pass and you can explain a class, an instance, and a method.

**Stand out:** Tests and tidy structure instantly separate you from notebook-only candidates.

### Week 12: Algorithms and data structures: the interview toolkit

- [ ] Checkpoint passed from memory

**Learn:** Big-O intuition (how runtime grows), arrays, hash maps and sets, stacks and queues, sorting, binary search, two pointers, sliding window, recursion, and basic trees and graphs (BFS and DFS). Data science interviews test this lightly; ML and AI engineer interviews often test it seriously.

**Do:** Solve 25 easy-to-medium problems (NeetCode 150 list is a good source), one per session. Say your approach out loud before coding and state time complexity afterward.

**Checkpoint:** Solve an easy problem like two-sum or valid parentheses in 15 minutes and state its complexity.

**Stand out:** Do a few problems every week for the rest of the program; consistency beats cramming.

### Week 13: NumPy

- [ ] Checkpoint passed from memory

**Learn:** Machine learning is arithmetic on grids of numbers. NumPy arrays make this fast through vectorization (no Python loops). Learn shapes, axes, indexing, broadcasting, random seeds, and why shape errors are the most common bug in ML code.

**Do:** Normalize a dataset, compute pairwise distances, and implement mean and standard deviation from scratch. Time a loop against a vectorized version.

**Checkpoint:** Predict the output shape of five broadcasting operations before running them.

### Week 14: pandas I

- [ ] Checkpoint passed from memory

**Learn:** pandas is Excel plus SQL inside Python. A DataFrame is a table. Learn read_csv, head, info, describe, loc and iloc, boolean filtering, sorting, creating columns, value_counts, and why apply is slow compared with vectorized operations.

**Do:** Reproduce your Week 2 and 3 SQL queries in pandas side by side.

**Checkpoint:** Translate 10 SQL queries into pandas and back.

### Week 15: pandas II: real, messy data

- [ ] Checkpoint passed from memory

**Learn:** Missing values (drop, fill, or flag), duplicates, dtype fixes, string and datetime methods, groupby and agg, merge (joins again), concat, pivot and melt, method chaining. Briefly meet Polars and DuckDB, which handle larger data faster.

**Do:** Clean a messy public dataset (NYC 311 requests or Airbnb listings). Document each cleaning decision and why you made it.

**Checkpoint:** Your cleaning is one readable pipeline you can rerun from raw data to final table.

### Week 16: Visualization, EDA, and storytelling (Mini-project 1)

- [ ] Checkpoint passed from memory

**Learn:** Exploratory data analysis (EDA) means looking before modeling: distributions, outliers, relationships, segments. Use matplotlib, seaborn, or plotly. Choose charts by purpose. A good chart title states the insight, and each chart carries one message.

**Do:** Pick a dataset, ask five business questions, answer them with charts, and write a one-page insight memo with recommendations. Publish on GitHub with a README.

**Checkpoint:** A non-technical reader understands your memo in two minutes and knows what to do next.

**Stand out:** End with a 'so what' and a recommended action. Employers hire people who drive decisions, not just charts.

**Phase milestone:** You can take a messy dataset, clean it in a reproducible script, analyze it, and present the findings in a way a manager acts on.

---

## Phase 2: Math, Statistics, and Experimentation (Weeks 17-23)

**Goal:** Build the statistical judgment that separates trustworthy analysts from people who just run code.

### Week 17: Descriptive statistics and probability

- [ ] Checkpoint passed from memory

**Learn:** Mean, median, mode, variance, standard deviation, quantiles, skew, and outliers each summarize data differently. Probability rules, conditional probability, independence, expected value, and Bayes' theorem (how to update beliefs with evidence).

**Do:** Khan Academy statistics and probability. Compute by hand, then in pandas. Solve 15 probability puzzles including medical-test false positives.

**Checkpoint:** Explain Bayes' theorem with a disease-test example, including why a positive test can still mean low risk.

### Week 18: Distributions, sampling, and the Central Limit Theorem

- [ ] Checkpoint passed from memory

**Learn:** Normal, binomial, Poisson, uniform, and exponential distributions. Sampling bias, the Law of Large Numbers, the Central Limit Theorem (averages of samples become bell-shaped), standard error, and bootstrapping (resampling to estimate uncertainty).

**Do:** Simulate the CLT in Python with a skewed distribution. Bootstrap a confidence interval for a median.

**Checkpoint:** Explain why 1,000 well-sampled people can describe millions, and when they cannot.

### Week 19: Statistical inference

- [ ] Checkpoint passed from memory

**Learn:** Null and alternative hypotheses, test statistics, p-values (the probability of data this extreme if the null were true; not the probability the null is true), confidence intervals, type I and II errors, power, effect size, t-tests, chi-square tests, and nonparametric alternatives.

**Do:** Run tests with scipy and statsmodels on real data and write each conclusion in plain English.

**Checkpoint:** Explain a p-value and a confidence interval to a manager without jargon.

### Week 20: Experimentation and A/B testing

- [ ] Checkpoint passed from memory

**Learn:** Choosing metrics, the randomization unit, sample-size and power calculations, test duration, sample ratio mismatch (SRM), novelty effects, peeking, multiple comparisons (Bonferroni, false discovery rate), variance reduction (CUPED), guardrail metrics, and Bayesian A/B testing basics.

**Do:** Design and analyze a simulated experiment end to end, including a written pre-analysis plan. Read selected chapters of Trustworthy Online Controlled Experiments (Kohavi).

**Checkpoint:** List five ways an A/B test goes wrong and how to prevent each.

**Stand out:** Experimentation fluency is prized at large tech companies. Few juniors have it.

### Week 21: Regression and causal thinking

- [ ] Checkpoint passed from memory

**Learn:** Linear regression for inference (statsmodels): interpreting coefficients, assumptions, and multicollinearity. Confounding, selection bias, and Simpson's paradox. Causal diagrams (DAGs). Intro to difference-in-differences, matching and propensity scores, and instrumental variables.

**Do:** Analyze a dataset where the naive correlation misleads. Try difference-in-differences on a policy or pricing example.

**Checkpoint:** Explain why 'users of feature X retain better' does not prove X causes retention.

**Stand out:** Causal reasoning is a top differentiator for data scientist roles.

### Week 22: Linear algebra

- [ ] Checkpoint passed from memory

**Learn:** Vectors are lists of numbers; the dot product measures similarity; matrices transform vectors; matrix multiplication chains transformations. Learn transpose, inverse, norms, cosine similarity, and eigenvectors and SVD at intuition level (they power PCA and embeddings).

**Do:** Watch 3Blue1Brown's Essence of Linear Algebra. Practice in NumPy: compute cosine similarity between text vectors.

**Checkpoint:** Explain why matrix multiplication is the workhorse of neural networks.

### Week 23: Calculus and optimization

- [ ] Checkpoint passed from memory

**Learn:** A derivative is a slope; a partial derivative is the slope along one input; the gradient points uphill. The chain rule is the engine of backpropagation. Gradient descent steps downhill to reduce error; learning rate controls step size; stochastic gradient descent uses small batches.

**Do:** Implement gradient descent for linear regression in NumPy. Plot loss curves for several learning rates.

**Checkpoint:** Explain what happens when the learning rate is too high or too low, and why.

**Phase milestone:** You can design an experiment, interpret it honestly, spot confounding, and explain the math behind gradient descent.

---

## Phase 3: Classical Machine Learning (Weeks 24-33)

**Goal:** Master the models and the engineering habits that solve most real-world business problems.

### Week 24: ML concepts and workflow

- [ ] Checkpoint passed from memory

**Learn:** Supervised, unsupervised, and reinforcement learning. Features and labels, train, validation, and test sets, overfitting and underfitting, the bias-variance tradeoff, and why you always build a dumb baseline first. The scikit-learn fit and predict pattern.

**Do:** Andrew Ng's Machine Learning Specialization (course 1) or Kaggle's Intro to ML. Fit and evaluate a baseline model.

**Checkpoint:** Explain why test data must never influence your modeling decisions.

### Week 25: Linear regression and regularization

- [ ] Checkpoint passed from memory

**Learn:** Loss functions (MSE), normal equation vs gradient descent, R-squared, RMSE and MAE, residual analysis, Ridge, Lasso, ElasticNet, and polynomial features.

**Do:** Predict house prices. Compare plain and regularized models. Plot residuals and diagnose problems.

**Checkpoint:** Explain why Lasso can set coefficients exactly to zero.

### Week 26: Classification and metrics

- [ ] Checkpoint passed from memory

**Learn:** Logistic regression, k-NN, SVM intro, naive Bayes. Confusion matrix, precision, recall, F1, ROC-AUC, PR-AUC, thresholds, and class imbalance (class weights, resampling). Metric choice should reflect the business cost of each error type.

**Do:** Build a churn or fraud model. Choose a decision threshold using explicit cost assumptions.

**Checkpoint:** Give two examples where recall matters more than precision and two for the reverse.

### Week 27: Trees and ensembles

- [ ] Checkpoint passed from memory

**Learn:** Decision trees (entropy, Gini), bagging, random forests, gradient boosting, and XGBoost, LightGBM, and CatBoost. Understand why boosted trees dominate tabular data and what the key hyperparameters do.

**Do:** Compare logistic regression, random forest, and LightGBM on the same data with proper cross-validation.

**Checkpoint:** Explain bagging vs boosting in two sentences.

### Week 28: Feature engineering, pipelines, and validation

- [ ] Checkpoint passed from memory

**Learn:** Encoding categoricals, scaling, missing-data strategies, date and text features. Target leakage and train-serving skew (the silent model killers). scikit-learn Pipeline and ColumnTransformer. k-fold, stratified, grouped, and time-based cross-validation. Hyperparameter search with Optuna.

**Do:** Improve your earlier model with logged experiments. Intentionally introduce leakage once, see the inflated score, then fix it.

**Checkpoint:** Spot leakage in three example scenarios.

**Stand out:** Showing you caught and fixed leakage in your own project is a strong interview story.

### Week 29: Unsupervised learning

- [ ] Checkpoint passed from memory

**Learn:** k-means, hierarchical clustering, DBSCAN, Gaussian mixtures, choosing k, PCA, t-SNE and UMAP for visualization, and anomaly detection (isolation forest).

**Do:** Segment customers using recency, frequency, and monetary (RFM) features and interpret each cluster for the business.

**Checkpoint:** Describe each segment in one sentence a marketer could act on.

### Week 30: Time series and forecasting

- [ ] Checkpoint passed from memory

**Learn:** Trend, seasonality, stationarity, autocorrelation, naive and seasonal-naive baselines, ARIMA and exponential smoothing, ML with lag features, backtesting with rolling windows, and prediction intervals.

**Do:** Forecast demand or sales and compare to the naive baseline. Plot forecasts with uncertainty bands.

**Checkpoint:** Explain why random cross-validation breaks on time series.

### Week 31: Recommenders and ranking

- [ ] Checkpoint passed from memory

**Learn:** Popularity baselines, content-based filtering, collaborative filtering, matrix factorization, implicit feedback, two-tower embedding models, ranking metrics (precision at k, MAP, NDCG), and the cold-start problem.

**Do:** Build a movie recommender on MovieLens and evaluate it offline.

**Checkpoint:** Explain cold start and two ways to mitigate it.

### Week 32: Responsible and trustworthy ML

- [ ] Checkpoint passed from memory

**Learn:** Interpretability (permutation importance, SHAP, partial dependence), calibration, uncertainty (conformal prediction intro), fairness metrics and their trade-offs, privacy basics (PII, differential privacy concept), and documentation (model cards and data sheets).

**Do:** Add SHAP and a fairness audit to your churn or credit model. Write a one-page model card.

**Checkpoint:** Explain demographic parity vs equal opportunity and why you cannot always satisfy both.

**Stand out:** Model cards and audits signal maturity beyond chasing accuracy.

### Week 33: Capstone 1: end-to-end classical ML

- [ ] Checkpoint passed from memory

**Learn:** Bring everything together: business question, data acquisition (API or legal scraping), cleaning, EDA, baseline, modeling, validation, error analysis, explanation, and recommendation. Package it as a reproducible repo with README, requirements, tests, and a results summary.

**Do:** Ship the project. Also enter a Kaggle Playground competition for practice under a leaderboard.

**Checkpoint:** A stranger can clone your repo and reproduce your headline result in 10 minutes.

**Stand out:** Lead the README with the business problem and the result, not the algorithm.

**Phase milestone:** You can scope, build, validate, explain, and package a model that beats a sensible baseline, and defend every choice.

---

## Phase 4: Deep Learning and Transformers (Weeks 34-39)

**Goal:** Understand neural networks from first principles, then climb to transformers and large language models.

### Week 34: Neural networks

- [ ] Checkpoint passed from memory

**Learn:** A neuron weights its inputs and applies an activation function (ReLU, sigmoid, softmax). Layers of neurons learn patterns. The forward pass makes predictions, the loss measures error, and backpropagation sends error signals backward to adjust weights. Learn initialization and the vanishing-gradient problem.

**Do:** Watch Karpathy's micrograd video and build a tiny network in pure NumPy (XOR, then MNIST digits).

**Checkpoint:** Draw the forward and backward pass of a two-layer network from memory.

### Week 35: PyTorch and training craft

- [ ] Checkpoint passed from memory

**Learn:** Tensors, autograd, nn.Module, DataLoader, the training loop, optimizers (SGD, Adam), learning-rate schedules, regularization (dropout, weight decay, early stopping), batch norm, and using a GPU on Colab. Debugging rule: first make the model overfit a tiny batch. Track runs with TensorBoard or Weights and Biases.

**Do:** Train MNIST, then Fashion-MNIST. Log loss curves and compare optimizers.

**Checkpoint:** Given training curves, diagnose overfitting, underfitting, and a bad learning rate.

### Week 36: Computer vision

- [ ] Checkpoint passed from memory

**Learn:** Convolutions detect local patterns (edges, textures, shapes); pooling shrinks images; CNN architectures stack them (ResNet's skip connections). Data augmentation. Transfer learning reuses a pretrained model so small datasets work. Vision transformers exist too.

**Do:** Fine-tune a pretrained model on a custom image dataset and deploy a demo with Gradio on Hugging Face Spaces.

**Checkpoint:** Explain why transfer learning works with little data.

**Stand out:** A live demo link on your resume beats any description.

### Week 37: Sequences, embeddings, and classic NLP

- [ ] Checkpoint passed from memory

**Learn:** Tokenization, bag-of-words, TF-IDF, word2vec's idea (words in similar contexts get similar vectors), and why RNNs and LSTMs were replaced. Embeddings turn items into vectors where distance means similarity.

**Do:** Build a sentiment classifier with TF-IDF and logistic regression, then try pretrained embeddings and compare.

**Checkpoint:** Explain what an embedding is and why nearby vectors mean similar things.

### Week 38: Attention and transformers

- [ ] Checkpoint passed from memory

**Learn:** Self-attention lets every token look at every other token. Queries, keys, and values decide what to attend to. Learn positional information, multi-head attention, residual connections, layer norm, encoder vs decoder, context windows, and the KV cache that makes generation fast.

**Do:** Read Jay Alammar's Illustrated Transformer and follow Karpathy's 'Let's build GPT'. Implement scaled dot-product attention in about 30 lines.

**Checkpoint:** Explain attention in plain language and compute one attention step by hand.

### Week 39: Large language models and foundation models

- [ ] Checkpoint passed from memory

**Learn:** Pretraining by next-token prediction, tokenization (BPE), scaling laws, instruction tuning, RLHF and DPO concepts, hallucination, context limits, sampling (temperature, top-p), open vs closed models, and the Hugging Face ecosystem. Learn to read a research paper: abstract, figures, method, experiments, limitations.

**Do:** Run an open model with Hugging Face Transformers. Read 'Attention Is All You Need' and one recent paper; write a one-page summary of each.

**Checkpoint:** Explain temperature and why LLMs hallucinate.

**Stand out:** Keep a paper-notes repo. Discussing papers intelligently is a depth signal in AI interviews.

**Phase milestone:** You can train and debug a neural network in PyTorch and explain how an LLM works from tokens to output.

---

## Phase 5: LLM and AI Engineering (Weeks 40-45)

**Goal:** Build reliable AI applications: retrieval, tools, agents, and above all, rigorous evaluation.

### Week 40: LLM APIs and prompting

- [ ] Checkpoint passed from memory

**Learn:** Chat roles, system prompts, few-shot examples, step-by-step reasoning where it helps, structured outputs (JSON schemas, Pydantic validation), function calling, streaming, retries, rate limits, token costs, and prompt caching.

**Do:** Build two tools: an email summarizer and an extractor that turns messy text into validated JSON.

**Checkpoint:** Your tools handle malformed output and API errors gracefully.

### Week 41: Embeddings and RAG

- [ ] Checkpoint passed from memory

**Learn:** Retrieval-augmented generation (RAG) fetches relevant documents and gives them to the LLM so answers use fresh or private data and are checkable. Components: chunking, embeddings, a vector store (FAISS, Chroma, pgvector), retrieval, prompt assembly, and citations.

**Do:** Build a chat-with-your-documents app over PDFs you care about, with source citations.

**Checkpoint:** Explain each RAG component and one way each can fail.

### Week 42: Advanced retrieval

- [ ] Checkpoint passed from memory

**Learn:** Hybrid search (keyword BM25 plus vectors), reranking, query rewriting, metadata filtering, chunking strategies, long context vs RAG, and retrieval metrics (recall at k, MRR).

**Do:** Create a labeled question set and improve your Week 41 app, measuring each change.

**Checkpoint:** Show a before-and-after metric table with real numbers.

### Week 43: Tools and agents

- [ ] Checkpoint passed from memory

**Learn:** The tool-use loop, planning, memory, multi-step workflows, orchestration (learn concepts first, frameworks second), Model Context Protocol (MCP), human-in-the-loop checkpoints, and reliability. Know when not to use agents: a fixed workflow is usually cheaper and more reliable.

**Do:** Build a text-to-SQL analyst agent over a database with read-only permissions, query validation, and a row limit.

**Checkpoint:** List three failure modes of your agent and the mitigation for each.

### Week 44: Evaluation, observability, safety, and cost

- [ ] Checkpoint passed from memory

**Learn:** Golden datasets, LLM-as-judge (and its biases), regression tests for prompts, tracing (Langfuse, LangSmith, or similar), latency and cost budgets, prompt injection, data exfiltration, PII handling, jailbreaks, guardrails, and rate limiting.

**Do:** Write 50 to 100 eval cases for your best app, run them before and after each change, and add tracing and cost tracking.

**Checkpoint:** You can show quantitatively that a change improved the system and by how much.

**Stand out:** Evaluation rigor is today's biggest differentiator among AI engineers.

### Week 45: Fine-tuning, small models, and multimodal

- [ ] Checkpoint passed from memory

**Learn:** When to prompt, retrieve, or fine-tune (usually in that order). Data curation, LoRA and QLoRA, distillation, quantization, running local models (Ollama, llama.cpp, vLLM concepts), and multimodal inputs (vision, audio, speech).

**Do:** Fine-tune a small model with LoRA on a narrow task in Colab and compare it with a well-prompted baseline.

**Checkpoint:** Decide with evidence whether fine-tuning beat prompting and justify the cost.

**Phase milestone:** You have an AI application with measured quality, logged cost and latency, and documented failure modes.

---

## Phase 6: Production, Data Engineering, and MLOps (Weeks 46-50)

**Goal:** Ship and maintain real systems. This is what separates hobbyists from hires.

### Week 46: Developer toolbox

- [ ] Checkpoint passed from memory

**Learn:** Terminal fluency, Git workflows (branches, pull requests, code review, rebase basics), Docker (images, containers, volumes), dependency management (uv or poetry), configuration and secrets, and Makefiles.

**Do:** Containerize an earlier project. Open pull requests on your own repo with descriptions, as if working on a team.

**Checkpoint:** A fresh machine can run your app with one docker run command.

### Week 47: Serving and CI/CD

- [ ] Checkpoint passed from memory

**Learn:** FastAPI, request and response validation with Pydantic, REST basics, authentication basics, batch vs real-time inference, API testing, GitHub Actions for tests and linting, and deployment to Render, Fly, Cloud Run, or AWS.

**Do:** Deploy a model or LLM app behind an API with a public URL and automated tests.

**Checkpoint:** Your README shows a passing CI badge and a working link.

### Week 48: Data engineering essentials

- [ ] Checkpoint passed from memory

**Learn:** ETL vs ELT, batch vs streaming, orchestration concepts (Airflow, Dagster, Prefect), dbt for SQL transformations, warehouses, lakes, and lakehouses, Parquet, PySpark and BigQuery basics, data quality tests, and schema changes.

**Do:** Build a small pipeline: ingest an API daily, store it in Parquet or DuckDB, transform it, test it, and schedule it.

**Checkpoint:** Explain idempotency and why every pipeline step must be safe to rerun.

### Week 49: MLOps and monitoring

- [ ] Checkpoint passed from memory

**Learn:** Experiment tracking (MLflow, Weights and Biases), data and model versioning (DVC), model registry, monitoring (data drift, concept drift, performance decay), shadow deployments, canary releases, retraining triggers, and reproducibility.

**Do:** Add tracking and a drift check to your churn or forecast project.

**Checkpoint:** Describe how you would know a deployed model has degraded and what you would do next.

### Week 50: Cloud for AI

- [ ] Checkpoint passed from memory

**Learn:** IAM and least privilege, object storage (S3), compute (EC2, containers, Lambda), managed ML (SageMaker, Bedrock, or Azure and GCP equivalents), GPUs and cost control, infrastructure as code (Terraform), budgets and alarms. This overlaps heavily with a cloud study path, so reuse that work.

**Do:** Deploy a project to AWS with scoped IAM access and a billing alarm. Estimate monthly cost.

**Checkpoint:** You can explain your architecture, security choices, and cost in five minutes.

**Stand out:** Optional certifications: AWS Cloud Practitioner, then AWS AI Practitioner or Machine Learning Engineer Associate (verify current names and availability).

**Phase milestone:** A project of yours runs in the cloud with tests, CI, monitoring, and a cost estimate.

---

## Phase 7: Portfolio, Presence, and Job Search (Weeks 51-56)

**Goal:** Convert skills into offers: flagship projects, a visible track record, sharp positioning, and interview readiness.

### Week 51: Flagship project A: applied AI

- [ ] Checkpoint passed from memory

**Learn:** Pick a domain you genuinely care about (health, finance, sports, education, local government). Define the user, the problem, success metrics, and what 'good' looks like before building. Include evaluation, a deployed demo, cost and latency numbers, and failure analysis.

**Do:** Build and deploy. Write a 1,000-word write-up covering decisions, trade-offs, and what you would do next.

**Checkpoint:** A recruiter can understand the value of the project in 60 seconds from the README.

### Week 52: Flagship project B: data science with business impact

- [ ] Checkpoint passed from memory

**Learn:** Choose a project that ends in a decision and a number: dollars saved, hours saved, or conversion lifted. Include a causal or experimental component, uncertainty, and a stakeholder-style memo with a clear recommendation.

**Do:** Build it with real or realistic data. Present it as a 5-slide readout you could give to a director.

**Checkpoint:** Your headline result is quantified and you can defend its assumptions.

**Stand out:** Translating technical work into business impact is the rarest skill in junior candidates.

### Week 53: Portfolio polish and public presence

- [ ] Checkpoint passed from memory

**Learn:** GitHub profile README, pinned repos, clear project structure, 2-3 minute demo videos (Loom), and blog posts about what you learned (for example, how you evaluated your RAG app). Make a small open-source contribution: documentation fixes and bug reports count. Maintain Kaggle and Hugging Face profiles.

**Do:** Polish four to five projects. Publish two write-ups. Submit one open-source pull request.

**Checkpoint:** A stranger finds your best work in under 30 seconds from your LinkedIn.

### Week 54: Resume, LinkedIn, positioning, and networking

- [ ] Checkpoint passed from memory

**Learn:** Write impact bullets: did X, measured by Y, resulting in Z. Tailor to each job description. Understand ATS keyword matching. Target a ladder of roles: data analyst, analytics engineer, data scientist, ML engineer, AI engineer, applied scientist. Use your business and information-systems background as a differentiator: you can bridge business and technical teams.

**Do:** Hold 10 informational chats, ask for referrals, apply to 5 roles per week, and track everything in a spreadsheet.

**Checkpoint:** Your resume fits one page and every bullet has a measurable result.

### Week 55: Interview preparation I: technical rounds

- [ ] Checkpoint passed from memory

**Learn:** SQL, Python coding, probability and statistics, ML theory (bias-variance, regularization, metrics, boosting), product and metrics questions, and experiment questions. Practice explaining aloud. Use spaced-repetition flashcards for concepts.

**Do:** Do two mock interviews a week (Pramp, a friend, or recorded self-practice). Complete the question bank in this guide.

**Checkpoint:** You can solve a medium SQL problem in 15 minutes and explain bias-variance clearly.

### Week 56: Interview preparation II: design, case, and behavioral

- [ ] Checkpoint passed from memory

**Learn:** ML system design (frame the problem, data, features, model, serving, monitoring, trade-offs), LLM system design (RAG, evaluation, cost, safety), case studies, take-home strategy, behavioral stories using STAR (prepare 5 to 6), negotiation basics, and your first 90 days.

**Do:** Practice three system designs on a whiteboard. Write and rehearse your stories. Time-box any take-home and document assumptions.

**Checkpoint:** You can walk through a full ML system design in 30 minutes, covering failure modes.

**Phase milestone:** Active applications, a polished portfolio, and a repeatable interview-practice routine.

---

## Notes

- Tools and certification names change quickly. Verify current versions before committing time.
- Start applying after Phase 3 for analyst and data scientist roles, and after Phase 5 for AI engineer roles.