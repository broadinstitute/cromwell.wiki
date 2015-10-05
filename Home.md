# Sprint Release Process

## Prepping and Releasing

* Make sure all branches for the release are merged into the `develop` branch
* Run tests locally on develop to ensure tests still pass
* Check [cromwell-dev-build](https://dsde-jenkins.broadinstitute.org/view/Cromwell/job/cromwell-dev-build/) on Jenkins to make sure it passes too
* Ensure the `build.sbt` file has the correct version.  If it does not, adjust it, commit and push to `develop`.
* Merge `develop` into `master`.
* Tag the resulting merge commit on `master` with the version number (e.g. `0.10`, `1.2.0`)
* `git push origin master`
* `git push --tags`
* This should kick off the [cromwell-prod-build](https://dsde-jenkins.broadinstitute.org/view/Cromwell/job/cromwell-prod-build/) Jenkins job.  Ensure that it completes successfully.
* On `develop`, update `build.sbt` with the next version number

## Build JAR && Updating Release Notes

* On the newly merged `master` branch, run `sbt assembly` to generate the JAR file for this release, it should be named `cromwell-<version>.jar`.
* Go to the [Cromwell Releases page](https://github.com/broadinstitute/cromwell/releases) and do **Draft a new release**.
* Fill in all the required data, write some release notes, and attach the JAR binary.

## Undo a release

Sometimes a release is completed but something small is forgotten.  To undo a release and redo it, which **only works for the latest release**, follow this process:

* on `master` branch: `git reset --hard <prior version tag>` then `git push origin master --force`
* Modify `develop` branch with changes, then redo the *Prepping and Releasing* steps.