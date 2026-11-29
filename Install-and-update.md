**The install or uninstall pauses with "waiting for another package manager to finish".**
Another apt process, usually automatic updates on a new machine, is using the package system. The installer waits up to 5 minutes and then carries on. Set `LLMSYS_APT_LOCK_TIMEOUT=<seconds>` to wait longer or shorter.

**The install warns "a package list didn't match its release file" or "installing InfluxDB from InfluxData's download files instead".**
A server for InfluxData's package repository is serving a list from part-way through an update. The installer tries again up to 3 more times, 20 seconds apart. If InfluxDB still can't be installed from the repository, the installer downloads it from InfluxData's download site, checks the files' signatures and installs them. This works with apt and dnf. Set `LLMSYS_INFLUXDB_FROM_DOWNLOADS=1` to go straight to the download files.

**The install fails with "pins a release tag to download and conflicts with --source=git", or takes an unexpected path.**
An `LLMSYS_*` variable from an earlier attempt is still set in your shell. Run `env | grep LLMSYS_`, `unset` the ones you did not mean to set, and run the installer again. The installer prints `using LLMSYS_SOURCE=… from the environment` or `using LLMSYS_RELEASE_TAG=… from the environment` when it picks one of them up.

**After reinstalling, the install stops at the InfluxDB setup step with a `jq` error.**
An `influx` settings file from the earlier install is still on the machine. Update to the latest release and run the installer again. On an older release, delete the `configs` file in root's `~/.influxdbv2/` folder first.

**After an update, the Admin tab shows an older release than the one you installed, or no "new release" notice.**
Run the update again: `sudo bash /opt/llm-systems-manager/tools/installer/install.sh --update`. It records the installed release for the dashboard. See [Updating](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#updating).

**After updating a split install, every agent logs "alarm engine certificate has no role yet".**
The alarm engine still serves its old certificate. On the manager host, copy `data/ae-tls.crt` and `data/ae-tls.key` to the alarm engine host's `data/` folder, make them owned by the user the services run as (`llmsys` by default), and restart the alarm engine. Then run **Admin → Agents → Manage ▾ → Update all agents**. The updater prints these steps under **Next steps**. See [Internal certificate roles](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#internal-certificate-roles).

**An agent stopped connecting after you moved the manager or turned HTTPS off.**
An agent that has checked the manager's certificate keeps using its HTTPS address.

- New manager address: put the new `https://` address in the agent's config and restart the agent.
- HTTPS turned off: delete `data/tls-roles.json` on each agent's host and restart the agent.
