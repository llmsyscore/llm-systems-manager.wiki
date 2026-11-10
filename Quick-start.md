LLM Systems Manager has three parts: the **manager** (the dashboard), the **alarm engine** (stores metrics and sends alerts, with InfluxDB) and an **agent** on every machine you want to watch. Install the dashboard on one machine, then add an agent on each of the others.

Try it first without installing: https://demo.llmsysmanager.com

## 1. Install the dashboard

Pick one way.

**Install script (Linux, recommended).** One interactive command sets up everything on this machine: prerequisites, InfluxDB, config, TLS and the first agent. Choose **mode 1 (Full system)** when it asks.

```bash
bash <(curl -fsSL https://get.llmsysmanager.com/install.sh)
```

The installer turns the services on but does not start them. Start them when it finishes:

```bash
sudo systemctl start llm-systems-manager
sudo systemctl start llm-systems-alarm-engine
sudo systemctl start llm-systems-agent
```

**Docker Compose.** Fill in `.env` before the last command. Agents still install on each machine.

```bash
curl -fsSLO https://raw.githubusercontent.com/llmsyscore/llm-systems-manager/main/docker-compose.yml
curl -fsSL https://raw.githubusercontent.com/llmsyscore/llm-systems-manager/main/.env.example -o .env
docker compose up -d
```

**Homebrew (macOS Apple Silicon and Linux).**

```bash
brew tap llmsyscore/tap && brew trust llmsyscore/tap
brew install llm-systems-manager llm-systems-alarm-engine influxdb@2 influxdb-cli
llm-systems-influx-setup
brew services start llm-systems-manager
brew services start llm-systems-alarm-engine
llm-systems-admin-password reset
```

**.deb or .rpm package.** See [Installing from native packages](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#installing-from-native-packages-deb--rpm).

## 2. Sign in

Open `http://<this-host>:5000/` and sign in with the temporary admin password the installer showed you. The dashboard then asks you to set your own. Lost it? See [Signing in and the dashboard](Signing-in-and-the-dashboard).

## 3. Add your other machines

1. In the dashboard, open **Admin → Agents → Manage ▾ → Enrollment** and copy the ready-made install command.
2. Run it on the machine you want to watch. It installs the agent (**mode 5**).
3. Back on **Admin → Agents**, press **Approve** on the new row.

The machine appears within about 30 seconds. New machines can join for 15 minutes after each manager start; press **Open enrollment** on **Admin → Agents** to allow more time. Other ways to install an agent (package, Homebrew, a single binary): [Installing agents](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#installing-agents-on-remote-computers).

Already run your own `llama-server`? See [Using a llama-server you installed yourself](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#using-a-llama-server-you-installed-yourself).

## 4. Keep it up to date

- **Install script:** `sudo bash /opt/llm-systems-manager/tools/installer/install.sh --update`
- **Docker:** `docker compose pull && docker compose up -d`
- **Homebrew, .deb, .rpm:** `brew upgrade`, or your package manager.
- **Agents:** **Admin → Agents → Manage ▾ → Update all**.

What changed in each release: [Releases](Releases).

## Next

- Machines spread over several hosts, or InfluxDB on its own host: [Multiple hosts](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#multiple-hosts)
- All settings: [Configuration](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#configuration)
- Something not working: [Troubleshooting](Home)
