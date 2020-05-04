_(These instructions will have to be updated when we start releasing the software publicly to PyPi.)_

We assume you have a local clone of your fork of `https://github.com/spacetelescope/jwst` and that `origin` points to your fork and `upstream` points the central repo.  I.e. the following (or ssh equivalents):

```
$ git remote -v
origin	        https://github.com/jdavies-st/jwst.git (fetch)
origin	        https://github.com/jdavies-st/jwst.git (push)
upstream	https://github.com/spacetelescope/jwst.git (fetch)
upstream	https://github.com/spacetelescope/jwst.git (push)
```

## Prepare master branch for release

These steps should be undertaken on the master branch:

1. Update `CHANGES.rst` to have the correct release version and date.  Change "unreleased" next to the intended release to the current date in YYYY-MM-DD format.

2. Create a PR against `upstream/master` and merge it.

## Prepare the release branch

If you're making a major or minor version release, then the release branch will not yet exist. If you're releasing a patch version, then a release branch will already exist. Select one of the next two sections accordingly. The following steps assume that the `spacetelescope/jwst` remote is named `upstream`, just as above.

### Major or minor version release

1. Update pointer to `master`:

       $ git fetch upstream
       $ git checkout master
       $ git pull upstream master

2. Verify that the last commit in the log is as expected:

       $ git log

3. Create a new release branch. The name of the release branch should share the major and minor version of your release version, but the patch version should be x. For example, when releasing `0.15.0`, name the branch `0.`5.x`.

       $ git checkout -b a.b.x upstream/master

4. Push the branch to the upstream remote.

       $ git push -u upstream HEAD

4. Travis should notice the new branch and run the tests [here](https://travis-ci.org/github/spacetelescope/jwst/builds). Wait until the build passes before proceeding.

### Patch release

In the case of a patch release, the release branch will already exist.

1. Checkout and freshen release branch (this assumes that your local branch is already tracking upstream/a.b.x):

       $ git checkout a.b.x
       $ git pull

2. Cherry-pick relevant commits from master that should be included in the patch release (including the new changelog commit):

       $ git cherry-pick ...

3. Push updates to the upstream remote:

       $ git push upstream HEAD

Travis should notice the updated branch and run the tests. Wait until the build passes before proceeding.


A bug needs to be fixed in 0.9.4. It is also present on master. i.e. in the future 0.10.0. 

Fix the bug on "master" through a PR and get the hash of the commit. As an example, let's say the commit hash is `f41120e`.

1. Start by creating a branch for the bug fix from the release branch.

       git checkout -b 0.9.5_patch origin/0.9.x

2. Cherry pick all commits that need to be included in the patch release.

       git cherry-pick -x f41120e


If there are conflicts resolve them before you continue with other commits. In general start with the oldest commit so that conflicts are minimized.

Sometimes a commit is a merge commit with more than one parent. The above command will fail with an error message:

```
error: Commit f41120e is a merge but no -m option was given.
fatal: cherry-pick failed
```
This discussion is helpful:

https://stackoverflow.com/questions/12626754/git-cherry-pick-syntax-and-merge-branches

In this case look at the parents and choose which one is the ancestor. The command then is

```
git cherry-pick -x -m 1 f41120e
```

This tells git to use the first parent.

Use `git show` to verify what changes are going in the branch.

After all commits are cherry-picked on the patch branch follow the usual procedure to merge the 0.9.5_patch branch into the release 0.9.x branch. Then make a PR and merge 0.9.x into "stable" and tag stable with the new tag - "0.9.5"


## Create the release tag

At this point, you should have the release branch checked out and ready to tag.

1. Create an annotated tag with a name that matches your intended release:

       $ git tag -a a.b.c -m "Tagging a.b.c release"

2. Push the new tag to the upstream remote:

       $ git push upstream a.b.c

## Maintain the stable branch (if necessary)

The `stable` branch points to the latest official release of asdf.  If the current release has become the latest, then the next step is to rewrite the stable branch to point our new tag.

```
$ git checkout stable
$ git reset --hard a.b.c
$ git push upstream stable --force
```

## Make the official release to DMS

1. If the build artifacts from the passing regression tests have been produced here

       https://bytesalad.stsci.edu/artifactory/jwst-pipeline-results/*stable*.txt

   then one can do the delivery by running this Jenkins JWSTDP release job

       https://plwishmaster.stsci.edu:8081/job/Releases/job/JWSTDP/build?delay=0sec

   Just put the tag in the top box and hit the BUILD button.  Add yourself to the "notification_recipients" if you're not already there.  If there are any problems, contact Matt Rendina.

   If the regression tests have not passed, you will have to trawl `jwcalibdev` and `boyle` (currently) to get the linux and MacOS build artifacts.  Current locations (which get wiped daily) are

       jwcalibdev:/data1/jenkins/workspace/RT/JWST/clone/*stable*.txt
       boyle:/users/iraf/build/boyle/workspace/RT/JWST/clone/*stable*.txt

   And push these up to Artifactory at

       https://bytesalad.stsci.edu/artifactory/jwst-pipeline-results/

   And then run the Jenkins JWSTDP release job as above.

   The release job will edit the requirements files so that `jwst` will have the specified tag (instead of the git hash from the regression tests run), and it will populate the new release at

       https://github.com/astroconda/astroconda-releases/tree/master/jwstdp

   And it will send out an email to "notificaiton_recipients" listed in the Jenkins JWSTDP release job.

2. Once the email is received announcing the release and you've verified it exists in the above location, update the "Software to DMS version map" table in the repo README.rst.

3. If this is the final release for a build, an announcement email should be sent that includes all of JWST DMS, INS, and Mission Office.   This email should include the link to the SDN documentation and installations for how to install the specific build. 


## Prepare master for further development

1. Create a new branch for updating change log for the next release and push it to master.  The diff should look like this

       $ git diff
       diff --git a/CHANGES.rst b/CHANGES.rst
       index e8771c7b..d7fac87e 100644
       --- a/CHANGES.rst
       +++ b/CHANGES.rst
       @@ -1,3 +1,8 @@
       +0.9.5 (Unreleased)
       +==================
       +
       +
       +
        0.9.4 (2019-11-11)
        ==================

   and make a PR.  Merge.

2. Switch to the master branch

       git checkout master

3. Tag **master** for further development. The suggested tag is the next version, followed by `.dev`.

       git checkout master
       git tag -a "0.9.5.dev" -m "tagging for further development"
       git push origin 0.9.5.dev


## Update artifactory regression test data

Copy the _passing_ test input and truth data from

     https://bytesalad.stsci.edu/artifactory/jwst-pipeline/dev

to a new directory named the same as the release tag under `jwst-pipeline` repo

     https://bytesalad.stsci.edu/artifactory/jwst-pipeline/0.16.0

[[images/bytesalad_copy_dev.png]]

[[images/bytesalad_copy_dev2.png]]

## CRDS-related Updates ##

CRDS maintains a reference file, CALVER, and metadata that are tied to JWST software releases. Review the two substeps that are part of the [CRDS S/W Release Process](https://innerspace.stsci.edu/pages/viewpage.action?pageId=186183604). If either require updates due to a JWST release, file a CCD issue to update CRDS as needed.  The two subseps are:

- [Update SYSTEM CALVER reference file / AUI web service](https://innerspace.stsci.edu/pages/viewpage.action?pageId=155585055)
- [Update SYSTEM CRDSCFG CRDS repro metadata](https://innerspace.stsci.edu/display/CRDS/Updating+the+SYSTEM+CRDSCFG+repro+metadata)

## Releasing JWST on PyPi (when the time comes) ##

To release a package on PyPi:

1. Checkout the release using the release tag, clean the directory, make sure umask and permissions are set correctly:

```
git checkout 0.9.4
git clean -xdf
umask 0022
chmod -R a+Xr .
```

Create the package sdist and wheel

```
python -m pep517.build .
```

Use twine to upload to PyPi (make sure credentials are correct)

```
twine upload dist/*
```

**Note (optional)**: Before uploading to PyPi you may want to test the package by uploading to the testpypi server.
```
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```
Both `pypi` and `test.pypi` require a maintainer account.