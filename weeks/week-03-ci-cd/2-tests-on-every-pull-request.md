# Part 2: Tests on every pull request

[Week 3](README.md) › Part 2 of 5

**In this part:** Make GitHub run every service's tests on every pull request. Then watch it catch the bug that got past the team yesterday.

---

## 4. The CI workflow

📖 **Official docs:** [Building and testing Python](https://docs.github.com/en/actions/tutorials/build-and-test-code/python), [using a matrix](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations), and [uv in GitHub Actions](https://docs.astral.sh/uv/guides/integration/github/).

Start a branch:
```
git checkout -b run-tests-in-ci
```

The hello workflow has done its job: it runs on every single push, so remove it.
```
git rm .github/workflows/hello.yml
```

Now create `.github/workflows/ci.yml`:
```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [skeleton, orders, payments]
    defaults:
      run:
        working-directory: services/${{ matrix.service }}
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10.4.0
      - run: uv run pytest
```

What's new:
- **`on:`** runs it on every **pull request**, and on every push to **`main`** (that is, every merge).
- **`matrix:`** runs the **same job once for each service**: three copies, side by side, at the same time. `${{ matrix.service }}` is filled in with `skeleton`, then `orders`, then `payments`.
- **`working-directory:`** runs each command inside that service's folder, like your `cd services/orders` last week.
- **`astral-sh/setup-uv`** installs uv on the machine, the way `pip install uv` did on your laptop.
- **`uv run pytest`**: exactly what you ran last week. CI runs the **same commands** you run on your laptop; it just never forgets to.

Push it, and open a pull request:
```
git add .github
git commit -m "Run every service's tests in CI"
git push -u origin run-tests-in-ci
```
On GitHub: **Compare & pull request → Create pull request**. Wait a minute, and scroll down the pull request:

**You'll see something like:**
```text
✅ CI / test (skeleton) (pull_request)   Successful in 8s
✅ CI / test (orders) (pull_request)     Successful in 9s
✅ CI / test (payments) (pull_request)   Successful in 10s
```
Three green checks: every test of every service passed, on a machine that isn't yours. Click **Details** next to one to see the same `passed` lines you saw on your laptop.

**Merge pull request → Delete branch**. Then on your laptop: `git checkout main` and `git pull`.

---

## 5. Red: the bug from yesterday

Let's replay what happened. Make Arun's change, on a new branch:
```
git checkout -b change-total
```
In `services/orders/main.py`, find this line:
```python
    total = product["price"] * request.quantity
```
and change the `*` (times) to a `+` (plus), the bug that got through:
```python
    total = product["price"] + request.quantity
```
Save. Don't run the tests yourself: that's what Arun forgot to do. Commit, push, and open a pull request:
```
git commit -am "Change how the order total is worked out"
git push -u origin change-total
```
(`commit -am` adds every changed file that Git already knows, and commits, in one go.)

On GitHub: **Compare & pull request → Create pull request**, and wait a minute.

**You'll see something like:**
```text
❌ CI / test (orders) (pull_request)     Failing after 10s
✅ CI / test (skeleton) (pull_request)   Successful in 8s
✅ CI / test (payments) (pull_request)   Successful in 10s
```
**Red.** CI caught it. Now find out **why**, the way engineers do: click **Details** next to the red one, and open the step **Run uv run pytest**.

**You'll see something like:**
```text
>       assert order["total"] == 2 * main.PRODUCTS[1]["price"]
E       assert 252 == (2 * 250)

FAILED test_main.py::test_places_and_finds_an_order - assert 252 == (2 * 250)
========================= 1 failed, 5 passed in 1.31s ==========================
```
Two of a 250-rupee product came to **252**, not **500**. The test says exactly what's wrong, and where.

**Fix it:** change the `+` back to `*`, save, and push to the same branch:
```
git commit -am "Fix the order total: price times quantity"
git push
```
The pull request runs again, by itself: ✅ green.

### But notice something

Before you fixed it, the **Merge pull request** button was still there, and it worked. CI told you the change was broken, but nothing **stopped** you from merging it. That's exactly how yesterday's bug reached customers.

This branch only broke something and then fixed it, so there's nothing worth keeping. Click **Close pull request** (not merge), then **Delete branch**. On your laptop:
```
git checkout main
git branch -D change-total
```

---

✅ **Part 2 done.** Next: make sure a red pull request **can't** be merged: **[Part 3: Protected main](3-protected-main.md)** →
