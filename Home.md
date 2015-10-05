# Sprint Release Process

* Make sure all branches for the release are merged into the `develop` branch
* Run tests locally on develop to ensure tests still pass
* Check [cromwell-dev-build](https://dsde-jenkins.broadinstitute.org/view/Cromwell/job/cromwell-dev-build/) on Jenkins to make sure it passes too
* Ensure the `build.sbt` file has the correct version.  If it does not, adjust it, commit and push to `develop`.
* Merge `develop` into `master`.
* Tag the resulting merge commit on `master` with the version number (e.g. `0.10`, `1.2.0`)
* `git push origin master`
* `git push --tags`
* This should kick off the [cromwell-prod-build](https://dsde-jenkins.broadinstitute.org/view/Cromwell/job/cromwell-prod-build/) Jenkins job.  Ensure that it completes successfully.
