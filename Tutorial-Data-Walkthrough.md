
# Tutorial Data Walkthrough

## Running the tutorial dataset from start to finish 

The easiest way to put spm12w through its paces is by using the provided tutorial dataset and the spm12w_tester command (see help spm12w_tester for more information). This command can be called with a list of tests and, optionally, a list of sids. For example:

```Matlab
spm12w_tester('tests', 1, 'sids', {'s01','s02'})
```

The tests available in spm12w_tester cover most of the functions provided with spm12w, specifically:

* 0  = Prepare the data (i.e., extract archived data and copy & rename to raw)
* 1  = Preprocess the data (normalize to epi template)
* 2  = Preprocess and segment the data (create GM/WM/CSF maps) 
* 3  = Dartel normalization
* 4  = GLM build and compute.
* 5  = Compute contrasts of task effects
* 6  = 2nd level random effects analysis
* 7  = ROI analysis
* 8  = VOI timeseries extraction
* 9  = PPI regressor creation
* 10 = Reset tutorial data to original state (warning: will viciously delete files)

The default is to run all tests. To do so you can enter `spm12w_tester` with no arguments and all of the above tests will be run (except for test 10 which resets the tutorial data). Alternatively, you can specify the keyword 'all' (e.g. `spm12w_tester('all')`). However, running all the tests can be time consuming (especially dartel normalization). A quicker way of testing spm12w is to specify a few of the main tests. Some tests need a list of subject ids to run on, if you do not provide these, spm12w_tester will open a dialog box asking you to specify the appropriate subjects. Note that if no subjects exist yet (i.e., you have not run the `spm12w_prepare` step from test 0, then you will be unable to select subjects but can still specify them manually). For instance, to run tests 0,1,4,5,6,7 on subjects s01 and s02, you can type:

```matlab
spm12w_tester('tests', [0,1,4:7], 'sids', {'s01','s02')
```

## spm12w steps in detail

#### `spm12w_tester('tests',0)`
##### Prepare the data
First prepare the archived data by converting/copying from scanner archived files to anonymized raw files. This is done using `spm12w_prepare`. This script will look in the arch directory for either parrec or nifti files and will convert/extract them to a new directory called raw. In addition, the files will be renamed according to spm12w naming conventions. Subject ids are specified in the subid_list.txt file and indicate the correspondence between imaging center ID (e.g., 01mar15aa) to study specific subject ids (e.g., s01,s02,etc.). This way, if you need to share the data at a later time, you simply omit the arch directory which may contain identifying information. The command to prepare the data is as follows: 

```Matlab
% For parrec archived files
spm12w_prepare('parrec')
% For nifti archived files
spm12w_prepare('nifti')
```

__Note__: When you first run spm12w_prepare [or spm12w_tester('tests',0)] if you receive the `BLAS loading error: dlopen: cannot load any more object with static TLS` then simply restart matlab and it should work. This error appears to be specific to Linux and has to do with a limited number of lib slots internal to Matlab. Read more about this error [here](http://stackoverflow.com/questions/19268293/matlab-error-cannot-open-with-static-tls). It should only occur during conversion from par/rec, afterwards you should never see it again! 

#### `spm12w_tester('tests',1)`
##### Preprocess the data and normalize to the EPI template
The preprocessing step relies on the `spm12w_preprocess` command. This command is a general purpose tool for preprocessing fMRI data according to parameters set in the parameters file (stored in scripts/p_tutorial.m). For the tutorial dataset, a number of parameters files are provided. In order to run spm12w on other datasets, these parameter files can be modified accordingly (see the section XXX in the wiki to learn more about the parameter files). The command to preprocess a subjects' fMRI data is as follows:

```Matlab
spm12w_preprocess('sid','s01','para_file','p_tutorial.m')
% Alternatively, if no parameters file is specified, spm12w_preprocess
% will open a dialog box allowing you to select the parameters file.
spm12w_preprocess('sid','s01')
```

#### `spm12w_tester('tests',4)`
##### Build and compute a first-level GLM
The GLM modeling step relies on the `spm12w_glm_compute` command. This command takes a series of task onset files and study parameters and builds a GLM design matrix and computes the parameter estimates for that design. The result of which is output to the root/analysis directory. Alternatively, `spm12w_glm_compute` can compute a design matrix without data (for testing models and their efficiency prior to running a study). For more information see the page on GLM specification. The command to compute a GLM design for a subject is as follows:

```Matlab
spm12w_glm_compute('sid','s01','glm_file','glm_tutorial.m')
% Alternatively, if no parameters file is specified, spm12w_glm_compute
% will open a dialog box allowing you to select the parameters file.
spm12w_glm_compute('sid','s01')
```

#### `spm12w_tester('tests',5)`
##### Generate contrasts
The GLM modeling step relies on the `spm12w_glm_design` command. This command takes a series of task onset files and study parameters and builds a GLM design matrix and computes the parameter estimates for that design. The result of which is output to the root/analysis directory. Alternatively, `spm12w_glm_design` can compute a design matrix without data (for testing models and their efficiency prior to running a study). For more information see the page on GLM specification. The command to compute a GLM design for a subject is as follows:

```Matlab
spm12w_glm_contrasts('sid','s01','glm_file','glm_tutorial.m')
% Alternatively, if no parameters file is specified, spm12w_glm_contrasts
% will open a dialog box allowing you to select the parameters file.
spm12w_glm_contrasts('sid','s01')
```

#### `spm12w_tester('tests',6)`
##### Compute 2nd level random effects analysis
The GLM modeling step relies on the `spm12w_glm_design` command. This command takes a series of task onset files and study parameters and builds a GLM design matrix and computes the parameter estimates for that design. The result of which is output to the root/analysis directory. Alternatively, `spm12w_glm_design` can compute a design matrix without data (for testing models and their efficiency prior to running a study). For more information see the page on GLM specification. The command to compute a GLM design for a subject is as follows:

```Matlab
spm12w_glm_rfx('sid','s01','glm_file','glm_tutorial.m')
% Alternatively, if no parameters file is specified, spm12w_glm_contrasts
% will open a dialog box allowing you to select the parameters file.
spm12w_glm_rfx('sid','s01')