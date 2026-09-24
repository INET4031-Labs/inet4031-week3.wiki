# Week 3 Lab: Git Fundamentals & Your First Docker Container

## What you'll be able to do after this lab

- Create a personal GitHub repository and authenticate to it from the command line
- Use the core Git workflow: branch, stage, commit, push, open a pull request, merge, instead of committing straight to `master`
- Open a port forwarding rule so a service running inside your VM is reachable from your own browser
- Explain the difference between a Docker image and a running container
- Write a basic Dockerfile from scratch and understand what each instruction does
- Build an image, run it as a container, and verify it's working
- Keep secrets out of both your image and your Git history, and understand why the order you do things in matters

This is the first week working with the incident tracking application, a Flask app built for an IT helpdesk to log and track tickets. The application code is provided; your job this week is to get it under version control and running inside a container. This same repository is what you'll keep building on for the rest of the semester, so set it up like you mean to keep it.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **Repository (repo)** | A folder Git is tracking the history of. Lives on GitHub (remote) and on your VM (local, after cloning). |
| **Staging area** | A holding area for changes you're about to commit. `git add` moves changes here; `git commit` locks them in. |
| **Commit** | A saved snapshot of your staged changes, with a message describing what changed and why. |
| **Branch** | An independent line of work. `master` is your default branch; a feature branch lets you make changes without touching `master` until they're ready. |
| **Pull Request (PR)** | A request on GitHub to merge one branch into another, with a review step in between. Even working solo, this gives you a paper trail and a chance to catch your own mistakes before they land in `master`. |
| **Remote** | The GitHub-hosted copy of your repo. `origin` is the default name Git gives it. |
| **Dockerfile** | A text file with step-by-step instructions for building a Docker image: what to start from, what to copy in, what to install, what to run. |
| **Image** | A built, read-only template containing your app and everything it needs to run. You build an image once; you can run it as a container many times. |
| **Container** | A running (or stopped) instance of an image. The image is the recipe, and the container is the meal made from it, you can make more than one from the same recipe. |
| **Base image** | The starting point your Dockerfile builds on top of (e.g. `python:3.12-slim`), pulled from a registry like Docker Hub. |
| **Tag** | A label on an image, usually `name:version` (e.g. `incident-tracker:1.0`). `latest` is the default tag if you don't specify one, don't rely on it in real work. |
| **Port forwarding** | A VirtualBox rule that redirects traffic hitting a port on your own computer into a port inside your VM. You already used this for SSH; this lab adds a second rule for the app itself. |
| **Port mapping** | The `-p host:container` flag on `docker run` that connects a port on the VM to a port inside the container. Without it, the app is running but nothing outside the container can reach it. Not the same thing as VirtualBox port forwarding, it's the same idea one layer deeper. |
| **`.dockerignore`** | Tells `docker build` which files to leave out of the image (e.g. `.git`, `__pycache__`), same idea as `.gitignore`, different tool. |
| **`.gitignore`** | Tells Git which files to never track, so they can't be accidentally committed. |
| **Environment variable** | A configuration value passed into a process at runtime instead of hardcoded into the source, how you hand a container a secret without baking it into the image. |

---

## Before You Begin

You'll be editing files inside your VM all semester. Doing that over `nano` or `vim` through a raw SSH session works, but a real editor with syntax highlighting, a file tree, and a terminal built in is going to save you a lot of frustration. VS Code's Remote - SSH extension lets you open and edit files that live on the VM directly, using an editor that runs on your own computer.

### Step 1: Install VS Code

Download it from [code.visualstudio.com](https://code.visualstudio.com/) for your OS (Windows or Mac) and run the installer with default settings.

### Step 2: Install the Remote - SSH extension

1. Open VS Code
2. Click the Extensions icon in the sidebar (or press `Ctrl+Shift+X` on Windows, `Cmd+Shift+X` on Mac)
3. Search for **Remote - SSH** (published by Microsoft)
4. Click **Install**

### Step 3: Connect to your VM

1. Press `Ctrl+Shift+P` (Windows) or `Cmd+Shift+P` (Mac) to open the Command Palette
2. Type and select **Remote-SSH: Connect to Host**
3. Select **+ Add New SSH Host**
4. Enter your VM's connection string, using the same details from Week 1: `ssh <your-username>@127.0.0.1 -p 2222`
5. When asked which SSH config file to update, pick the default option
6. Open the Command Palette again, select **Remote-SSH: Connect to Host**, and choose the host you just added
7. If prompted for the platform, choose **Linux**
8. Enter your VM's password when prompted

A new VS Code window opens, connected to your VM. The blue status bar in the bottom-left corner will show `SSH: 127.0.0.1` once you're in.

### Step 4: Open your working folder

Once connected: **File → Open Folder**, and navigate to wherever you'll be keeping your repo (e.g. your home directory). From here on, you can browse, edit, and use the built-in terminal (`` Ctrl+` ``) instead of a separate SSH terminal window, though either works fine, use whichever you're more comfortable with.

Create a new Google Doc for Week 3, same as last week. This is where your discussion answers and screenshots go before submission in Canvas.

> **Discussion Q1:** Right now your VM is the only place your code exists. If its disk failed tonight, what would you lose? Keep this question in mind as you work through Part 1, you'll be building the answer to "how do I avoid that" for the rest of this lab.

---

## Part 1: Create Your Personal Repository

Every week from here on, you'll add a new `week-N/` folder to this same repository. It's your project history for the whole semester, so treat the setup as permanent, not disposable.

### Step 1: Install the GitHub CLI

`gh` handles GitHub authentication for you, so you don't have to manage a token by hand. From your SSH session:

```
sudo apt update
sudo apt install gh -y
```

If that fails with a "package not found" error, use GitHub's official install script instead:

```
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
&& sudo mkdir -p -m 755 /etc/apt/keyrings \
&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
&& sudo mkdir -p -m 755 /etc/apt/sources.list.d \
&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
&& sudo apt update \
&& sudo apt install gh -y
```

### Step 2: Authenticate

```
gh auth login
```

Choose:
- `GitHub.com`
- `HTTPS`
- `Y` to authenticate Git with your GitHub credentials
- `Login with a web browser`

`gh` will show you a one-time code and a URL. Your VM has no browser, so open that URL on your **own computer**, paste in the code, and approve it there. The terminal session will confirm once it's linked.

Verify it worked:

```
gh auth status
```

**Take a screenshot of `gh auth status` confirming you're authenticated, and add it to your Google Doc.**

### Step 3: Create the repository

```
gh repo create inet4031-<your-username> --clone --public
cd inet4031-<your-username>
```

Replace `<your-username>` with your actual GitHub username. `--clone` creates it on GitHub and clones it locally in the same step, so you land inside a working local repo.

> **Discussion Q2:** You just created a *public* repo. What's the tradeoff between a private repo and a public one? Is there a middle ground?

---

## Part 2: Pull In This Week's Starter Files

Your instructor's starter content lives in a separate reference repo, not something you clone directly into your own project. Pull just the files you need into your repo, the same way the old team-based version of this course did it.

```
git clone https://github.com/INET4031-Labs/inet4031-week3.git temp-week3
rm -rf temp-week3/.git
mkdir -p week-3
mv temp-week3/app week-3/
rm -rf temp-week3
```

> **Why remove `temp-week3/.git` first?** If you skip that step, you end up with a second, independent Git repository nested inside your own. Git tracks your outer repo but ignores everything inside `temp-week3`, so none of those files would actually show up when you check `git status`.

Confirm what landed:

```
ls week-3/app/
```

You should see at minimum `app.py` and `requirements.txt`. Open `app.py` and skim it. You don't need to understand every line, but find where it reads its port, and check whether it reads any values from environment variables (look for `os.environ.get(...)`). You'll need both in a few minutes.

### Stage and commit the starter files

```
git status
git add week-3/app
git commit -m "feat: add week 3 starter application files"
git push origin master
```

Notice this staged `week-3/app` specifically, not everything in the working directory with `git add .`. That habit matters more once there are files nearby you don't want committed, which is exactly what Part 6 is about.

> **Discussion Q3:** `git status` showed you what changed before you staged anything. What's the actual difference between a file that's "modified but not staged" and one that's "staged"? What would `git add .` have picked up here that targeted `git add week-3/app` didn't risk?

---

## Part 3: Open Port 8080 for the Application

Right now your VM works the same way it did last week: reachable for SSH, and nothing else. Later in this lab, your container will publish the app on port 8080 inside the VM. Just like SSH needed its own port forwarding rule, the app needs one too, or the container can be running perfectly and your computer's browser still won't be able to reach it.

1. **Shut down the VM** (send the shutdown signal, not power off).
2. In VirtualBox Manager, select your VM, then **Settings → Network → Adapter 1**. This should already be attached to **NAT** from Week 1.
3. Click **Port Forwarding**.
4. Add a second rule, alongside the SSH rule you already have from last week:

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
| ---- | -------- | ------- | --------- | -------- | ---------- |
| App  | TCP      | (blank) | 8080      | (blank)  | 8080       |

5. Boot the VM back up.

**Take a screenshot showing both port forwarding rules, SSH and App, configured together, and add it to your Google Doc.**

You won't be able to actually test this rule until Part 7, once your container is running and something is listening on port 8080 inside the VM. A port forwarding rule with nothing behind it just times out, so don't worry yet if nothing loads.

> **Discussion Q4:** A real server usually runs more than one service, and each one needing outside access means another forwarded or open port. Why might a company want to keep the number of open ports on a server as small as possible, and how would they figure out which ones actually need to stay open?

---

## Part 4: Install Docker

Install the official Docker Engine from Docker's own apt repository rather than the older version Ubuntu bundles.

### Step 1: Remove any conflicting packages

```
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg -y; done
```

It's fine if some of these report "not installed," that just means there was nothing to remove.

### Step 2: Add Docker's official repository

```
sudo apt-get update
sudo apt-get install ca-certificates curl -y
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

### Step 3: Install Docker Engine

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

### Step 4: Run Docker without `sudo`

By default, only `root` can run Docker commands. Add yourself to the `docker` group so you don't need `sudo` for every command:

```
sudo usermod -aG docker $USER
newgrp docker
```

`newgrp docker` starts a new shell with the group change applied immediately, so you don't have to log out and back in.

### Step 5: Verify

```
docker run hello-world
```

If you see a message starting with "Hello from Docker!", it's working. Also check the version to confirm you're on the official Docker Engine build, not the older packaged one:

```
docker --version
```

> **Discussion Q5:** You just ran a container without building anything yourself. `hello-world` was pulled straight from Docker Hub. Where did that image actually come from, and what would stop someone from publishing a malicious image under a name close to something popular?

---

## Part 5: Write a Dockerfile and Build Your Image

### Step 1: Create the Dockerfile

Inside `week-3/app/`, create a file named `Dockerfile` (no extension):

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

Walk through what each line is doing before moving on:

- `FROM` sets your starting point, a minimal Python 3.12 environment, so you're not configuring a blank Linux box from nothing.
- `WORKDIR` sets the working directory inside the image for every instruction after it.
- Copying `requirements.txt` and running `pip install` before copying the rest of the app is intentional, not arbitrary ordering. Docker caches each layer, so if your dependencies haven't changed, a rebuild after editing `app.py` skips reinstalling them entirely.
- `EXPOSE` documents which port the app listens on inside the container. It's informational and doesn't publish anything by itself; that happens at `docker run`.
- `CMD` is what actually runs when the container starts.

> **Discussion Q6:** What would happen if you swapped the order and copied everything first, then ran `pip install`? Why does Docker's layer caching make that a worse default, especially once you're rebuilding several times an hour?

### Step 2: Add a `.dockerignore`

Also inside `week-3/app/`:

```
__pycache__
*.pyc
.git
.env
```

This keeps Python cache files, your Git metadata, and, critically, your `.env` file out of the image entirely. An image can end up in a registry or on someone else's machine; anything baked into it should be treated as effectively public.

### Step 3: Build the image

```
cd .. (Until you're back in your repository root folder)
cd week-3/app
docker build -t incident-tracker:1.0 .
```

`-t` tags the image with a name and version instead of leaving it identified only by a hash. Confirm it exists:

```
docker images
```

**Take a screenshot of `docker images` showing `incident-tracker:1.0`, and add it to your Google Doc.**

---

## Part 6: Secrets, Order Matters

Before you create anything that holds a real secret, the `.gitignore` rule that protects it needs to already exist. Doing this in the wrong order is one of the most common ways a secret ends up committed by accident.

### Step 1: Add `.gitignore` first

From your repo root (`inet4031-<your-username>/`):

```
echo "week-3/app/.env" >> .gitignore
git add .gitignore
git commit -m "chore: ignore .env before it exists"
git push origin master
```

### Step 2: Now create the example and real files

```
cd week-3/app
echo "FLASK_SECRET_KEY=replace-me" > .env.example
cp .env.example .env
```

Notice `.env.example` has a placeholder, not a real-looking default like `changeme`. A placeholder is obviously not a working value, nobody could mistake it for a credential you forgot to change. Generate an actual secret for your local `.env`:

```
python3 -c "import secrets; print(secrets.token_hex(16))"
```

Copy that output into `.env`, replacing `replace-me`.

### Step 3: Verify the rule actually works before trusting it

```
cd ../..
git check-ignore -v week-3/app/.env
```

You should see a line pointing at the `.gitignore` rule you just added. If nothing prints, the rule isn't matching, stop and fix it before going further, since an untested `.gitignore` rule is just a guess.

**Take a screenshot of `git check-ignore -v week-3/app/.env` confirming the ignore rule works, and add it to your Google Doc.**

> **Discussion Q7:** Why does `.env.example` get committed while `.env` never does? If a classmate cloned your repo right now, what would they have to do before the app would even run for them?

---

## Part 7: Run the Container

```
cd week-3/app
docker run -d -p 8080:5000 --env-file .env --name incident-tracker incident-tracker:1.0
```

- `-d` runs it in the background instead of tying up your terminal
- `-p 8080:5000` maps port 8080 on the VM to port 5000 inside the container, where Flask is listening
- `--env-file .env` passes your environment variables into the running container without them ever being part of the image itself
- `--name` gives the container a name you can refer to instead of a random ID

Check it's actually running:

```
docker ps
```

You should see `incident-tracker` with a status of `Up`.

**Take a screenshot of `docker ps` showing the container running, and add it to your Google Doc.**

From inside the VM:

```
curl http://localhost:8080
```

Then, from your **own computer's browser**, go to `http://localhost:8080`. This should now reach the container, routed through the port forwarding rule you set up in Part 3. Try creating a ticket through the app if the UI supports it, and confirm it shows up.

**Take a screenshot of the app loaded in your browser at `http://localhost:8080`, and add it to your Google Doc.**

> **⚠️ If the browser can't reach it but `curl` inside the VM works:** the container itself is fine. The problem is somewhere in the path between your computer and the VM, most likely the port forwarding rule from Part 3. Double check the host and guest ports both say 8080 and that Adapter 1 is still attached to NAT.
> **⚠️ Sometimes if your computer already occupies the 8080 port, VSCode may auto forward it to another port instead. Double check what is being port-forwarded for your containerized application by clicking the "Ports" tab directly above your terminal window in VSCode. You may see something like "http://localhost:8081" which may be where your application lives in instead. This will still count as credit to the screenshot, as long as the application loads on your browser.

### Basic container lifecycle

A few commands you'll use constantly from here on:

```
docker logs incident-tracker        # see what the app has printed
docker exec -it incident-tracker bash   # get a shell inside the running container
docker stop incident-tracker        # stop it
docker start incident-tracker       # start it again (same container, same state)
docker rm incident-tracker          # delete the container entirely
```

Stop and remove the container, then start a fresh one, to see what survives:

```
docker stop incident-tracker
docker rm incident-tracker
docker run -d -p 8080:5000 --env-file .env --name incident-tracker incident-tracker:1.0
```

Check the app again, any ticket you created before is gone.

> **Discussion Q8:** Your data didn't survive `docker rm`. Is that a bug? What would have to be different about this setup for data to persist across a container being removed and recreated? (You don't need to fix this yet, just explain what's missing.)

### A quick note on disk space

Your VM has a 40 GB disk, and Docker images and unused containers accumulate fast. Get in the habit now:

```
docker system df
```

This shows how much space images, containers, and volumes are actually using. If you rebuild an image several times while testing, old dangling images pile up. `docker image prune` clears out the ones nothing is using anymore. You'll want this habit well before Week 9.

---

## Part 8: Branch, Commit, and Open a Pull Request

Everything so far in Parts 5 and 6, the Dockerfile, `.dockerignore`, and `.env.example`, has been sitting in your working directory uncommitted. Instead of committing straight to `master`, practice the branch workflow you'll use for the rest of the semester.

### Step 1: Create a feature branch

```
cd ../..
git checkout -b add-dockerfile
```

### Step 2: Stage only what belongs in version control

```
git status
git add week-3/app/Dockerfile week-3/app/.dockerignore week-3/app/.env.example
git commit -m "feat: containerize the incident tracker app"
```

Run `git status` again before you push, just to confirm `.env` genuinely isn't sitting in the staged changes.

### Step 3: Push the branch and open a PR

```
git push origin add-dockerfile
gh pr create --fill
```

`--fill` uses your commit message as the PR title and description automatically. Follow the URL `gh` prints to view it on GitHub.

### Step 4: Review your own PR, then merge it

Even working solo, open the PR in your browser and look at the diff the way a reviewer would. This is often where you catch a stray `print()` statement or a file you didn't mean to include. Once it looks right:

```
gh pr merge --merge --delete-branch
```

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

This merges the PR, deletes the remote branch, and you can clean up locally:

```
git checkout master
git pull origin master
git branch -d add-dockerfile
```

**Take a screenshot of `git log --oneline` showing your commit history including the merged PR, and add it to your Google Doc.**

> **Discussion Q9:** What did opening a PR make you look at that you wouldn't have looked at if you'd just run `git push origin master` directly? Is that habit worth keeping once these projects get bigger?

---

## Part 9: Document What You Built

Create `week-3/README.md`:

```markdown
# Week 3, Containerizing the Incident Tracker

## What this does
Packages the Flask incident tracking app into a Docker image and runs it as a container, reachable on port 8080.

## Requirements
- Docker
- A `.env` file in `app/` (copy `app/.env.example` and fill in `FLASK_SECRET_KEY`)

## Build and run
\`\`\`
cd app
docker build -t incident-tracker:1.0 .
docker run -d -p 8080:5000 --env-file .env --name incident-tracker incident-tracker:1.0
\`\`\`

## Verify
\`\`\`
curl http://localhost:8080
\`\`\`
Or visit http://localhost:8080 in a browser.

## Known limitation
Data does not persist across `docker rm`, no volume is configured yet.
```

Commit and push it:

```
git add week-3/README.md
git commit -m "docs: add week 3 README"
git push origin master
```

---

## Deliverables

Screenshots showing:

1. `gh auth status` confirming authentication
2. Both port forwarding rules (SSH and App) configured in VirtualBox
3. `git log --oneline` showing your commit history including the merged PR
4. Your merged pull request on GitHub
5. `docker images` showing `incident-tracker:1.0`
6. `docker ps` showing the container running
7. The app loading in your browser at `http://localhost:8080`
8. `git check-ignore -v week-3/app/.env` confirming the ignore rule works

Files that should exist in your repo:

- `week-3/app/Dockerfile`
- `week-3/app/.dockerignore`
- `week-3/app/.env.example`
- `week-3/README.md`
- `.gitignore` (repo root, containing the `.env` rule)

Files that should **not** exist in your repo:

- `week-3/app/.env`

Plus answers to all discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

The container you built this week runs on its own and forgets everything the moment it's removed. Next week introduces a second service, the database this app actually needs, and the coordination problem that comes with running more than one container together. That's where Docker Compose comes in, and where the volume question from Discussion Q8 gets answered for real.
