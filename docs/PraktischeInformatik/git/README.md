<div class="u-hero">
  <span class="u-eyebrow">University of Bremen · Praktische Informatik</span>
  <h1>WTF is Git?</h1>
  <p class="u-lead">An oversimplified, no-nonsense guide to version control, SSH keys, everyday commands, branches, and fixing merge conflicts without losing your mind.</p>
  <div class="u-actions">
    <a class="u-pill" href="#ssh-vs-https">SSH Setup</a>
    <a class="u-pill" href="#how-does-git-work-oversimplified">Core Workflow</a>
    <a class="u-pill" href="#branches">Branches &amp; Merging</a>
    <a class="u-pill" href="#pull-requests-merge-requests">Pull Requests</a>
    <a class="u-pill" href="#quick-cheat-sheet">Cheat Sheet</a>
  </div>
</div>

## What is Git?

To quote Wikipedia (yes, not a scientific source—give me a break):

> *"Git is software for tracking changes in any set of files, usually used for coordinating work among programmers collaboratively developing source code during software development. Its goals include speed, data integrity, and support for distributed, non-linear workflows."*

### Okay... what does that actually mean for me?

When you work on a university project with a team, zipping folders and sending `Final_v3_ACTUALLY_FINAL.zip` back and forth on WhatsApp is not just a hassle—it completely falls apart as soon as two people edit the same project at once.

**Git** solves this by acting like a time machine for your codebase:

* It tracks every change you (and your teammates) make, down to the individual line.
* It lets you jump back to older working versions whenever something breaks.
* It automatically combines (**merges**) everyone's work when you sync your changes.

### Where do my changes get uploaded?

Git works with **repositories** ("repos"). For simplicity, think of a remote Git repository as a cloud folder that doesn't just store your files—it stores the complete history of every creation, edit, and deletion ever made to them.

The two platforms you will run into most are **GitHub** and **GitLab** (Uni Bremen's FB3 hosts its own GitLab instance at `gitlab.informatik.uni-bremen.de`).

---

## First-Time Setup

Before making your first commit on a new computer, tell Git who you are so your commits are labeled properly:

```bash
git config --global user.name "Leonard Haddad"
git config --global user.email "your_studip_name@uni-bremen.de"
git config --global init.defaultBranch main
```

You can verify your configuration at any time:

```console
$ git config --list
user.name=Leonard Haddad
user.email=your_studip_name@uni-bremen.de
init.defaultbranch=main
```

---

## SSH vs. HTTPS

When talking to a remote hosting provider (GitHub/GitLab), you can connect over either **HTTPS** or **SSH**:

| Method | How It Authenticates | Pros & Cons |
| :--- | :--- | :--- |
| **HTTPS** | Username + **Personal Access Token (PAT)** *(GitHub & GitLab no longer accept plain account passwords for Git)* | Works everywhere (even behind strict firewalls), but requires setting up a token or credential manager. |
| **SSH** | **Public / Private Keypair** | Set up once per machine, then push/pull password-free (or with a cached passphrase). |

### How Public-Private Key Authentication Works

In asymmetric cryptography, keys come in a mathematically linked pair:

* **Public key** (`.pub`): Safe to share with anyone—you upload this to GitHub or GitLab.
* **Private key** (no extension): Stays strictly on your machine and **must never be shared**.

When you connect over SSH, the server encrypts/negotiates a secure **SSH session** and sends your computer a cryptographic challenge. Your computer signs that challenge using your **private key**, and the server verifies the signature using your **public key**—proving your identity without your private key ever leaving your laptop.

### Generating an SSH Keypair

Open a terminal (on Windows, **Windows Terminal** with PowerShell or Git Bash is great; avoid legacy `cmd`) and generate an **Ed25519** keypair—the modern standard recommended by both GitHub and GitLab:

```bash
ssh-keygen -t ed25519 -C "your_email@uni-bremen.de"
```

!!! note "Older Systems"
    If you're on a very old system that doesn't support Ed25519, fall back to 4096-bit RSA: `ssh-keygen -t rsa -b 4096 -C "your_email@uni-bremen.de"`. Never use 1024-bit RSA—it is no longer considered secure.

Here is what the interactive prompt looks like:

```console
$ ssh-keygen -t ed25519 -C "s_xsipo6@uni-bremen.de"
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/leonard/.ssh/id_ed25519):   <-- Just press Enter
Enter passphrase (empty for no passphrase):                           <-- Optional password
Enter same passphrase again:
Your identification has been saved in /home/leonard/.ssh/id_ed25519
Your public key has been saved in /home/leonard/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:4kX9pL... s_xsipo6@uni-bremen.de
The key's randomart image is:
+--[ED25519 256]--+
|      ..o+o.     |
|     . o.=o .    |
|      o *+.o     |
+----[SHA256]-----+
```

1. **Save location:** Hit **Enter** to keep the default path (`~/.ssh/id_ed25519`). Don't change this unless you know how to configure `~/.ssh/config`.
2. **Passphrase:** Adding a passphrase encrypts your private key on disk so nobody can impersonate you if your laptop is stolen. You can leave it blank for convenience, though it is less secure.

### Adding Your Public Key to GitHub or GitLab

Print your **public** key to the terminal (works on macOS, Linux, and Windows PowerShell):

```console
$ cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExampleKeyDataGoesHere1234567890 s_xsipo6@uni-bremen.de
```

!!! danger "Always Copy the `.pub` File—Never the Private Key!"
    * **Public key (`id_ed25519.pub`):** A **single line** starting with `ssh-ed25519 ...` (or `ssh-rsa ...`). **Copy this.**
    * **Private key (`id_ed25519`):** Multiple lines wrapped in `-----BEGIN OPENSSH PRIVATE KEY-----`. **Never share or paste this anywhere.**

1. Copy the entire single line output from `cat ~/.ssh/id_ed25519.pub`.
2. **GitHub:** Go to **Settings → SSH and GPG keys → New SSH key**.
   **GitLab:** Go to **Preferences → SSH Keys → Add new key**.
3. Give it a recognizable title (e.g., `ThinkPad Linux` or `MacBook Air`), paste the key into the **Key** box, and save.
4. Test that your connection works:

```console
$ ssh -T git@github.com
Hi leolion3! You've successfully authenticated, but GitHub does not provide shell access.
```

*(For Uni Bremen GitLab, test with `ssh -T git@gitlab.informatik.uni-bremen.de`.)*

---

## How Does Git Work? (Oversimplified)

Let's use a simple office analogy to see how every daily Git command fits together.

### 1. Remote & Local Repositories (`git clone`)

Imagine you work in an office. The archiving department holds a master cardboard box full of A4 project papers—that's the **remote repository** (on GitHub/GitLab).

When you **clone** a repository, you walk into the archiving room, photocopy the entire project (including its history), and put it into your own cardboard box at your desk. That copy on your computer is your **local repository**.

```console
$ git clone git@github.com:leolion3/my-project.git
Cloning into 'my-project'...
remote: Enumerating objects: 42, done.
Receiving objects: 100% (42/42), 14.2 KiB | 4.7 MiB/s, done.
$ cd my-project
```

### 2. Checking Your Desk (`git status`)

Before staging or committing anything, run `git status`. It tells you which branch you're on, which files you edited, and which ones are ready to be saved:

```console
$ git status
On branch main
Changes not staged for commit:
  modified:   src/Main.java

Untracked files:
  src/Helper.java
```

### 3. Staging Changes (`git add`)

To work on papers, you pull them out of the box onto your desk. When you're happy with your edits and want them included in your next snapshot, you place those specific papers into the **staging area** (ready to be boxed up):

```bash
# Stage a single file
git add src/Main.java

# Stage multiple specific files
git add src/Main.java src/Helper.java

# Stage ALL modified, new, and deleted files in the repository
git add .
```

### 4. Saving a Snapshot (`git commit`)

Committing means putting the lid on your box of staged changes and slapping a descriptive label (your **commit message**) on top. Git's "label printer" also attaches a unique hash ID (like `a3f91c2`), your name, and a timestamp so every snapshot can be tracked later.

```console
$ git commit -m "Add binary search implementation"
[main a3f91c2] Add binary search implementation
 2 files changed, 48 insertions(+), 3 deletions(-)
 create mode 100644 src/Helper.java
```

Useful `commit` variations:

```bash
# Standard commit with an inline message
git commit -m "Fix null pointer in LinkedList"

# Opens your configured text editor to write a longer multi-line message
git commit

# Automatically stage all ALREADY-TRACKED modified/deleted files, then commit
# (Note: does NOT include brand-new untracked files!)
git commit -am "Update README typos"

# Modify the PREVIOUS commit (e.g., fix a typo in the last message or include a forgotten staged file)
git commit --amend -m "Fix null pointer in LinkedList.remove()"
```

!!! warning "Be Careful with `--amend`"
    `git commit --amend` rewrites your last commit into a brand-new commit ID. It's great for fixing mistakes locally, but avoid amending commits you have already pushed to a shared branch.

### 5. Uploading Changes & Merge Conflicts (`git push`)

Pushing means carrying your sealed commits to the archiving department so they can update the master box. Added files get copied in, edited files get updated, and deleted files get shredded:

```console
$ git push
Enumerating objects: 6, done.
Writing objects: 100% (4/4), 612 bytes | 612.00 KiB/s, done.
To github.com:leolion3/my-project.git
   91b04e1..a3f91c2  main -> main
```

#### What happens when there's a Conflict?

If a teammate pushed changes to the **same file and the same lines** before you, Git refuses to blindly overwrite their work:

```console
$ git push
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:leolion3/my-project.git'
hint: Updates were rejected because the remote contains work that you do not have locally.
```

To fix it, run `git pull`. Git will mark the clashing lines directly inside the file:

```java
<<<<<<< HEAD
int maxRetries = 5;   // Your local change
=======
int maxRetries = 10;  // Your teammate's change from the remote
>>>>>>> 8c2d9f1a
```

Resolve it in three steps:

1. Open the file, decide what the final code should look like, and **delete the `<<<<<<<`, `=======`, and `>>>>>>>` markers**.
2. Stage and commit the resolved file:
   ```bash
   git add src/Main.java
   git commit -m "Resolve merge conflict in Main.java"
   ```
3. Push again with `git push`.

### 6. Syncing Changes (`git pull` vs. `git fetch`)

| Command | What It Does | Office Analogy |
| :--- | :--- | :--- |
| **`git fetch`** | Downloads information about remote changes **without** touching your local files. | Checking what's new in the archive room without changing the papers on your desk. |
| **`git pull`** | Runs `git fetch` **and immediately merges** the remote changes into your current branch. | Bringing the latest copies back to your desk and merging them into your box right away. |

```bash
# Safely inspect what changed on the remote first
git fetch
git log HEAD..origin/main --oneline

# Or fetch + merge directly into your current branch
git pull
```

---

## Branches

What if you need to build a new feature or experiment with a risky refactor without breaking the working `main` codebase? That's what **branches** are for.

Creating a branch is like opening a separate parallel workspace. You can make as many commits as you want on your branch while `main` stays clean and untouched.

### Creating & Switching Branches

```bash
# Create a new branch and switch to it immediately
git switch -c feature/login
# (Older equivalent you'll still see everywhere: git checkout -b feature/login)

# Switch between existing branches
git switch main
# (Older equivalent: git checkout main)

# List all local branches (* marks your current branch)
git branch
```

### Publishing a Local Branch

Git is decentralized—creating a branch locally does **not** automatically create it on GitHub/GitLab. The first time you push a new branch, link it to the remote with `-u` (`--set-upstream`):

```console
$ git push -u origin feature/login
 * [new branch]      feature/login -> feature/login
branch 'feature/login' set up to track 'origin/feature/login'.
```

After that first push, a plain `git push` is all you need on that branch.

### Deleting Branches

```bash
# Safe delete (only succeeds if the branch has already been merged)
git branch -d feature/login

# Force delete (discards unmerged commits on that branch)
git branch -D feature/abandoned-idea
```

### Merging Branches

Once a feature branch is finished, switch to the branch that should **receive** the changes (e.g., `main`), then merge the other branch into it:

```console
$ git switch main
Switched to branch 'main'
$ git merge feature/login
Updating a3f91c2..f4e890b
Fast-forward
 src/Login.java | 64 ++++++++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 64 insertions(+)
```

If both branches edited the same lines, Git pauses and asks you to resolve the conflicts using the exact same steps shown above.

---

## Pull Requests / Merge Requests

In real team and company projects, you almost never push directly to `main`—it is usually **protected** so buggy code can't break production.

Instead, the standard workflow looks like this:

1. Create a feature branch (`git switch -c fix/navbar-bug`).
2. Make your commits and push the branch (`git push -u origin fix/navbar-bug`).
3. Open a **Pull Request (PR)** on GitHub—or a **Merge Request (MR)** on GitLab.
4. Teammates review your diff, leave comments, and suggest improvements.
5. Push any requested fixes to the same branch (the PR/MR updates automatically).
6. Once approved (and automated tests pass), an authorized reviewer merges your branch into `main`.

---

## Quick Cheat Sheet

| Goal | Command |
| :--- | :--- |
| Download an existing repo | `git clone <url>` |
| See changed & staged files | `git status` |
| View recent commit history | `git log --oneline -n 10` |
| Stage a file / all files | `git add <file>` / `git add .` |
| Commit staged changes | `git commit -m "message"` |
| Undo unstaged edits in a file | `git restore <file>` |
| Download + merge latest changes | `git pull` |
| Upload commits to remote | `git push` |
| Create & switch to a new branch | `git switch -c <branch>` |
| Publish a new branch to remote | `git push -u origin <branch>` |
| Merge another branch into current | `git merge <other-branch>` |
| Delete a merged local branch | `git branch -d <branch>` |
