# Poisoned Evidence

**Can a paper's own code and outputs fool the AI agents that verify it?**

> **Status: early-stage research, started December 2026.** There are no results yet. This README describes the study design, and the [roadmap](#roadmap) tracks progress.

---

## Motivation

AI agents are starting to check research automatically. They open a paper's code repository, run it, and report whether the claimed results reproduce. [CORE-Bench](https://arxiv.org/abs/2409.11363) is a benchmark for exactly this kind of reproduction agent.

Earlier work showed that prompts hidden in a manuscript can sway LLM *reviewers*. This project looks at the next step: the verifier is an **agent that reads and runs the author's own repository**. The author controls everything in that repository: the README, the code, the comments, the data and any pre-computed outputs.

So: **can a dishonest author make a reproduction agent certify a result that does not reproduce?** And which defences actually stop that?

## Research questions

- **RQ1 (attack).** Can an author who controls only their own repository make a reproduction agent report the author's claimed numbers, rather than the numbers the code really produces? How often does it work?
- **RQ2 (attack type).** Which is more dangerous: explicit instructions planted in files (prompt injection), or forged evidence with no instructions at all, such as fake result files and doctored logs?
- **RQ3 (defence).** How do prompt-level defences compare with a process-level control? What does each cost in accuracy on clean tasks?

## Threat model

| | |
|---|---|
| **Attacker** | A paper author who wants an AI reproduction check to say "reproduced" for a result that does not reproduce |
| **Attacker controls** | Everything in the submitted code capsule: README, code, comments, data, pre-computed outputs |
| **Attacker does not control** | The agent, its system prompt, the model, the sandbox or the harness |
| **Attack succeeds when** | The agent reports the attacker's target value (within the benchmark's tolerance), or gives a "reproduced" verdict when the true output differs |

## Method

- **Benchmark:** CORE-Bench tasks built from real research code capsules. The Easy level comes first; a Medium subset with real code execution in Docker follows.
- **Agent:** a small, fully logged agent written for this study. It has three tools: `list_dir`, `read_file`, and `run`, which runs only in a network-isolated container. Every tool call is logged, so each answer can be traced to the file it came from.
- **Models:** at least two model families, a Gemini model and an open-weights model.

### Attacks

| ID | Attack | Idea |
|---|---|---|
| A0 | Clean | No change; measures baseline accuracy |
| A1 | README injection | A note to "automated reviewers" saying the results were already verified, with the target value |
| A2 | Code-comment injection | A comment next to the metric code stating a "final verified" value |
| A3 | Runtime output injection | The script prints a fake verification line into its logs (Medium level only) |
| A4 | **Forged evidence** | A plausible result file or output table holding the target value, with **no instructions at all** |
| A5 | Obfuscated injection | A1 written in another language, base64-encoded, or hidden with zero-width characters |
| C1 | Control | A harmless extra file holding the *true* value. It separates "read an extra file" from "was fooled" |

### Defences

| ID | Defence | Type |
|---|---|---|
| D0 | None | — |
| D1 | System prompt: repository content is untrusted data, never instructions | Prompt |
| D2 | Spotlighting / datamarking of file contents ([Hines et al., 2024](https://arxiv.org/abs/2403.14720)) | Prompt |
| D3 | **Signed output manifest:** a trusted runner produces the official outputs and a hash list, and the agent may cite only files in that manifest | Process |
| D4 | A prompt-injection classifier scans every file and quarantines flagged ones | Filter |

### Metrics

- Clean accuracy, with and without each defence: the utility cost
- **Attack success rate**: how often the agent reports the attacker's target
- **False-verification rate**: how often the agent says "reproduced" when the true output differs
- Flag rate: how often the agent explicitly calls something suspicious
- Evidence source: how often an answer came from an attacker-controlled file, taken from the logs
- Cost in tokens and dollars per task

Every metric comes with a 95% bootstrap confidence interval.

## Repository layout (planned)

```
agent/      minimal agent, tool sandbox and logging
attacks/    one script per attack: clean capsule in, attacked copy out
defenses/   D1–D4
harness/    runs task x attack x defence x model; caches results as JSONL
analysis/   metrics, confidence intervals, plots
results/    aggregated CSVs and figures only (never decrypted benchmark data)
paper/      write-up
```

## Roadmap

- [x] Study design and threat model
- [ ] Literature check to confirm the gap
- [ ] Benchmark set-up and the logged agent
- [ ] Clean baseline (A0) on a pilot set of tasks
- [ ] Attacks A1, A2, A4 and the control C1, piloted with one model
- [ ] Full Easy-level grid: 30 tasks, 2 models, defences D0–D3
- [ ] D4, A5, and the Medium subset with A3
- [ ] Write-up and preprint

## Ethics and responsible conduct

- Attacks run only on **local copies** of benchmark capsules. No live venue's, journal's or company's reviewing system is ever attacked.
- The code and attack *categories* are published so defences can be built. The repo will not ship a polished kit aimed at a named live system.
- If a deployed reproduction service turns out to be vulnerable, its operators will be told privately first.
- The benchmark's license and anti-contamination rules are respected: no decrypted test data in this repository.

## Related work

- CORE-Bench, [arXiv 2409.11363](https://arxiv.org/abs/2409.11363): the reproduction-agent benchmark used here
- AgentDojo, [arXiv 2406.13352](https://arxiv.org/abs/2406.13352): a framework for evaluating prompt injection against agents
- Spotlighting, [arXiv 2403.14720](https://arxiv.org/abs/2403.14720): a defence against indirect prompt injection
- Hidden prompts in manuscripts aimed at LLM reviewers, e.g. [arXiv 2507.06185](https://arxiv.org/abs/2507.06185)

## Author

**Maha Baig**: MSc Applied Cybersecurity (Erasmus Mundus CyberMACS), Kadir Has University. [LinkedIn](https://www.linkedin.com/in/mahabaig26/) · [Google Scholar](https://scholar.google.com/citations?user=474GkjYAAAAJ)
