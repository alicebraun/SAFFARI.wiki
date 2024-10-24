In order to run SAFFARI you need to install the following dependencies prior to the workflow execution: <br>

### [Polyfun](https://github.com/omerwe/polyfun)
``` 
git clone https://github.com/omerwe/polyfun
cd polyfun
conda env create -f polyfun.yml
conda activate polyfun
```
### [FINEMAP](http://www.christianbenner.com/)
```
wget http://www.christianbenner.com/finemap_v1.4.2_x86_64.tgz
tar -xvzf finemap_v1.4.2_x86_64.tgz
```

### [SuSiE](https://github.com/stephenslab/susieR) 
```
conda install conda-forge::r-susier
```
### [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)

```
conda create -c conda-forge -c bioconda -n snakemake snakemake
conda activate snakemake
```
### Annotations (**baseline LF2.2 model**) <br>
For estimating the functional priors

```
mkdir UKBB_priors
cd UKBB_priors
wget https://broad-alkesgroup-ukbb-ld.s3.amazonaws.com/UKBB_LD/baselineLF_v2.2.UKB.polyfun.tar.gz
tar -xvzf baselineLF_v2.2.UKB.polyfun.tar.gz
```
### Precomputed UKB LD matrices <br>
LD matrices generate by Alkes Price group can be downloaded from an Amazon S3 bucket via the AWS CLI.

```
conda install awscli # if not installed
mkdir UKBB_LD
aws s3 cp --no-sign-request  s3://broad-alkesgroup-ukbb-ld/UKBB_LD/ UKBB_LD --recursive
```
