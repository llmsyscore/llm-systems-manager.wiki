**The dashboard does not load, or the browser shows 502.**
Check the manager service and its log ([First checks](Home#first-checks)). A manager that fails to start names the reason in its last log lines.

**You lost the temporary password, or the login page says the admin password is not set.**
Create a new one on the manager host:

```bash
sudo /opt/llm-systems-manager/llm-systems-manager/venv/bin/python \
  /opt/llm-systems-manager/llm-systems-manager/backend/admin_password.py reset
```

On Homebrew, run `llm-systems-admin-password reset`. Add `--user <name>` for a different account. After several failed attempts the account is locked for a while; wait, or restart the manager.

**System Health warns "SSE stream pool full", and live panels show "Stream error".**
Too many live streams are open at once, for example many dashboard tabs. Close the tabs you do not need. The warning clears up to 10 minutes after the load drops. If it keeps coming back, raise `[manager].http_threads` (default 64) or lower `[manager].stream_reserve_threads` (default 24) in the manager config and restart the manager. See [Key settings](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#key-settings).

**Alarm engine settings in Admin → Settings are locked on a split install.**
The manager and the alarm engine need the same `[alarm_engine].management_token`, different from the `ingest_token`. Set it on both hosts and restart both. System Health shows `no token` or `token mismatch` until it matches.

**The Events stream shows "disconnected" on an HTTPS dashboard.**
A browser blocks a plain `ws://` connection from an HTTPS page. Set up a certificate browsers trust and keep `[manager].ws_proxy_tls_port` at 5446, with that port open. See [Operator-provided TLS certificate](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#operator-provided-tls-certificate).
