**Does it make Ornith finish more tasks?**
We don't know yet. So far 6 of 8 runs passed with the guard and 4 of 5 without. That's too few to tell.

**Does it work with other models?**
It should work with any model behind an OpenAI-style server, but only Ornith 1.5 35B-A3B with the omp agent has been tested. The thinking limits need a server that reads `reasoning_budget_tokens`, such as Strata. A server that doesn't know that field may ignore it, or refuse the request.

**Does it send my code anywhere?**
It passes your agent's requests to the model server you choose, and nowhere else. Logs stay on your PC. They can hold your prompts and code, so check them before you share one.

**Is it a security tool?**
No. It keeps a model on track. It doesn't stop an agent from running a harmful command.

**It stopped my run. Why?**
Start it with `--log my-run.jsonl` and look at the last lines. [[What it watches for]] lists every limit. If you think it was wrong, please [open an issue](https://github.com/Vyeche/OrnithGuard/issues).
