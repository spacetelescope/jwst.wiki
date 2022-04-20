To run the full JWST regression test suite against code contained in a PR branch, go to the RT Jenkins pipeline page that's dedicated to making special runs for developers: https://plwishmaster.stsci.edu:8081/job/RT/job/JWST-Developers-Pull-Requests/

Before running the tests, you need to configure the Jenkins pipeline to use the PR code branch. To do this, first click the "Configure" link on the left hand side of the page:

![image](https://user-images.githubusercontent.com/12860084/164223432-d3d157db-1c90-4667-a352-29f98cfaee8f.png)

![Screen Shot 2022-04-20 at 7 57 57 AM](https://user-images.githubusercontent.com/12860084/164226167-0b39f33d-f6c1-4e67-a160-8459b55085bd.png)



Second, on the new page that appears, scroll down to the Pipeline section and update the Repository URL and Branch Specifier fields to select a branch of jwst.  The default settings for these, which will test against the master branch, are "https://github.com/spacetelescope/jwst.git" and "\*/master". To test against a particular PR branch, set the Repository URL to the developer's repository, e.g. "https://github.com/mcara/jwst.git" and set Branch Specifier to the PR branch name, e.g. "\*/fix-tweakreg-mltichip-test":

![image](https://user-images.githubusercontent.com/12860084/164225005-f7c79676-1f1e-4b6d-83e8-ec64809c5272.png)


Scroll down and click the "SAVE" button to save your settings and return to the main page. Click "Build with Parameters" (just above "Configure"), which summons the following form:

![image](https://user-images.githubusercontent.com/12860084/164225067-5ebab725-e824-40a8-839f-077966d18188.png)

The branch of jwst has already been selected by the previous steps, but if you need a dev branch of one or more dependencies, enter them as pip requirements in the OVERRIDE_REQUIREMENTS parameter.  For example, to override stcal to a dev branch, add a line like this:

git+https://github.com/<username>/stcal.git@<branch>

Press BUILD to start the tests.  A new job should appear on the pipeline's main page.