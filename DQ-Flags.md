# DQ FLAGS for CAL_DETECTOR1 Pipeline

| Step | DQ Flag read from Reference File | DQ flag used that was set in a previous step | DQ flag set|
| ---- | -------------------------------- | -------------------------------------------- | ---------- |
| DQ Init | All Flags set in Mask Ref File |     | pixeldq: DO_NOT_USE, REFERENCE_PIXEL, HOT, DEAD, RC, WARM |
|      |                                  |      | TELEGRAPH, UNRELIABLE_SLOPE, OPEN, OPEN_ADJ, MSA_FAILED_OPEN|
| SATURATION | NO_SAT_CHECK               |      | For all groups saturated groupdq set to SATURATED |
|            |                            |      | propagate NO_SAT_CHECK to pixeldq|
| REFPIX |       NA                       | pixeldq: REFERENCE_PIXEL, DO_NOT_USE (reference pixel) | none |
| FIRSTFRAME |   NA                       |      | groupdq: DO_NOT_USE |                  
| LASTFRAME |    NA                       |      | groupdq: DO_NOT_USE |                  
| LINEARITY | NO_LIN_CORR                 | groupdq: SATURATED | propogate NO_LIN_CORR to pixels |
| DARK_CURRENT |    NA                    |      |  none  |
| RSCD      | NA                          | groupdq: SATURATED |  none |
| PERSISTENCE |                           |      |        |
| JUMP   | NO_GAIN_VALUE                  | groupdq: SATURATED, DO_NOT_USE | groupdq: JUMP_DET |
| RAMP_FIT |                              |                                |                   |

