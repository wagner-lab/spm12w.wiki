# spm12w

###### Feel free to edit the wiki, fix mistakes and update anything that is outdated. If you do so, please us Markdown. 

1. [[Downloading and installing spm12w|1.Installing spm12w]]:
    * Downloading spm12w from github
        * Why Git?
        * Installing spm12w from github
        * Updating spm12w
    * Setting up the matlab paths
    * Cross-platform compatibility
    * Tutorial dataset and additional files provided with spm12w
    * Optional additional toolboxes 

2. [[Testing spm12w with the tutorial dataset|2.Tutorial dataset]]:
    * Study directory struture
    * Data formats and conversion to nifti (_spm12w_prepare.m_)

3. [[Preparing a study for use with spm12w|2.Preparing for spm12w]]:
    * Study directory struture
    * Data formats and conversion to nifti (_spm12w_prepare.m_)

3. [[The spm12w parameter files|3.spm12w parameter files]]:
    * How defaults and user defaults interact parameter files
    * The __p__ file (_preprocessing_)
    * The __glm__ file (_glm analysis_)
    * The __roi__ file (_roi analysis_)
    * The __voi__ file (_ppi analysis_) 

4. [[spm12w preprocessing and analysis steps|4.spm12w analysis steps]]:
    * Pre-processing (_spm12w_preprocess.m_)
    * 1st level: estimating a GLM (_spm12w_glm_compute.m_)
    * 1st level: generating contrasts (_spm12w_glm_contrast.m_)
    * 2nd level: random effects analysis (_spm12w_glm_rfx.m_)
    * 2nd level: region of interest analysis (_spm12w_roitool.m_)
    * 2nd level: PPI analysis (_spm12w_voitool.m_)

5. [[The tutorial dataset|5.tutorial dataset]]:
    * Running the tutorial dataset from start to finish (_spm12w_tester.m_)
    * Description of individual steps in the tutorial analysis. 

6. [[History|6.history]]:
    * Contributors
    * Scattered history of changes from spm2w to spm8w to spm12w
    * Spot checking of how updates effect statistics

7. [[FAQ and tips|7.FAQ and tips]]:
    * Setting the bounding box for normalization. 
    * Motion
    * High pass filtering vs. detrending
    * Parametric analyses (orthogonalization, mean-centering, and other issues)

8. [[Future additions and issues|8.Future additions]]:
    * List of potential future functions and analysis types
    * Unresolved issues