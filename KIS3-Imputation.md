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

