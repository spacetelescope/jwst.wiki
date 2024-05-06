This guide assumes that you have cloned `jwst`, and added a remote named `upstream` pointing to the central repository:
```shell
git remote add upstream https://github.com/spacetelescope/jwst.git
```

Before starting the release process, ensure that the latest [Jenkins regression test run for the `main` / `master` branch](https://plwishmaster.stsci.edu:8081/blue/organizations/jenkins/RT%2FJWST/activity) has passed successfully.

# 1. Update metadata in the `main` / `master` branch

1. Edit the change log `CHANGES.rst`; in the entry corresponding to your intended release (`a.b.c (unreleased)`), change `unreleased` to the current date in `YYYY-MM-DD` format. Also add a new change log entry above, with the format `a.b.d (unreleased)`.
   ```diff
   +0.16.1 (unreleased)
   +===================
   +
   +
   +
   -0.16.0 (unreleased)
   +0.16.0 (2020-05-04)
   ===================
   ```

2. Update the `Software vs DMS build version map` section of `README.md` to show the latest release version, date, and the `CRDS_CONTEXT` this release is being currently tested with (this is usually the current operational context: `crds list --operational-context`).

3. Update the release version and date in `CITATION.cff`, and add any new contributors.

4. Make sure dependencies in `pyproject.toml` are updated. In particular, ensure that `crds`, `stcal`, `stdatamodels`, and `stpipe` include their newest tested versions, and exclude any older versions with incompatible API.

> [!IMPORTANT]
> If `stcal` and `stdatamodels` have new updates that change the API used by `jwst`, make sure to use the relevant reference files on Artifactory when testing.

> [!CAUTION]
> **PyPI will reject any submission with Git dependencies in its metadata** (i.e. `git+https://github.com/spacetelescope/stcal.git@main`). Dependencies **must** be defined against a released version available on PyPI (i.e. `stcal>=1.5.0`).

5. Update the `requirements-sdp.txt` file, as per its commented instructions.

6. Commit your changes, make a PR, and merge to `main` / `master` on `spacetelescope/jwst`.

If this release is a cherry-picked patch to an release branch, make the changes on the `master` branch first, then cherry-pick and modify as needed over to the release branch. Note that cherry-picked release branches may also need to change `JenkinsfileRT`, so artifact publication happens when then regression tests pass.

# 2. Create or update the release branch

If you're making a major or minor version release, then the release branch will not yet exist. If you're releasing a patch version, then a release branch will already exist. Select one of the next two sections accordingly.

## New major / minor version

1. Fetch and checkout the upstream `main` / `master`:
   ```shell
   git fetch --all --tags
   git checkout -t upstream/master
   ```

2. Inspect the log to ensure that no commits have snuck in since your change log update:
   ```shell
   git log
   ```

3.  Create a new release branch. The name of the release branch should share the major and minor version of your release version, but the patch version should be `x`. For example, when releasing `1.8.0`, name the branch `release/1.8.x`.
   ```shell
   git checkout -b release/a.b.x
   ```

4. Push the branch to the upstream remote:
   ```shell
   git push -u upstream HEAD
   ```

## Patch release of an existing major / minor version

In the case of a patch release, the release branch will already exist.

1. Checkout and freshen release branch (this assumes that your local branch is already tracking `upstream/release/a.b.x`):
   ```shell
   git checkout release/a.b.x
   git pull
   ```

2. Cherry-pick relevant commits from `main` / `master` that should be included in the patch release (including the new changelog commit):
   ```shell
   git cherry-pick ...
   ```

> [!TIP]
> Alternatively, you can pull **all** changes from `master` into the release branch:
> ```shell
> git fetch upstream
> git pull upstream master
> ```

3. Push updates to the upstream remote:
   ```shell
   git push upstream HEAD
   ```

> [!WARNING]
> If the release branch has diverged from `master`, you will have to run the regression tests on the release branch and have them pass to be able to do the automated release to DMS (see the DMS release section below for details). Additionally, you should tag `main` / `master` with a development tag (i.e. `1.8.9dev`) so the locally-installed version shows correctly.

#### Tips for `git cherry-pick`

Say a bug needs to be fixed in `0.16.0`, and is also present in `master`.

1. Fix the bug on `master` through a PR. Merge it and get the hash of the commit. As an example, let's say the commit hash is `f41120e`.

2. Cherry pick all commits that need to be included in the patch release.
   ```shell
   git cherry-pick -x f41120e
   ```

3. If there are conflicts, resolve them before you continue with other commits. In general, start with the oldest commit so that conflicts are minimized.

> [!TIP]
> Sometimes a commit is a merge commit with more than one parent. In that case, the above command will fail with an error message:
> ```
> error: Commit f41120e is a merge but no -m option was given.
> fatal: cherry-pick failed
> ```
> This [discussion](https://stackoverflow.com/questions/12626754/git-cherry-pick-syntax-and-merge-branches) might be helpful.
>
> To resolve this, look at the parents of the commit and choose which one is the ancestor:
> ```shell
> git cherry-pick -x -m 1 f41120e
> ```
> (this tells `git` to use the first parent)

4. Use `git show` to verify which changes are going into the release branch.

# 3. Review the release branch's latest automated test run

The creation or update of the release branch should have triggered a CI job on GitHub actions. Find the latest build on the release branch in the `Actions` tab:
https://github.com/spacetelescope/jwst/actions/workflows/ci.yml

# 4. Tag the desired release commit with the release version

At this point, you should have the release branch checked out and ready to tag.

1. Create an annotated tag with a name that matches your intended release:
   ```shell
   git tag -a a.b.c -m "JWST DMS Build x.y"
   ```

2. Push the new tag to the upstream remote:
   ```shell
   git push upstream a.b.c
   ```

# 5. Update the stable branch to point to the new tag

The `stable` branch points to the latest official release of `jwst`. If the current release has become the latest, then the next step is to rewrite the stable branch to point our new tag. The purpose of the `stable` branch is to be able to point the documentation on RTD to the latest release, as well as the latest commit on the main branch.

```shell
git checkout stable
git reset --hard a.b.c
git push upstream stable --force
```

# 6. Publish to `test.pypi.org`

This step is optional, but it is a good smoke check, especially if there have been any changes to the install procedure (i.e. `setup.py`, `pyproject.toml`) since the last release, or any changes to `README.md` or anything else that gets included in `description` in `pyproject.toml`.

This step requires permissions to write to `test.pypi.org` for `jwst`.

Before proceeding, you will need the `twine` and `build` packages:
```shell
pip install twine build
``` 

1. Checkout the release tag, clean the directory, and make sure umask and permissions are set correctly:
   ```shell
   git checkout a.b.c
   git clean -xdf
   umask 0022
   chmod -R a+Xr .
   ```

2. Check the package setup and create the package sdist and wheel:
   ```shell
   python -m build .
   ```

3. Upload the package to PyPi's test server (you need an account and be added as maintainer):
   ```shell
   twine check --strict dist/*
   twine upload --repository testpypi dist/*
   ```

4. Check that it looks good on [the test server](https://test.pypi.org/project/jwst/). Make sure it installs without errors in a new environment:
   ```shell
   pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple jwst[test]==a.b.c
   pip install pytest-xdist
   ```

5. Run the tests on the installed package. Change to a directory that does not contain the `jwst` source and confirm that tests pass on the installed package.
   ```shell
   pushd /
   pytest -n auto --pyargs jwst
   popd
   ```

6. If the package looks good on test.pypi.org and installs OK and the tests pass, then proceed.

# 7. Make a GitHub release and publish the package to PyPI

## Create a new GitHub release

1. Visit the [`spacetelescope/jwst` repository's releases page](https://github.com/spacetelescope/jwst/releases).

2. Click [Draft a new release](https://github.com/spacetelescope/jwst/releases/new).

3. Select the existing tag that you just created and pushed, and title the release `JWST Build x.y rcN`, where `N` is the current release candidate for DMS (we can always remove the `rcN` part from the title later if this turns out to be the final release).

5. `Publish` the release.

## Validate that the package did publish to PyPI

Publishing the GitHub release should trigger [an automated workflow that should build the wheel and source distribution and publish the package to PyPI](https://github.com/spacetelescope/jwst/actions/workflows/publish-to-pypi.yml). 

After this workflow completes, you can confirm that the new release appears on PyPI:
https://pypi.org/project/jwst/#history

Additionally, you can test installing the new version with `pip`:
```shell
pip install jwst==a.b.c
```

# 8. Prepare `main` / `master` for further development

1. Make sure `CHANGES.rst` has a section for the next release.

2. Remove requirements from `requirements-sdp.txt`.

3. **If the commit with the release tag is not on `main` / `master`**, you should tag the next commit on `main` / `master` with a development tag (i.e. if we just released version `1.2.1` on `release/1.2.x`, the development tag should be `1.2.1.dev` on the `main` / `master` commit directly after the divergence). This allows `setuptools-scm` to show the correct version when installing the package locally (`pip install .`).
   ```
   git fetch upstream
   git checkout upstream/master
   git tag -a a.b.c.dev -m "development tag after divergence"
   git push upstream a.b.c.dev
   ```

# 9. Deliver the release to DMS

If the tagged commit is on the `main` / `master` branch, skip the next section and go to **Run the `JWSTDP` Jenkins job**, below.

### If the tagged commit is on the release branch (cherry-picked or pulled from `main` / `master`)

If you are making a patch release that required cherry-picking onto the release branch, **run the regression tests on that release branch and make sure they pass** so that the build artifacts are created with the correct environment.

1. Use the `Configure` button (the gear icon) on the [`RT / JWST` regression test job on `plwishmaster`](https://plwishmaster.stsci.edu:8081/job/RT/job/JWST), go to the `Pipeline` section, and change the target branch from

   ```
   Branch Specifier (blank for default): */master
   ```

   to the tag

   ```
   Branch Specifier (blank for default): tags/a.b.c
   ```

2. Automatic publication to Artifactory of the [build artifacts](https://bytesalad.stsci.edu/artifactory/jwst-pipeline-results/*stable*.txt) only happens when running from the `RT / JWST` job on the `main` / `master` branch. To allow it to publish from a release branch, remove this line in `JenkinsfileRT` from the release branch:
   ```
   jobconfig.publish_env_filter = "spacetelescope/master"
   ```

3. Click the `Build with Parameters` button (the play icon) and set the following parameters:
   - `env`: if the regression test suite for this patch has not diverged from master, use the default (`dev`). Otherwise, use the correct `a.b.c` snapshot on Artifactory.
   - `PYTEST_ARGS`: this parameter can be used to target the build towards tests that need to be "okified", to quickly run them. 
> [!WARNING]
> If you use `-k some_test_pattern`, you should also add `--no-cov` to avoid uploading a coverage report.

4. **Go back to `Configure` and switch the branch back to `*/master` for subsequent jobs.**

### Run the `JWSTDP` Jenkins job

1. Check the [Artifactory results directory](https://bytesalad.stsci.edu/artifactory/jwst-pipeline-results) for build artifacts from the passing regression tests (`*stable*.txt`).

2. If the regression tests have not passed, you will have to trawl `jwcalibdev` and `boyle` (currently) to get the linux and MacOS build artifacts. Current locations (which get wiped daily) are

   ```
   jwcalibdev:/data1/jenkins/workspace/RT/JWST/clone/*stable*.txt
   boyle:/users/iraf/build/boyle/workspace/RT/JWST/clone/*stable*.txt
   ```

   And push these up to Artifactory at

   ```
   https://bytesalad.stsci.edu/artifactory/jwst-pipeline-results/
   ```

   The release job will edit the requirements files so that `jwst` will have the specified tag (instead of the git hash from the regression tests run), and it will populate the [new release here](https://github.com/astroconda/astroconda-releases/tree/master/jwstdp).

3. Run the [Jenkins JWSTDP release job](https://plwishmaster.stsci.edu:8081/job/Releases/job/JWSTDP), adding yourself to the `notification_recipients`. Contact Nadia Dencheva if there are any problems.

4. If this is the final release for a build, an announcement email should be sent that includes all of JWST DMS, INS, and Mission Office. This email should include the link to the SDN documentation and installations for how to install the specific build. 

# 10. Update Artifactory regression test data

Go to the [Artifactory web interface](https://bytesalad.stsci.edu/ui/repos/tree/General/jwst-pipeline) and copy the **passing** test input and truth data from

```
jwst-pipeline/dev
```

to a new directory named the same as the release tag

```
jwst-pipeline/a.b.c
```

[[images/bytesalad_copy_dev.png]]

[[images/bytesalad_copy_dev2.png]]

# 11. Update CRDS `CALVER` and `CRDSCFG`

CRDS maintains a reference file, `CALVER`, and metadata that are tied to JWST software releases. Review the two substeps that are part of the [CRDS S/W Release Process](https://innerspace.stsci.edu/pages/viewpage.action?pageId=186183604). If either require updates due to a JWST release, file a CCD issue to update CRDS as needed. 

The two subseps are:
- [Update SYSTEM `CALVER` reference file / AUI web service](https://innerspace.stsci.edu/pages/viewpage.action?pageId=155585055)
- [Update SYSTEM `CRDSCFG` CRDS repro metadata](https://innerspace.stsci.edu/display/CRDS/Updating+the+SYSTEM+CRDSCFG+repro+metadata)
