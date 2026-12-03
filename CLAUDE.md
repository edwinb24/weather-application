# CLAUDE.md

## Task sizes and merging

Every change goes through a pull request into `main`, whatever its size. The steps are in the `task-development` skill of the Active Projects workspace (`../.claude/skills/task-development/`), and the sizes are in its `project-development` skill.

- **Verified:** in small, medium and large tasks, the success criteria in Highground Manager are a checklist. The verifying agent (a fresh agent that reviews the change) ticks each line it confirmed, and the task is verified when every line is ticked.
- **Tiny and small:** the `merging-agent` (Opus) merges the pull request without the user, or makes the task medium.
- **Medium and large:** the user reviews and merges the pull request. The user also merges every pull request into `prod`.
- The agent that does the task, the verifying agent and the merging agent are always different agents.
- Where the skill or the `merging-agent` isn't available (for example in a cloud session), the user merges.

## Production server

The app is deployed to a DigitalOcean droplet. Reach it over SSH with the alias from the local SSH config:

```bash
ssh -o BatchMode=yes edwinbroce-claude "sudo -n /usr/bin/docker ps"
```

- Claude uses the `edwinbroce-claude` alias, which logs in as the read-only `claude` user. Do not use `edwinbroce-droplet` (the developer's own account) or root.
- The `claude` user is not in the `docker` or `sudo` groups. `sudo` allows only `/usr/bin/docker ps`, `docker logs`, and `docker images`, and you must call them as `sudo -n /usr/bin/docker ...`. Anything else is denied, including `docker inspect`, which would print the `.env` secrets.
- If a task needs more access (deploy, restart, editing files), give the user the command to run as their own account. Do not ask them to widen the `claude` permissions.
- The aliases are defined in the developer's local SSH config (`~/.ssh/edwinbroce.com/config`). Do not write the IP, user names, or key paths in this repo.
- The developer's own user is in the `docker` group, so run `docker` without `sudo` there.
- The app runs in one container named `weather-application`. The image is `ghcr.io/edwinb24/weather-application:<git-sha>`.
- The GHCR package is public (since 2026-12-01), so the server pulls without `docker login`. Anyone can pull every image, so never put a secret in the image, in a build argument or in the build output. `.dockerignore` excludes `.next/standalone/**/.env*`.
- The container publishes `127.0.0.1:3000:3000` only. Apache sits in front of it and handles HTTPS. Never publish port 3000 without `127.0.0.1:`.
- Environment variables are in `/opt/weather-application/.env` on the server.
- Do not use the GitHub Actions deploy key for interactive access. It is only for CI.

### Rules for working on the server

- Read-only commands are fine to run when asked, such as `sudo -n /usr/bin/docker logs --tail 200 weather-application`.
- Ask the user before any command that changes state, such as pulling or removing images, `docker rm`, `docker run`, restarts, editing files, or package installs.
- For deploys and rollbacks, follow the procedures in [README.md](README.md). Normal deploys run from [.github/workflows/deploy.yml](.github/workflows/deploy.yml) on a push to `prod`, which is a merged release pull request. Merging into `main` never deploys. The workflow skips the deploy job when it runs from any other branch.
- To find out which version is live, look at the image tag in `docker ps --format '{{.Image}}'`. The tag is the short git SHA of the deployed commit.
