# Branching strategy
Here's an overview of what work to do on what branches.
## Master branch (`master`)
Don't do any direct work on this branch. The code on this branch should always be the most recently released version.
## Development branch (`develop`)
This is the branch that's going to be the next major release. Avoid doing work directly on this branch. It's allowed for small fixes.
## Feature branch (`feature/your-feature-here`)
Feature branches is where most development should take place. When starting a new feature, branch a new branch from the `develop` branch and pick an appropriate name, prefixed with `feature/`
## Hotfix branch (`hotfix/0.1.1`)
Hotfix branches are for fixing (critical) bugs on versions that have already been released. Hotfix branches should be branched from `master` and use the version number of the hotfix. Example: if `master` is version 0.1, then your hotfix branch should be `hotfix/0.1.1`.
