# Git and GitHub Mastery - Collaborative Version Control

**Author:** Favour (favourkose@gmail.com)  
**GitHub Account:** [favour757](https://github.com/favour757)  
**Repository:** [favour757/git-github-mastery](https://github.com/favour757/git-github-mastery)  
**Status:** Completed & Fully Verified  

---

## 1. Project Overview & Architecture

Version control is the foundation of modern software engineering, DevOps automation, and cloud-native infrastructure delivery. This project demonstrates end-to-end practical mastery of the **distributed Git version control system** and the **GitHub collaborative platform**, following production-grade standards.

```
+---------------------------------------------------------------------------------------+
|                               GIT & GITHUB COLLABORATION                              |
+---------------------------------------------------------------------------------------+
|  LOCAL GIT REPOSITORY (Ubuntu WSL2)            |  REMOTE GITHUB PLATFORM              |
|  - Working Directory (Untracked / Modified)    |  - Remote Origin (favour757)         |
|  - Staging Area / Index (git add)              |  - Pull Requests (Feature -> Main)   |
|  - Local Repository (git commit -m)            |  - GitHub Issues (Task Tracking)     |
|  - Branch Isolation (main & feature/*)         |  - GitHub Releases & Tags (v1.0.0)   |
+------------------------------------------------+--------------------------------------+
```

---

## 2. Visual Proof & Screenshots Gallery

All hands-on steps and validation milestones have been recorded and saved in the [`screenshots/`](./screenshots/) directory:

| ID | Rubric Milestone | Description | Visual Evidence |
| :--- | :--- | :--- | :--- |
| **01** | **Repository Setup & Identity** | Git global config (`user.name`, `user.email`, `init.defaultBranch`) & initial commit | [`screenshots/01-repo-setup-and-identity.png`](./screenshots/01-repo-setup-and-identity.png) |
| **02** | **Branching & Atomic Commits** | Feature branch (`feature/user-auth`) created, staged (`git add`), and committed atomically | [`screenshots/02-branching-and-commits.png`](./screenshots/02-branching-and-commits.png) |
| **03** | **Merge Conflict Simulation** | Divergent edits on `config.json` triggering conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) | [`screenshots/03-merge-conflict.png`](./screenshots/03-merge-conflict.png) |
| **04** | **Conflict Resolution & Graph** | Clean manual resolution without markers, explicit merge commit, and `git log --graph` verification | [`screenshots/04-conflict-resolution-and-log.png`](./screenshots/04-conflict-resolution-and-log.png) |
| **05** | **Tagging & Remote Push** | Annotated Git tag (`v1.0.0`) created and all branches/tags pushed to remote origin | [`screenshots/05-tag-and-push-remote.png`](./screenshots/05-tag-and-push-remote.png) |
| **06** | **GitHub Issue Tracking** | Issue #2 opened with clear specifications and acceptance criteria | [`screenshots/06-github-issue.png`](./screenshots/06-github-issue.png) |
| **07** | **Pull Request Review & Merge** | Feature branch `feature/docs-update` reviewed and successfully merged into `main` (PR #3) | [`screenshots/07-pull-request-merged.png`](./screenshots/07-pull-request-merged.png) |
| **08** | **GitHub Release Publication** | Published Release `v1.0.0` with assets, changelog notes, and linked commit `c6c3df0` | [`screenshots/08-github-release.png`](./screenshots/08-github-release.png) |

---

## 3. Branching Strategy: GitHub Flow

This repository implements the **GitHub Flow** branching model, optimized for continuous deployment and team collaboration:
1. **`main` Branch (Production Baseline):** 
   - Represents production-ready code.
   - Protected against direct unstaged changes; changes are introduced strictly through verified merges or reviewed Pull Requests.
2. **`feature/*` Branches (Isolated Development):** 
   - Work is isolated in dedicated branches (e.g., `feature/user-auth`, `feature/docs-update`).
   - Ensures developers can iterate independently without affecting the stability of `main`.
3. **Pull Request (PR) & Collaborative Code Review:** 
   - Enables peer review, automated testing, and discussion before code is integrated.
   - PR #3 was created from `feature/docs-update` and merged cleanly into `main`.
4. **Integration & Branch Lifecycle:** 
   - Merged branches are documented and safely pruned to maintain a clean Git graph.

---

## 4. Merge Conflict Engineering & Resolution

Merge conflicts occur when changes are made to the same lines of a file across different branches, requiring human decision-making to reconcile intent.

### Step 1: Simulating the Conflict
- On `main`: `config.json` was committed with `"environment": "production"` and `"theme": "light"`.
- On `feature/user-auth`: `config.json` was committed with `"environment": "staging"` and `"theme": "dark"`.
- Running `git merge feature/user-auth` generated:
  ```text
  CONFLICT (add/add): Merge conflict in config.json
  Automatic merge failed; fix conflicts and then commit the result.
  ```

### Step 2: Conflict Marker Inspection
Executing `cat config.json` revealed Git's three conflict markers:
```json
{
  "app_name": "DevOpsAuthService",
  "version": "1.0.0",
<<<<<<< HEAD
  "environment": "production",
  "theme": "light"
=======
  "environment": "staging",
  "theme": "dark"
>>>>>>> feature/user-auth
}
```

### Step 3: Manual Resolution
1. Preserved the production environment while integrating the requested dark theme:
   ```json
   {
     "app_name": "DevOpsAuthService",
     "version": "1.0.0",
     "environment": "production",
     "theme": "dark"
   }
   ```
2. Stripped all conflict delimiters (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Staged the resolved file:
   ```bash
   git add config.json
   ```
4. Finalized the resolution with an explicit merge commit:
   ```bash
   git commit -m "fix(merge): resolve merge conflict in config.json with production environment and dark theme"
   ```
5. Verified the unified commit tree:
   ```bash
   git log --graph --oneline
   ```

---

## 5. Repository Hygiene: `.gitignore` Enforcement

To protect production security and eliminate repo bloat, `.gitignore` rules prevent sensitive credentials and environment-specific artifacts from entering version control:
- **Environment Secrets:** `.env`, `*.pem`, `*.key`
- **Build & Dependency Directories:** `node_modules/`, `dist/`, `build/`, `__pycache__/`
- **Operating System Artifacts:** `.DS_Store`, `Thumbs.db`
- **Runtime Logs:** `*.log`

---

## 6. GitHub Collaboration: Issues, Pull Requests & Releases

- **GitHub Issue #2:** Created under *"Feature: Add User Authentication and Role-Based Access Control"* to track requirements, acceptance criteria, and user stories.
- **Pull Request #3:** Created for branch `feature/docs-update`, reviewed, and merged into `main` with a clean merge commit.
- **Git Tag & Release v1.0.0:** Annotated tag `v1.0.0` was generated (`git tag -a v1.0.0 -m "Release v1.0.0: Production configuration with dark theme"`) and published as an official GitHub Release titled **"Release v1.0.0 - Production Authentication Service"**.
