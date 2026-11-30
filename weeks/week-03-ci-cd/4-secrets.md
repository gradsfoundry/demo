# Part 4: Secrets don't belong in Git

[Week 3](README.md) › Part 4 of 5

**In this part:** See why a secret that reaches Git is never really deleted, what to do when it happens, and how CI gets the secrets it needs safely.

---

## 7. A secret in Git, "deleted"

> **From:** Kavya
>
> One more thing from yesterday: while fixing the total, Arun also committed the payments API key "by mistake", then deleted it in the next commit. He says it's fine now, because the file's gone. Is it?

Find out, on your laptop only. **Don't push any of this.** Start a branch:
```
git checkout -b try-a-secret
```
Create `services/payments/settings.txt`, with a fake key in it:
```text
PAYMENTS_API_KEY=pay-7f3a9c2e-not-a-real-key
```
Commit it, then "delete" it, just as Arun did:
```
git add services/payments/settings.txt
git commit -m "Add the payments key"
git rm services/payments/settings.txt
git commit -m "Remove the payments key"
```
The file's gone from your folder. Now ask Git for the history of that file, with `-p` (show each commit's **changes**):
```
git log -p --oneline -- services/payments/settings.txt
```

**You'll see something like:**
```text
b0f5e45 Remove the payments key
--- a/services/payments/settings.txt
+++ /dev/null
-PAYMENTS_API_KEY=pay-7f3a9c2e-not-a-real-key
4f780b4 Add the payments key
--- /dev/null
+++ b/services/payments/settings.txt
+PAYMENTS_API_KEY=pay-7f3a9c2e-not-a-real-key
```
The key is still there, **twice**: once when it was added, once when it was removed. Git keeps **every** version of every file. That's what makes it so useful, and it's exactly why a "deleted" secret isn't deleted.

**Had this been pushed**, it would be on GitHub, in a public repo, for anyone to read. Automated programs scan public repos for keys all day, and find new ones within minutes.

### What to do when a secret leaks

1. **Change the secret, straight away** (this is called **rotating** it): make a new key, and put it everywhere it's used. For our payments key, that's in two places, as you saw in last week's incident. The old key is now useless to anyone who found it.
2. **Then** tidy up the code, so it doesn't happen again: secrets go in `.env` files (never committed), or in CI secrets (next section).

Deleting the file is not a fix. Rewriting Git's history isn't either, once it's been pushed: someone may already have a copy. **Rotate first.**

GitHub helps a little too: it scans pushes for many well-known kinds of keys, and can block them ([about secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)). It can't know every secret, though, like our own made-up payments key.

Throw away this branch:
```
git checkout main
git branch -D try-a-secret
```

---

## 8. How CI gets its secrets

📖 **Official docs:** [Using secrets in GitHub Actions](https://docs.github.com/en/actions/concepts/security/secrets), and [the GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token).

**What it is:** *"Secrets are variables that you create to use in GitHub Actions workflows in an organization, repository, or repository environment."* ([GitHub Docs](https://docs.github.com/en/actions/concepts/security/secrets))

**Simply:** a workflow often needs a password or key, for example to store images (next part) or to deploy. It's never written in the workflow file. It's saved in GitHub's settings, by the repo's admins, and the workflow refers to it **by name**: `${{ secrets.NAME }}`. GitHub hides it in the logs: it shows `***` instead.

One secret exists in every workflow without anyone setting it up: **`GITHUB_TOKEN`**. *"At the start of each workflow job, GitHub automatically creates a unique GITHUB_TOKEN secret to use in your workflow."* And *"The GITHUB_TOKEN expires when the job finishes"* ([GitHub Docs](https://docs.github.com/en/actions/concepts/security/github_token)). A key that's made fresh for each job, can only do what that job needs, and dies when it ends, can't leak in the way Arun's key did. You'll use it in the next part.

---

✅ **Part 4 done.** Next: **[Part 5: Build and store the images](5-build-and-store-the-images.md)** →
