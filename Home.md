# spm12w

1. [[Downloading and installing spm12w|1.Installing spm12w]]:
    1. Downloading spm12w from github
        1. Why Git?
        2. Installing spm12w from github
        3. Updating spm12w
    2. Setting up the matlab paths
    3. Cross-platform compatibility
    4. Tutorial dataset and additional files provided with spm12w
    5. Optional additional toolboxes 

2. [[Preparing a study for use with spm12w|2.Preparing for spm12w]]:
    1. Study directory struture
    2. Data formats and conversion to nifti (_spm12w_prepare.m_)

3. [[The spm12w parameter files|3.spm12w parameter files]]:
    1. The __p__ file (_preprocessing_)
    2. The __glm__ file (_glm analysis_)
    3. The __roi__ file (_roi analysis_)
    4. The __voi__ file (_ppi analysis_) 

4. [[spm12w preprocessing and analysis steps|4.spm12w analysis steps]]:
    1. Pre-processing (_spm12w_preprocess.m_)
    2. 1st level: estimating a GLM (_spm12w_glm_compute.m_)
    3. 1st level: generating contrasts (_spm12w_glm_contrast.m_)
    4. 2nd level: random effects analysis (_spm12w_glm_rfx.m_)
    5. 2nd level: region of interest analysis (_spm12w_roitool.m_)
    6. 2nd level: PPI analysis (_spm12w_voitool.m_)

5. [[The tutorial dataset|5.tutorial dataset]]:
    1. Running the tutorial dataset from start to finish (_spm12w_tester.m_)
    2. Description of individual steps in the tutorial analysis. 

6. [[History|6.history]]:
    1. Contributors
    2. Scattered history of changes from spm2w to spm8w to spm12w
    3. Spot checking of how updates effect statistics

7. [[FAQ and tips|7.FAQ and tips]]:
    1. Motion
    2. High pass filtering vs. detrending
    3. Parametric analyses (orthogonalization, mean-centering, and other issues)

8. [[Future additions and issues|8.Future additions]]"
    1. List of potential future functions and analysis types
    2. Unresolved issues