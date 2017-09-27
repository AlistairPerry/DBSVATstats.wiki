# PDmultivariate wiki!
# Predicting Psychiatric Cases: Outline of Proposed Paper

## Overview:

Deep brain stimulation (DBS) of the subthalamic nucleus (STN) for Parkinson's disease (PD) can lead to changes in mood, personality and decision-making that are stimulation-dependent. Namely, they arise after the DBS electrode has been inserted and can be modulated by adjusting the stimulation field. 
These changes can be harmful and distressing to the patient and their caregivers. 
We want to use our dataset to identify predictors of this phenomenon, in order to improve the informed consent process (at present there is no method of stratifying _"at risk"_ surgical candidates), facilitate  early detection and potentially prevent this problem occuring in vulnerable patients. 

### Introduction:

* Literature review (_already completed_). Note the conflicting literature on PD patients with impulse-control disorders, behavioural addictions. Some do well after DBS, some do poorly. Note the preliminary evidence that ventral stimulation within the STN is more likely to be associated with psychiatric symptoms. Although most evidence at the level of the case report. Some pre-clinical evidence from non-human primates. Diffusion imaging in this cohort has focussed on motor symptoms, but some evidence of a role for certain key tracts (STN-IFG and STN-SMA) in inhibitory control. GThe medial forebrain bundle is another potential source of psychiatric change.
 
* Define _"caseness"_ in this cohort: Stimulation-dependent psychiatric symptoms with a characteristic phenomenology - mood elevation, irritability, impulsivity, loss of empathy. Significant enough to cause personal impairment or relationship disruption. As assessed by a psychiatrist with expertise in movement disorders. 

### Methodology:

* __Summary of study cohort and measures employed:__ Describe surgical pathway. We are also using some caregiver-derived variables to due reported discrepancy between patient and caregiver assessment of psychiatric change (cite relevant papers).

* __Psychiatric and neuropsychological symptom scales.__ Can the non-motor symptom profile at baseline predict caseness? Use the LASSO optimisation and regularisation paradigm for this method. Cluster key variables (_BIS, EQ, Hayling, ELF_) using the Calinski-Harabasz criterion. Can high or low cluster assignment be predicted without collinearity?   

* __Electrode position and Volume of Activated Tissue (VAT).__ Structural acquisition parameters. LEAD-DBS methodology. Lasso for preliminary analysis of anatomical data. Voxels within group VAT associated with caseness (_is this possible for yes/no binary outcome?_)  and change in key variables, corrected for false discovery rate.  

* __Diffusion Imaging.__ STN-SMA and STN-IFG tract AFD as predictors of caseness and changes in impulsivity. Distribution of VAT connectivity as a predictor of symptoms (_i.e balance between M1, premotor, SMA, IFG, VMPFC, OFC_). How to best quantify this metric? AFD per VAT-target pair? Streamline weights from a whole-brain SIFT? Other studies have used Probtrackx. 
