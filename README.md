# Git & GitHub Assignment

## 📌 Objective

The objective of this assignment is to understand and implement the basic concepts of Git and GitHub, including installation, configuration, version control, and repository management.

---

## 🛠️ Tools Used

* Git
* GitHub
* Command Prompt / Terminal

---

## ⚙️ Installation and Configuration

### Step 1: Install Git

Git was downloaded and installed from the official website.

### Step 2: Verify Installation

```bash
git --version
```

### Step 3: Configure User

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 📂 Repository Setup

### Step 1: Initialize Repository

```bash
git init
```

### Step 2: Add Remote Repository

```bash
git remote add origin https://github.com/your-username/your-repo.git
```

### Step 3: Verify Remote

```bash
git remote -v
```

---

## 📄 File Creation and Commit

### Step 1: Create File

```bash
echo "DevOps Assignment" > readme.md
```

### Step 2: Check Status

```bash
git status
```

### Step 3: Add Files

```bash
git add .
```

### Step 4: Commit Changes

```bash
git commit -m "Initial commit"
```

---

## 🚀 Push to GitHub

```bash
git branch -M main
git push -u origin main
```

---

## 🌿 Branching

### Create New Branch

```bash
git checkout -b feature-branch
```

### Merge Branch

```bash
git checkout main
git merge feature-branch
```

---

## 🔄 Git Concepts

* **Version Control:** Tracks changes in code.
* **Distributed System:** Each user has full repository copy.
* **Staging Area:** Intermediate step before commit.
* **Branching:** Allows parallel development.
* **Merge Conflicts:** Occur when changes overlap.

---

## ✅ Conclusion

This assignment helped in understanding Git and GitHub fundamentals, including repository creation, file management, commits, branching, and remote synchronization. It provides a strong foundation for version control and collaborative development.

---
