---
myst:
  html_meta:
    description: "How to build, preview and check the Charmed Apache Spark documentation on your own machine."
---

(contributing-local-development)=
# Local development

This page explains how to build, preview and check the documentation on your own machine before you open a pull request.

## Prerequisites

You need `git`, `make` and Python 3 with the `venv` module.

## Get the documentation

Clone the repository and go to the `docs/` folder:

```bash
git clone https://github.com/canonical/spark-k8s-bundle.git
cd spark-k8s-bundle/docs
```

## Build and preview

To build the documentation and serve it locally, run:

```bash
make run
```

The first run creates a Python virtual environment in `docs/.venv` and installs the dependencies. When the build finishes, open `http://127.0.0.1:8000` in your browser. The preview rebuilds when you save a file.

To build the documentation once, without serving it, run `make html`.

## Check your changes

Run the checks before you open a pull request:

```bash
make spelling    # spelling
make woke        # inclusive language
make linkcheck   # links
make lint-md     # Markdown style
```

If the spelling check flags a correct word, such as a product name, add it to `docs/.custom_wordlist.txt`.

To see all available commands, run `make help`.
