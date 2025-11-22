# 🎓 Git & GitHub Release Workflow: The Ultimate Cheat Sheet

This document serves as the definitive guide for managing versions, tags, and releases within the **@Matyslgr** ecosystem.

---

## 1. Core Concepts

Understanding the difference between commits, branches, and tags is crucial for professional release management.

| Concept | Definition | Analogy |
| :--- | :--- | :--- |
| **Commit** | A specific snapshot of the code history. | A specific page in a book. |
| **Branch** | A parallel line of development that moves forward. | A bookmark that moves as you write. |
| **Tag** | An immutable, permanent label on a specific commit. | A permanent "Chapter Finished" sticky note. |
| **Release** | A packaged product (Zip + Changelog) hosted on GitHub. | The book wrapped and put on the store shelf. |

---

## 2. The Two Types of Tags

Technically, Git offers two ways to tag. Using the wrong one can break release automation.

### A. Lightweight Tag (🚫 Avoid for Releases)
- **What is it?** A simple pointer to a commit (like a branch that doesn't move).
- **Structure:** Just a text file in `.git/`. No author, no date, no message.
- **Command:** `git tag v1.0`
- **Use Case:** strictly local, temporary save points.

### B. Annotated Tag (✅ The Professional Standard)
- **What is it?** A full object in the Git database (checksummed).
- **Structure:** Contains the tagger name, email, date, and a tagging message.
- **Command:** `git tag -a v1.0 -m "Message"` (or `-s` for signed).
- **Use Case:** **Mandatory for Public Releases**. GitHub uses this metadata to build the Release page.

---

## 3. Semantic Versioning (SemVer)

We follow the industry standard **`vMAJOR.MINOR.PATCH`** (e.g., `v1.2.5`).

| Type | Format | When to increment? | Example |
| :--- | :--- | :--- | :--- |
| **PATCH** | `1.2.x` | Bug fixes only (Backward compatible). | `1.2.4` → `1.2.5` |
| **MINOR** | `1.x.0` | New features (Backward compatible). | `1.2.5` → `1.3.0` |
| **MAJOR** | `x.0.0` | Breaking Changes (Not backward compatible). | `1.3.0` → `2.0.0` |

> **Pre-releases:** Append a hyphen for betas or release candidates (e.g., `v2.0.0-beta.1`).

---

## 4. The Release Workflow (Step-by-Step)

Perform this specific dance when `main` is stable and ready to ship.

### Step 1: Sync Local Environment
**Crucial:** Never tag an outdated version. Always update your local `main` first.
```bash
git checkout main
git pull origin main
```

### Step 2: Create the Tag (Signed/Annotated)
Always use `-s` (signed) if you have GPG/SSH keys, or `-a` (annotated) otherwise.

```bash
# Syntax: git tag -s v[Version] -m "[Short Title/Theme]"
git tag -s v1.0.0 -m "Initial Release: Core features implemented"
```

### Step 3: Push to GitHub
⚠️ **Warning**: `git push` does NOT send tags by default. You must be explicit.

✅ **The Surgical Method (Recommended)**: Push only the specific tag you just created.

⛔ **The Bulldozer Method (Avoid)**: `git push --tags` sends ALL local tags (including temporary/trash tags) to the server. This can trigger multiple workflows and pollute the release history.

### Step 4: Automation

Once the tag is pushed, the `release.yml` GitHub Action will automatically:

1. Detect the new tag v*.
2. Generate the Changelog based on PR titles.
3. Create the Release page on GitHub.
4. Attach build artifacts (if configured).

---

## 5. Emergency Commands

### Delete a Tag (Mistake)

If the Release was already created by the bot, you must also delete it manually on GitHub's website.

```bash
# 1. Delete locally
git tag -d v1.0.0

# 2. Delete on remote (server)
git push --delete origin v1.0.0
```

### Retag a Past Commit

Useful if you forgot to tag yesterday's work (e.g., commit `9fceb02`).

```bash
git tag -s v1.0.1 9fceb02 -m "Forgot to tag yesterday"
git push origin v1.0.1
```

---

## 6. Local Tags: "Save Points"

You can use tags locally without pushing them, acting as personal bookmarks.

- **Safety Belt**: Before a complex rebase: `git tag backup-before-rebase`.
- **Debugging**: Marking a working state: `git tag works-here`.
- **Cleanup**: When done, delete them: `git tag -d backup-name`.

---

## 7. Best Practices Checklist

- ✅ **Always** `git pull` main before tagging.

- ✅ **Always** explicitly name the tag when pushing (`push origin vX`).

- ✅ **Always** use `-s` or `-a` for releases.

- ❌ **Never** tag the `dev` branch (except for internal betas).

- ❌ **Never** move a tag (delete and recreate). If v1.0.0 is broken, create v1.0.1.