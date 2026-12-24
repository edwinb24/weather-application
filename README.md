This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

Here are the steps to get started:
1. Clone the repo `git clone https://github.com/edwinb24/weather-application.git`
2. Run `yarn`
3. Run `yarn dev`
4. Check port [3000](http://localhost:3000/)

## Server Access
For server access, you need an invitation to our DigitalOcean server. Reach out to edwinbroce@gmail.com to get one.

## Production Application
The production application lives at [weather.edwinbroce.com](https://weather.edwinbroce.com).

## Deploying On Digital Ocean

The application runs in a Docker container on the Ubuntu server, behind an Apache reverse proxy on `127.0.0.1:3000`. Each image in GitHub Container Registry (GHCR) has the short commit SHA as its tag, so you can deploy or roll back to any commit.

The GHCR package `ghcr.io/edwinb24/weather-application` is **public** (since 2026-12-01): anyone can pull it, and the server pulls it without `docker login`. Never put a secret in the image. `.dockerignore` keeps every `.env*` file out of it, and the server reads the API key from `/opt/weather-application/.env` when the container starts. A public package can't be made private again.

Production runs the `prod` branch. Work is merged into `main` through pull requests, and merging into `main` never deploys. A release is a pull request from a release branch (`main` plus a new build) into `prod`.

**Who merges:** tiny and small task pull requests go to a merging agent (Claude Opus). It merges them into `main` with the `model-edwinb24` account, or makes the task medium, so that the developer reviews and merges it. It did not work on the change, and it did not verify it. The required check passes first. The developer merges medium and large tasks, any change to `.github/`, `.claude/settings*` or `Dockerfile`, and every release pull request into `prod`.

### Release to production

The workflow [deploy.yml](.github/workflows/deploy.yml) deploys every push to `prod` that changes `.next/standalone/**`, `Dockerfile`, `.dockerignore` or the workflow itself.

Task pull requests into `main` carry source changes only. A release builds the app **once**, from the latest `main`, so the build always matches the code being released.

1. Start a release branch from the latest `main`, and merge `prod` into it so that the release pull request has no conflict:
   ```
   git fetch origin && git checkout -b release/<release_date> --no-track origin/main && git merge --no-edit origin/prod
   git diff --quiet origin/main HEAD -- ':/' ':(top,exclude).next/standalone' && echo CLEAN
   ```
   Make sure to replace `<release_date>` with today's date, for example `2026-12-03`. The last command must print `CLEAN`. If it doesn't, or the merge has a conflict, `prod` has a change that `main` doesn't have: put that change into `main` with a task pull request first, then start again.
2. Build the standalone app:
   ```
   yarn build:standalone
   ```
3. Test the build: start `node server.js` from `.next/standalone` and check the main pages on http://localhost:3000. Stop the server, then delete `.next/standalone/.next/server/route-cache/` if the run created it.
4. Commit **only the `.next/standalone` folder** and push the branch:
   ```
   git add -A .next/standalone
   git commit -m "Standalone build for the <release_date> release"
   git push -u origin release/<release_date>
   ```
   Make sure to replace `<release_date>` with the same date as in step 1. `-A` also stages the build files that the new build deleted. The build goes into `prod` only, so `main` keeps an older `.next/standalone`.

   > **CAUTION:** The deploy uses the committed `.next/standalone` folder as it is. Without a new build, the old build goes to production again.

5. Open the release pull request from the release branch into `prod`:
   ```
   gh pr create --base prod --head release/<release_date> --title "Release <release_date>" --body "Release main to prod"
   ```
   Make sure to replace `<release_date>` with the same date as in step 1. On GitHub, the comparison `main...release/<release_date>` must show only `.next/standalone`.
6. Merge the release pull request with **Create a merge commit**. Do not squash or rebase it: that rewrites the commits, so `prod` drifts away from `main` and the next release pull request shows old changes again or conflicts.
7. GitHub Actions builds the image, tags it with the short SHA of the new commit on `prod`, and deploys it. Follow the run under **Actions → Deploy to production**.
8. Do the steps in [Verify production](#verify-production).

To deploy `prod` again without changes, open **Actions → Deploy to production → Run workflow** and choose `prod`. A run started from any other branch skips the deploy job.

### Deploy manually (when GitHub Actions is down)

#### Your computer

Run these steps in **Git Bash**, in the project root (the folder with `Dockerfile` and `package.json`).

1. Start Docker Desktop and wait until it shows **Engine running**.
2. Do steps 1 to 6 of [Release to production](#release-to-production), so the release is merged into `prod`. If GitHub Actions comes back later, it deploys the same commit again, which is harmless.
3. Check out `prod` with the release:
   ```
   git checkout prod
   git pull --ff-only origin prod
   ```
4. Save the short SHA of the release commit:
   ```
   sha=$(git rev-parse --short HEAD)
   echo $sha
   ```
   Record the value, because you use it on the server.

   > **NOTE:** Do this step after the checkout in step 3. Otherwise the tag points to a different commit. Do not put spaces around `=`. In PowerShell, use `$sha = git rev-parse --short HEAD`.

5. Build the image with two tags:
   ```
   docker build --platform linux/amd64 -t ghcr.io/edwinb24/weather-application:$sha -t ghcr.io/edwinb24/weather-application:latest .
   ```
   Do not forget the `.` at the end.
6. Make sure that both tags exist:
   ```
   docker images ghcr.io/edwinb24/weather-application
   ```
7. Push both tags:
   ```
   docker push ghcr.io/edwinb24/weather-application:$sha
   docker push ghcr.io/edwinb24/weather-application:latest
   ```

#### The Linux server

1. Connect to the server with SSH as your own user, not root.
2. Record the SHA that runs now. You need it if you must roll back:
   ```
   docker ps --format '{{.Image}}'
   ```
3. Set the new SHA from step 4 on your computer:
   ```
   sha=<sha>
   ```
4. Pull the new image:
   ```
   docker pull ghcr.io/edwinb24/weather-application:$sha
   ```
5. Remove the old container. The site is down until step 6 finishes, usually for a few seconds:
   ```
   docker rm -f weather-application
   ```
6. Start the new container:
   ```
   docker run -d --name weather-application --restart unless-stopped -p 127.0.0.1:3000:3000 --env-file /opt/weather-application/.env ghcr.io/edwinb24/weather-application:$sha
   ```
7. Delete old images that no container uses:
   ```
   docker image prune -f
   ```
8. Do the steps in [Verify production](#verify-production).

> **WARNING:** Do not run `docker` commands with `sudo`. Always keep `127.0.0.1:` in the `-p` option. Without it, port 3000 is open to the internet and users can bypass Apache and HTTPS.

### Roll back a bad version

Use this procedure if the version in production does not work. You do not build anything, because GHCR keeps every image that was pushed.

#### Your computer

1. Find the SHA of the last version that worked. Use one of these sources:
   - The SHA you recorded in step 2 of the server deployment.
   - The output of `git log --oneline origin/prod`.
   - The tags at https://github.com/edwinb24?tab=packages → **weather-application**.

#### The Linux server

1. Connect to the server with SSH as your own user, not root.
2. Set the SHA of the version that worked:
   ```
   sha=<last-good-sha>
   ```
3. Pull that image. If it is still on the server, this step is fast:
   ```
   docker pull ghcr.io/edwinb24/weather-application:$sha
   ```
4. Remove the bad container:
   ```
   docker rm -f weather-application
   ```
5. Start the version that worked:
   ```
   docker run -d --name weather-application --restart unless-stopped -p 127.0.0.1:3000:3000 --env-file /opt/weather-application/.env ghcr.io/edwinb24/weather-application:$sha
   ```
6. Do the steps in [Verify production](#verify-production).

> **CAUTION:** A rollback changes only the server. The `prod` branch and the `latest` tag still point to the bad commit, and the next push to `prod` deploys from it. Fix the problem on `main`, or undo the commit there with `git revert <bad-sha>`, then do [Release to production](#release-to-production) again.

### Verify production

#### The Linux server

1. Make sure that the container status is `Up` and that the tag is the SHA you expect:
   ```
   docker ps
   ```
2. Make sure that the app responds with `200`:
   ```
   curl -I http://127.0.0.1:3000
   ```
3. Make sure that the logs show no errors:
   ```
   docker logs weather-application
   ```

#### Your computer

4. Open [weather.edwinbroce.com](https://weather.edwinbroce.com).
5. Search for a city and a ZIP code, and make sure that weather data shows.

### Common errors

| Where | Error | Fix |
|---|---|---|
| Your computer | `failed to connect to the docker API` | Start Docker Desktop and wait for **Engine running** |
| Your computer | `bash: =: command not found` | You used PowerShell syntax in Git Bash. Use `sha=$(git rev-parse --short HEAD)` |
| Your computer | `tag does not exist` on `docker push` | The build did not make that tag. Run `docker build` again |
| Your computer | `denied` or `unauthorized` on `docker push` | Run `docker login ghcr.io -u edwinb24` again. Your token may have expired. The server needs no login, because the package is public |
| The Linux server | `syntax error near unexpected token 'newline'` | You typed a placeholder such as `<sha>`. Use the real value |
| The Linux server | `.env: permission denied` | Your user does not own `/opt/weather-application/.env`. Do not use `sudo`. Fix the owner with `chown` |
| The Linux server | `container name "/weather-application" is already in use` | Run `docker rm -f weather-application`, then `docker run` again |

## Previous setup

> **NOTE:** This section describes how a previous version of the application operated. The current version doesn't work this way. It is kept here for reference only.

### VPN access

- The production application at [weather.edwinbroce.com](https://weather.edwinbroce.com) was only reachable through a VPN.
- To open it, you needed a VPN client (an `.ovpn` file) provided by the development team.
- To check a release in [Verify production](#verify-production), you first connected to the VPN on your computer, then opened the site.
