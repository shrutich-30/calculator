# CONTRIBUTING.md

# Contributing Guide

Thank you for contributing to this project. This document describes the workflow followed by our team to ensure smooth collaboration and maintain code quality.

---

## Team Workflow

We follow a Git Feature Branch Workflow.

### Main Branch Rules

* The `main` branch is protected.
* Direct pushes to `main` are not allowed.
* All changes must be made through Pull Requests.
* At least one review is required before merging.

---

## Repository Setup

Clone the repository:

```bash
git clone <repository-url>
cd <repository-name>
```

Check current branches:

```bash
git branch -a
```

---

## Creating a Feature Branch

Before starting any work:

```bash
git checkout main
git pull origin main
```

Create a new feature branch:

```bash
git checkout -b feature-login
```

Branch naming convention:

```text
feature-login
feature-dashboard
feature-payment

bugfix-auth
bugfix-navbar

docs-readme-update
```

---

## Making Changes

After completing your work:

```bash
git add .
git commit -m "feat: add login functionality"
```

Push the branch:

```bash
git push origin feature-login
```

---

## Pull Request Process

1. Push your feature branch.
2. Open a Pull Request on GitHub.
3. Request review from a teammate.
4. Address review comments if required.
5. Merge only after approval.

Example Pull Request Flow:

```text
feature-login
      ↓
Create PR
      ↓
Code Review
      ↓
Approval
      ↓
Merge into main
```

---

## Keeping Branch Updated

Before continuing work:

```bash
git checkout main
git pull origin main
```

Switch back to your feature branch:

```bash
git checkout feature-login
```

Merge latest changes:

```bash
git merge main
```

Or rebase:

```bash
git rebase main
```

---

## Handling Merge Conflicts

If a conflict occurs:

```bash
git pull origin main
```

Git will show conflicting files.

Resolve the conflict manually.

After resolving:

```bash
git add .
git commit -m "fix: resolve merge conflict"
git push
```

---

## Commit Message Convention

Use meaningful commit messages.

Examples:

```text
feat: add login page
feat: add dashboard

fix: resolve authentication bug
fix: correct navbar alignment

docs: update README
docs: add contributing guide

refactor: improve folder structure

test: add login unit tests
```

---

## Code Review Guidelines

Reviewers should:

* Check code quality.
* Verify functionality.
* Suggest improvements.
* Ensure coding standards are followed.

Example review comments:

```text
Please validate empty input fields.

Consider moving credentials to environment variables.

Add comments for complex logic.
```

---

## Release Process

After major features are merged:

Create a release tag:

```bash
git checkout main
git pull origin main

git tag -a v1.0 -m "First Stable Release"

git push origin v1.0
```

Release naming convention:

```text
v1.0
v1.1
v2.0
```

---

## Branch Protection

The repository owner must enable:

* Require Pull Request before merging.
* Require review approval.
* Restrict direct pushes to main.
* Require status checks before merge.

---

## Collaboration Model Used

This project simulates a professional software development workflow involving:

* Multiple contributors
* Feature branches
* Pull Requests
* Code Reviews
* Merge Conflict Resolution
* Protected Main Branch
* Release Tagging

This workflow reflects industry-standard Git collaboration practices.
