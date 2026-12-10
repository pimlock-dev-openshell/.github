<img src="https://raw.githubusercontent.com/pimlock-dev-openshell/.github/main/profile/openshell.png" alt="OpenShell" width="96">

**OpenShell extensions** add features to [OpenShell](https://github.com/ai-openshell), the safe, private runtime for autonomous AI agents. An extension can be supervisor middleware that inspects and changes a sandbox's HTTP traffic.

> [!NOTE]
> This organization is a spike of hosting extensions apart from OpenShell. It will be deleted after the spike.

### How this organization differs from ai-openshell

[ai-openshell](https://github.com/ai-openshell) holds OpenShell itself, and its core maintainers review every change there. This organization holds extensions:

- Each extension has its own repository and its own maintainers team, who review changes to its code.
- Each extension releases its own images, one line for each OpenShell minor line.
- Each extension has a designation: Example, Supported, Deprecated, or Archived. Only supported and deprecated extensions get security fixes, so check the designation before you run one.
- A core maintainer sponsors each extension. Core maintainers also review every change to an extension's CI, because CI runs on this organization's runners.

### Get started

- Find an extension in the [index](https://github.com/pimlock-dev-openshell/community#extensions)
- Read the [rules](https://github.com/pimlock-dev-openshell/community/blob/main/RULES.md) every extension follows
- Build your own from [repo-template](https://github.com/pimlock-dev-openshell/repo-template), then propose it with the [proposal form](https://github.com/pimlock-dev-openshell/community/issues/new?template=propose-extension.yml)
- For OpenShell itself, start with the [docs](https://docs.nvidia.com/openshell/latest/) and the [ai-openshell community channels](https://github.com/ai-openshell)

---

<sub>Found a security issue in an extension? Report it through that repository's Security tab, as [SECURITY.md](https://github.com/pimlock-dev-openshell/.github/blob/main/SECURITY.md) describes. Issues in OpenShell itself go to [ai-openshell/openshell](https://github.com/ai-openshell/openshell/blob/main/SECURITY.md).</sub>
