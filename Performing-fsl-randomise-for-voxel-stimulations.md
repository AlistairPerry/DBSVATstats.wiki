# Codes for fsl randomise on inferring DBS changes
## Here, just for ELF changes based on t3 - baseline
* randomise wiki: https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Randomise/UserGuide
* eg application http://www.sciencedirect.com/science/article/pii/S1053811917305803


## 1. Extract behavioural variables of interest from R

* `ELFout_F3Diff <- TimepointPlusAnatomical$ELF_FU3Diff`

Remove NAs (# behavioural variables needs to match # VAT volume data)
* `ELFout_F3Diff[is.na(ELFout_F3Diff)]<- mean(ELFout_F3Diff,na.rm = T)`

Now Write
* `write(ELFout_FU3Diff, file="ELF_FU3Diff.txt", ncolumns=1)`

Copy to randomise working directory (on neurosrv)
* `rsync ELF_F3Diff.txt /mnt/data/alistairp/Park/VAToutput/randomise/FU3/`

## 2. Extract all the subjects VAT data
For now, just the right-hemisphere VATs

* `cd /mnt/data/alistairp/Park/VAToutput/FU3` - Directory containing VAT data

Find all relevant VAT files
* `find * -name "*_RIGHT.nii" > RSTNfiles.txt`

Concatenate each subjects VAT into one 4D nii file
* `mrcat $(cat RSTNfiles.txt) allRSTNvat.nii -force -nthreads 1`

Copy VATdata file into randomise working directory
* `rsync allRSTNvat.nii /mnt/data/alistairp/Park/VAToutput/randomise/FU3/`

And voxels consistently stimulated across subjects
* `rsync VATdataabvthr.nii /mnt/data/alistairp/Park/VAToutput/randomise/FU3/`

## 3. Create design matrices
Again, now just the ELF changes

* `cd /mnt/data/alistairp/Park/VAToutput/randomise/FU3/`

* `paste /mnt/data/alistairp/Park/VAToutput/randomise/DMones.txt ELF_F3Diff.txt > DM_ELF3.txt` 

Convert into structure readable by FSL

* `Text2Vest DM_ELF3.txt DM_ELF3-vest.mat`

## Running _randomise_
### Inputs required:

Subjects VATdata (`-i`):
* eg., `allRSTNvat.nii`

Output basefilename (`-o`):
* eg., `ELFrand`

Mask selection (`-m`):
* `R_STN_MNI_nlin.nii` - Right STN resliced to nlinear MNI space
* or, `VATdataabvthr.nii` - Consistently stimulated voxels (i.e. those in 25% subjects, in right-hemisphere)

Design Matrix (i.e., behavioural data, `-d`):
* eg., `DM_ELF3-vest.mat`

Contrast Matrix (`-t`):
* depends on expected direction of brain-behaviour association
* for positive, `POSvest.con` ; negative `NEGvest.con` 

Number permutations (`-n`):
* Set to _100_ for exploratory analysis
* For final analysis, _n_ = 5000


`randomise -i allRSTNvat.nii -o ELFrand -m /mnt/data/alistairp/Park/VAToutput/randomise/R_STN_MNI_nlin.nii -d DM_ELF3-vest.mat -t /mnt/data/alistairp/Park/VAToutput/randomise/POSvest.con -n 100 -x -T -R --uncorrp -D`


## Visualising results

Open FSLview
* Select high-res mni as base image
* Overlay with `ELFrand_tfce_corrp_tstat1.nii.gz`

![egvis](https://user-images.githubusercontent.com/23748735/31313276-726b7cc6-ac21-11e7-80a6-f1c45068f86f.png)

To identify which voxel-clusters are significant, set the `min value` to _0.95_

N.B: A quick way to determine if cluster-voxels are significant

* `mrstats ELFrand_tfce_corrp_tstat1.nii.gz`

For exploratory analysis, `mrstats ELFrand_p_tstat1.nii.gz` - You will need to look at the [wiki](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Randomise/UserGuide) for information regarding the relevant output