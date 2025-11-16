Welcome to the ZodArt wiki!

# Release steps

* Create a branch named `release/v<version>` e.g. `release/v0.3.0`
* Update `CHANGELOG.md`
* Update version in `pubspec.yaml`
* Update MILESTONE BADGE at `README.md` for the next version `https://img.shields.io/github/milestones/progress-percent/zzundalek/zodart/2?logo=rocket`
* Test pub.dev dry run deploy using `rps deploy dry`
* Create PR named `release/v<version>` e.g. `release/v0.3.0` and merge to `main` branch (**don't delete the release branch yet**)
* Pull main and create a signed tag e.g. `git tag -s v0.3.0 -m "Release version 0.3.0"`
* Push the signed release tag: `git push origin v0.3.0`
* Deploy to **pub.dev** using `rps deploy pub`
* Create a PR from **the release branch** to `develop` named `v<version> to develop` e.g. `v0.3.0 to develop` and merge
* Check the deployed package at [pub.dev](https://pub.dev/packages/zodart)
* Delete the release branch
* Close the milestone on GitHub and pull all changes