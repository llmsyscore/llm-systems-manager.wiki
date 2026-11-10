New here? Start with the [Quick start](Quick-start) or the [FAQ](FAQ). What changed in each version: [Releases](Releases).

## Troubleshooting

Find your problem below. Each entry says what you see, why it happens and how to fix it. If nothing here matches, see [Reporting a problem](Reporting-a-problem).

## First checks

1. **Admin → System Health** shows which part is unhealthy. The Admin tab button turns red when something needs attention.
2. Check the service on the machine that runs it:

   ```bash
   sudo systemctl status llm-systems-manager
   sudo systemctl status llm-systems-alarm-engine
   sudo systemctl status llm-systems-agent
   ```

3. Read its recent log lines:

   ```bash
   sudo journalctl -u llm-systems-manager -n 100 --no-pager
   ```

   Use `llm-systems-alarm-engine` or `llm-systems-agent` in place of `llm-systems-manager` for the other services.

4. Make sure the ports between the machines are open: [Required ports](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#required-ports). The Events and alerts stream on an HTTPS dashboard also uses port 5446.

## Topics

- [Install and update](Install-and-update)
- [Signing in and the dashboard](Signing-in-and-the-dashboard)
- [Agents](Agents)
- [Alarm engine, InfluxDB and alerts](Alarm-engine-InfluxDB-and-alerts)
- [llama.cpp](llama.cpp)
- [LM Studio and vLLM](LM-Studio-and-vLLM)
- [Docker](Docker)
- [Homebrew and macOS](Homebrew-and-macOS)
- [.deb and .rpm packages](Deb-and-rpm-packages)
- [Fixed in a recent release](Fixed-in-a-recent-release)
- [Reporting a problem](Reporting-a-problem)
