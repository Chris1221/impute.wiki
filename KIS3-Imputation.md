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

```
$ cd /path/to/impute
$ git checkout KIS3
```

The code required for splitting the chromosomes is found in two files (master / slave)

```
app/split_by_chr.sh
app/m_split_by_chr.sh
```

Run the master script to submit all jobs

```
$ bash app/m_split_by_chr.sh
```

After splitting by chromosome, we check the alignment of the data against the reference panel:

```
app/align_check.sh
app/m_align_check.sh
```

However, we get errors complaining about duplicated SNPs. We want to eliminate duplicated SNPs, preferentially eliminating the `exm` SNPs. We remove all chromosomal files and residual log files with

```
rm -f neam_alignment_chr*.log
rm -f KIS3_AA_QC_complete_150731_chr*.*
```

We now want to remove the duplicated sites, done with

```
app/remove_dups.R
```

This creates a file named `exclude_snp_list.txt` with 19538 duplicated SNPs that will be removed from the analysis. We then split the data by chromosome again, and redo the alignment check:

```
app/m_split_by_chr2.sh
app/m_align_check.sh
```

which runs through without issue. 

