This page describes the release process for artifacts in this repository. The term release here refers to

* Testing content and when passed tag the repository
* Release docker containers for all artifacts

All docker artifacts are listed at: https://github.com/orgs/eclipse/packages?repo_name=kuksa.val.feeders

## Release Preparations

* Make sure that wanted versions of KUKSA.val components have been released (Databroker, kuksa-client pypi package and so on).
See [KUKSA.val release process](https://github.com/eclipse/kuksa.val/wiki/Release-Process)

A suggested approach when it is time to release a kuksa.val.feeder component is to:

* Make sure that a stable new `kuksa-client`exists in [pypi](https://pypi.org/project/kuksa-client/#history).
* Adapt all `requirements.in`, `requirements.txt` so they use the official version, for example `kuksa-client ~= 0.4.0` to assure that only `0.4` version can be used. Alternativetely we can keep `> 0.3` if we like to allow also even newer kuksa-clients, like `0.5`, but then we should anyway regenerate `requirements.txt` (with `pip-compile requirements.in` instead of `pip-compile --pre requirements.in`) to include an official version.
* Review all *.in/*.txt-files; check if there is a need to do any update in dependencies. In the future check for known vulnerabilities
* Remove all `--pre` statements from e.g. Dockerfile to make sure that not we by mistake get pre-releases. (*This should not be a problem for kuksa-client if we use strict versioning, but may be a problem for other packages*)

### Known files to update

Preferred kuksa-client dependency criteria is:

* `>=X.YaN` during development if we cannot use last released version, remeber to add `--pre` where needed
* `>=X.Y` for master/main if using latest seems to work. Might be good for actual development on master/main
* `==X.Y.Z` for releases, so that we can rebuild the same.

This means - for a release we first change to a fix version, test, tag and release. Then we may change to a `>=`dependency.

File |  What to do
-----|----------------
`*.txt, *.in` | Search for `kuksa-client` and update version
`*.in` | Regenerate `*.txt` with `pip-compile --pre requirements.in` or `pip-compile requirements.in`
`Dockerfile` | Search for `pip install` and `pip3 install` and add/remove `--pre` as needed for installation of `requirements.txt`




## Test

TODO: Add acceptance criteria

## Tag repo

TODO: Describing version guidelines, when to increment major/minor version

## Create Docker releases

TODO: Describe

## Docker Version Matrix

Component   | main | tagged | latest | other
------------|------|--------|------- |------
dbc2val | yes | yes | no | no
gps     | yes | no | no | pr-34
someip-feeder | no | no | yes (on latest main) | edge, sha...
csv-provider | yes | no | no
