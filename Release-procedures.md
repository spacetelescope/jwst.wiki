## Releasing JWST to DMS (no public releases yet) ## 

_(These instructions will have to be updated when we start releasing the software publicly.)_

Releases are prepared on release branches. When done the branch is merged with the **stable** branch via a Pull Request (PR).

The example below creates a hypothetical release version _0.9.4_.

Clone the main jwst (this) repository.

  `git clone git@github.com:spacetelescope/jwst.git`

### Prepare the release branch ### 

1. Make sure you are on the **master** branch. Make a branch for the release. Name the branch **0.9.4x**. Always use a letter at the end of the branch name so that the version number (0.9.4) can be used later as a tag.

```
$ git remote -v
origin	git@github.com:spacetelescope/jwst.git (fetch)
origin	git@github.com:spacetelescope/jwst.git (push)


$ git status # should show you are on master.
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working tree clean

git branch 0.9.4x
git checkout 0.9.4x
```

2. Edit the change log file to include the release date and push to the release branch.

3. Push the **0.9.4x** branch to **STScI-JWST** and create a PR to the **stable** branch. Note, that **origin** below refers to the **STScI-JWST** repository.

```
git push origin 0.9.4x
```

3. After Travis and Jenkins tests pass merge the PR into **stable**. 

5. Checkout and update the **stable** branch and tag it with the new release.

```
git checkout stable
git pull origin stable
git tag -a "0.9.4" -m "tagging release 0.9.4"
git push origin 0.9.4
```

6. Send email to Matt to notify him the release is ready for delivery to DMS.

7. Once the email is received from Matt announcing the release, update the README to the new release date.

### Prepare master for further development ### 

1. Create a new branch for updating change log for the next release and push it to master.

2. Switch to the master branch

```
git checkout master
```

3. Tag **master** for further development. The suggested tag is the next version, followed by **a**. The tag name should be chosen in such a way that conda would resolve it as the latest tag. 
This allows the nightly build scripts to pick up the latest version from **master**.

```
git checkout master
git tag -a "0.9.5a" -m "tagging for further development"
git push origin 0.9.5a
```


