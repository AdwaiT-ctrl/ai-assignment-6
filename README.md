# AI Engineering · Transformer experiments and serving protocols

This repository collects the CSCI 5942 course materials for six related experiments, from character-level modeling to GPT-2 inference. The final module defines benchmark workloads and tests for serving variable-length requests.

## GPT-2 serving

| Component | Benchmark or test |
| --- | --- |
| Reusing attention keys and values | [Cache benchmark](assignment-6/bench_kv.py) · [Cache tests](assignment-6/tests/test_kvcache.py) |
| Allocating token blocks | [Paged cache tests](assignment-6/tests/test_paged.py) |
| Scheduling requests | [Serving benchmark](assignment-6/bench_serve.py) · [Engine tests](assignment-6/tests/test_engine.py) |

The [GPT-2 XL serving study](https://github.com/AdwaiT-ctrl/ai-lab-6) contains the implementation, timing logs and throughput comparisons for 1 GB and 4 GB cache budgets.

## Related experiments

- [Training and evaluating a decoder-only transformer](https://github.com/AdwaiT-ctrl/A2-FInal)
- [Distributed training with data, tensor and pipeline parallelism](https://github.com/AdwaiT-ctrl/ai-assignment-4)
- [LoRA rank sweep and full fine-tuning](https://github.com/AdwaiT-ctrl/ai-assignment-5)

[Serving assignment and environment](assignment-6/README.md)

---

<details>
<summary>Original course instructions and setup</summary>

# CSCI 5942: AI Engineering — Assignments

**Fall 2026 · University of Colorado Boulder**

This repository is where all assignments for the course are released. Each
assignment is a single Markdown file (`assignment_N.md`) containing the writeup,
requirements, and submission instructions; assignments that ship starter code
also get a matching `assignment_N/` directory.

Related resources:

- **[Course website](https://csci5942.github.io)** — the source of truth for the schedule and readings
- **[Logistics & policies](https://csci5942.github.io/logistics/)** — grading, late policy, honor code, AI-use policy
- **Slack** — announcements, discussion, office hours
- **Gradescope** — where you submit everything

---

## Assignments

| | Assignment | Released | Writeup | Deadline |
| :--- | :--- | :--- | :--- |:--- |
| **A0** | Compute Account Setup | 8/20 | [assignment_0.md](assignment_0.md) | 8/29 11:59 PM |
| **A1** | Transformers on Shakespeare, from scratch | 8/27 | [README_A1.md](./assignment-1/README.md) | 9/03 11:59 PM |
| **A2** | Evaluation | 9/3 | [README_A2.md](./assignment-2/README.md) | 9/15 11:59 PM |
| **A3** | Data Pipelines| 9/15 | [README_A3.md](./assignment-3/README.md) | 9/24 11:59 PM |
| **A4** | Distributed Training | 9/24 | [README_A4.md](./assignment-4/README.md) | 10/6 11:59 PM |
| **A5** | PEFT vs FFT | 10/06 | [README_A5.md](./assignment-5/README.md) | 10/20 11:59 PM |
| **A6** | Serving GPT-2 | 10/20 | [README_A6.md](./assignment-6/README.md) | 11/3 11:59 PM |

Release dates follow the [course schedule](https://csci5942.github.io/schedule/).
Due dates are announced in Slack and are authoritative on Gradescope.

---

## Getting the assignments

Clone once, then pull before starting each new assignment:

```bash
git clone git@github.com:csci5942/assignments.git
cd assignments

# before each new assignment
git pull
```

New assignments appear here as new files; existing assignments are occasionally
corrected or clarified in place. **Pull before you start and before you submit.**
Corrections that change what is required are always announced in Slack.

If you keep your work in this clone, do it on your own branch so `git pull` stays
clean:

```bash
git checkout -b my-work
```

Do **not** push your solutions to this repository, and do not fork it publicly.
Publicly visible solutions are an honor-code problem for you and for whoever
copies them.

---

</details>
