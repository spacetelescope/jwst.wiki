This is how we are currently updating truth files on our regression tests since we started using Artifactory.

1) You need JFROG CLI to talk to Artifactory.  Get it here via cURL:

    https://jfrog.com/getcli/

    Install it and do the initial setup.  Our artifactory server is https://bytesalad.stsci.edu/artifactory/ and it accepts your AD credentials. It will save these to a profile so you don't have to enter them every time you use it.

2) Find out what truth files need updating by looking at the test results.  So this failed result:

```
https://plwishmaster.stsci.edu:8081/job/RT/job/JWST/9/testReport/jwst.tests_nightly.general.miri.test_miri_lrs_bkgnod/TestSpec2Pipeline/test_mrs2pipeline1/
```

I look at the Standard Output to find

```
Renamed jw80500018001_02101_00002_MIRIFUSHORT_s3d.fits as new 'truth' file: jw80500018001_02101_00002_MIRIFUSHORT_s3d_ref.fits
```

And then if I look further up at the start of the error message I can find where this has been dumped in jwcalibdev:

```
/data1/jenkins/workspace/RT/JWST/test_outputs/test_mrs2pipeline10/jw80500018001_02101_00002_MIRIFUSHORT_x1d_ref.fits
```

3) Copy the new truth file to the current staging area located at

```
/grp/jwst/ssb/jwst_test_data/
```

This is only currently used for staging new files to be uploaded to Artifactory.

So let's copy that file above (on jwcalibdev):

```
cp /data4/jenkins/workspace/RT/JWST/test_outputs/test_mrs2pipeline10/jw80500018001_02101_00002_MIRIFUSHORT_s3d_ref.fits /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_mrs2pipeline/truth/jw80500018001_02101_00002_MIRIFUSHORT_s3d_ref.fits
```

Rinse, repeat for all other files.

4) Upload these files to Artifactory.  Once you've updated the staging area with all the new truth files, you can push them all to Artifactory.  I wrote a little script that generates jfrog commands to do this.  It just finds all the files in the staging area that are 1 day old or less.  You can adjust it for your needs:

```
import os
import datetime as dt
from glob import glob

now = dt.datetime.now()
ago = now-dt.timedelta(days=1)

files_to_update = []

for root, dirs, files in os.walk('/grp/jwst/ssb/jwst_test_data'):
    for fname in files:
        path = os.path.abspath(os.path.join(root, fname))
        st = os.stat(path)    
        mod_time = dt.datetime.fromtimestamp(st.st_mtime)
        if mod_time > ago:
            print(mod_time, path)
            files_to_update.append(path)
print('')
jfrog_cmd = ['jfrog rt u ' + \
              line + ' ' + \
              line.replace('/grp/jwst/ssb/jwst_test_data', '') for line in files_to_update]
for line in jfrog_cmd:
    print(line)
```

It produces output like this:

```
2018-10-26 10:55:12.314465 /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/nirspec/test_pipelines/truth/jw84600007001_02101_00001_nrs1_rate_ref.fits
2018-10-26 10:52:03.870664 /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_sloperpipeline/truth/jw00001001001_01101_00001_MIRIMAGE_uncal_integ.fits
2018-10-26 10:53:26.463755 /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_sloperpipeline/truth/jw00001001001_01101_00001_MIRIMAGE_uncal_MiriSloperPipeline.fits
2018-10-26 10:49:06.212180 /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_mrs2pipeline/truth/jw80500018001_02101_00002_MIRIFUSHORT_s3d_ref.fits
2018-10-26 10:50:30.831892 /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_cube_build/truth/jw10001001001_01101_00001_mirifushort_s3d_ref.fits

jfrog rt u /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/nirspec/test_pipelines/truth/jw84600007001_02101_00001_nrs1_rate_ref.fits /jwst-pipeline/dev/nirspec/test_pipelines/truth/jw84600007001_02101_00001_nrs1_rate_ref.fits
jfrog rt u /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_sloperpipeline/truth/jw00001001001_01101_00001_MIRIMAGE_uncal_integ.fits /jwst-pipeline/dev/miri/test_sloperpipeline/truth/jw00001001001_01101_00001_MIRIMAGE_uncal_integ.fits
jfrog rt u /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_sloperpipeline/truth/jw00001001001_01101_00001_MIRIMAGE_uncal_MiriSloperPipeline.fits /jwst-pipeline/dev/miri/test_sloperpipeline/truth/jw00001001001_01101_00001_MIRIMAGE_uncal_MiriSloperPipeline.fits
jfrog rt u /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_mrs2pipeline/truth/jw80500018001_02101_00002_MIRIFUSHORT_s3d_ref.fits /jwst-pipeline/dev/miri/test_mrs2pipeline/truth/jw80500018001_02101_00002_MIRIFUSHORT_s3d_ref.fits
jfrog rt u /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_cube_build/truth/jw10001001001_01101_00001_mirifushort_s3d_ref.fits /jwst-pipeline/dev/miri/test_cube_build/truth/jw10001001001_01101_00001_mirifushort_s3d_ref.fits
```

The lines it prints out can be copy/pasted to upload the files to Artifactory.

`jfrog` will give you a success/fail notice when you do the upload:

```
$ jfrog rt u /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_cube_build/truth/jw10001001001_01101_00001_mirifushort_s3d_ref.fits /jwst-pipeline/dev/miri/test_cube_build/truth/jw10001001001_01101_00001_mirifushort_s3d_ref.fits
[Info] [Thread 2] Uploading artifact: /grp/jwst/ssb/jwst_test_data/jwst-pipeline/dev/miri/test_cube_build/truth/jw10001001001_01101_00001_mirifushort_s3d_ref.fits
{
  "status": "success",
  "totals": {
    "success": 1,
    "failure": 0
  }
}
```