# Software Engineering Legends — CS Study Roadmap

Self-paced path from zero programming experience to software engineering fundamentals. Finish each phase's exit criteria before moving on.

---

## How to use this roadmap

1. **Watch → Read → Build** — consume the material, then apply it immediately.
2. **Track progress** — check off items as you complete them.
3. **Do not skip practice** — assignments and problem-solving matter as much as lectures.
4. **Write in Markdown** — keep a `notes/` folder for learning logs and project READMEs.

---

## Phase 1 — Foundations

**Goal:** Set up your toolchain, learn how computers think, and write your first real programs in C++.

### Step 1 — Markdown

| ☐ | [Markdown Crash Course](https://www.youtube.com/watch?v=_PPWWRV6gbA) |
|---|--------|
| | Learn to write READMEs, notes, and docs (`.md` syntax) |

### Step 2 — Visual Studio Code

| ☐ | [Visual Studio Code \| هنشخبط الكود على إيه؟](https://www.youtube.com/watch?v=DsJOSKyxqMc) — بالعربي Big Data |
|---|--------|
| | Install and configure VS Code; extensions, terminal, and workflow (~57 min, Arabic) |

### Step 3 — C++ fundamentals

| ☐ | [Fundamentals of Programming with C++](https://www.youtube.com/watch?v=XDuWyYxksXU&list=PLDoPjvoNmBAwy-rS6WKudwVeb_x63EzgS) — Elzero Web School |
|---|--------|
| | Variables, types, control flow, functions, arrays, pointers |

**Also do:**

| ☐ | **Book — Chapters 1 & 2:** [Course book (PDF)](https://drive.google.com/file/d/19QwHsvjhpahkuZgMYZktMcBQO2fEg958/view?usp=sharing) |
|---|--------|
| ☐ | [CS Course playlist](https://www.youtube.com/playlist?list=PLxADqpeFWjH0ynxn2wQRmqoD7udPpY_gc) — supplementary lectures |

**Assignments:** Complete Elzero C++ assignments on [elzero.org](https://elzero.org/category/assignments/cpp-assignments/) as you finish each video section.

### Step 4 — Git & GitHub

| ☐ | [Git & GitHub Crash Course](https://www.youtube.com/watch?v=mAFoROnOfHs) |
|---|--------|
| | Version control, branches, commits, pull requests |

### Step 5 — C++ problem solving

| ☐ | [C++ Problem Solving — Level 1](https://www.youtube.com/watch?v=YwiXDtIJ9Vo&list=PLDoPjvoNmBAyX4CCOP--TR36SfD5g7gru) — Elzero |
|---|--------|
| | Apply C++ syntax to 105 easy problems (1 video = 3 problems) |

### Project

**Student grade tracker (CLI)** — C++ program that stores courses/grades, computes averages, and saves/loads data from a file. Put it on GitHub with a README.

### Exit criteria

- [ ] Can write and format notes in Markdown
- [ ] VS Code installed and configured
- [ ] Can use Git to commit, branch, and push to GitHub
- [ ] Can explain variables, loops, conditionals, and functions
- [ ] Solved at least 30 C++ problems from Level 1 playlist
- [ ] Finished the Phase 1 project

---

## Phase 2 — Core Computer Science (CS50x)

**Goal:** Understand how computers work under the hood — memory, algorithms, and multiple languages.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | C & memory | [CS50x 2026](https://cs50.harvard.edu/x/) — Weeks 1–5 |
| ☐ | Data structures | CS50x — Weeks 5–7 |
| ☐ | Python | [CS50's Python (CS50P)](https://cs50.harvard.edu/python/) |
| ☐ | SQL intro | CS50x — Week 7 |
| ☐ | Web basics | CS50x — Weeks 8–9 |

### Project

**Personal finance tracker** — web app (HTML/CSS/JS + SQL) to log income/expenses, filter by category, and show totals. Or submit CS50x's official final project with the same bar.

### Exit criteria

- [ ] Completed all CS50 problem sets (or equivalent practice)
- [ ] Can explain stack vs heap, pointers, and Big-O notation
- [ ] Finished the Phase 2 project

---

## Phase 3 — Data Structures & Algorithms

**Goal:** Efficient problem solving for interviews and real projects.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Algorithm analysis | [MIT 6.006 Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) |
| ☐ | Practice platform | [LeetCode](https://leetcode.com/) or [NeetCode roadmap](https://neetcode.io/roadmap) |
| ☐ | Reference book | *Grokking Algorithms* (Aditya Bhargava) or *CLRS* (advanced) |

**Focus:** arrays, hash maps, stacks/queues, trees, graphs, recursion, dynamic programming, greedy algorithms.

### Project

**Pathfinding visualizer** — visualize BFS, DFS, and Dijkstra on a grid (CLI or simple web UI). Document time/space complexity for each algorithm in the README.

### Exit criteria

- [ ] Solved 100+ medium problems across major patterns
- [ ] Can analyze time/space complexity of your own solutions
- [ ] Comfortable explaining trade-offs between data structures
- [ ] Finished the Phase 3 project

---

## Phase 4 — Systems

**Goal:** Understand what happens from code to hardware.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Computer architecture | [Nand2Tetris](https://www.nand2tetris.org/) |
| ☐ | Operating systems | [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) |
| ☐ | Networking | [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/online_lectures.htm) |
| ☐ | C deep dive | [CS107 — Programming Paradigms](https://www.youtube.com/playlist?list=PL9B382292A2EF5972) (Stanford) |

### Project

**Mini shell or TCP chat** — implement a basic shell (cd, ls, pipes) *or* a multi-client TCP chat server in C/C++. README must explain processes/sockets/memory choices.

### Exit criteria

- [ ] Built the Nand2Tetris CPU and assembler (at minimum)
- [ ] Can explain processes, threads, virtual memory, and TCP/IP basics
- [ ] Read and reason about C code involving memory management
- [ ] Finished the Phase 4 project

---

## Phase 5 — Databases (SQL & NoSQL)

**Goal:** Know when to use which database and how to model, query, and index real data.

### SQL (relational)

| # | Topic | Resource |
|---|-------|----------|
| ☐ | SQL fundamentals | [SQLBolt](https://sqlbolt.com/) or [Mode SQL Tutorial](https://mode.com/sql-tutorial/) |
| ☐ | PostgreSQL | [PostgreSQL Official Docs — Tutorial](https://www.postgresql.org/docs/current/tutorial.html) |
| ☐ | Schema design | Tables, PKs/FKs, normalization (1NF–3NF), indexes, joins |
| ☐ | Transactions | ACID, isolation levels, migrations |

### NoSQL

| # | Type | When to use | Resource |
|---|------|-------------|----------|
| ☐ | Document (MongoDB) | Flexible JSON-like documents | [MongoDB University — M001](https://learn.mongodb.com/) |
| ☐ | Key-value (Redis) | Cache, sessions, rate limits | [Redis University — RU101](https://university.redis.com/) |
| ☐ | Wide-column (Cassandra / DynamoDB) | Massive write scale, time-series | Overview + one short tutorial |
| ☐ | Search (Elasticsearch / OpenSearch) | Full-text search | Overview of inverted indexes |

**Know the trade-offs:** consistency vs availability, schema vs flexibility, joins vs denormalization.

### Project

**Library / bookstore DB** — design a PostgreSQL schema (books, authors, users, loans), seed data, write queries (joins, aggregates). Add a MongoDB collection for reviews/comments and a Redis cache for hot reads. Document why each store was chosen.

### Exit criteria

- [ ] Can write SELECT/JOIN/GROUP BY and design a normalized schema
- [ ] Can explain SQL vs NoSQL and pick a type for a given use case
- [ ] Used Redis for at least one caching pattern
- [ ] Finished the Phase 5 project

---

## Phase 6 — Backend

**Goal:** Build APIs that are secure, structured, and talk to databases.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | HTTP & REST | Methods, status codes, headers, idempotency — [REST API Tutorial](https://restfulapi.net/) |
| ☐ | Backend language | [FastAPI](https://fastapi.tiangolo.com/tutorial/) *or* [Node.js + Express](https://expressjs.com/) |
| ☐ | Auth | Sessions vs JWT, password hashing (bcrypt/argon2), role-based access |
| ☐ | Validation & errors | Input validation, consistent error responses |
| ☐ | Persistence | Connect to PostgreSQL; migrations (Alembic / Prisma / Knex) |
| ☐ | Async & queues | Background jobs basics (Celery / Bull / Redis queues) |

### Project

**Notes API** — CRUD notes with user auth, PostgreSQL storage, pagination, and clear error handling. Include a Postman/Insomnia collection or OpenAPI docs.

### Exit criteria

- [ ] Can design and implement a REST API with auth
- [ ] Can connect an API to a relational database with migrations
- [ ] Finished the Phase 6 project

---

## Phase 7 — Frontend

**Goal:** Build usable UIs that consume APIs.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | HTML & CSS | [Elzero Web School — HTML & CSS](https://elzero.org/) |
| ☐ | JavaScript | [Elzero — JavaScript Bootcamp](https://youtube.com/playlist?list=PLDoPjvoNmBAx3kiplQR_oeDqLDBUDYwVv) |
| ☐ | DOM & Fetch | Call your backend API from the browser |
| ☐ | Modern framework | [React](https://react.dev/learn) or [Vue](https://vuejs.org/guide/introduction.html) — official docs |
| ☐ | State & routing | Client state, forms, protected routes |
| ☐ | UI craft | Accessibility basics, responsive layout, loading/error states |

### Project

**Notes frontend** — build a UI for your Phase 6 Notes API (login, list/create/edit/delete notes). Responsive, with loading and error states.

### Exit criteria

- [ ] Comfortable with HTML/CSS/JS and one modern framework
- [ ] Can fetch and display API data with proper UX states
- [ ] Finished the Phase 7 project

---

## Phase 8 — Security (hashing, encryption, decryption)

**Goal:** Protect data at rest and in transit — know hashing vs encryption, and when to use each.

### Hashing (one-way)

| # | Topic | Focus |
|---|-------|--------|
| ☐ | Hash vs encrypt | Hashes are one-way; encryption is reversible with a key |
| ☐ | Hash functions | SHA-256, SHA-3 — integrity checks, checksums (not for passwords) |
| ☐ | Password hashing | bcrypt, Argon2, scrypt — salt, cost/work factor |
| ☐ | HMAC | Message authentication (API signatures, tokens) |

### Encryption & decryption

| # | Topic | Focus |
|---|-------|--------|
| ☐ | Symmetric encryption | AES — one shared key to encrypt and decrypt |
| ☐ | Asymmetric encryption | RSA / ECC — public key encrypts, private key decrypts (and signing) |
| ☐ | Hybrid crypto | TLS pattern: asymmetric for key exchange, symmetric for the session |
| ☐ | Encoding ≠ encryption | Base64/hex are reversible encodings, not security |

### Applied security

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Crypto basics | [Cryptography I (Coursera / Dan Boneh)](https://www.coursera.org/learn/crypto) *or* [Practical Cryptography for Developers](https://cryptobook.nakov.com/) |
| ☐ | HTTPS / TLS | Certificates, why HTTP is unsafe, HSTS basics |
| ☐ | Secrets handling | Env vars, key rotation, never log secrets or raw passwords |
| ☐ | Common failures | Hardcoded keys, inventing your own crypto, unsalted hashes, storing JWTs insecurely |

**Rule:** use battle-tested libraries — do not roll your own crypto.

### Project

**Secure vault CLI** — small tool that: (1) hashes passwords with Argon2/bcrypt and verifies them; (2) encrypts a file with AES (password-derived key) and decrypts it back; (3) README explains hash vs encrypt, salt, and why Base64 is not encryption.

### Exit criteria

- [ ] Can explain hashing vs encryption vs encoding
- [ ] Can hash/verify passwords and encrypt/decrypt data with a standard library
- [ ] Knows why custom crypto is dangerous
- [ ] Finished the Phase 8 project

---

## Phase 9 — DevOps

**Goal:** Run and ship software reliably — Linux, containers, CI/CD, and cloud basics.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Linux fundamentals | [Linux Journey](https://linuxjourney.com/) — shell, files, permissions, processes, networking |
| ☐ | Shell scripting | Bash basics: variables, loops, pipes, cron |
| ☐ | Docker | [Docker Getting Started](https://docs.docker.com/get-started/) — images, containers, volumes, networks |
| ☐ | Compose | `docker-compose` for app + DB (+ Redis) |
| ☐ | CI/CD | [GitHub Actions](https://docs.github.com/en/actions) — test and build on every push |
| ☐ | Env & secrets | `.env`, secrets managers, never commit credentials |
| ☐ | Deploy basics | Deploy one app (Railway, Render, Fly.io, or a VPS) |
| ☐ | Observability intro | Logs, health checks, basic metrics |

### Project

**Containerized full stack** — Dockerize your Notes API + frontend + PostgreSQL with Compose. Add a GitHub Actions workflow that runs tests. Deploy a public demo URL.

### Exit criteria

- [ ] Comfortable navigating Linux from the terminal
- [ ] Can write a Dockerfile and a Compose stack
- [ ] Has CI running on a repo
- [ ] Finished the Phase 9 project

---

## Phase 10 — Software Engineering practices

**Goal:** Write code that teams can maintain.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Clean code & design | [Clean Code](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882) (Martin) |
| ☐ | Design patterns | [Refactoring Guru](https://refactoring.guru/design-patterns) |
| ☐ | Testing | Unit + integration tests; TDD intro — [obeythetestinggoat.com](https://www.obeythetestinggoat.com/) |
| ☐ | Code review | How to give and receive useful PR feedback |
| ☐ | SOLID & architecture | Layers, separation of concerns, dependency injection basics |

### Project

**Refactor & harden** — take an earlier project, apply SOLID, add meaningful tests, and open a PR-style writeup of what you changed and why.

### Exit criteria

- [ ] Can conduct a meaningful code review
- [ ] Finished the Phase 10 project

---

## Phase 11 — Math for AI

**Goal:** Build the math foundation needed to understand ML/AI — not just call APIs.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Linear algebra | [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) — vectors, matrices, eigenvalues |
| ☐ | Calculus intuition | [3Blue1Brown — Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) — derivatives, gradients |
| ☐ | Probability & stats | [Khan Academy — Statistics & Probability](https://www.khanacademy.org/math/statistics-probability) + [StatQuest](https://www.youtube.com/user/joshstarmer) |
| ☐ | Key ideas for ML | Distributions, mean/variance, Bayes intuition, loss functions, gradient descent |

### Project

**Math notebook** — Jupyter notebook that implements gradient descent from scratch on a simple function, and visualizes vectors/matrices with NumPy. Explain each formula in Markdown.

### Exit criteria

- [ ] Can explain vectors, matrices, derivatives, and basic probability in your own words
- [ ] Understand what gradient descent is doing geometrically
- [ ] Finished the Phase 11 project

---

## Phase 12 — Data Science fundamentals

**Goal:** Turn raw data into insight — the bridge between code and AI.

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Python data stack | NumPy, pandas, Matplotlib/Seaborn |
| ☐ | Data wrangling | Cleaning, missing values, joins, groupbys — [Kaggle Learn — Pandas](https://www.kaggle.com/learn/pandas) |
| ☐ | EDA | Exploratory data analysis and basic visualization |
| ☐ | Classical ML intro | Train/test split, overfitting, metrics — [Kaggle Learn — Intro to ML](https://www.kaggle.com/learn/intro-to-machine-learning) |
| ☐ | Practice | Complete 2–3 [Kaggle](https://www.kaggle.com/) getting-started notebooks |

### Project

**Dataset deep dive** — pick a public dataset, clean it, explore it, train a simple model (regression or classification), and write a short report of findings + limitations.

### Exit criteria

- [ ] Fluent with pandas for cleaning and analysis
- [ ] Can train/evaluate a simple sklearn model without copying blindly
- [ ] Finished the Phase 12 project

---

## Phase 13 — AI: how it works & how to use it

**Goal:** Understand what AI actually does under the hood, and use it effectively as a builder.

### How AI works

| # | Topic | Resource |
|---|-------|----------|
| ☐ | Neural nets intuition | [3Blue1Brown — Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) |
| ☐ | Modern ML course | [fast.ai](https://course.fast.ai/) *or* [Andrew Ng — Machine Learning](https://www.coursera.org/learn/machine-learning) |
| ☐ | Deep learning basics | Layers, activations, training loops — PyTorch or TensorFlow |
| ☐ | LLMs & transformers | Tokens, attention, training vs inference — [Andrej Karpathy — intro to LLMs](https://www.youtube.com/watch?v=zjkBMFhNj_g) |
| ☐ | Embeddings & RAG | Vector search, retrieval-augmented generation overview |

### How to use AI well

| # | Topic | Focus |
|---|-------|--------|
| ☐ | Prompting | Clear goals, context, constraints, examples, iteration |
| ☐ | AI as a coding partner | Use Cursor/ChatGPT/Claude for design, debugging, tests — verify every output |
| ☐ | Tooling | APIs (OpenAI / Anthropic / local models), Hugging Face basics |
| ☐ | Safety & judgment | Hallucinations, data privacy, when *not* to trust the model |
| ☐ | Build with AI | Wrap an LLM in a small app (chatbot, summarizer, or RAG over your notes) |

### Project

**AI-assisted app** — build a small tool (e.g. study-notes Q&A with RAG, or a code explainer) that calls an LLM API. README must explain: model choice, prompt design, failure modes, and what you verified manually.

### Exit criteria

- [ ] Can explain neural nets, training, and what an LLM is doing at a high level
- [ ] Can use AI tools productively without shipping unchecked code
- [ ] Finished the Phase 13 project

---

## Phase 14 — Specialization

**Goal:** Go deep in the direction that matches your career interest. Pick one or more tracks.

### Track A — Full-stack web

| ☐ | Advanced React/Vue patterns |
| ☐ | Auth, payments, file uploads, background jobs |
| ☐ | Production PostgreSQL + Redis |

### Track B — Backend & systems

| ☐ | Advanced C++ or Rust fundamentals |
| ☐ | Distributed systems — [MIT 6.824](https://pdos.csail.mit.edu/6.824/) |
| ☐ | Message queues, caching strategies, observability |

### Track C — Mobile

| ☐ | Flutter or React Native official codelabs |
| ☐ | App Store / Play Store publishing flow |

### Track D — AI / Machine Learning

| ☐ | Deepen PyTorch/TensorFlow |
| ☐ | Fine-tuning, evaluation, MLOps basics |
| ☐ | One end-to-end trained model in production-ish form |

### Track E — DevOps / Platform

| ☐ | Kubernetes basics, IaC (Terraform), cloud (AWS/GCP/Azure) |
| ☐ | Monitoring (Prometheus/Grafana), incident basics |

### Project

Build **one** track project and deploy or publish it:

| Track | Project |
|-------|---------|
| A — Full-stack | Deployed app with auth, DB, and a real UI |
| B — Backend | Service with caching/queues + monitoring |
| C — Mobile | App published to a store |
| D — AI / ML | Trained model with demo notebook or API |
| E — DevOps | Infra-as-code deploy of a multi-service app |

### Exit criteria

- [ ] Finished the Phase 14 project for your chosen track

---

## Phase 15 — Portfolio & career

**Goal:** Prove what you know and get hired (or advance).

| # | Action |
|---|--------|
| ☐ | Contribute to one open-source project |
| ☐ | Write technical blog posts or articles from your learning |
| ☐ | Mock technical interviews (Pramp, interviewing.io) |
| ☐ | Tailored resume + LinkedIn highlighting projects, not courses |

### Project

**Flagship portfolio** — polish 3–5 best projects from earlier phases (README, tests, live demo where possible). Pick one as your featured project and write a case study (problem → design → trade-offs → result).

### Exit criteria

- [ ] Finished the Phase 15 project
- [ ] Open-source contribution, writing, mocks, and resume/LinkedIn done

---

## Repo structure

```
Software Engineering legends/
├── README.md              ← this roadmap
├── notes/                 ← Markdown learning logs
├── phase-1-cpp/           ← C++ exercises & mini-projects
├── phase-2-cs50/          ← CS50 problem set solutions
├── phase-3-dsa/           ← algorithm practice solutions
├── phase-5-databases/     ← SQL/NoSQL projects
├── phase-6-backend/       ← API projects
├── phase-7-frontend/      ← UI projects
├── phase-8-security/      ← hashing & crypto experiments
├── phase-9-devops/        ← Docker/CI configs
├── phase-11-math-ai/      ← math notebooks
├── phase-12-data-science/ ← EDA & ML notebooks
├── phase-13-ai/           ← AI apps & experiments
└── projects/              ← portfolio builds
```
