
# 🏷️ Versioning Guide (Semantic Versioning)

We use **Semantic Versioning (SemVer)** to manage project releases in a clean and consistent way.

---

## 📦 Format

```

v\[MAJOR].\[MINOR].\[PATCH]\[-stage.number]

````

Examples:
- `v1.0.0`
- `v0.3.2-beta.1`
- `v2.1.0-alpha.3`

---

## 🧠 Core Versioning Rules

| Version Part | Purpose                              | When to Increment                                 |
|--------------|--------------------------------------|---------------------------------------------------|
| `MAJOR`      | Breaking changes                     | - Data structure changes<br>- Incompatible logic updates |
| `MINOR`      | Backward-compatible new features     | - New modules<br>- UX features<br>- Role-based access |
| `PATCH`      | Backward-compatible bug fixes        | - UI bugs<br>- Styling tweaks<br>- Small logic corrections |

---

## 🚦 When to Increment

### 🔺 MAJOR (`v2.0.0`)
- Removing or changing existing features in a way that breaks current usage
- Major redesigns or migrations (e.g., DB schema overhaul)

### ✨ MINOR (`v1.2.0`)
- Adding new functionality in a compatible way
- New pages, dashboards, permissions, or utility tools

### 🛠 PATCH (`v1.2.1`)
- Fixes, refinements, and minor code-level corrections
- Changes that **do not affect** feature logic or workflows

---

## 🧪 Pre-Release Tags (Alpha/Beta/RC)

Use pre-release tags to release incomplete or unstable features **without marking them as production-ready**.

| Tag Format             | Meaning                            | Use When                                            |
|------------------------|------------------------------------|-----------------------------------------------------|
| `v1.0.0-alpha.1`       | First internal test version        | Initial incomplete implementation                   |
| `v1.0.0-beta.1`        | Almost ready, needs testing        | Near-stable, pending QA or UI review                |
| `v1.0.0-rc.1`          | Release Candidate                  | Final candidate for release, awaiting confirmation  |

### 🚀 How to Increment Pre-release Tags

- Increment `.number` for each build of the same stage:
  - `v1.0.0-alpha.1`, `v1.0.0-alpha.2`, `v1.0.0-alpha.3`
- Once stable → Promote to a **final version**:
  - `v1.0.0-alpha.3` → `v1.0.0`

---

## 🛠 Tagging a Version in Git

```bash
# Regular version
git tag v1.0.0
git push origin v1.0.0

# Pre-release
git tag v1.0.0-beta.1
git push origin v1.0.0-beta.1

# Annotated tag (recommended)
git tag -a v1.1.0 -m "Add borrower tracking feature"
git push origin v1.1.0
````

---

## 🎯 Examples of Versioning in Action

| Tag              | Reason                                      |
| ---------------- | ------------------------------------------- |
| `v0.1.0`         | First working draft                         |
| `v0.2.0`         | Added login and role functionality          |
| `v0.2.1`         | Fixed password mismatch validation          |
| `v0.3.0-alpha.1` | Started implementation of new dashboard UI  |
| `v0.3.0-beta.2`  | Dashboard is functional, needs final polish |
| `v1.0.0`         | Official stable release 🎉                  |

---

## 📝 Best Practices

* Start at `v0.1.0` for early development.
* Use **tags** for all releases.
* Keep release notes or changelog in sync.
* **Pre-releases are your friends** — use them for testable but not-final features.
* Aim for `v1.0.0` milestone as your first **complete and stable** release.
