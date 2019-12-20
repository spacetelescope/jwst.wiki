### Interactive okifying

This is how we are currently updating truth files on our regression tests.

The `okify_regression_tests.py` script parses a raw Jenkins output file and prompts the user to okify or skip files for which there is diff output in the logs.  The script relies on JFrog CLI (see [below](#basic-test-inputtruth-updates) for instructions on installing and configuring JFrog CLI).

To OKify test(s), download the Jenkins Console Output for a build by clicking on the build number from the main screen and then right click and save as "View as plain text" at the upper left.

Run the script like so:

```bash
$ okify_regression_tests.py path/to/jenkins/consoleText.txt
```

The script will provide diff output and request a decision:

```
Diff output:

E            fitsdiff: 3.2.1
E            a: jw86600004001_gs-id_1_stacked-cal.fits
E            b: jw86600004001_gs-id_1_stacked-cal_ref.fits
E            HDU(s) not to be compared:
E             ASDF
E            Keyword(s) not to be compared:
E             CAL_VCS CAL_VER CRDS_CTX CRDS_VER DATE FILENAME
E            Maximum number of different data values to be reported: 10
E            Relative tolerance: 1e-06, Absolute tolerance: 0
E
E           Primary HDU:
E
E              Headers contain differences:
E                Keyword DATE-END has different comments:
E                   a> Date-time end of data acquisition
E                   b> [yyyy-mm-dd] UTC date at end of exposure

Artifactory result path: jwst-pipeline-results/2019-07-08_jenkins-RT-JWST-314_0/test_guider_pipeline30/jw86600004001_gs-id_1_stacked-cal.fits
Artifactory truth path: jwst-pipeline/dev/fgs/test_guiderpipeline/truth/jw86600004001_gs-id_1_stacked-cal_ref.fits

Enter 'o' to okify, 's' to skip:
```

Choosing 'o' will cause the script to overwrite the artifactory truth file with the result file from the failed test run.  's' will ignore this diff output and move on to the next.

Note that this script is only able to capture failures due to fitsdiff and unified_diff; other types of failures will still need to be investigated manually.

### Basic test input/truth updates

If the OKify script above does not work for you, then you may have to use the following method.

1) You need JFROG CLI to talk to Artifactory.  Get it here via cURL:

    https://jfrog.com/getcli/

    Install it and do the initial setup.  Our artifactory server is https://bytesalad.stsci.edu/artifactory/ and it accepts your AD credentials. It will save these to a profile so you don't have to enter them every time you use it.  When you update your AD password, you will need to run **jfrog rt config** again, and just update the password, which it will cache (encrypted).

2) Find out what truth files need updating by looking at the test results.  So this failed result:

       https://plwishmaster.stsci.edu:8081/job/RT/job/JWST/9/testReport/jwst.tests_nightly.general.miri.test_miri_lrs_bkgnod/TestSpec2Pipeline/test_mrs2pipeline1/

    I look at the Standard Output to find

       Renamed jw80500018001_02101_00002_MIRIFUSHORT_s3d.fits as new 'truth' file: jw80500018001_02101_00002_MIRIFUSHORT_s3d_ref.fits

    And then if I look further up at the start of the error message I can find where this has been dumped in jwcalibdev:

       /data1/jenkins/workspace/RT/JWST/test_outputs/test_mrs2pipeline10/jw80500018001_02101_00002_MIRIFUSHORT_x1d_ref.fits

3) Find the results for the failed tests here

       https://bytesalad.stsci.edu/artifactory/jwst-pipeline-results/

   There is a directory with test results for each build ordered by date.  Only the most recent builds are retained.

4) Copy these files from ``jwst-pipeline-results`` to ``jwst-pipeline/dev``, using the dropdown menu in the upper right, making sure the the correct path and file names are used.
