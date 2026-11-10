**The agent is installed but the machine does not appear in the dashboard.**
Check these in order:

1. **Not approved.** Go to **Admin → Agents** and press **Approve**.
2. **Enrollment is closed.** Enrollment is open for 15 minutes after each manager start. Press **Open enrollment** on **Admin → Agents**. A waiting agent keeps trying and appears once enrollment opens.
3. **Missing enrollment secret.** The agent log says `registration BLOCKED: the manager requires an enrollment secret`. Copy the secret from **Admin → Agents → Manage ▾ → Enrollment** and run the installer again on that machine with `--enrollment-secret <secret>`.
4. **An old record for the same machine.** The agent log says `registration BLOCKED by stale record on the manager`. Delete the old agent under **Admin → Agents** (⋯ → **Delete agent**); the agent registers again and needs approval.
5. **Waiting for a secure connection.** The agent log has a `control channel:` line that mentions `holding the token`. See [Installing agents](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#step-1-get-the-installer-on-the-remote-host).

**The machine appears but its charts are flat.**
The agent cannot reach the alarm engine. On the agent's machine, run `curl -i http://<manager-host>:8081/health` (`https://` if the alarm engine uses HTTPS). A `401` means the agent has no ingest token yet: wait up to a minute, or restart the agent.

**GPU, temperature, UPS or cooler cards stay empty.**
Open **Admin → Agents → ⋯ → Edit agent config…** and set `COLLECT_GPU_ENABLED`, `COLLECT_SENSORS_ENABLED`, `COLLECT_UPS_ENABLED` and `COLLECT_LIQUIDCTL_ENABLED` to `auto`. Older installs may have them set to `false`. With `auto`, the agent checks for the hardware again every 15 minutes.

**After a power loss on the manager host, every agent is offline.**
The manager could not read its agent list. The manager log says whether it restored the previous copy or started with an empty list.

- **Previous copy restored:** agents connect again by themselves within a few minutes and keep their approval.
- **Empty list:** approved agents no longer have the enrollment secret, so they cannot register again on their own. Restore the agent list from **Admin → Backups** if you have a backup. Otherwise run the installer again on each machine with `--enrollment-secret <secret>`, approve the agents under **Admin → Agents**, and set default agents, pools and pins again.

**Changing an agent's settings.**
Use **Admin → Agents → ⋯ → Edit agent config…**, press **Save**, then **Restart** the agent when it offers. You can also edit `agent_config.yaml` on that machine and restart `llm-systems-agent`.
