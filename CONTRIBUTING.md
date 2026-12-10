# Contributing

These rules apply to every repository in this organization unless the repository has its own `CONTRIBUTING.md`.

## Sign off your commits

Every commit needs a `Signed-off-by` trailer from its author, which certifies the [Developer Certificate of Origin](https://developercertificate.org/). The DCO check fails a pull request that has a commit without one.

```shell
git commit --signoff
```

To sign off commits you already made:

```shell
git rebase --signoff main
```

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/), such as `fix: reject an empty term list`.

## Pull requests

Pull requests need passing checks and an approval from a code owner before they merge. Code owners are the extension's maintainers team, named in `.github/CODEOWNERS`.

## New extensions

Propose a new extension in the [community repository](https://github.com/pimlock-dev-openshell/community/issues/new?template=propose-extension.yml). [RULES.md](https://github.com/pimlock-dev-openshell/community/blob/main/RULES.md) describes what an extension needs before it is accepted.
