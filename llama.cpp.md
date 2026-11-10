These entries are for a `llama-server` you installed yourself, from a distro package or your own build. The full setup is in [Using a llama-server you installed yourself](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#using-a-llama-server-you-installed-yourself).

**Models you download in the dashboard are not found by `llama-server`.**
The agent downloads into the Hugging Face cache of its own user and adds the model to `llama-server`'s presets file. Check:

- `llama-server` runs in multi-model mode with `--models-preset <presets file>`. If LLM Control says the server serves one fixed model, press **Switch to multi-model mode**. If there is no presets file, press **Add a presets file**.
- `LLAMA_CONFIG_INI` in the agent config names the same presets file.
- `llama-server` runs as the agent's user, with that user's normal home folder, so both use the same cache.

**Models `llama-server` downloaded itself are not listed.**
The dashboard lists llama.cpp's own cache (`~/.cache/llama.cpp`, or the folder in the service's `LLAMA_CACHE` setting) and the server's `--models-dir` folder. If yours is somewhere else, set `LLAMA_CACHE_DIR` or `LLAMA_MODELS_DIR` in the agent config.

**Downloads fail because `hf` is not found.**
If `hf` is installed in a virtual environment, set `HF_CLI_PATH` to its full path, for example `/home/<user>/venv/bin/hf`. Leave it blank to use `hf` on the path or the built-in download tool.

**The dashboard cannot reach `llama-server`, or start and stop do nothing.**
Set `LLAMA_API_URL` to the server's address (for example `http://localhost:9931` when it does not use port 8080) and `LLAMA_SYSTEMD_UNIT` to its service name. If you see settings the agent found but has not saved, press **Save** on the LLM Control page.

**A button says the agent's helper needs updating.**
Run this once on that machine, then try again:

```bash
sudo bash <(curl -fsSL https://get.llmsysmanager.com/install.sh) --mode 5 -- --update
```

For a .deb install run `sudo dpkg-reconfigure llm-systems-agent`; for an .rpm install run `sudo dnf reinstall llm-systems-agent`. See [Updating the agent's helper](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#updating-the-agents-helper).

**Update llama.cpp refuses and nothing changes.**
The `llama-server` came from a package (`apt`, `dnf`), from Homebrew, or sits in a folder the agent's user cannot write to. Update it the same way you installed it, for example `sudo apt upgrade` or `brew upgrade llama.cpp`.
