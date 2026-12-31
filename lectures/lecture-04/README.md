# Lecture 04 - More About the Command Line

Everything you can do to files, text, and repetitive work without ever touching a mouse.

[View the slides](https://danilofreire.github.io/datasci350/lectures/lecture-04/04-more-command-line.html)

## What we cover

- Installing command line tools with Homebrew (`brew install`)
- Managing files: `mkdir`, `touch`, `rm`, `rmdir`, `cp`, and `mv`
- Acting on many files at once with wildcards (`*`, `?`) and braces (`{}`)
- Combining commands with pipes (`|`)
- Finding files with `find`, by name or type
- Reading text with `cat`, `head`, `tail`, and `wc`
- Searching text with `grep` and replacing it with `sed`
- `nano`, for quick edits inside the terminal
- Redirects (`>`, `>>`), `for` loops, and your first shell script

## Files in this folder

`sonnets.txt` holds Shakespeare's sonnets and feeds all the text examples. `create_project.sh` is the example script, and `meals/` is used to demonstrate `grep -r` in the appendix.

## Practice

Two exercises: one builds and reorganises a small project, the other works on `sonnets.txt`. There are also two slides with quick questions to discuss in class. All the answers are in the appendix slides.

The appendix also has extra material to read at home: how to fix `man` on WSL, more ways to use `find`, `grep`, and `sed`, and a list of books and tools.

Be careful with `rm -r`, `rm -rf`, and `sed -i`. All three change or delete things immediately, with no undo and no Trash. Read the path before you press Enter.

## Before the next class

1. Work through both exercises.
2. Install Git from [git-scm.com](https://git-scm.com/downloads).
3. Create a GitHub account if you have not already.

Next time we leave the shell for version control: project structure, Git, and GitHub.

Many thanks to [Davi Moreira](https://davi-moreira.github.io) and [Simon Munzert](https://github.com/intro-to-data-science-21/lectures/tree/main) for sharing their materials, which I used as a basis for this lecture.
