## Reference Panel

Similar to the NEAM imputation, we choose an earlier release of 1000G due to known problems with current releases. Note that the reference data is found at 

`/scratch/hpc2862/CAMH/jen/ALL.integrated_phase1_SHAPEIT_16-06-14.nomono`

The folder contains 

- `*.legend.gz`
- `*.haplotype.gz`
- `genetic_map_*`

## Quality Control 

#### Chromosome Splitting

To make the imputation more parallel, we will split up the original dataset into individual chromosomes. 

First, navigate to the `impute` directory and switch to the **KIS3** branch:

```bash
$ cd /path/to/impute
$ git checkout KIS3
```

The code required for splitting the chromosomes is found in two files (master / slave)

```bash
app/split_by_chr.sh
app/m_split_by_chr.sh
```

Run the master script to submit all jobs

```bash
$ bash app/m_split_by_chr.sh
```

After splitting by chromosome, we check the alignment of the data against the reference panel:

```bash
app/align_check.sh
app/m_align_check.sh
```

However, we get errors complaining about duplicated SNPs. We want to eliminate duplicated SNPs, preferentially eliminating the `exm` SNPs. We remove all chromosomal files and residual log files with

```bash
rm -f neam_alignment_chr*.log
rm -f KIS3_AA_QC_complete_150731_chr*.*
```

We now want to remove the duplicated sites, done with

```bash
app/remove_dups.R
```

This creates a file named `exclude_snp_list.txt` with 19538 duplicated SNPs that will be removed from the analysis. We then split the data by chromosome again, and redo the alignment check:

```bash
app/m_split_by_chr2.sh
app/m_align_check.sh
```

which runs through without issue. Now we find any alignment issues and pipe them to two different files, the first will be flipped and the second will be excluded:

```bash
app/find_flips2.sh
```

**Note:** *I messed and and the order is reversed for now, so 2 comes first. I will fix this.*

After finding the flipped sites, we flip them in the original files:

```bash
app/m_flip_strands.sh
```

We now check the alignment again and exclude all issues (flipping again won't do anything). 

```bash
app/find_flips.sh
```

This now creates an exhaustive exclusion list that can be used in the subsequent pre-phasing.

## PrePhasing

The pre-phasing is very simple, involving only one script.  Specify the correct parameters and run

```bash
app/m_prephase.sh
app/prephase.sh
```

This creates two output files for each chromosome:

```bash
*.haps
*.sample
```

which will be used in the subsequent imputation.

## Imputation

Specify chromosomal boundaries in `assets/chromosomal_boundaries.txt` or use the defaults. Run 

```bash
app/m_impute.R
```

Which is an R script which chunks each of the chromosomes into 5MB chunks (as recommended by `Impute2`) and joins together boundary regions, as they are known to have detrimentally low SNP density. The script takes these into account and submits a separate job to the cluster for each chunk. After running, this produces four (plus one) files for each chunk.

```bash
*_region.start.region.end
*_region.start.region.end_info
*_region.start.region.end_info_by_sample
*_region.start.region.end_warnings
(*_region.start.region.end_diplotype_ordering)
```

We save each of the process files in a separate folder, remove them from the original folder, and cat all of the genotypes together into separate chromosome files for easy parallelization. Ensure `grep` ReGeX uses regular ticks, not back ticks, double quotes for variable expansion

```bash
cd /scratch/hpc2862/CAMH/jen/KIS3_AA/out
rsync -a --stat --progress2 * ../process/
ls | grep 'info\|summary\|warnings\|diplotype' | xargs -d"\n" rm 

mkdir ../final
for CHR in $(seq 1 22)
do
    ls | grep "_chr${CHR}.flipped" | xargs -d"\n" cat > ../final/KIS3.imputed.chr${CHR}.gen
done

cp -R ../final ../KIS3_AA_imputed
cp #sample files?
gzip ../KIS3_AA_imputed #check this
```

This produces our final files. 