# DATASCI 350 - Data Science Computing

## Course Description

Welcome to [DATASCI 350](https://github.com/danilofreire/datasci350)! This course
introduces key tools in modern data science, with a focus on reliable and
reproducible work. We start with the
[command line](https://en.wikipedia.org/wiki/Command-line_interface), version
control with [Git](https://git-scm.com/) and [GitHub](https://github.com/), and
reproducible reports with [Quarto](https://quarto.org/) and
[Jupyter Notebooks](https://jupyter.org/). You will then work with language
models: first running one on your own laptop with [Ollama](https://ollama.com/),
then calling hosted models from Python, and finally building a small retrieval
system over your own documents. We will rent machines in the cloud with
[Amazon Web Services](https://aws.amazon.com/), collect data from web APIs with
[requests](https://requests.readthedocs.io/), and query and process it at scale
with [DuckDB](https://duckdb.org/) and [Dask](https://www.dask.org/). We finish
with dependency management, virtual environments, and containers with
[Docker](https://www.docker.com/).

## Contact Information

- Instructor: [Danilo Freire](https://danilofreire.github.io/)
  - Email: [`danilo.freire@emory.edu`](mailto:danilo.freire@emory.edu)
  - Office hours: By appointment at any time (online or in person)
- Teaching assistant: Joe Xia ([`joe.xia@emory.edu`](mailto:joe.xia@emory.edu))

## Learning Outcomes

By the end of this course, students will be able to:

- Use the command line to manage files, directories, and scripts
- Track changes and collaborate on code with Git and GitHub
- Create reproducible reports and presentations with Quarto
- Run local and hosted language models and call them from your own code
- Run code on cloud servers with Amazon Web Services
- Collect data from web APIs and query it with SQL in DuckDB
- Speed up data processing with parallel computing
- Package projects with virtual environments and Docker containers

## Repository Structure

This repository is organised as follows:

- [`assignments/`](https://github.com/danilofreire/datasci350/tree/main/assignments): Contains all course assignments
- [`lectures/`](https://github.com/danilofreire/datasci350/tree/main/lectures): Includes lecture materials and code
- [`tutorials/`](https://github.com/danilofreire/datasci350/tree/main/tutorials): Step-by-step guides for the tools used in the course
- [`grades/`](https://github.com/danilofreire/datasci350/tree/main/grades): Reusable Python script for computing final grades from a Canvas CSV export, applying the syllabus weights and 11-band rubric. Student data is excluded from version control via a folder-level `.gitignore`.
- [`README.md`](https://github.com/danilofreire/datasci350/blob/main/README.md): This file, providing an overview of the course and repository
- [`syllabus.pdf`](https://github.com/danilofreire/datasci350/blob/main/syllabus/syllabus.pdf): Course syllabus in PDF format

The course website is available at <https://danilofreire.github.io/datasci350/>.

## Website

The site is a Quarto website project in this repository. The `.qmd` files at the root, in `tutorials/` and in `lectures/` render into `docs/`, which GitHub Pages serves from the `main` branch. To update the site:

```bash
QUARTO_PYTHON=~/miniconda3/bin/python3 quarto render
git add docs _freeze
git commit -m "docs(website): describe the change"
git push
```

Pushing to `main` publishes the site. Python decks use Quarto's freeze, so code only re-runs when its source changes; commit `_freeze/` together with `docs/`.

## Downloading the Repository

The quickest way to download the course materials is a **shallow clone**, which fetches only the current files without the full history of past changes. This keeps the download small and works well on slow connections:

```bash
git clone --depth 1 https://github.com/danilofreire/datasci350.git
```

If you would like the complete history (for example, to see how the materials evolved over the semester), omit the flag:

```bash
git clone https://github.com/danilofreire/datasci350.git
```

The full clone takes longer and uses more disk space, but it is not required for the course.

### Updating Your Copy

When new lectures or fixes are added, pull the latest changes from inside the repository folder:

```bash
cd datasci350
git pull
```

This works the same way on shallow and full clones.

## Getting Help

If you encounter any issues with the course materials or have questions about the content, please:

1. Check the [course syllabus](https://github.com/danilofreire/datasci350/blob/main/syllabus/syllabus.pdf) and this README for relevant information
2. Review the [lecture materials](https://github.com/danilofreire/datasci350/tree/main/lectures) and [tutorials](https://github.com/danilofreire/datasci350/tree/main/tutorials) in the repository
3. Consult with your classmates or post in the [course discussion forum](https://github.com/danilofreire/datasci350/discussions)
4. Schedule an appointment with the instructor

## Contributing to the Repository

While this repository is primarily maintained by the course instructor, everyone is welcome to contribute. Please feel free to suggest improvements or report issues by [opening a GitHub issue](https://github.com/danilofreire/datasci350/issues), [submitting a pull request](https://github.com/danilofreire/datasci350/pulls), [creating a discussion post](https://github.com/danilofreire/datasci350/discussions), or [contacting the instructor directly](mailto:danilo.freire@emory.edu).

## License

This repository is licensed under the [MIT License](https://github.com/danilofreire/datasci350/blob/main/LICENSE.qmd). You are free to use, modify, and distribute the materials as needed, with appropriate attribution to the original source.

-----

We look forward to an engaging and productive semester! Good luck, and happy coding! :smiley:
