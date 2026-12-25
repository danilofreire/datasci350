# Lecture 07 - More Git Commands, CLI and Git Practice

More Git commands: how to see what changed, correct mistakes, copy and move commits, and save work that is not ready to commit.

[View the slides](https://danilofreire.github.io/datasci350/lectures/lecture-07/07-practice.html)

## What we cover

- `git diff`, and how to read its output
- `git commit --amend`, to correct your last commit
- `git reset`, and the difference between `--soft`, the default, and `--hard`
- `git revert`, to undo a commit you have already pushed
- `git cherry-pick`, to copy one commit from another branch
- `git rebase`, to move your commits after the newest commit of `main`
- `git stash`, to save unfinished work without committing it
- `gh repo create`, to send a folder to GitHub with one command

## A rule to remember

`--amend`, `reset`, and `rebase` change the history of your repository. Use them only on commits that are still on your computer. If you have already pushed a commit, use `git revert`.

## Practice

The lecture ends with two exercises. We do the first one in class, in pairs. The second one is longer, and you can do it at home. It covers most of the Git commands in the course. The answers to both are in the appendix. Try the exercises before you look, because they are good practice for Quiz 01.

## Before the next class

1. Do the "Practice at home" exercise.
2. Run `gh auth status` to check that you are still logged in to GitHub. If you are not, run `gh auth login`, as in Lecture 06.
3. Make a list of the topics you find difficult.

Next class is the review session for Quiz 01. Bring your questions.

Many thanks to [Davi Moreira](https://davi-moreira.github.io) and [Simon Munzert](https://github.com/intro-to-data-science-21/lectures/tree/main) for sharing their materials, which I used as a basis for this lecture.
