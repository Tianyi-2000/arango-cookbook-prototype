<!-- DRAFT -->

# A GraphRAG support assistant on ArangoDB (practice prototype)

> **Personal practice project.** Not an official ArangoDB cookbook or product, and not affiliated with or endorsed by ArangoDB or CarMax.
>
> **Synthetic data.** No CarMax data is used. The help center belongs to "Northwind Auto", a fictional used-car retailer; state names are real, and every rule, policy and number is made up and is not legal information.

## 1. Why I built this
When I sold my car to CarMax, the AI chatbot, customer service and the people I dealt with told me different things, and none of it quite matched what actually happened. I had to check every answer with several sources myself. Answers like these depend on the current policy, the customer's state, and two or three articles that link to each other, which is where plain RAG over a help center tends to slip.

So I treated CarMax as a potential customer and built the retrieval layer I would pitch to them: one ArangoDB database that keeps answers current and connected. The goal is a chatbot that gets routine questions right, so customer service can spend its time on the problems that need a person.

| What went wrong | What this demo does | ArangoDB features |
|---|---|---|
| An old policy is quoted as if it still applies | every article is versioned; one query filters by date and state; a `supersedes` edge links old → new | vector index with a pre-filter, edges |
| The answer needs two articles that link to each other | a graph walk from the best matches to linked articles (a link, a shared form, lender or leasing company) | named graph, traversal in AQL |
| "Which forms are new since February 2026?" needs a complete list, not a top 5 | an agent reads the records directly through fixed AQL templates | documents, AQL |
| A policy changes | one transaction adds the new version; the next answer uses it, with no re-indexing | stream transactions |

## 2. What's inside
| Part | What |
|---|---|
| Data (synthetic) | a help center of 51 articles in 68 versions (2022 → 2026), 15 forms, 5 states, 12 lenders, 6 leasing companies, 25 stores, 200 past support tickets |
| One database | documents, a graph (`kb_graph`), a BM25 search view and a vector index, all queried with AQL |
| Methods | 9 retrieval methods, from BM25 to graph walks and a wide → narrow reranker, and 2 answering agents ([all methods](docs/DETAILS.md#the-methods)) |
| Tests | two frozen question sets: 30 general support questions, and 20 written to need a graph (12 *chain*, 8 *list*) |

## 3. Results
The 20 graph questions; Claude Opus 5.5 answers, Claude Fable 5.2 judges, mean of 3 runs:

| method | facts found (20 questions) | exact lists (8 list questions) | $ per answer, judge included |
|---|---|---|---|
| M3 Vector + filter (top 5) | 0.64 | 3/8 | 0.023 |
| M8 Wide → narrow (top 5) | 0.74 | 4/8 | 0.023 |
| M9s Agent: search only | 0.88 | 6/8 | 0.034 |
| M9 Agent: search + graph tools | 0.98 | 8/8 | 0.031 |

- **Lists need the database, not a better top 5.** The agent that can read the records got every list exactly right; vector search with a filter got 3 of 8.
- **Searching more than once helps on its own** (0.88 vs 0.74 for the same search used once); the graph tools added the rest, at about the cost of a plain RAG answer.
- **The date/state filter removes outdated answers.** On the 30 general questions, BM25 and vector search put an outdated version in the top 5 for 78% of questions; with the filter, 0%.

A small, self-written test: read it as a sanity check, not a benchmark (limits below). [Full results](docs/DETAILS.md#results-in-full).

## 4. Try it
Docker and Python 3.10+:
```bash
make setup   # start ArangoDB 3.12 in Docker, create .venv, check the features used here
make load    # build the database from data/ (about 25 s; embeddings run locally)
make demo    # data checks, every retrieval eval, the freshness demo, answer tables from the cache
```
No API key needed: Claude's answers are cached in `data/eval/`. Then walk through the notebooks (`make nb` runs them all):

| notebook | what it shows |
|---|---|
| [01 setup](notebooks/01_setup.ipynb) | ArangoDB 3.12 with the vector index on; vector, filtered vector and BM25 search checked before any data code |
| [02 data model](notebooks/02_data_model.ipynb) | documents, edges, a named graph, a BM25 view and a vector index in one database |
| [03 freshness](notebooks/03_freshness.ipynb) | a policy change reaching the next answer with no re-indexing |
| [04 retrieval](notebooks/04_retrieval.ipynb) | BM25, vector search, a date/state filter and a graph walk, each as one AQL query |
| [05 evaluation](notebooks/05_evaluation.ipynb) | a frozen question set, trap articles, an LLM judge, run-to-run variance |
| [06 graph questions](notebooks/06_graph_questions.ipynb) | names → graph, wide → narrow, and graph tools for an agent |

## 5. Limits and more detail
- **Same author.** The data and both question sets come from one person, and the 20 graph questions were written to need a graph. The numbers show how each method handles these kinds of question, not real-world accuracy.
- **The filter is handed the right date and state.** Getting them from a real customer's account and message isn't built or measured.
- **Small sets.** 30 and 20 questions: a difference of one or two questions is noise.
- **An LLM judges the answers** (a different model from the one answering); spot-checks are linked in the details.

More: [docs/DETAILS.md](docs/DETAILS.md) has every method, the freshness demo, the full results and limits, all commands, engine notes, and why a graph might matter more in a large help center. Score tables: [data/eval/scores/](data/eval/scores/). Runs on ArangoDB 3.12 Community Edition (ArangoDB Community License: free for non-commercial use).
