If you see one of these, update to the latest release ([Updating](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#updating)):

| What you see | Fixed in |
|---|---|
| Email alerts never arrive on SMTP port 465 | v3.1.0 |
| A log-watch alert you closed by hand opens again seconds later | v3.1.0 |
| Autotune or Autopilot counts a model twice when the Hugging Face cache holds two copies | v3.0.0 |
| The alarm engine looks healthy while InfluxDB is down | v3.1.0 |
| A "restart pending" chip stays after the alarm engine restarted | v3.1.0 |
| After an upgrade the dashboard starts with empty history | v3.2.0 |
| The InfluxDB setup fails with a `jq` error after reinstalling | v3.3.0 |
| `llm-systems-influx-setup` fails on a new Homebrew machine | v3.3.0 |
| An agent self-update fails with `tarball download failed` | v3.0.0 |
| `llama-perplexity` or another llama.cpp tool crashes after Update llama.cpp | v3.0.0 |
