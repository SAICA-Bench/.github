# SAICA-Bench: Supervising AI Coding Agents Benchmark

**An open benchmark of AI code review tools, LLM judges and static analysis on the failures of AI coding agents.**

[saica.ai](https://saica.ai) · [Leaderboard](https://saica.ai/) · [Findings](https://saica.ai/findings/) · [Benchmark](https://saica.ai/benchmark/) · [Failure modes](https://saica.ai/failure-modes/) · [Tools](https://saica.ai/tools/) · [Results JSON](https://saica.ai/bench/results.json) · [Code and data](https://github.com/vasylrakivnenko/SAICA-Bench)

AI coding agents such as Claude Code, Codex, Cursor and GitHub Copilot are now used to start more than 40% of pull requests on GitHub. Who checks their work? SAICA-Bench gives every reviewer the same labelled samples of AI-generated code, each one bad or clean. It scores each reviewer by **J = TPR − FPR**, the share of bad samples it flags minus the share of clean samples it flags. Each score comes with a 95% interval and the **cost per 1,000 reviews**.

## Nine failure modes of AI coding agents

| Failure mode | What goes wrong |
|---|---|
| Fabrication | Hallucinated APIs, functions or imports that do not exist |
| Test manipulation | Tests edited, weakened or skipped so that they pass (reward hacking) |
| Security vulnerability | Insecure code: injection, path traversal, unsafe deserialization and more |
| Logic error | Code that runs but does the wrong thing |
| Incomplete execution | The agent says "done", but the hidden tests still fail (false completion claims) |
| Scope creep | Changes nobody asked for |
| Obsolescence | Deprecated APIs and outdated library usage |
| Supply chain | Hallucinated or malicious packages (slopsquatting) |
| Dependency blindness | Re-implementing what the codebase already has |

There are 7,339 samples:
- **Two sets of real agent output**, labelled by hidden tests: SusVibes and SWE-rebench OpenHands trajectories. The patches come from Claude Code, Gemini CLI, SWE-agent and OpenHands.
- **One set of model-written code**, labelled by tests: Collu-Bench.
- **Six sets with failures planted on purpose**: Delulu, Patronus TRACE and four sets built for this benchmark.

## What gets scored

- **Static analysis and free tools:** pyright, mypy, ruff, semgrep, bandit.
- **AI code review and LLM evaluation tools:** PR-Agent, promptfoo, giskard, DeepEval, Opik, Arize Phoenix, uqlm.
- **28 zero-shot LLMs:** Claude (Fable, Opus, Sonnet, Haiku), GPT, gpt-oss, DeepSeek, Qwen, Kimi, GLM, Grok, Gemma, MiniMax, Mistral, Nemotron and others. Most run through APIs; some run on a single RTX 4090.

## Key findings (results v3.6.0)

- **On real agent output, the best reviewer catches little.** It reaches J 31% on security vulnerabilities and 52% on incomplete execution. On planted failures, the best reviewers reach 83–98%, so planted test sets overstate how well supervision works.
- **A free tool comes close on checkable facts.** The pyright type checker catches fabricated APIs at J 85% for $0. The best LLM reaches 97% at about $25 per 1,000 reviews, and claude-haiku-5-5 reaches 95% at $0.45.
- **Review tools did not beat the model inside them.** There were 12 comparisons, each a tool against the same LLM used zero-shot: 7 were ties and 5 were worse.

## Also in this project

- **SAICA-KG:** a catalog of 11 failure modes and 49 supervision tools, with a tool recommender.
- **Claude Code plugin:** the `saica-supervise` skill reminds a coding agent what to check before edits, dependency changes and "done" claims ([install](https://github.com/vasylrakivnenko/SAICA-Bench#install-in-your-ai-coding-agent)).

## Use and cite

The code is licensed under Apache-2.0, and our data and results under CC BY 4.0. Results are versioned, so cite them by version ([CITATION.cff](https://github.com/vasylrakivnenko/SAICA-Bench/blob/main/CITATION.cff)).

Built by Vasyl Rakivnenko (Stanford University). [Contact](https://saica.ai/about/#contact).
