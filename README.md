# TODO Pair Project

A simple pair project for practicing Git, GitHub, branches, commits, pull requests, and teamwork.

---

## Project Goal

Two students work together on a shared TODO project.

- Each student **creates tasks** for the other student.
- Each task must be completed through a **full GitHub workflow**: new branch → local work → commits → pull request → review → merge → update.

---

## Project Files

| File | Purpose |
|------|---------|
| `README.md` | Project explanation, rules, and workflow |
| `participants.md` | Names of the two students |
| `tasks.md` | All tasks created by both students |
| `tasks_in_progress.md` | Tasks currently being worked on |
| `results.md` | Final answers and results from completed tasks |

---

## GitHub Workflow (Required for Every Change)

```
1. Make sure your local main is up to date
       git checkout main
       git pull origin main

2. Create a new branch with a descriptive name
       git checkout -b your-branch-name

3. Make your changes locally

4. Stage and commit your changes
       git add .
       git commit -m "describe what you did"

5. Push your branch to GitHub
       git push origin your-branch-name

6. Open a Pull Request on GitHub
   - Write a clear title and description
   - Request a review from your partner

7. Wait for your partner to review and approve

8. Merge the Pull Request into main

9. Delete the branch after merging

10. Pull the updated main locally
        git checkout main
        git pull origin main
```

> **Rule:** Every change — even a small one — must go through this workflow. Never commit directly to `main`.

---

## Phases

### Phase 1 — Create the Project Structure
- Both students create the basic files together.
- Decide how to divide the work (who creates which file).
- Use the full GitHub workflow for every file added.

### Phase 2 — Create Tasks
- Each student writes **3 tasks** for the other student.
- Every task must require editing `results.md`.
- When all 6 tasks are merged into `main`, move to Phase 3.

### Phase 3 — Complete Tasks
1. Check which tasks are assigned to you in `tasks.md`.
2. Pick one task to start.
3. Add the task title to `tasks_in_progress.md` (via a PR).
4. Complete the task (edit `results.md`).
5. Open a Pull Request.
6. Wait for the **task creator** to review and approve.
7. Merge.
8. Update the task status to `completed` in `tasks.md`.
9. Remove the task title from `tasks_in_progress.md`.
10. Repeat for the next task.

---

## Task Format (in `tasks.md`)

Each task must include:

- [ ] **Task title**

**Actions:**
- Step-by-step instructions

**Image:**
![Description](image-url)

**Assignee:** Student Name
**Status:** `new` / `in progress` / `completed`

---

## Main Practice Goals

- Working in pairs
- Creating clear tasks
- Reading task requirements carefully
- Updating shared files
- Using branches for every change
- Creating pull requests
- Reviewing another student's work
- Keeping `main` clean and updated
- Handling a real team workflow in a simple project
