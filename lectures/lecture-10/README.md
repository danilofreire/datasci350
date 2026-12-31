# Lecture 10 - Reproducible Research and Literate Programming

In this lecture, we see why it is often hard to get the same results as a published study, how to organise a project so that other people can run your code, and how to write your first document with Quarto.

[View the slides](https://danilofreire.github.io/datasci350/lectures/lecture-10/10-quarto.html)

## Before this class

1. Install Quarto from [quarto.org/docs/download](https://quarto.org/docs/download/)
2. Run `quarto check` in the terminal. If you see an error, please let me know
3. Install the Quarto extension for VS Code

## Topics

- The reproducibility crisis, and why shared code often fails on other computers
- The reproducibility ladder: re-runnable, reproducible, reusable and replicable
- What other people need to reproduce your results: code, data, environment and documentation
- Project structure and README files. The files in `data/raw/` should never change
- Relative paths, random seeds and package versions
- Literate programming: text, code and results in the same file
- Quarto: installation, the VS Code extension, the YAML header, code chunks and chunk options

## Two studies from the slides

Reinhart and Rogoff (2010) wrote that economies shrink when public debt is above 90% of GDP, and many politicians used the paper to defend cuts in public spending. In 2013, a graduate student could not reproduce the results. The student and two co-authors found three problems. One spreadsheet formula used rows 30 to 44 instead of 30 to 49, some data were left out, and the weights were unusual. After the corrections, average growth was 2.2%, not -0.1%.

Trisovic et al. (2022) ran 9,078 R files that researchers had shared on Harvard Dataverse. 74% of them failed the first time.

## Exercise

Create a file called `weather.qmd` with a YAML header, a heading, a table, and a bar chart with its code hidden. The solution is in the appendix of the slides, with the answers to the quick questions.

## Next class

We will learn more about Markdown, PDFs, citations, `freeze`, slides, websites and parameterised reports.
