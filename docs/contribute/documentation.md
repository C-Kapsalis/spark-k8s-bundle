
(contribute-documentation)=
# Documentation

The documentation is in the `docs/` folder of the [spark-k8s-bundle](https://github.com/canonical/spark-k8s-bundle) repository and is hosted on [Read the Docs](https://canonical-charmed-spark.readthedocs-hosted.com/).

## Propose a change

To edit the documentation content, we recommend the following process:

1. Create a branch, either in the main repository or in a fork, from the current `track/<major>.<minor>` branch, and modify the documentation files as necessary.
2. Open a pull request against the same `track/<major>.<minor>` branch to start the review. The pull request links to a preview build.
3. Once the pull request is approved and all comments are addressed, it can be merged. Read the Docs then builds the documentation from the branch and publishes it.

The [contributing guide](https://github.com/canonical/spark-k8s-bundle/blob/HEAD/CONTRIBUTING.md) explains what we expect from a pull request.

## Build and preview

You need `git`, `make` and Python 3 with the `venv` module. Clone the repository and go to the `docs/` folder:

```bash
git clone https://github.com/canonical/spark-k8s-bundle.git
cd spark-k8s-bundle/docs
```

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

## Terminology

Use product names as described on the {ref}`Trademarks <explanation-trademarks>` page.

### Kubernetes terminology

When documenting Kubernetes concepts, follow the [Kubernetes Documentation Style Guide](https://kubernetes.io/docs/contribute/style/style-guide/#use-upper-camel-case-for-api-objects) for API object capitalization:

- **Use UpperCamelCase** (PascalCase) when referring specifically to Kubernetes API objects: Pod, Service, Namespace, ConfigMap, Secret, Ingress, Deployment, Node, etc.
- **Use lowercase** when generally discussing the concept or referring to instances in prose.

For example, "The Pod object contains a `hostPath` field" (API reference) vs "the pod is running on node-1" (general discussion).

Special cases:

- **kubeconfig**: Use lowercase when referring to the configuration file (e.g., "update the kubeconfig file").
- **KUBECONFIG**: Use uppercase when referring to the environment variable.
- **Product names**: Capitalize properly (e.g., "Azure Kubernetes Service", "Amazon Elastic Kubernetes Service").
