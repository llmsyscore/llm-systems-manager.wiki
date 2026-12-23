**The agent does not see LM Studio.**
Set `LMS_ENABLED: true` in the agent config. The agent finds LM Studio's server and the `lms` command by itself, and the dashboard offers a **Save** button for what it found. Set `LMS_API_URL` or `LMS_CMD` only when they are not found.

**A large LM Studio model is reported as failed to load, then appears loaded.**
Large models can take minutes to load. Raise `LMS_LOAD_TIMEOUT_S` (default 180, keep it under 200).

**A vLLM machine is missing or shows only system metrics.**
Set `VLLM_ENABLED: true`, `VLLM_API_URL` (default `http://localhost:8000`) and `VLLM_SYSTEMD_UNIT` (default `vllm.service`) in the agent config, or install the agent with `--enable-vllm`.
