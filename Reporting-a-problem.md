If nothing above fixes it, open a bug report: **Issues → New issue → Bug report** ([open one](https://github.com/llmsyscore/llm-systems-manager/issues/new/choose)). Include:

- How you installed it: install script, .deb, .rpm, Docker or Homebrew.
- The versions shown in **Admin → System Health**.
- Your inference server and its version, for example the output of `llama-server --version`.
- For llama.cpp problems: the `ExecStart=` line from the `llama-server` service file, and the `LLAMA_*` and `HF_CLI_PATH` lines from `agent_config.yaml`.
- Log lines from the time of the problem ([First checks](Home#first-checks)).

Remove passwords, tokens and addresses before you post.
