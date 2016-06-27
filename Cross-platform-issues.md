## Step 8 - Cross-platform compatibility

In general spm12w is cross-platform compatible (Linux, Mac, Windows). The spm12w author typically tests on Linux (Ubuntu, CentOS) and Windows regularly. The Mac platform is reported to be working, however we have less experience with it. If you come across any platform specific bugs, do let us know.


### Cross-platform issues

For the most part, preprocessing and statistical analyses will not differ across platforms. However, there is one step that does appear to show some not insignificant differences owing to platform. That step is unwarping, specifically the estimation of the deformation fields during unwarping (__spm_uw_estimate.m__). For most files the cross-platform differences are vanishingly small, however for one run of the tutorial dataset (s02, run1) for reasons which are utterly unclear, the estimate deformation field differs enough to have an impact on subsequent steps and to ultimately produce different beta values during GLM. This appears to be due to calls to the spm_krutil.m which is a compiled .c file. The code used for comparing these estimates across platforms is as follows:

    epitmp = spm_vol('aepi_r01.nii');
    uwe_flags.M = epitmp(1).mat;
    ds = spm_uw_estimate(epifile, uwe_flags);   

It is unclear which platform is more correct (Linux appears to produce marginally smaller sums of squares on the estimates with this one file). For the most part this is probably a minor issues, but I'm noting it here in case others find cross-platform differences in results and are wondering as to their source.