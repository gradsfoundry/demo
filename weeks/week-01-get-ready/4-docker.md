# Part 4: Docker

[Week 1](README.md) › Part 4 of 6

**In this part:** Install Docker, and run your first container.

---

## 8. Docker

📖 **Official docs:** [What is a container?](https://docs.docker.com/learn/content/what-is-a-container/), from Docker's own guide (it covers images too), and the [Docker Desktop docs](https://docs.docker.com/desktop/).

### What Docker is, and why teams use it

An app needs more than its own code to run: the right version of the language, the right libraries, the right settings. On your laptop they're one way, on a teammate's another, on the server another again. That's why "it works on my machine" is such a common problem.

> **In Docker's words:** *"A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another."* ([docker.com](https://www.docker.com/resources/what-container/))

**In plain words:** Docker solves this. It packs an app together with everything it needs, and runs it as a **container**. The same container runs the same way on your laptop, a teammate's, a test server or the cloud. Teams use Docker to build, share and run their services.

### Why we're using it this week

This week we want to learn the **Linux terminal** and **bash scripts**. Docker can give us a small Linux machine, an **Ubuntu container**, in a few seconds, without changing anything in Windows. When we're done, we throw it away.

You'll use Docker for its main job, packaging your own service, in week 3.

### Docker Desktop

> **In its own words:** *"Docker Desktop is a one-click-install application for your Mac, Linux, or Windows environment that lets you build, share, and run containerized applications and microservices."* ([Docker Docs](https://docs.docker.com/desktop/))

**In plain words:** it's the app that runs Docker on your laptop (on Windows, for you). It does two things:
- it runs the **Docker Engine** in the background: *"an open source containerization technology for building and containerizing your applications"* ([Docker Docs](https://docs.docker.com/engine/)). It's the part that actually downloads images and runs containers;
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

**You'll see:**
```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```
`docker run`: *"Create and run a new container from an image"*. So Docker downloaded a small **image**, started a **container** from it, the container printed this message, and then it stopped.

Two words to remember:
In Docker's words ([What is a container?](https://docs.docker.com/learn/content/what-is-a-container/)):
- **Image**: *"An image is a package of everything a container needs to start: the operating system files, the language runtime, the app's dependencies and code, and settings such as which command to run."*
- **Container**: *"A container is an ordinary process on your computer, such as a Node.js server, that runs in isolation."*

In plain words: an image is like an app you download; a container is that app, opened and running. You can start many containers from one image, and throw them away when you're done.

```
docker ps -a
```
`docker ps`: *"List containers"*. With `-a` (*all*), it lists stopped ones too.

**Now look in Docker Desktop → Containers.** The same hello-world container is there, **Exited**, with a name Docker made up. The terminal and the window are two ways to look at the same thing. Click it and open **Logs**: it's the message it printed. Then delete it with 🗑.

---

✅ **Part 4 done.** Next: **[Part 5: Linux](5-linux.md)** →
