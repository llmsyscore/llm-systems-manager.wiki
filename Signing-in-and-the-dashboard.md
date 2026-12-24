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
Too many live streams and gateway requests are open at once, for example many dashboard tabs or a program sending many chat requests together. Close the tabs you do not need, or have the program send fewer requests at a time. While the pool is full, the gateway answers 503 with a `Retry-After` header. The warning clears up to 10 minutes after the load drops. If it keeps coming back, raise `[manager].http_threads` (default 64) or lower `[manager].stream_reserve_threads` (default 24) in the manager config and restart the manager. See [Key settings](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#key-settings).

**Saving in the dashboard fails with `cross-origin request refused`.**
The dashboard is open through a reverse proxy that does not pass on the address in your browser. In nginx, add `proxy_set_header Host $http_host;` to each `location` block; in Apache, add `ProxyPreserveHost On`. This check applies in every login mode. See the [nginx example](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#protecting-the-manager-from-request-floods).

**Saved model names, profiles or accounts are gone, or there is a file with `.corrupt-` and a date in its name.**
The manager could not read the saved file, so it started an empty one and kept the damaged file next to it in the `data` folder. The manager log names the file. If there is no `.corrupt-` file yet, nothing has been saved since the damage: the log says which file is unreadable, and it is still under its original name. Stop the manager, repair the damaged file or restore a backup, put it back under its original name, and start the manager. Delete the `.corrupt-` file when you no longer need it.

**An agent on the manager's own machine waits for approval.**
It reaches the manager through a proxy. Approve it in Admin › Agents, or point it straight at the manager's own port.

**Alarm engine settings in Admin → Settings are locked on a split install.**
The manager and the alarm engine need the same `[alarm_engine].management_token`, different from the `ingest_token`. Set it on both hosts and restart both. System Health shows `no token` or `token mismatch` until it matches.

**The Events stream shows "disconnected" on an HTTPS dashboard.**
A browser blocks a plain `ws://` connection from an HTTPS page. Set up a certificate browsers trust and keep `[manager].ws_proxy_tls_port` at 5446, with that port open. See [Operator-provided TLS certificate](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#operator-provided-tls-certificate).
