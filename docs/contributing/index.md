---
myst:
  html_meta:
    description: "How to contribute to Charmed Apache Spark: report a problem, contribute code, or propose a change to the documentation."
---

(contributing)=
# Contribute to our docs

We welcome contributions to the Charmed Apache Spark documentation. This page explains how to report a problem, where code contributions go, and how to propose a documentation change.

## Report a problem

To report a problem with a page, select **Give feedback** at the top of that page. It opens a new GitHub issue that records which page you came from.

You can also [open an issue](https://github.com/canonical/spark-k8s-bundle/issues/new) directly.

## Contribute code

For changes to the code, follow the [contributing guide](https://github.com/canonical/spark-k8s-bundle/blob/HEAD/CONTRIBUTING.md). To set up the Python package for development, see [DEVELOPING.md](https://github.com/canonical/spark-k8s-bundle/blob/HEAD/python/DEVELOPING.md).

## Contribute to the documentation

The documentation is in the `docs/` folder of the [spark-k8s-bundle](https://github.com/canonical/spark-k8s-bundle) repository and is hosted on [Read the Docs](https://canonical-charmed-spark.readthedocs-hosted.com/).

To edit the documentation content, we recommend the following process:

1. Create a branch, either in the main repository or in a fork, from the current `track/<major>.<minor>` branch, and modify the documentation files as necessary.
2. Open a pull request against the same `track/<major>.<minor>` branch to start the review. The pull request links to a preview build.
3. Once the pull request is approved and all comments are addressed, it can be merged. Read the Docs then builds the documentation from the branch and publishes it.

The [contributing guide](https://github.com/canonical/spark-k8s-bundle/blob/HEAD/CONTRIBUTING.md) explains what we expect from a pull request. To build and check the documentation on your machine, see {ref}`contributing-local-development`.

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

```{toctree}
:hidden:

Local development <local-development>
```
