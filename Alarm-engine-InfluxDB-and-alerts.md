**The Admin tab is red and charts have no history.**
InfluxDB is probably down or unreachable. Open **Admin → System Health**: the alarm engine shows as degraded while it cannot reach InfluxDB. On the InfluxDB host, run `sudo systemctl status influxdb`. A package install also needs its `[influxdb.tokens]` filled in; `REPLACE_ME` means it is not finished.

**`llm-systems-influx-setup` says "waiting for the InfluxDB API to finish starting".**
InfluxDB answers its health check before it is ready. The command waits up to 2 minutes (`LSM_INFLUX_WAIT_S=<seconds>` changes that). If it gives up, check `brew services info influxdb@2` and the InfluxDB log it prints.

**The Admin tab shows the alarm engine as unhealthy on a split install.**
Common causes: the alarm engine certificate was not copied from the manager host (see [Install and update](Install-and-update)), the two hosts have different ingest tokens, or InfluxDB is down.
