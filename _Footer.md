# Git Commands

This document provides a list of Git commands for basic operations, branch management, log viewing, and managing remote repositories.

# Table of Contents

1. [Basic Commands](#basic-commands)
2. [Branch Management](#branch-management)
3. [Log Viewing](#log-viewing)
4. [Adding Remote Repository](#adding-remote-repository)


## Basic Commands

- **`git init`**  
  Initializes a new Git repository in the current directory.
  
- **`git add [file]`**  
  Adds a file or a set of files to the staging area.
  
- **`git commit -m "[message]"`**  
  Records snapshots of the staging area along with a descriptive message.
  
- **`git status`**  
  Displays the status of changes as untracked, modified, or staged.
  
- **`git diff`**  
  Shows file differences not yet staged.
  
- **`git diff --staged`**  
  Shows file differences between staging and the last file version.

## Branch Management

- **`git branch`**  
  Lists all local branches in the repository.
  
- **`git branch [branch-name]`**  
  Creates a new branch.
  
- **`git checkout [branch-name]`**  
  Switches to the specified branch and updates the working directory.
  
- **`git merge [branch]`**  
  Combines the specified branch’s history into the current branch.
  
- **`git branch -d [branch-name]`**  
  Deletes the specified branch.

## Log Viewing

- **`git log`**  
  Shows the commit logs.
  
- **`git log --oneline`**  
  Shows the commit logs with each commit condensed to a single line.
  
- **`git log --graph`**  
  Displays the commits in the form of a graph.
  
- **`git log --author="[name]"`**  
  Shows commits by a particular author.
  
- **`git log --since="3 days ago"`**  
  Shows commits from the last 3 days.

## Adding Remote Repository

- **`git remote add origin [url]`**  
  Adds a new remote Git repository.

- **`git push -u origin [branch-name]`**  
  Pushes the branch to the remote repository along with necessary commits and objects. Creates named branch in the remote repository if it doesn’t exist.
