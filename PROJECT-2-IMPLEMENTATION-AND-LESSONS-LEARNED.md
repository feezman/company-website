# Project 2: Feature Branch and Merge Workflow

**Difficulty:** 3/5  
**Project:** Git Hands-On Projects for DevOps Development  
**Repository:** company-website  
**Status:** Completed

---

## 1. Project Overview

This project focused on understanding and implementing Git feature branching, merging and conflict resolution through a practical company website development scenario.

A fictional company, TechNova Solutions, was used to simulate a collaborative software development environment where different developers work on independent website features without directly modifying the main branch.

The project provided hands-on experience with branch management, isolated development, branch comparison, merging, merge conflict identification and manual conflict resolution.

## 2. Project Objectives

The objectives were to practise:

1. Creating Git branches.
2. Switching between branches.
3. Making isolated changes.
4. Comparing branches.
5. Merging feature branches.
6. Understanding fast-forward and three-way merges.
7. Deleting completed branches.
8. Identifying and resolving merge conflicts.
9. Inspecting Git commit history.

## 3. Project Repository Structure

The repository was created locally using Git.

The project structure:

```text
company-website/
├── index.html
├── about.html
├── contact.html
└── README.md
```

### Description of files

| File | Description |
|---|---|
| index.html | Company homepage |
| about.html | Company information |
| contact.html | Company contact information |
| README.md | Project documentation |

The fictional company used throughout the project was TechNova Solutions.

## 4. Repository Initialization

The repository was created using:

```bash
mkdir company-website
cd company-website
git init
```

The default branch was renamed from master to main:

```bash
git branch -M main
```

The initial website files were created and populated with basic HTML content.

The initial commit was:

```text
1aef9b6 Create initial company website
```

## 5. Feature Branch Development

Two independent feature branches were created to simulate separate development tasks.

### 5.1 Homepage Feature

Branch:

```text
feature/homepage
```

Objective:

Improve the company homepage by adding a services section and a call-to-action message.

Changes included:

- Cloud Computing.
- Software Development.
- IT Infrastructure.
- Network Engineering.
- Business engagement message.

Commit:

```text
af30b60 Improve homepage content
```

The branch was compared with main using:

```bash
git diff main..feature/homepage
```

The changes were subsequently merged into main using a fast-forward merge.

### 5.2 Contact Page Feature

Branch:

```text
feature/contact-page
```

Objective:

Improve the contact page by adding company contact information and business enquiry details.

Changes included:

- Company email address.
- Company telephone number.
- Company location.
- Business enquiry information.

Commit:

```text
c4bc1ef Add contact information
```

The branch was merged into main using a three-way merge.

The merge commit was:

```text
1e3cfdf Merge branch 'feature/contact-page'
```

### 5.3 Branch Cleanup

After both feature branches were merged, they were deleted using:

```bash
git branch -d feature/homepage
git branch -d feature/contact-page
```

This demonstrated how completed feature branches can be removed while preserving their commits in Git history.

## 6. Understanding Git Merge Strategies

Two different merge behaviours were experienced during the project.

### 6.1 Fast-Forward Merge

The homepage feature branch was merged into main.

Command:

```bash
git merge feature/homepage
```

Git performed a fast-forward merge because main had not advanced independently since the feature branch was created.

Git simply moved the main branch pointer forward to the feature commit.

### 6.2 Three-Way Merge

The contact-page feature branch was merged after main had already advanced.

Command:

```bash
git merge feature/contact-page
```

Git created a merge commit to combine the independent development histories.

This demonstrated how Git uses a common ancestor and the two branch tips to combine changes.

## 7. Merge Conflict Challenge

A deliberate merge conflict was introduced to understand how Git handles competing changes to the same file.

Two branches were created from main.

### 7.1 Developer A – update-header

Branch:

```text
update-header
```

Developer A modified the homepage heading from:

Commit:
```

A small HTML closing-tag correction was also committed:

```text
9b3b4cb Fix homepage HTML head tag
```

### 7.2 Developer B – redesign-header

Branch:

```text
redesign-header
```

Developer B independently modified the same homepage heading to:

```html
<h1>Welcome to TechNova Global</h1>
```

Commit:

```text
3ab1a61 Redesign homepage header
```

### 7.3 Triggering the Merge Conflict

Developer A's branch was first merged into main:

```bash
git switch main
git merge update-header
```

Git performed a fast-forward merge.

Developer B's branch was then merged:

```bash
git merge redesign-header
```

Git reported:

```text
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

The conflict occurred because both developers modified the same line in index.html differently.

### 7.4 Understanding Conflict Markers

Git inserted conflict markers into index.html:

```text
<<<<<<< HEAD
Developer A's version
=======
Developer B's version
>>>>>>> redesign-header
```

The markers identified the competing versions of the file.

### 7.5 Manual Conflict Resolution

After reviewing both versions, Developer A's heading was retained:

```html
<h1>Welcome to TechNova Digital Solutions</h1>
```

The following were removed:

- The opening conflict marker.
- The separator marker.
- The closing conflict marker.
- Developer B's competing heading.

The corrected file was saved and staged:

```bash
git add index.html
```

The merge was completed using:

```bash
git commit -m "Resolve homepage header conflict"
```

Final merge commit:

```text
7a7c757 Resolve homepage header conflict
```

This exercise demonstrated that Git identifies conflicts but requires a developer to decide how the final content should look.

Developer B's original commit remained part of the Git history even though its heading was not retained in the final homepage.

## 8. Final Repository Verification

The final Git history was inspected using:

```bash
git log --oneline --graph --all
```

The final commit history was:

```text
7a7c757 Resolve homepage header conflict
3ab1a61 Redesign homepage header
9b3b4cb Fix homepage HTML head tag
da721f9 Update homepage header
1e3cfdf Merge branch 'feature/contact-page'
c4bc1ef Add contact information
af30b60 Improve homepage content
1aef9b6 Create initial company website
```

The final active local branch was:

```text
main
```

The final homepage heading was verified using:

```bash
grep "<h1>" index.html
```

Result:

```html
<h1>Welcome to TechNova Digital Solutions</h1>
```

The final repository status was:

```text
On branch main
nothing to commit, working tree clean
```

## 9. Git Commands Practised

| Command | Purpose |
|---|---|
| git init | Initialize a Git repository |
| git branch | List branches |
| git switch | Switch branches |
| git switch -c | Create and switch to a branch |
| git add | Stage changes |
| git commit | Record changes |
| git status | Inspect repository status |
| git diff | Compare changes |
| git merge | Merge branches |
| git branch -d | Delete a merged branch |
| git log --oneline | Display commit history |
| git log --graph --all | Visualize branching and merging |
| grep | Inspect matching content in a file |

## 10. Challenges and Lessons Learned

### Challenge 1: Branch Management

Initially, there was some confusion between creating a new branch and switching to an existing branch.

Lesson learned:

- `git switch -c` creates and switches to a new branch.
- `git switch` moves to an existing branch.
- A branch name cannot be created again if it already exists.

### Challenge 2: Understanding Merge Strategies

The project demonstrated that Git can perform different merge operations depending on the branch histories.

Lesson learned:

- Fast-forward merges move a branch pointer forward.
- Three-way merges create a merge commit when independent branch histories need to be combined.

### Challenge 3: Merge Conflict Resolution

Both developers modified the same homepage heading differently, causing Git to stop the automatic merge.

Lesson learned:

- Git cannot always determine the correct version of competing changes.
- Conflict markers identify the affected sections.
- Developers must inspect and resolve conflicts manually.
- `git add` marks the conflict as resolved.
- `git commit` completes the merge.

### Challenge 4: Command Accuracy

Some command-line errors occurred during the exercise, including incorrect command syntax and attempting to delete branches that were already absent.

Lesson learned:

Always verify the current branch and repository status before performing Git operations.

### Challenge 5: HTML Editing

An unwanted character was introduced into the HTML closing tag during editing.

Lesson learned:

Inspect file differences using `git diff` before staging and committing changes.

## 11. Key Learning Outcomes

At the end of this project, the following practical skills were developed:

1. Creating and managing independent Git branches.
2. Working on separate features without directly modifying main.
3. Comparing changes between branches.
4. Merging feature branches into main.
5. Understanding fast-forward and three-way merging.
6. Reading Git commit graphs.
7. Identifying merge conflicts.
8. Resolving conflicts manually.
9. Completing merge commits.
10. Cleaning up completed branches.

## 12. Application to DevOps Engineering

The skills practised in this project are important in collaborative DevOps environments.

Feature branching and merging are commonly used when managing:

- Application source code.
- Infrastructure as Code repositories.
- Terraform configurations.
- Kubernetes manifests.
- CI/CD pipeline configurations.
- Cloud deployment scripts.
- Shared technical documentation.

Understanding Git collaboration workflows provides a foundation for working with GitHub, GitLab and automated CI/CD pipelines.

## 13. Conclusion

Project 2 successfully demonstrated the practical use of Git branching, merging and conflict resolution through a simulated company website development workflow.

The project provided hands-on experience with independent feature development, branch comparisons, merge strategies, manual conflict resolution and repository history management.

The final repository was verified with main as the only local branch and a clean working tree.

**Project Status: Completed.**
