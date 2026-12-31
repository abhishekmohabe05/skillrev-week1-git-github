# SkillRev Learning Internship — Week 1 Final Progress Report

**Intern:** Abhishek Mohabe  
**Repository:** `abhishekmohabe05/skillrev-week1-git-github`  
**Default Branch:** `main`  
**Week 1 Focus:** Git & GitHub Workflows  

---

## 1. Environment Setup
- **Git:** Installed and updated to the latest version (Git for Windows 2.56.1.2) via Windows installer.
  - Default editor: **Visual Studio Code**
  - Initial branch name: **`main`**
  - Default `git pull` behavior: **Merge**
  - SSH client: **Bundled OpenSSH**
  - PATH option: **Git from the command line and 3rd-party software**
  - Extra options: File system caching enabled
- **IDE:** Visual Studio Code configured with integrated Git workflow.
- **GitHub:** Authenticated and linked local repository (`skillrev-week1`) to remote `origin`.

---

## 2. Daily Progress Summary

### Monday — Intro to Git & GitHub + Environment Setup
- Understood version control fundamentals and repository architecture.
- Installed and configured Git, VS Code, and GitHub credentials (`user.name` and `user.email`).

### Tuesday — Repository Basics, Undoing Changes & `.gitignore`
- Initialized local repository and practiced staging, committing, and tracking changes.
- Configured `.gitignore` to exclude temporary/sensitive files.
- Practiced inspecting history and undoing local modifications.

### Wednesday — Remote Repositories, Push/Pull & Branching
- Connected local repository to GitHub remote (`origin`).
- Practiced `git push`, `git pull`, and creating/switching branches.

### Thursday — Merging, Merge Conflicts & Pull Request Workflow
- Created feature branch **`day4-pr`** and practiced making isolated changes.
- Completed a hands-on merge conflict resolution exercise.
- Opened and merged **Pull Request `#1`** into **`main`**.
- Synced local `main` branch using `git pull origin main` (fast-forward update bringing in `day4-notes.txt`).

### Friday — Practical Assessment & Week 1 Wrap-Up
- Updated and verified Git installation (`git --version`).
- Verified clean working tree on `main` (`git status`).
- Documented and committed the Week 1 Final Progress Report (`reports/week1-final-report.md`).

---

## 3. Repository Contents
- `README.md` — Repository overview
- `.gitignore` — Ignored file patterns
- `day4-notes.txt` — Notes merged via PR `#1`
- `hello.py`, `notes.txt`, `practice.txt`, `temp.txt`, `debug.log` — Practice files
- `reports/week1-final-report.md` — Week 1 Final Progress Report

---

## 4. Key Takeaways
- Comfortable with the end-to-end Git workflow: `clone` / `init` → `branch` → `add` → `commit` → `push` → **Pull Request** → `merge` → `pull`.
- Gained hands-on experience resolving merge conflicts cleanly.
- Environment is fully configured and standardized on `main` for Week 2.