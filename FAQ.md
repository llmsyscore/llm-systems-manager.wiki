**What does it do?**
It is one self-hosted dashboard to monitor, control, benchmark and tune every machine that runs your local LLMs. Full list: [Features](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/FEATURES.md).

**Which inference servers does it work with?**
llama.cpp, vLLM, LM Studio and stable-diffusion.cpp. It can also manage a `llama-server` you installed yourself, from a distro package, Homebrew or your own build.

**Which GPUs?**
NVIDIA, AMD (ROCm and Vulkan) and Apple Silicon.

**Which operating systems?**
- **Dashboard:** Linux (Ubuntu 22.04 or later, Debian, Rocky Linux, AlmaLinux and RHEL 10; version 9 of those through the `.rpm` package), or macOS through Homebrew.
- **Agents:** Linux and macOS 13 or later.
- **Windows** is not supported.

See [Supported platforms](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#supported-platforms).

**What does the dashboard machine need?**
2 GB of RAM (4 GB recommended), 10 GB of free disk and Python 3.11 or later. The `.deb`, `.rpm`, Docker and Homebrew installs bring what they need.

**What runs where?**
The manager (the dashboard), the alarm engine and InfluxDB usually share one machine. Every machine you want to watch runs an agent, and the dashboard machine can run one too. They can also sit on separate hosts: see [Multiple hosts](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#multiple-hosts).

**Which ports do I open?**

| Port | What it is | Who needs to reach it |
|---|---|---|
| 5000 / 5443 | Dashboard (HTTP / HTTPS) | Browser |
| 5444 | Events and alerts stream | Browser |
| 5447 / 5448 | Tools tab pages (HTTP / HTTPS) | Browser |
| 8081 | Alarm engine, receives metrics | Agents and manager |
| 8082 | Agent | Manager |
| 8086 | InfluxDB | Alarm engine and manager |

An HTTPS dashboard also uses port 5446 for the events stream. Details: [Required ports](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#required-ports).

**Can I try it before installing?**
Yes: https://demo.llmsysmanager.com runs the dashboard in your browser with a sample fleet.

**Can I install without internet access?**
You can install from a release file you copy over by hand, with no GitHub access. The machine still needs `apt` and `pip`, or local copies of them. See [Offline / air-gapped install](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#offline--air-gapped-install).

**Does it send anything home?**
The installer asks once whether to send an anonymous install report, crash reports and a daily check-in. Turn any of them off in **Settings › Telemetry & analytics**, or set `DO_NOT_TRACK=1`. What each one contains: [Anonymous reports](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#anonymous-reports).

**How do I update?**
See step 4 of the [Quick start](Quick-start#4-keep-it-up-to-date). Update the dashboard machine first, then the alarm engine host, then the agents.

**Can I mix install methods on one machine?**
No. Use one method per machine. To switch, see [Mixing install methods](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#mixing-install-methods).

**How do I uninstall?**
Run `sudo bash /opt/llm-systems-manager/tools/installer/install.sh --uninstall`. It asks before deleting the service account and the InfluxDB data. See [Uninstalling](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#uninstalling).

**What license is it under?**
[GNU Affero General Public License v3.0](https://github.com/llmsyscore/llm-systems-manager/blob/main/LICENSE).

**Where do I report a bug or ask for a feature?**
[Open an issue](https://github.com/llmsyscore/llm-systems-manager/issues/new/choose). For a bug, include what [Reporting a problem](Reporting-a-problem) lists.
