# Week 1: Get ready

This week is about one thing: being **ready to start**. You'll set up your laptop, and learn the handful of tools every engineer uses every day: **Git**, **Docker**, the **Linux terminal** and **bash scripts**. Take your time over it: everything after this builds on it.

Next week you'll join the team and pick up your **first real task**.

## How each step works

1. **First, a few lines on what it is, and why it matters.** Read these properly: they're the part you'll still remember in a year.
2. **Then you do it**, on your own laptop.
3. **📖 Go deeper:** a link to the tool's official documentation, for when you're curious or need more. It's optional: you don't need it to finish the week.

## Your week

**Time:** about 10 hours. A good pace is about 2 hours a day:

| Day | Steps |
|---|---|
| 1 | 1–4: VS Code, GitHub, Git, your repo |
| 2 | 5–6: saving and sharing your work |
| 3 | 7: branches and pull requests |
| 4 | 8–9: Docker, and Linux |
| 5 | 10: bash scripts |

**Stuck?** Copy the exact error message into a search engine or an AI assistant. That's what engineers do first, every day.

**Try things.** Change a command, see what happens, break it and fix it. You can't damage anything: the containers are thrown away, and Git keeps every version of your work.

## By the end of this week you'll have

- [ ] VS Code on your laptop
- [ ] a GitHub account
- [ ] Git on your laptop, signed in to GitHub
- [ ] your repo on your laptop, with your first commits
- [ ] your first pull request, merged
- [ ] Docker on your laptop, and your first containers
- [ ] the basic Linux commands, inside an Ubuntu container
- [ ] your first bash scripts, in your repo

---

## 1. VS Code

> **In its own words:** *"Visual Studio Code is a code editor for any language."* ([VS Code docs](https://code.visualstudio.com/docs/getstarted/what-is-vscode))

**In plain words:** it's the app where you'll write code, and type commands. It's free, and made by Microsoft. It has a **terminal** built in, so you can edit a file and run it in the same window.

**Install it:** [code.visualstudio.com](https://code.visualstudio.com/). The default options are fine.

**Try it:** open VS Code, then open the terminal: **Terminal → New Terminal**. A panel opens at the bottom, with a blinking cursor.

This is the **terminal**. You type a command, press **Enter**, and the computer answers. Everything in this guide that's in a grey box is a command to type here.

Why type commands, when you could click? Commands are **fast**, they're **exact**, and you can **save them and run them again**, or let a machine run them for you. Servers don't have a mouse. Most of an engineer's tools work this way.

📖 **Go deeper:** [Getting started with VS Code](https://code.visualstudio.com/docs/getstarted/getting-started), and [the terminal in VS Code](https://code.visualstudio.com/docs/terminal/basics).

---

## 2. A GitHub account

> **In its own words:** *"GitHub is a platform that supports your entire software development process, from planning work to deploying and operating software."* ([GitHub Docs](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git))

**In plain words:** GitHub keeps your code online, so a team can work on it together: see each other's changes, discuss them, and agree on what goes in. Many companies use GitHub, or a similar platform such as GitLab or Bitbucket. Anyone you share your GitHub link with can see what you've built.

**You're reading this guide on GitHub right now**, in a repo we made for you. To work in it, you need your own GitHub account.

**Sign up:** [github.com/signup](https://github.com/signup), with your **personal email**. (Already have an account? You can use it.)

- **Choose your username with care:** employers will see it. Your name works well, for example `demo-grad`.
- GitHub emails you a code to check it's you.
- It may ask you to set up **two-factor authentication**: a code from an app on your phone each time you sign in. Follow its steps; it keeps your account safe.

**Then email your GitHub username to [admin.gradsfoundry@gmail.com](mailto:admin.gradsfoundry@gmail.com).** We'll give you access to your repo, and GitHub will email you an invitation (step 4). Carry on with step 3 while you wait.

📖 **Go deeper:** [Getting started with GitHub](https://docs.github.com/en/get-started/start-your-journey).

---

## 3. Git

> **In its own words:** *"Git is a version control system that tracks changes to files."* ([GitHub Docs](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git)) And *"Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later."* ([Pro Git](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control))

**In plain words:** Git keeps the **history** of your code. Every time you save a snapshot, Git remembers what changed, who changed it, when, and (from your message) why. So you can:
- see how your code got to where it is,
- go back to any earlier version, if something breaks,
- work on the same code as other people, without overwriting each other.

**Git and GitHub are different things.** Git is a program that runs on your laptop, and keeps the history. GitHub *"builds on Git by hosting your Git projects, called repositories, in the cloud"*, so your team can share them. You'll use both, all the time.

**Install it:** [git-scm.com/downloads](https://git-scm.com/downloads). The default options are fine.

**Check it:** close VS Code, open it again, and in the terminal type:
```
git --version
```
```
git version 2.47.1.windows.1
```
Any version number means it works.

**Tell Git who you are.** Use the **same email** as your GitHub account:
```
git config --global user.name "Demo Grad"
git config --global user.email "your.email@gmail.com"
```
You do this once per laptop. Git writes your name and email into every snapshot you save, so everyone can see who made each change.

📖 **Go deeper:** [*Pro Git*](https://git-scm.com/book/en/v2), Git's official book, free online. Chapter 1 explains what Git is and why it works the way it does.

---

## 4. Your repo

> **In its own words:** a repository is *"a place where you can store your code, your files, and each file's revision history."* ([GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories))

**In plain words:** a **repo** is a project folder, with its whole history. At work, each project or service usually has its own repo. There are two copies: the one on GitHub, which the whole team shares, and a **clone** on your laptop, where you actually work. You make changes on your laptop, then send them to GitHub; you'll see how in steps 5 and 6.

Yours has been made for you:

**https://github.com/gradsfoundry/demo**

It's **public**: anyone with the link can read it, which is how you'll show your work to others. But **only you can change it**. That's why you need the invitation below.

### Accept the invitation

GitHub has emailed you: *"invited you to collaborate on gradsfoundry/demo"*. Click **View invitation → Accept**. (Or open https://github.com/gradsfoundry/demo/invitations while signed in to GitHub.)

### Sign in to GitHub from the terminal

Your laptop needs to prove to GitHub that it's you, before Git can save your work there. **GitHub CLI** (`gh`) is GitHub's own tool for the terminal, and it handles that sign-in.

**Install it:** [cli.github.com](https://cli.github.com/). The default options are fine. Then close VS Code completely and open it again.

**Sign in:**
```
gh auth login
```
It asks a few questions. Use the arrow keys and **Enter**:
1. **Where do you use GitHub?** → `GitHub.com`
2. **Preferred protocol?** → `HTTPS`
3. **Authenticate Git with your GitHub credentials?** → `Yes`
4. **How would you like to authenticate?** → `Login with a web browser`

It shows a one-time code, like `ABCD-1234`. Press **Enter**: your browser opens. Type the code, click **Continue**, then **Authorize**.

**Check it:**
```
gh auth status
```
```
✓ Logged in to github.com account demo-grad
```
(It shows your own username.) That's it: from now on, `git push` and `git pull` work without asking for a password.

### Get it onto your laptop

In the VS Code terminal:
```
cd ~
git clone https://github.com/gradsfoundry/demo.git
cd demo
code .
```
- `git clone` downloads the repo onto your laptop, with its whole history.
- `cd` moves into a folder.
- `code .` opens this folder in VS Code.

A new VS Code window opens with your repo: you'll see `README.md` and the `weeks` folder, with this guide inside. Open a terminal there too (**Terminal → New Terminal**) and keep working in this window.

📖 **Go deeper:** [About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories), and the [GitHub CLI manual](https://cli.github.com/manual/).

---

## 5. Save a change: status, diff, add, commit

> **In its own words:** *"A commit, or "revision", is an individual change to a file (or set of files)."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**In plain words:** a **commit** is a snapshot of your work, saved in the history with a short message. Saving a file in VS Code only changes the file; it doesn't go into the history until you commit it. That's on purpose: you decide **which** changes go into each snapshot, and you describe them, so the history makes sense to the next person who reads it (often you, months later).

This is what you'll do many times a day: **change → add → commit**. Two commands help you along the way: `git status` (what has changed?) and `git diff` (exactly which lines?).

**Make a new file.** In VS Code, create a file called `notes.md` in your repo (right-click in the panel on the left → **New File**). Type this, and save (**Ctrl+S**):
```
# My notes for week 1
```
`.md` files are **Markdown**: *"an easy-to-read, easy-to-write language for formatting plain text"* ([GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github)). A line starting with `#` is a heading. Your repo's `README.md` is written in Markdown too.

**See what changed:**
```
git status
```
```
Untracked files:
        notes.md
```
**Untracked** means "Git sees this file, but it isn't in the history yet".

**Save a snapshot:**
```
git add notes.md
git commit -m "Start my week 1 notes"
```
- `git add` picks which changes go into the snapshot.
- `git commit` saves the snapshot, with a short message saying **what** you changed.

**Change it, and see exactly what changed.** Add a new line at the end of `notes.md`, and save:
```
- Git saves snapshots of my work.
```
(A line starting with `- ` is a list item. In Markdown, lines next to each other are joined into one, so start each note with `- ` to keep it on its own line.)

Then:
```
git status
git diff
```
`git status` now says `modified: notes.md`. `git diff` shows exactly which lines changed: `+` for added, `-` for removed. (Press **q** to close it if it fills the screen.)
```
git add notes.md
git commit -m "Add what I learned about Git"
```

**See your history:**
```
git log --oneline
```
```
4f2a91c (HEAD -> main) Add what I learned about Git
9b1c3e0 Start my week 1 notes
a03b7de Welcome
```
Newest first. Each line is a commit. The oldest one is ours: it's how your repo was made.

(If Git ever prints a warning about **LF** or **CRLF**, ignore it. It's about how Windows ends lines of text.)

**A good commit message** says what the change does, in a few words: "Add about me", "Fix the order total". Not "update", "changes" or "stuff". Your team reads these messages to understand the history.

📖 **Go deeper:** [*Pro Git*: recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository), and [writing Markdown on GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

---

## 6. Send it to GitHub: push

> **In GitHub's words:** *"To push means to send your committed changes to a remote repository on GitHub.com."* and *"Pull refers to when you are fetching in changes and merging them."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**In plain words:** your commits are only on your laptop so far. If your laptop broke today, they'd be gone, and nobody else can see them. **Pushing** sends your commits to GitHub; **pulling** brings other people's commits down to you. That's how a team stays in step: everyone pushes their work to the shared copy on GitHub, and pulls everyone else's.

Send yours to GitHub:
```
git push
```
You signed in with `gh auth login` in step 4, so it just works. (If it ever asks for a password, run `gh auth login` again.)

Open https://github.com/gradsfoundry/demo and refresh. `notes.md` is there, and your commits are in the history (click **commits**).

Do one more round on your own: add a few notes about your day to `notes.md`, each on its own line starting with `- `, then **add → commit → push**. Check it appears on GitHub.

### Get changes from GitHub: fetch and pull

The code on GitHub can change without you: a teammate pushes, or someone edits on the website. Try it. On github.com, open `notes.md` in your repo, click the ✏️ (**Edit**), add a line `- Edited on GitHub.`, and click **Commit changes**.

Your laptop doesn't know yet. Ask GitHub what's new:
```
git fetch
git status
```
```
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
```
`git fetch` downloads what's new on GitHub, **without changing your files**. Now Git knows two versions:
- `main`: your branch, as it is on your laptop
- `origin/main`: the same branch, as it is on GitHub (`origin` is *"the default name Git gives to the server you cloned from"*, here your repo on GitHub)

**See what's coming, before you take it:**
```
git diff main origin/main
```
```
+- Edited on GitHub.
```
The `+` means "this line will be added". (Press **q** to close it if it fills the screen.)

**Now take the change:**
```
git pull
```
```
Fast-forward
 notes.md | 1 +
```
Look at `notes.md` in VS Code: the new line is there. `git pull` is **fetch, then bring the changes into your files**.

Most days you'll just run `git pull`, especially before you start new work.

📖 **Go deeper:** [*Pro Git*: working with remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes).

---

## 7. Branch, pull request, merge

**What it is, and why:** on a team, many people change the same code every day. If everyone changed the main version directly, one person's half-finished work would break it for everyone else, and mistakes would go in without anyone noticing. So nobody changes it directly. You make your change on a **branch**, ask for it to be checked with a **pull request**, and only then **merge** it in. Every change gets a second pair of eyes (and, later in your journey, automatic tests) before it reaches everyone.

In GitHub's words ([glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary), [about pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)):
- **`main`**: *"The default development branch."*
- **Branch**: *"A branch is a parallel version of a repository."* Your own copy to work on, without touching `main`.
- **Pull request** (PR): *"Pull requests are proposals to merge code changes into a project."* It says: "here's my change, please look at it and add it to `main`".
- **Merge**: *"Merging takes the changes from one branch … and applies them into another."*

### Make a branch and a change

```
git checkout -b add-about-me
```
`git checkout -b` makes a new branch and moves you onto it.

Create a file `about-me.md` with a few lines about you: where you studied, what you'd like to build. Save it. Then:
```
git add about-me.md
git commit -m "Add about me"
git push -u origin add-about-me
```
`-u origin add-about-me` sends the new branch to GitHub. You only need it the first time you push a branch.

### Open the pull request

1. Open your repo on github.com. A yellow bar says **add-about-me had recent pushes**. Click **Compare & pull request**.
2. Write a short description: what you changed, and why.
3. Click **Create pull request**.
4. Open the **Files changed** tab. This is what a reviewer sees: every line you added.

### Merge it

1. Click **Merge pull request**, then **Confirm merge**.
2. Click **Delete branch**. Its work is in `main` now.

### Bring your laptop up to date

```
git checkout main
git pull
git log --oneline
```
Your "Add about me" commit is now on `main`, on GitHub and on your laptop.

That's the whole loop that engineers use every day: **branch → change → commit → push → pull request → merge → pull**.

Today you opened and merged your own pull request, so nobody else looked at it. At work, a teammate **reviews** it first: reads the changes, asks questions, suggests fixes. You'll do that with your team from week 5.

📖 **Go deeper:** [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), and [*Pro Git*: branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell).

---

## 8. Docker

### What Docker is, and why teams use it

An app needs more than its own code to run: the right version of the language, the right libraries, the right settings. On your laptop they're one way, on a teammate's another, on the server another again. That's why "it works on my machine" is such a common problem.

**Docker** solves this. It packs an app together with everything it needs into an **image**, and runs it as a **container**. The same image runs the same way on your laptop, a teammate's, a test server or the cloud. Teams use Docker to build, share and run their services.

### Why we're using it this week

This week we want to learn the **Linux terminal** and **bash scripts**. Docker can give us a small Linux machine, an **Ubuntu container**, in a few seconds, without changing anything in Windows. When we're done, we throw it away.

You'll use Docker for its main job, packaging your own service, in week 3.

### Docker Desktop

> **In its own words:** *"Docker Desktop is a one-click-install application for your Mac, Linux, or Windows environment that lets you build, share, and run containerized applications and microservices."* ([Docker Docs](https://docs.docker.com/desktop/))

**In plain words:** it's the Docker app for Windows. It does two things:
- it runs the **Docker engine** in the background: the part that actually downloads images and runs containers;
- it gives you a **window** where you can see your containers and images, and stop or delete them with a click.

You'll mostly use Docker with `docker` commands in the terminal. Those commands talk to the engine inside Docker Desktop, so **Docker Desktop must be running** whenever you use them.

**Install it:** [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/). You don't need a Docker account: if it asks you to sign in, you can skip it.

**Check it:** open Docker Desktop and wait until the bottom of the window shows **Engine running** (green).

<details><summary>Docker won't start?</summary>

- **"Virtualization support not detected"**: virtualisation is switched off in your laptop's settings (the BIOS). Search the web for your laptop model plus "enable virtualization"; it's a 2-minute fix.
- **"WSL needs updating"**: open a terminal as administrator (Start → type `terminal` → right-click → **Run as administrator**), run `wsl --update`, then open Docker Desktop again.
- **Everything gets slow**: Docker needs memory. Close other programs, especially browser tabs.
</details>

### A quick tour of Docker Desktop

The names can change a little between versions, but you'll always find these:

| Where | What it shows |
|---|---|
| **Containers** (left menu) | Every container on your laptop, and whether it's **Running** or **Exited**. Click one to see its **Logs**: everything it printed. 🗑 deletes it. |
| **Images** (left menu) | Every image you've downloaded. |
| Bottom of the window | Whether the engine is running. |

Keep Docker Desktop open next to VS Code this week. Every time you run a `docker` command, look at what changes in the window.

### Your first container

In the VS Code terminal:
```
docker run hello-world
```
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```
Docker downloaded a small **image**, started a **container** from it, the container printed this message, and then it stopped.

Two words to remember:
In Docker's words ([What is a container?](https://docs.docker.com/learn/content/what-is-a-container/)):
- **Image**: *"An image is a package of everything a container needs to start: the operating system files, the language runtime, the app's dependencies and code, and settings such as which command to run."*
- **Container**: *"A container is an ordinary process on your computer, such as a Node.js server, that runs in isolation."*

In plain words: an image is like an app you download; a container is that app, opened and running. You can start many containers from one image, and throw them away when you're done.

```
docker ps -a
```
`docker ps -a` lists your containers, including stopped ones.

**Now look in Docker Desktop → Containers.** The same hello-world container is there, **Exited**, with a name Docker made up. The terminal and the window are two ways to look at the same thing. Click it and open **Logs**: it's the message it printed. Then delete it with 🗑.

📖 **Go deeper:** [What is a container?](https://docs.docker.com/learn/content/what-is-a-container/), from Docker's own guide (it covers images too), and the [Docker Desktop docs](https://docs.docker.com/desktop/).

---

## 9. Linux, inside an Ubuntu container

> **In Ubuntu's words:** *"The Linux command line is a text interface to your computer."* ([Ubuntu tutorial](https://ubuntu.com/tutorials/command-line-for-beginners))

**In plain words:** Linux is an operating system, like Windows. It runs a large share of the world's servers and the cloud, and the containers you'll use on this journey run Linux. When something goes wrong on a server, there's no desktop to click around in: an engineer opens a terminal there and types commands to look around, read the logs, and fix it.

You don't need hundreds of commands. A dozen cover most days, and that's all this step teaches.

### Start Ubuntu

**Ubuntu** is a Linux distribution: a complete Linux system, ready to use. In its own words: *"The open source software platform that runs everywhere from the smartphone, the tablet and the PC to the server and the cloud."* ([ubuntu.com](https://ubuntu.com/about))

In the VS Code terminal, inside your repo folder:
```
docker run -it --rm -v "${PWD}:/work" -w /work ubuntu
```
```
root@3f2a1b9c4d5e:/work#
```
The prompt has changed: you're in **Linux** now. Your repo folder is shared into the container as `/work`, so any file you make here also appears in VS Code, and the other way round. (`-it` gives you a terminal inside it; `--rm` throws the container away when you leave.)

### Find your way around

```bash
pwd
ls
```
- `pwd` (**p**rint **w**orking **d**irectory): where am I? Here, `/work`.
- `ls` (**l**i**s**t): what's in this folder?

```bash
mkdir practice
cd practice
cd ..
```
- `mkdir` (**m**a**k**e **dir**ectory) makes a folder. *Directory* is Linux's word for a folder.
- `cd` (**c**hange **d**irectory) moves into a folder. `cd ..` goes back up one level.

Run `pwd` after each `cd` to see where you are. Getting lost is normal at first; `pwd` always tells you.

### Work with files

```bash
cd practice
echo "learn Linux" > todo.txt
cat todo.txt
```
- `echo "text" > file` writes text into a file. (`>` **replaces** what's there; `>>` adds to the end.)
- `cat file` shows what's in a file.

Look in VS Code: `practice/todo.txt` is there.

```bash
cp todo.txt backup.txt
mv backup.txt old-todo.txt
rm old-todo.txt
```
- `cp` copies a file.
- `mv` moves a file, or renames it (to Linux, they're the same thing).
- `rm` deletes a file. **There's no recycle bin**: deleted is gone.

### Search a log: grep, the pipe, tail

Every service writes a **log**: a file where it notes what it's doing, one line at a time. When something goes wrong, the log is the first place an engineer looks. Real logs have thousands of lines, so you need to find the right ones quickly.

In VS Code, create `practice/app.log` and paste in these lines, the kind a real orders service writes:
```
INFO server started
INFO order 1001 placed
ERROR payment failed for order 1001
INFO order 1002 placed
ERROR database timeout
INFO order 1003 placed
```

**`grep` shows only the lines that contain a word.** In its own words: *"grep prints lines that contain a match for one or more patterns."* ([GNU grep](https://www.gnu.org/software/grep/manual/grep.html))
```bash
grep ERROR app.log
```
```
ERROR payment failed for order 1001
ERROR database timeout
```
Two lines, out of six. In a log of 10,000 lines, that's the difference between minutes and seconds.

**The pipe `|` sends one command's output into the next.** `wc -l` counts lines, so together they answer "how many errors?":
```bash
grep ERROR app.log | wc -l
```
```
2
```
Small commands, joined with `|`, to answer a real question: that's how engineers use the terminal.

**`tail -f` watches a log as it grows.** New lines go at the bottom of a log, so `tail` shows the end of a file:
```bash
tail -f app.log
```
Now add a line `ERROR card declined` to `app.log` in VS Code, and save. It appears in the terminal straight away. Press **Ctrl+C** to stop watching. When a service misbehaves, this is often the first command an engineer runs.

### Three habits that save time

- Press **Tab** while typing a file or folder name, and Linux finishes it for you.
- Press **↑** to bring back your last command.
- Add `--help` to any command, and it explains itself: `grep --help`.

### Leave the container

```bash
exit
```
You're back on Windows. In Docker Desktop → **Containers**, your Ubuntu container has gone (that's `--rm`), but your `practice` folder is still in VS Code, because it was in your shared repo folder. **Anything outside `/work` is gone with the container.** That's how containers are meant to work: throw them away, and keep your files.

📖 **Go deeper:** [The Linux command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners), Ubuntu's official tutorial. It covers these commands and many more.

---

## 10. Bash scripts

> **In its own words:** *"Bash is the shell, or command language interpreter, for the GNU operating system."* and *"A shell script is a text file containing shell commands."* ([Bash manual](https://www.gnu.org/software/bash/manual/bash.html))

**In plain words:** **bash** is the program that reads the commands you type in the Linux terminal, and runs them. (That kind of program is called a **shell**.) A **bash script** is a list of those commands, saved in a file. Instead of typing the same commands again and again, you run the script, and it:
- does it **the same way every time**,
- can be **shared** with your team, in Git,
- can be run **by machines**. Servers and build systems run scripts all day: to set things up, test them, and ship them.

### Your first script

In VS Code, create a folder `scripts` in your repo, and in it a file **`hello.sh`**:
```bash
#!/usr/bin/env bash
# My first script: says hello.

echo "Hello from my first script!"
```
> ⚠️ **Before you save, look at the bottom-right corner of VS Code.** If it says **CRLF**, click it and choose **LF**. Windows ends lines differently from Linux, and bash can't read Windows line endings. If you forget, bash says `$'\r': command not found`. Switching to LF fixes it.

- The first line, `#!/usr/bin/env bash`, says "run me with bash".
- Lines starting with `#` are **comments**: notes for people. Bash skips them.

Start an Ubuntu container again (same command as in step 9) and run it:
```bash
bash scripts/hello.sh
```
```
Hello from my first script!
```

### Give it input: `$1`

Scripts are most useful when you can tell them what to work on. Create **`scripts/greet.sh`**:
```bash
#!/usr/bin/env bash
# Greets whoever you name: bash scripts/greet.sh Demo

name="$1"

if [ -z "$name" ]; then
  echo "Usage: bash scripts/greet.sh NAME"
  exit 1
fi

echo "Hello, $name!"
```
```bash
bash scripts/greet.sh Demo
bash scripts/greet.sh
```
- `$1` is the first word you type after the script's name. `name="$1"` keeps it in a **variable** called `name`; `$name` uses it.
- `if [ -z "$name" ]` means "if `name` is empty". Then the script explains how to use it, and stops.

### Did it work? Exit codes

Every command finishes with a number, its **exit code**: **0 means it worked**, anything else means it didn't. `exit 1` in your script is how it says "that didn't work". `echo $?` shows the last command's exit code:
```bash
bash scripts/greet.sh Demo
echo $?
bash scripts/greet.sh
echo $?
```
`0`, then `1`. You'll rarely look at this yourself, but machines always do: it's how an automated build knows whether each step worked, and whether to carry on.

### A script that does a job

Each time you start something new, you make the same folders and files. Let a script do it. Create **`scripts/new-project.sh`**:
```bash
#!/usr/bin/env bash
# Makes the folders and files for a new project: bash scripts/new-project.sh NAME

name="$1"

if [ -z "$name" ]; then
  echo "Usage: bash scripts/new-project.sh NAME"
  exit 1
fi

mkdir -p "$name/src"
echo "# $name" > "$name/README.md"
echo "Created $name/ with README.md and src/"
```
```bash
bash scripts/new-project.sh weekend-plan
ls weekend-plan
```
(`mkdir -p` makes a folder and the folders inside it, in one go.)

That's `mkdir`, `echo`, `>`, a variable, `if` and an exit code, put together into one tool that saves you time. Most scripts at work are just like this, only longer.

You'll also see scripts run as `./hello.sh` instead of `bash hello.sh`. That only works once the file is allowed to run as a program, with `chmod +x hello.sh`. `bash hello.sh` always works, so we use that.

### Save your scripts to GitHub

Still inside the container, delete the practice folders, then leave:
```bash
rm -r practice weekend-plan
exit
```
(`rm -r` deletes a folder and everything in it.)

Now send your scripts through a branch and a pull request, just like step 7:
```
git checkout -b add-scripts
git add scripts
git commit -m "Add my first bash scripts"
git push -u origin add-scripts
```

On GitHub: **Compare & pull request → Create pull request → Merge pull request → Delete branch**. Then on your laptop:
```
git checkout main
git pull
```

📖 **Go deeper:** the [GNU Bash manual](https://www.gnu.org/software/bash/manual/bash.html), the official reference. It's long: use it to look things up, not to read from start to end.

---

## Your commands this week

| Command | What it does |
|---|---|
| **Git** | |
| `git clone URL` | download a repo to your laptop |
| `git status` | what has changed? |
| `git diff` | exactly which lines changed? |
| `git add FILE` | pick a change for the next commit |
| `git commit -m "message"` | save a snapshot, with a message |
| `git log --oneline` | the history, newest first |
| `git push` | send your commits to GitHub |
| `git fetch`, then `git diff main origin/main` | see what's new on GitHub, before you take it |
| `git pull` | get the latest from GitHub |
| `git checkout -b NAME` | make a new branch, and move onto it |
| `git checkout main` | go back to `main` |
| **Docker** | |
| `docker run hello-world` | check Docker works |
| `docker run -it --rm -v "${PWD}:/work" -w /work ubuntu` | start an Ubuntu container, with this folder shared as `/work` |
| `docker ps -a` | list your containers |
| **Linux** | |
| `pwd`, `ls`, `cd folder`, `cd ..` | where am I, what's here, move around |
| `mkdir folder` | make a folder |
| `echo "text" > file`, `cat file` | write a file, show a file |
| `cp`, `mv`, `rm` | copy, move or rename, delete |
| `grep WORD file` | show only the lines containing WORD |
| `command \| wc -l` | count the lines a command prints |
| `tail -f file` | watch a log as it grows (**Ctrl+C** to stop) |
| `bash script.sh` | run a script |
| `exit` | leave the container |

## Done?

When everything in **By the end of this week** is ticked, your repo has your commits, your notes, `about-me.md`, your three scripts, and two merged pull requests.

**There's nothing to send us.** Your repo is checked automatically every time you push, so as soon as it's all there, week 1 is done.

**Next week you'll join the team and get your first real task.** 🎉
