# Part 5: Build and store the images

[Week 3](README.md) › Part 5 of 5

**In this part:** Every change that reaches `main` gets built into images and stored in a registry, automatically. Then you sign in, and run your own image from it.

---

## 9. An image registry

📖 **Official docs:** [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

**What it is:** *"The Container registry stores container images within your organization or personal account, and allows you to associate an image with a repository."* ([GitHub Docs](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry))

**Simply:** a **registry** is a store for images. Last week you built images on your laptop, so only your laptop had them. A server in the cloud can't use those. A registry is where CI puts each image it builds, so any machine that's allowed in can download it and run it. We use GitHub's registry, `ghcr.io`. Others, like JFrog **Artifactory**, AWS **ECR** and Docker Hub, work the same way: build, tag, push, pull.

### Tags: which version is which

Every image gets a name and a **tag**: `ghcr.io/gradsfoundry/demo/payments:TAG`. CI gives each image two tags:
- **the commit ID** (like `3c71999…`): exactly the code of that commit, forever. It never changes.
- **`latest`**: whatever was built most recently. It **moves** with every merge.

`latest` is handy for trying things out. But if a server runs "`latest`", you can't tell which code it's running, and the next merge silently changes it. When it matters, use the commit ID.

---

## 10. Build and store, in CI

Start a branch:
```
git checkout -b build-and-store-images
```
Open `.github/workflows/ci.yml`, and add this second job at the end. Mind the indentation: `images:` lines up with `test:`.
```yaml
  images:
    needs: test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    strategy:
      matrix:
        service: [orders, payments]
    steps:
      - uses: actions/checkout@v7
      - name: Sign in to the registry
        run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
      - name: Get ready to build for Intel/AMD and ARM machines
        uses: docker/setup-qemu-action@v4
      - uses: docker/setup-buildx-action@v4
      - name: Build the image, and push it to the registry
        run: docker buildx build --platform linux/amd64,linux/arm64 --label org.opencontainers.image.source=https://github.com/${{ github.repository }} -t ghcr.io/${{ github.repository }}/${{ matrix.service }}:${{ github.sha }} -t ghcr.io/${{ github.repository }}/${{ matrix.service }}:latest --push services/${{ matrix.service }}
```

| Line | What it means |
|---|---|
| `needs: test` | only start once **every** test job has passed. Broken code never becomes an image |
| `if: github.event_name == 'push'` | only on a push to `main` (a merge), not on pull requests: only code that's really in gets built |
| `permissions: packages: write` | this job's `GITHUB_TOKEN` may store images. Nothing more |
| `matrix: service:` | one job for orders, one for payments |
| `docker login ... --password-stdin` | sign in to `ghcr.io` with the `GITHUB_TOKEN` from Part 4. `--password-stdin` reads it from the pipe, so it never appears in the logs |
| `setup-qemu-action`, `setup-buildx-action` | let Docker build for both kinds of processor: Intel/AMD (most laptops and servers) and ARM (Apple Silicon Macs, some new laptops, some cloud servers) |
| `docker buildx build ... --push` | build the image, the way `docker build` did last week, but for both kinds of processor at once, tag it twice (`${{ github.sha }}` is the commit ID, and `latest`), and push it to the registry |
| `--label ...source=...` | connect the image to your repo on GitHub |

Commit, push, and open a pull request:
```
git add .github
git commit -m "Build and store the images"
git push -u origin build-and-store-images
```
On the pull request, the three test checks run, and `images` shows as **skipped**: on a pull request, it only tests. When they're green, **Merge pull request → Delete branch**.

Now open the **Actions** tab, and the newest **CI** run, the one for your merge. This time it runs both stages, one after the other:
```mermaid
flowchart LR
  T1["test (skeleton)"] --> I["images (orders), images (payments)"]
  T2["test (orders)"] --> I
  T3["test (payments)"] --> I
```
Building for two kinds of processor takes a minute or two. When it's ✅, your images are stored. On your repo's main page, look for **Packages** on the right: `orders` and `payments`. (If you don't see them there, they're under the **Packages** tab of the gradsfoundry organisation.)

---

## 11. Sign in, and run your own image

Your images are **private**: only people in the company can download them. That's normal: almost every company's registry is private. To download one, you sign in first, with a **token**.

📖 **Official docs:** [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

**What it is:** *"Personal access tokens are an alternative to using passwords for authentication to GitHub when using the GitHub API or the command line."* ([GitHub Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens))

**Simply:** a password for programs, not people. Unlike your real password, you choose **what it can do**, and **when it expires**. Give it the least it needs, and a short life.

### Make a token

1. Open **https://github.com/settings/tokens/new?scopes=read:packages&description=docker-on-my-laptop** (signed in to GitHub).
2. **Expiration:** 30 days.
3. Check that only **`read:packages`** is ticked: it can download images, and nothing else.
4. Click **Generate token**, and **copy it**. GitHub shows it only once.

Treat it like the secret from Part 4: never paste it into a file in your repo.

### Sign in to the registry

In the VS Code terminal (use your own GitHub username):
```
docker login ghcr.io -u YOUR-GITHUB-USERNAME
```
When it asks for **Password**, paste the token, and press **Enter**. Nothing shows while you paste: that's normal.

**You'll see:**
```text
Login Succeeded
```
Docker remembers this, so you only sign in once, until the token expires.

### Run the image of your latest merge

Get the commit ID of your merge:
```
git checkout main
git pull
git rev-parse HEAD
```
`git rev-parse HEAD` prints the full ID of the commit you're on: the one CI just built. Use it as the tag (replace `COMMIT-ID`):
```
docker run --rm -p 8001:8001 ghcr.io/gradsfoundry/demo/payments:COMMIT-ID
```
Docker downloads the image from the registry (the right one for your laptop's processor), and runs it. In your second terminal:
```
curl http://localhost:8001/health
```

**You'll see:**
```text
{"status":"ok","service":"payments"}
```
This time, the image wasn't built on your laptop. It was **tested, built and stored by the pipeline**, from code that passed every test, and you can say exactly which commit it is. That's what gets shipped to servers, in week 5. Press **Ctrl+C** to stop it.

---

## 12. Update ARCHITECTURE.md

Add a section to `ARCHITECTURE.md`, **How a change gets in**, describing in your own words the journey of a change: branch → pull request → tests in CI → merge into protected `main` → images built and stored, tagged with the commit ID. A simple diagram is fine.

`main` is protected now, so this goes through a pull request too:
```
git checkout -b describe-the-pipeline
git add ARCHITECTURE.md
git commit -m "Describe how a change gets in"
git push -u origin describe-the-pipeline
```
Open the pull request, wait for green, merge.

---

## Done?

When everything in [By the end of this week](README.md#by-the-end-of-this-week-youll-have) is ticked, your repo has:
- `.github/workflows/ci.yml`, with a `test` job and an `images` job;
- a protected `main`, with every change since then merged through a pull request with green checks;
- `orders` and `payments` images in the registry, for your latest merge;
- `ARCHITECTURE.md`, with **How a change gets in**.

Your repo is checked automatically every time you push, so as soon as it's all there, week 3 is done.

**Next week:** customers sign in. Orders will need to know **who** is asking, and only show them their own orders. 🎉
