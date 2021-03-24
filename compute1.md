### Welcome to the docs-compute1 wiki!

## Job Arrays
To set up a job array for example if you have sample names and you files are prefixed with the sample name do the following:
1. Set an environment variable to a file that contains ONLY the samples names - one for each line
```bash
export WORKLIST=/storage1/fs1/bolton/Active/projects/HIV/samples.txt
```
2. Create a shell script for your job and include a command to get the sample name such as `sample="$(sed -n "${LSB_JOBINDEX}p" ${WORKLIST})"`:
```bash
#! /usr/bin/bash
# complement_above5.sh
sample="$(sed -n "${LSB_JOBINDEX}p" ${WORKLIST})"

bcftools isec -C $sample.gnomad.ontarget.GATKnormalized.vcf.gz mutect2.merged.nsamples.5orGreater.vcf.gz -w1 -Oz -o $sample.gnomad.ontarget.GATKnormalized.nsamples.vcf.gz
```
3. Call your job with the `-J` parameter and an array:
```bash
bsub -o mutect2_gnomadFilter_%J_%I.out -G compute-timley -g /bwileytest2 -q general -M 16G -R 'select[mem>16G] span[hosts=1] rusage[mem=16G]' -a 'docker(kboltonlab/sam_bcftools_tabix_bgzip:1.0)' -J "mutectGnomad[1-161]" ./complement_above5.sh