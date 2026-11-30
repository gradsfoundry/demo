# Part 1: Your first workflow

[Week 3](README.md) › Part 1 of 5

**In this part:** Learn what CI/CD is, and make GitHub run a few commands for you, on its own machine.

---

## 1. CI/CD

📖 **Official docs:** [About continuous integration](https://docs.github.com/en/actions/get-started/continuous-integration), and [about continuous deployment](https://docs.github.com/en/actions/get-started/continuous-deployment).

**What it is:** *"Continuous integration (CI) is a software practice that requires frequently committing code to a shared repository."* And *"Continuous deployment (CD) is the practice of using automation to publish and deploy software updates."* ([GitHub Docs](https://docs.github.com/en/actions/get-started/continuous-integration))

**Simply:** **CI** means every change is tested automatically, as soon as it's pushed, so mistakes are caught in minutes, not by customers. **CD** means that once a change is in, it's built and shipped automatically too. Together, they're the **pipeline** every change goes through. This week you build the first half: test, build, store. You'll ship in week 5.

---

## 2. GitHub Actions, and your first workflow

📖 **Official docs:** [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions).

**What it is:** *"GitHub Actions is a continuous integration and continuous delivery (CI/CD) platform that allows you to automate your build, test, and deployment pipeline."* And *"A workflow is a configurable automated process that will run one or more jobs."* ([GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions))

**Simply:** you write a file saying **when** to run (for example, on every push) and **what** to run (commands). GitHub runs it for you, on a fresh machine of its own, and shows you the result.

Workflows are written in **YAML**: *"a human-friendly data serialization language for all programming languages"* ([yaml.org](https://yaml.org/)). In plain words: settings written as `name: value`, with **indentation** (spaces, never tabs) showing what belongs to what.

### Write it

Start a branch, in your repo:
```
git checkout -b add-hello-workflow
```

Workflows live in a special folder: `.github/workflows/`. In VS Code, create the file `.github/workflows/hello.yml` (VS Code makes the folders for you if you type the whole path):
```yaml
name: Hello

on: push

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello from GitHub Actions!"
      - run: cat /etc/os-release
      - run: pwd
```

| Line | What it means |
|---|---|
| `name: Hello` | the workflow's name, as GitHub shows it |
| `on: push` | **when**: every time anyone pushes |
| `jobs:` | **what**: one or more jobs. This one is called `say-hello` |
| `runs-on: ubuntu-latest` | on a fresh **Ubuntu** machine, provided by GitHub |
| `steps:` | the commands, in order. Each `run:` is a command, just like in your terminal |

### Push it, and watch it run

```
git add .github
git commit -m "Add my first workflow"
git push -u origin add-hello-workflow
```

Open your repo on GitHub, and click the **Actions** tab. Your workflow **Hello** is there, running or done. Click it, then click the job **say-hello**, then open each step.

**You'll see something like:**
```text
Hello from GitHub Actions!
PRETTY_NAME="Ubuntu 26.04.1 LTS"
/home/runner/work/demo/demo
```
Recognise them? `echo`, `cat` and `pwd`, from week 1. GitHub's machine is **Linux**, and your commands ran in **bash** on it. Everything you learned in the Ubuntu container works here too.

---

## 3. Get your code onto the machine

GitHub's machine starts **empty**: your code isn't on it yet. Add a step at the **start** of `steps:` that fetches it, and one at the end that lists what's there:
```yaml
    steps:
      - uses: actions/checkout@v7
      - run: echo "Hello from GitHub Actions!"
      - run: cat /etc/os-release
      - run: pwd
      - run: ls services
```
- `uses:` runs a ready-made **action**, written by someone else, instead of a command. `actions/checkout` is GitHub's own: it does a `git clone` of your repo, onto the machine.
- `@v7` is the version of that action. Always say which one, so your workflow doesn't change by surprise.

Commit and push:
```
git add .github
git commit -m "Get the code in my first workflow"
git push
```
In the **Actions** tab, open the new run. The last step lists `orders`, `payments` and `skeleton`: your code, on GitHub's machine. That's all a CI pipeline needs to start: the code, a machine, and commands.

### Merge it

On GitHub: **Compare & pull request → Create pull request**. On the pull request, scroll down: GitHub shows your workflow's result right there, as a ✅ check. That's where you'll look from now on. Then **Merge pull request → Delete branch**, and on your laptop:
```
git checkout main
git pull
```

---

✅ **Part 1 done.** Next: **[Part 2: Tests on every pull request](2-tests-on-every-pull-request.md)** →
