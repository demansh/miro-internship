# 🎓 Practical Assignments [Miro Internship]

Welcome to the practical training repository! Here you will hone the skills acquired during lectures, write code, and undergo Code Reviews.

## 📅 Schedule & Deadlines

1.  **Assignments:** New tasks are announced by the lecturer after each lecture.
2.  **Deadline:** Strictly **1 week** from the moment the task is assigned.
3.  **Review Time:** Daily at **11:00 AM**.
    * If a Pull Request (PR) is created **before 11:00**, it will be reviewed the same day.
    * If a PR is created **after 11:00**, it will be reviewed the following day.
4.  **Corrections:** If a mentor requests changes to your code, aim to fix them as soon as possible. Re-reviews will take place the next day at 11:00 AM.

---

## ✅ Acceptance Criteria

A task is considered **passed** when:

1.  You have created a Pull Request to this repository.
2.  You have passed the Code Review (addressed all mentor feedback).
3.  **The mentor has closed your PR (Close) with the comment "done".**

> **Important:** We do **not Merge** your solutions into the main branch. Your success history is preserved in the closed Pull Requests.

---

## 🛠 Workflow Instructions

We follow the **Fork & Pull Request** workflow. Please follow these steps carefully:

### 1. Setup (One-time only)

1.  Click the **Fork** button in the top-right corner of this page. This creates a copy of the repository in your profile.
2.  Clone **your** fork to your local machine:
    ```bash
    git clone https://github.com/YOUR_GITHUB_USERNAME/miro-internship.git
    ```

### 2. Working on a Task

Always work on a **separate branch** for each new task. Never write code in the `main` branch!

1.  Go to the project folder and update `main` (to get the latest task descriptions):
    ```bash
    git checkout main
    git pull upstream main  # See "Useful Tips" below if upstream is not configured
    ```
2.  Create a branch for the current task (use a clear name):
    ```bash
    git checkout -b week01-task01
    ```
3.  Open the relevant folder (e.g., `week01/task01`) in your IDE.
4.  Write your solution.
5.  Commit your changes:
    ```bash
    git add .
    git commit -m "Solved week01-task01: Implemented hello world"
    ```

### 3. Submission

1.  Push the branch to **your** repository (on GitHub):
    ```bash
    git push origin week01-task01
    ```
2.  Go to the **original** course repository page.
3.  GitHub will show a banner suggesting **Compare & Pull Request**. Click it.
4.  Set the title as: `[Last Name First Name] Week 01 Task 01`.
5.  Click **Create Pull Request**.

Done! If you submitted before 11:00 AM, expect a review today. Otherwise, check back tomorrow.

---

## 💡 Useful Tips

### How to get new tasks?

Since you are working in your own fork, new task folders added to the main repository won't appear automatically for you. You need to link the original repository (upstream).

1.  Add the link to the lecturer's repository:
    ```bash
    git remote add upstream https://github.com/AlekseyDemshin/miro-internship.git
    ```
2.  When the lecturer announces a new task, run:
    ```bash
    git checkout main        # Switch to main branch
    git pull upstream main   # Download updates from the lecturer
    git push origin main     # Update your fork on GitHub
    ```

### Project Structure

Each topic resides in its own folder (`week01/task01`, `week01/task02`).

* Read the `README.md` inside the specific task folder carefully.
* Make sure your `.gitignore` is properly configured (it is already included in the root) to avoid pushing unnecessary files (like `node_modules`, `target/`, etc.).

---

**Good luck with your training! 🚀**
