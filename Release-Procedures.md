# Releasing JWST to DMS #

_(These instructions will have to be updated when we start releasing the software publicly to PyPi.)_

The example below creates release version `0.16.0`.

It assumes you have a local clone of your fork of `https://github.com/spacetelescope/jwst` and that the `origin` points to your fork and `upstream` points the central repo.  I.e. the following (or ssh equivalents):

```
$ git remote -v
origin	        https://github.com/jdavies-st/jwst.git (fetch)
origin	        https://github.com/jdavies-st/jwst.git (push)
upstream	https://github.com/spacetelescope/jwst.git (fetch)
upstream	https://github.com/spacetelescope/jwst.git (push)
```

## Prepare `master` branch for release ##

1. Make sure you are on the `master` branch and that is is up-to-date with `upstream/master`.

       $ git status
       On branch master
       Your branch is up-to-date with 'origin/master'.
       nothing to commit, working tree clean

2. Edit `CHANGES.rst` to include the release date and add as a commit via PR.  The diff should look something like

       $ git diff
       diff --git a/CHANGES.rst b/CHANGES.rst
       index b587e63e..562b7e78 100644
       --- a/CHANGES.rst
       +++ b/CHANGES.rst
       @@ -1,5 +1,5 @@
       -0.15.2 (unreleased)
       -==================
       +0.16.0 (2020-05-04)
       +===================

   Create a PR against `upstream/master` and merge it.

## Prepare the release branch ##

If you're making a major or minor version release, then the release branch will not yet exist. If you're releasing a patch version, then a release branch will already exist. Select one of the next two sections accordingly. The following steps assume that the `spacetelescope/jwst` remote is named `upstream`, just as above.

1. Make a branch for the release. Name the branch `0.16.x`. Always use a letter at the end of the branch name so that the version number (0.16.0) can be used later as a tag.  Otherwise they will conflict.

       git checkout -b 0.16.x upstream/master

2. Push the `0.16.x` branch to `spacetelescope`.

       git push upstream

   and create a PR to the **stable** branch. _Note, that **origin** above refers to the **spacetelescope** repository._

3. After CI checks pass, merge-commit the PR into **stable**. 

4. Checkout and update the **stable** branch and tag it with the new release.

       git checkout stable
       git pull origin stable
       git tag -a "0.9.4" -m "tagging release 0.9.4"
       git push origin 0.9.4

5. If the build artifacts from the passing regression tests have been produced here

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

6. Once the email is received announcing the release and you've verified it exists in the above location, update the "Software to DMS version map" table in the repo README.rst.

7. If this is the final release for a build, an announcement email should be sent that includes all of JWST DMS, INS, and Mission Office.   This email should include the link to the SDN documentation and installations for how to install the specific build. 


### Prepare master for further development ### 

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


### Update artifactory regression test data ###

Copy the _passing_ test input and truth data from

     https://bytesalad.stsci.edu/artifactory/jwst-pipeline/dev

to a new directory named the same as the release tag under `jwst-pipeline` repo

     https://bytesalad.stsci.edu/artifactory/jwst-pipeline/0.9.4


### Bug-fix (patch) release ###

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