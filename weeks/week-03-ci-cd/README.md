# Week 3: Every change checked, built and stored automatically

> **From:** Kavya, Team lead
>
> Hi Demo, great work last week: orders and payments are running, and you've followed an order all the way through.
>
> Yesterday, Arun merged a small change to how the order total is worked out. It had a bug. The tests would have caught it in a second, but nobody ran them, and customers were charged the wrong amount for a whole afternoon.
>
> So this week we make sure that can't happen again: **every change gets tested automatically, and nothing reaches `main` unless the tests pass.** Then, once a change is in, the services get built and stored, ready to ship.
>
> Kavya

## Your team

| | |
|---|---|
| **Kavya** | Team lead. Sets your task each week. |
| **Arun** | Your teammate. Works on the same services as you. |
| **You** | Engineer on the Cloud Native Platform team, working on orders and payments. |

## This week's task

By the end of the week:
- your tests run **automatically** on GitHub, on every pull request;
- `main` is **protected**: a change only gets in through a pull request whose tests pass;
- every change that reaches `main` is **built into images** and **stored** in a registry, ready to ship;
- you can explain why secrets never go into Git, and what to do if one does.

## How this week works

Same as before: a small version first, then the real one. Each step starts with 📖 **Official docs**, then **What it is** and **Simply**, then you do it.

**Time:** about 12 hours. A good pace is about 2½ hours a day:

| Day | Part |
|---|---|
| 1 | [Part 1: Your first workflow](1-your-first-workflow.md): CI/CD, GitHub Actions, YAML |
| 2 | [Part 2: Tests on every pull request](2-tests-on-every-pull-request.md): green, red, and fixing it |
| 3 | [Part 3: Protected main](3-protected-main.md), and [Part 4: Secrets don't belong in Git](4-secrets.md) |
| 4 | [Part 5: Build and store the images](5-build-and-store-the-images.md): a registry, tags, signing in |
| 5 | Finish Part 5, and update `ARCHITECTURE.md` |

**Stuck?** Copy the exact error message into a search engine or an AI assistant. That's what engineers do first, every day.

## By the end of this week you'll have

- [ ] a workflow that runs every service's tests on every pull request
- [ ] seen a pull request go ❌ red, found why in the log, and fixed it
- [ ] tried to push straight to `main`, and been stopped
- [ ] seen how a "deleted" secret stays in Git's history
- [ ] images of orders and payments built and stored automatically, for every change to `main`
- [ ] signed in to the registry, and run your own image from it
- [ ] `ARCHITECTURE.md` updated: how a change gets from your laptop to a stored image

---

👉 **Start here: [Part 1: Your first workflow](1-your-first-workflow.md)**
