# ✨ How to Contribute to This Project (The Forking Way)

Welcome, fellow developer! 🧑‍💻👩‍💻
Whether you're fixing a bug, adding a feature, or improving docs — this guide will walk you through **exactly how to contribute** to this project using a **fork-based Git workflow**.

Even if you're **completely new to open source**, this is for you. Let's dive in! 🚀

---

## 📦 Overview of the Process

```text
1. Fork the repo 🍴
2. Clone your fork to your machine 💻
3. Add the upstream remote 🔗
4. Create a branch from `dev` 🌿
5. Make your changes ✍️
6. Push to your fork 🚚
7. Open a Pull Request 🛠
8. Maintainers review → merge into `dev` 🧪
9. Eventually, merged to `main` 🌈
```

---

## 🧰 Step-by-Step Guide

### 1. 🍴 Fork the Repository

Go to the main repository on GitHub and click the **"Fork"** button (top right corner).
This creates **your own copy** of the project under your GitHub account.

> Example: `github.com/your-username/project-name`

---

### 2. 💻 Clone Your Fork

Open your terminal and run:

```bash
git clone https://github.com/your-username/project-name.git
cd project-name
```

---

### 3. 🔗 Add the Upstream Remote

This lets you keep your local project in sync with the original repo.

```bash
git remote add upstream https://github.com/original-owner/project-name.git
```

✅ Now you have:

* `origin` → your fork
* `upstream` → the main/original repo

---

### 4. 🌿 Checkout and Sync the `dev` Branch

Always branch off the latest `dev` branch to match the project's development workflow.

```bash
git checkout dev
git pull upstream dev
```

---

### 5. 🛠 Create a New Branch for Your Contribution

Create a descriptive branch name:

```bash
git checkout -b feature/your-feature-name
```

**Naming Examples**:

* `feature/add-dark-mode`
* `fix/navbar-toggle`
* `docs/update-readme`

---

### 6. ✍️ Make Your Changes

Now you're free to code away! Update files, add features, squash bugs — whatever your contribution is.
Don’t forget to write clear commit messages:

```bash
git add .
git commit -m "feat: add dark mode toggle"
```

---

### 7. 🚚 Push to Your Fork

Push your branch to your own forked repository on GitHub:

```bash
git push origin feature/your-feature-name
```

---

### 8. 🔁 Open a Pull Request

1. Go to your fork on GitHub
2. You’ll see a button: **“Compare & pull request”**
3. Set the **base branch** to `upstream/dev`
4. Review your changes, write a **clear title and description**, then click **Create Pull Request**

> ✅ Tip: Be polite, add context, and reference any related issues using `#issue-number`.

---

## 📥 What Happens Next?

* A maintainer will **review your PR** 🧐
* They may request changes or approve and **merge into `dev`**
* Eventually, your work will be **merged into `main`** for release

---

## 🙋 Common Questions

### ❓ Will I be credited even if I don’t merge to `main`?

**Yes!** Your contribution will still:

* Be in the commit history
* Show up in GitHub’s contributor graph
* Count toward your GitHub activity

### ❓ Should I branch from `main`?

**No.** This project uses `dev` as the working branch. `main` is only for stable releases.

### ❓ Can I make multiple changes in one PR?

It’s better to **keep each PR focused on one logical task**. This helps with clean reviews and faster merges.

---

## 🧠 Pro Tips

* Sync your `dev` often:

  ```bash
  git checkout dev
  git pull upstream dev
  ```

* Before pushing, always test and lint your code

* Use meaningful commit messages

* Be kind and collaborative in PR comments

---

## ✅ Contribution Checklist

* [ ] Forked the repo
* [ ] Cloned to local
* [ ] Added upstream remote
* [ ] Created a branch from `dev`
* [ ] Made and committed changes
* [ ] Pushed to fork
* [ ] Opened a PR to `upstream/dev`

---

## ❤️ Thank You!

We appreciate your interest in contributing!
Every line of code, comment, and suggestion helps make this project better.
Feel free to ask questions or tag maintainers if you're stuck.

**Happy coding and welcome to open source!** 🌍💻🚀
