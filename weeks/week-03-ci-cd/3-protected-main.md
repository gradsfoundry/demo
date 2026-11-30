# Part 3: Protected main

[Week 3](README.md) › Part 3 of 5

**In this part:** See how `main` is protected, so a change can only get in through a pull request whose tests pass.

---

## 6. Branch protection

> **From:** Kavya
>
> Thanks for the CI workflow! I've now **protected `main`** in your repo: from today, nobody can push to it directly, and a pull request can only be merged once all three test jobs are green. Have a go at getting round it. You shouldn't be able to. 🙂

📖 **Official docs:** [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).

**What it is:** *"You can protect important branches by setting branch protection rules, which define whether collaborators can delete or force push to the branch and set requirements for any pushes to the branch, such as passing status checks or a linear commit history."* ([GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches))

**Simply:** rules on `main` that GitHub enforces for everyone. Two rules here: **every change needs a pull request**, and **every pull request needs its tests to pass**. At work, the repo's admins set these rules (that's Kavya here), and they apply to everyone, however senior.

### Try to push straight to main

```
git checkout main
git pull
```
Add a line to `notes.md`, save, and try to push it directly:
```
git commit -am "Try to push straight to main"
git push
```

**You'll see something like:**
```text
remote: error: GH006: Protected branch update failed for refs/heads/main.
remote:
remote: - Changes must be made through a pull request.
remote:
remote: - 3 of 3 required status checks are expected.
 ! [remote rejected] main -> main (protected branch hook declined)
error: failed to push some refs
```
GitHub refused, and said why: no pull request, and no passing tests.

Your laptop still has that commit, though. Throw it away, and go back to exactly what's on GitHub:
```
git reset --hard origin/main
```
`git reset --hard` moves your branch back to `origin/main` (GitHub's `main`, from week 1), and **discards** your local commits and changes. Use it carefully: what it discards is gone.

(If your push **was** accepted, protection isn't switched on in your repo yet. Carry on with the next step anyway: it will be.)

### Try to merge a red pull request

Make the same bug as in Part 2, on a new branch:
```
git checkout -b try-red-again
```
In `services/orders/main.py`, change the `*` in the total to a `+` again, and save. Then:
```
git commit -am "Try to merge a broken change"
git push -u origin try-red-again
```
Open the pull request on GitHub and wait for the checks. `test (orders)` goes ❌ red, and this time the merge box looks different.

**You'll see something like:**
```text
Merging is blocked
Required statuses must pass before merging
```
The **Merge pull request** button is greyed out. The bug from yesterday can't reach `main` any more. That's the whole point of CI plus protection: the safe way is the only way.

Close the pull request without merging, delete the branch, and on your laptop:
```
git checkout main
git branch -D try-red-again
```

---

✅ **Part 3 done.** Next: **[Part 4: Secrets don't belong in Git](4-secrets.md)** →
