**The agent does not see LM Studio.**
Set `LMS_ENABLED: true` in the agent config. The agent expects LM Studio's server on port 1235; if yours uses another port (LM Studio's own default is 1234), set `LMS_API_URL`. If the `lms` command is not on the path, set `LMS_CMD`.

**A large LM Studio model is reported as failed to load, then appears loaded.**
Large models can take minutes to load. Raise `LMS_LOAD_TIMEOUT_S` (default 180, keep it under 200).

**A vLLM machine is missing or shows only system metrics.**
Set `VLLM_ENABLED: true`, `VLLM_API_URL` (default `http://localhost:8000`) and `VLLM_SYSTEMD_UNIT` (default `vllm.service`) in the agent config, or install the agent with `--enable-vllm`.
