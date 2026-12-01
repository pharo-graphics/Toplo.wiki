## In Short

The following are the conventions for tags and branches for this repository.

**Release tags**: Usual semantic versioning convention prefixed with a "v". Users depend on them. Only releases are stable.

**Long-term** branches:
- `dev` branch is the development branch: the default target for contributions (pull requests). It is not necessarily stable. Load it only for development.
- `PharoXX` are preview branches for each Pharo version. Load them from Pharo. (World Menu -> Library -> Load Toplo and Bloc)

**Short-term** branches:
- CamelCased named branches, for features
- Iceberg-generated issue branch names

**Dependencies**: `BaselineOfToplo` names a release tag for each dependency, never a branch.

## Details

**Users**. Users depend on our release tags. Users load `dev` only to develop Toplo.

**Releases**. To have repeatable builds, released versions must only depend on fixed versions. A fixed version is either a git tag, or a git commit id. The latter is only a last resource; only if it is too hard to create a tag in the other repository, because we cannot control.

**Versions on Pharo 15**. Pharo 15 resolves dependencies with Metacello's minimal version selection (MVS). MVS needs versions, so a branch name is not allowed in the baseline. To update a dependency, change its tag in `BaselineOfToplo`. A weekly job (`metacello-upgrades.yml`) opens or updates an issue when newer versions of the dependencies exist.

**Pharo 14**. Pharo 14 has no MVS. Its builds keep the smalltalkCI workflow.

**Testing against dependency branches**. Pharo 15 CI runs two builds:
- Dev build: Toplo from the checkout in dev mode, with its dependencies at the versions the baseline asks for. Its errors and test failures fail the pull request.
- Integration build: Toplo, Bloc, Album and Alexandrie in dev mode, at their `dev` branches. It shows early when upstream breaks Toplo. It is not required for merging.

Known limitation: in the integration build, XMLParser stays at its release, because Bloc's `dev` branch asks for XMLParser `master`.

**Contribution workflow**. Contributors are free to create branches either on their own forks, or on the main repository following the short-term branches convention described above. They submit a PR to `dev` branch when the contribution is ready for review. The integrators have the responsibility to review/merge/reject it. After merge, the changes are evaluated in action. At release time, `dev` is tagged and the tag becomes the stable version.
