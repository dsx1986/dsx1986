![Simon Dai, PhD | LLM inference and distributed systems](./inference.svg)

I build on-device LLM services in **C++ with llama.cpp**. I tune batching and memory use across CPUs, GPUs and NPUs, then check whether the faster build still gives the right answers.

[LinkedIn](https://www.linkedin.com/in/simondai1) · [Public repositories](https://github.com/dsx1986?tab=repositories)

### Would you add another GPU?

A short form meets its deadline in isolation. What if it arrives behind a long PDF? Before adding capacity, I’d replay the same traffic on the same hardware, first with a shared queue and then with separate queues.

- **Latency** · Compare p95 for short and long jobs separately. Did one group get faster at the other’s expense?
- **Quality** · Check accuracy separately, then count how many answers are both correct and on time.
- **Cost** · Check the invoice. Freeing up capacity on a prepaid GPU doesn’t lower this month’s bill by itself.

### Code, design & research

[**Candidate matching**](https://github.com/dsx1986/candidate_matching/blob/main/matching.py) · Python  
A small FastAPI service that ranks text matches using TF-IDF and cosine similarity.

[**Diogenes AI Factory**](https://github.com/dsx1986/diogenesaifactory/blob/main/docs/design.md) · Architecture notes  
A design for passing work between software agents and tracking retries.

[**Surface effects in ZnO nanowires**](https://people.bu.edu/parkhs/Papers/daiJMPS2013.pdf#page=2) · Computational mechanics  
Harold S. Park and I used molecular dynamics to study how a nanowire’s surface affects its piezoelectric response.

---

Earlier, I worked on personalization at Uber, deployment health in Azure Compute and scaling AWS Translate. I earned my PhD in Mechanical Engineering at Boston University.
