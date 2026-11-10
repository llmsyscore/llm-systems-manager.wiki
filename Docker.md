**Agents on other machines cannot send metrics to a manager in Docker.**
Set `LSM_MANAGER_PUBLIC_HOST` in `.env` to the Docker host's address on your network, then restart the containers. Leave `LSM_ALARM_ENGINE_URL` at its default. See [docker/README.md](https://github.com/llmsyscore/llm-systems-manager/blob/main/docker/README.md).

**The Docker host's CPU, memory and disk cards are empty.**
Install an agent on the Docker host, approve it, and turn on the **Manager host** toggle on its row in **Admin → Agents**.

**Updating.**
Run `docker compose pull && docker compose up -d`. The update script is not for container installs.
