# PDmultivariate wiki!
# Description of planned PD projects

## 1. Caregiver Burden:

* Longitudinal analysis of postoperative burden in caregivers.

### Author contributions:

* DS and PM

### Status:

* Paper almost completed and ready to submit.

## 2. Longitudinal phenotyping of patient sub-groups post-DBS 

As reported by Phil & David, there are two statistically-defined subgroups of PD patient's based on their longitudinal changes in impulsivity and empathy post-DBS:

<img width="524" alt="screen shot 2017-08-06 at 4 24 00 pm" src="https://user-images.githubusercontent.com/23748735/29001150-07a62bc2-7ac4-11e7-9300-2ea122bb7424.png">

These longitudinal models have been explored initially by treating impulsivity and empathy rating-scales as single outcome predictors. However, it is unknown whether:
1.  There is overlap between the classification of patients across these single-outcome models
2.  ..And hence if such changes in impulsivity and empathy follow similar trajectories post-DBS.

An alternative option would be to treat the outcome predictors (i.e. empathy & impulsivity changes, psychiatric case [yes/no]) with _multivariate generalized linear mixed models_ (http://cran.ms.unimelb.edu.au/web/packages/MCMCglmm/). 

In doing so, we can address the extent to which certain clinical/phenotypic features influence the sub-group differences in impulsivity/empathy changes post-DBS. Are they influenced by:
* Demographic features (i.e. age, sex), 
* Clinical subtype of PD (i.e. tremor/non-tremor, left/right-side onset), 
* ..Or rather dependent upon the baseline impulsivity/empathy of patients (which the data is suggesting to this point)?

_Neuroanatomical validation_

It is of further interest to determine whether is there any anatomical underpinning to the (potentially) derived sub-group clusters. The anatomical correlates can be either:

* Fiber-density calculations of particular white-matter fibers implicated in PD (and also those linked to emotional processing / executive functions)
* Voxel-wise calculations of microscopic fiber-density (i.e. fixel-based analysis) (https://www.ncbi.nlm.nih.gov/pubmed/27639350)

The follow-up neuronatomical analysis can be obviously statistically treated through a between-groups test (Cluster 1 <> Cluster 2) or some form of correlation with model parameters derived from the _multivariate generalized linear mixed model_ (i.e. extent to which each subject's variance is captured by the model).

### Methodological considerations:

### Potential caveats:
* Mediating/moderating effects of electrode position/volume of activated tissue

### Status:
* Study design

## Other

•	Predicting Psychiatric Cases

Use the electrode positioning data or the baseline pre-DBS patient data or a combination thereof to predict post-DBS psychiatric ‘cases’ (i.e. patients that develop a defined cluster of stimulation-dependent psychiatric symptoms during follow up). 

•	Gambling Task

Describe group-level behavioural changes in gambling behaviour post-DBS and inferred changes in learning within context of Bayesian belief updating. It may be possible to correlate these changes with the electrode positioning data and the postoperative patient questionnaire and neuropsychological testing data, as well as the diffusion data. This paper, or perhaps 2 papers, would be a collaboration with Klaas Stephan’s group. 

•	Predicting Psychiatric Cases from Diffusion Data

Reconstruct key white matter fibre pathways in impulse-control circuits within the brain. Investigate whether differences in fibre density can be linked to the baseline non-motor profile and the likelihood of impulsivity post-DBS. Use the stimulated electrical field to identify the distribution of connectivity to the stimulation site (i.e. where are the fibres going that are connected to the stimulation site?). Does this method predict psychiatric ‘cases’ more effectively than the electrode positioning data or the pre-DBS patient data?



---

Sources of Data:
1.	Questionnaire and neuropsychological testing data collected from participants pre-DBS and four occasions post-DBS
2.	Position of stimulating electrode and volume of simulated electrical field with reference to the subthalamic nucleus
3.	Gambling task data including metrics such as bet size, slot machine switches, bet increases, as well as Bayesian model parameters. Collected pre-DBS and 3-months post-DBS. Control group of patients with essential tremor who have DBS at a different surgical target (no association with psychiatric symptoms). 
4.	Diffusion MRI data