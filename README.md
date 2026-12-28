# Harbor Lab - Hello

A Harbor **trial** is one attempt by one agent at one task. Here, the agent writes a single line to `/app/answer.txt` in a Docker container. The verifier awards **1** if the file contains exactly `hello` followed by a newline and **0** if the file is missing or differs in any way.

## 1. Follow an Oracle trial

Install uv, Docker, and Docker Compose. Start Docker, then run this command from the repository root. The Oracle agent runs the reference solution without a model or API key.

```bash
uvx --python 3.12 --from harbor==0.31.0 harbor run -p tasks/hello -e docker -a oracle
```

```mermaid
sequenceDiagram
    participant H as Harbor
    participant A as Oracle Agent
    participant S as solve.sh
    participant F as /app/answer.txt
    participant V as Verifier
    participant T as test.sh

    H->>H: Read task.toml
    H->>H: Start container from Dockerfile
    H->>A: Run Oracle
    A->>S: Execute reference solution
    S->>F: Write hello and a newline
    S-->>A: Exit
    A-->>H: Finish
    H->>V: Verify in the same container
    V->>T: Run tests/test.sh
    T->>F: Read submitted file
    T->>T: Compare with expected content
    T-->>V: Write /logs/verifier/reward.txt
    V-->>H: Return reward
```

In this task, [solve.sh](tasks/hello/solution/solve.sh) writes the file and [test.sh](tasks/hello/tests/test.sh) reads it in the same container. The verifier defines the expected content independently of the reference solution. The `artifacts` setting in [task.toml](tasks/hello/task.toml) tells Harbor to save a copy of the answer for later inspection.

## 2. Run the same task with DeepSeek

Set `DEEPSEEK_API_KEY` in your shell before running this command. DeepSeek API usage may incur charges.

```bash
uvx --python 3.12 --from harbor==0.31.0 harbor run -p tasks/hello -e docker \
  -a deepseek-harness -m deepseek/deepseek-flash --ak disable_web_search=true -k 1 -n 1 -r 0
```

DeepSeek Harness reads the [task instructions](tasks/hello/instruction.md) and decides how to write the file without calling `solve.sh`. Both trials use the same [Dockerfile](tasks/hello/environment/Dockerfile) and verifier.

## 3. Inspect the results

Open the trial directory under `jobs/<job>/<trial>/` and compare these files.

| File | What it shows |
| --- | --- |
| `artifacts/app/answer.txt` | What the agent submitted |
| `verifier/reward.txt` | The score assigned by the verifier |
| `agent/trajectory.json` | The steps DeepSeek took during its trial |
