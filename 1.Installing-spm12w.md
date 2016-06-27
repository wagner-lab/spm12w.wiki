## Step 1 - Install spm12

As the name implies, the spm12w package is built atop of spm12 and requires that spm12 be installed in order to be used. SPM12 can be obtained at the [SPM website](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/) after filling out a short registration form. After downloading spm12, unzip its contents to a location of your choosing. For novice Matlab users, it's recommended you install it to your home's Matlab directory. Typically, on Linux that's: `/home/username/Matlab` and on Windows that's: `c:\Users\username\Documents\MATLAB`.

## Step 2 - Install spm12w from github

The spm12w package can be obtained either by cloning or forking the repository from [here](https://github.com/wagner-lab/spm12w) or downloading a zip file of the repository from the repository's main page or from here: [https://github.com/wagner-lab/spm12w/archive/master.zip](https://github.com/wagner-lab/spm12w/archive/master.zip). spm12w can be cloned or extracted to any location of your choosing. Typically, it can be installed to the your home's Matlab directory. 

## Step 3 - Installing optional tools 

A number of optional tools can be installed in order to gussy up your installation of spm12w. If you are planning to work with the tutorial dataset (see below), it is required that you at least install _r2agui_ and _dicm2nii_ in order to convert from common scanner formats (e.g. PAR/REC, DICOM) to nifti files. These additional tools are then added to the matlab path by the *spm12path* script described in the next section. Tools can be installed in any location you wish, however for novice users it's recommended you install them in your home Matlab directory under a directory called `tools`.  

The current list of additional tools, and links to where you can download them are below. Note that in all likelihood the precise version number listed below is not necessary. If there's a newer version than what is listed below, it should work fine. 

1. r2agui_2.7: http://sourceforge.net/projects/r2agui/]
1. dicm2nii: http://www.mathworks.com/matlabcentral/fileexchange/42997-dicom-to-nifti-converter--nifti-tool-and-viewer
1. motionfingerprint_1.5.2: http://www.medizin.uni-tuebingen.de/kinder/en/research/neuroimaging/software/
1. PhysIO_r534: http://www.translationalneuromodeling.org/tnu-checkphysretroicor-toolbox/
1. mni2tal: http://imaging.mrc-cbu.cam.ac.uk/downloads/MNI2tal/
1. xjview_8.12: http://www.alivelearn.net/xjview8/download/

## Step 4 (for Windows only) install ghostscript. 

If you are on a PC platform running a Matlab version from 2015 onwards, your intallation of Matlab no longer comes with a built in version of the Ghostscript pdf and postscript tool. spm12w relies on this tool for generating PDF outputs of preprocessing figures and QA plots. 

Ghostscript can be downloaded from here: [http://ghostscript.com/download/gsdnld.html] (http://ghostscript.com/download/gsdnld.html). The provided installer will generally install the application to this directory: `C:\Program Files\gs\gs9.18\bin\'. Take note of this path as we will need it in the next step. 

## Step 5 - Configuring the matlab path

In order to facilitate configuring the matlab path for spm12w, we provide a script called `spm12path.m` in the *additional_files* directory of the repository. This script will facilitate adding spm12, spm12w and the tool directories to the matlab path. If you have followed the instructions thus far, you will only need to edit only the spm12_path, spm12w_path, tools_path and gspath variables. It is recommended that you copy this file to your home's Matlab directory prior to editing. 

Below is an example of the relevant variables for a Windows installation:

```
% spm12 and spm12w path variables (edit these)
spm12_path  = 'C:\Users\anon\Dropbox\Matlab\spm12\spm12_6685';
spm12w_path = 'C:\Users\anon\Documents\GitHub\spm12w\spm12w';

% Optional tools paths (edit these, add additional tools to the tools var)
tools_path   = 'C:\Users\anon\Dropbox\Matlab\spm12\tools';
tools{1} = 'motionfingerprint_1.5.2'; % http://www.medizin.uni-tuebingen.de/kinder/en/research/neuroimaging/software/
tools{2} = 'PhysIO_r534'; % http://www.translationalneuromodeling.org/tnu-checkphysretroicor-toolbox/
tools{3} = 'mni2tal'; % http://imaging.mrc-cbu.cam.ac.uk/downloads/MNI2tal/
tools{4} = 'r2agui_2.7'; % http://sourceforge.net/projects/r2agui/
tools{5} = 'dicm2nii'; %http://www.mathworks.com/matlabcentral/fileexchange/42997-dicom-to-nifti-converter--nifti-tool-and-viewer 
tools{6} = 'xjview_8.12'; % http://www.alivelearn.net/xjview8/download/

% Optional ghostscript path (edit this to point local GS installation)
% Matlab 2015b no longer ships with ghostscript, thus we need to specify
% local path to GS installation.
% If using Maltab < 2014 or Linux you may leave this blank.
gspath = 'C:\Program Files\gs\gs9.18\bin\';
```

Below is an example of the relevant variables for a Linux installation:
```
% spm12 and spm12w path variables (edit these)
spm12_path  = '/lab/opt/matlab/spm12_6685';
spm12w_path = '/lab/opt/matlab/spm12w/spm12w';

% Optional tools paths (edit these, add additional tools to the tools var)
tools_path   = '/lab/opt/matlab/tools';
tools{1} = 'motionfingerprint_1.5.2'; % http://www.medizin.uni-tuebingen.de/kinder/en/research/neuroimaging/software/
tools{2} = 'PhysIO_r534'; % http://www.translationalneuromodeling.org/tnu-checkphysretroicor-toolbox/
tools{3} = 'mni2tal'; % http://imaging.mrc-cbu.cam.ac.uk/downloads/MNI2tal/
tools{4} = 'r2agui_2.7'; % http://sourceforge.net/projects/r2agui/
tools{5} = 'dicm2nii'; %http://www.mathworks.com/matlabcentral/fileexchange/42997-dicom-to-nifti-converter--nifti-tool-and-viewer 
tools{6} = 'xjview_8.12'; % http://www.alivelearn.net/xjview8/download/

% Optional ghostscript path (edit this to point local GS installation)
% Matlab 2015b no longer ships with ghostscript, thus we need to specify
% local path to GS installation.
% If using Maltab < 2014 or Linux you may leave this blank.
gspath = '';
```

## Step 6 - Additional files provided with spm12w

The additional_files directory provided with spm12w contained the following files that may prove useful when working with the packages:

1. canonical.7z: The archive canonical.7z contains high quality brains in MNI space that may be used
for visualization. These files need to be placed inside the spm12/canonical directory.

2. spm12: Dead simple bash script to start matlab in terminal mode and run the spm12 path script.
Only useful for Linux and possibly Mac.

3. spm12path.m: Example script of how to setup your matlab paths for spm12 and spm12w. Although you can
manually add spm12/spm12w and its associated directories to your Matlab path via the gui,
this method is preferable as it allows multiple versions of spm12 and multiple branches
of spm12w to coexist (simply change the paths in this script to point to other versions).

## Step 7 - The spm12w tutorial dataset

The spm12w package comes with a small tutorial dataset (3 subjects) that allows you to test the various preprocessing and statistical modeling functions within spm12. It is recommended that you copy this directory from the repository location and into your home's Matlab directory and work from there. The tutorial dataset is continually being developed with new _recipes_ for preprocessing and GLM and ROI analyses to cover various use cases. It is recommended that you begin working with this dataset, as it provides a good means of testing that your installation is setup properly. If you encounter bugs with this dataset, then get in contact with us or submit an issue here [https://github.com/wagner-lab/spm12w/issues](https://github.com/wagner-lab/spm12w/issues). 

## Step 8 - Cross-platform compatibility

In general spm12w is cross-platform compatible (Linux, Mac, Windows). The spm12w author typically tests on Linux (Ubuntu, CentOS) and Windows regularly. The Mac platform is reported to be working, however we have less experience with it. If you come across any platform specific bugs, do let us know.
