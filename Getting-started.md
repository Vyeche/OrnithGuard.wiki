You need Python 3, a model server that speaks `/v1/chat/completions`, and a coding agent. There is nothing else to install.

1. Download the [latest release](https://github.com/Vyeche/OrnithGuard/releases) and unpack it.
2. Start the guard. This example assumes your model server is on port 8160:

   ```bash
   python3 strata_guard.py --mode life --upstream http://127.0.0.1:8160 --port 8161 --ctx 262144
   ```

   Set `--ctx` to the context size your server really uses.
3. In your coding agent, change the model's address to `http://127.0.0.1:8161`. Keep the rest the same.
4. Give your agent a job. Add `--log my-run.jsonl` if you want to see what the guard did.

**One guard per job.** The guard counts edits and checks for one run, so restart it before a new job.

**Turn it off:** point your agent back at the model server. `--mode off` keeps the guard in place but only passes requests through.

`run-guard.sh` starts and stops the guard in the background, and can pause a run or add your own note. Open the file to see its commands.
