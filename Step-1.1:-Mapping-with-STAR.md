Now that we are in our own directory, let's make a STAR director for our analyses. 
```
mkdir star
cd star
```

Now we need to soft link over the files we need for our analysis and we'll check that they all linked over with an `ls` command.
```
ln -s ../../../raw_data/*fastq .
ln -s ../../../../rnaseq/raw_data/*fa .
ls -lt
```

We should now have all the files we need. 

## Indexing the Genome with STAR

Normally, we would need to index the genome. However, we already have access to an indexed genome so we can skip this step. Here's the code for if we needed to index it. When working in ISAAC, all jobs are submitted through a `SBATCH` script so all of my code will be written to be put into a file for that. 
```
#!/bin/bash
#SBATCH -J star-index
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:30:00
#SBATCH --mem-per-cpu=16G

module load star

STAR \
--runMode genomeGenerate \
--genomeDir STAR_idx \
--genomeFastaFiles Ppersica_298_v2.0.fa \
--runThreadN 1 \
--genomeSAindexNbases 11 \
--sjdbGTFfile Ppersica_298_v2.1.gene_exons.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 149
```

## Mapping with STAR
To map our files with STAR, we will first need to create a script for our job.
```
vi starmap.sh
```
This will take us to a new empty file where we can go into insert mode and paste our job information. 
```

#!/bin/bash
#SBATCH -J star-map
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ccatrett@vols.utk.edu

module load star

time \
for file in *fastq
do
sample=$(basename $file ".fastq")
STAR \
--genomeDir /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx \
--runThreadN 8 \
--readFilesIn $file \
--outFileNamePrefix ${sample}. \
--outSAMtype BAM SortedByCoordinate \
--quantMode GeneCounts
done
```
To close this file and save the information, press `escape` and then `:wq` and enter. This will save the changes made to the file. 

Once our file has been made, we can submit our job to ISAAC with an `sbatch` command
```
sbatch starmap.sh
```

Once our job has finished running, we can use a `cat` command to get information from our output files. 
```
cat <filename>.Log.final.out
```
This will allow us to see different parameters on how well our reads were mapped and other information about our reads. 

## Pulling information from output files
Using a `grep` command, we can pull out information about all of our reads. 
```
grep 'Number of input reads' *Log.final.out
grep 'Uniquely mapped reads %' *Log.final.out
grep '% of reads mapped to multiple loci' *Log.final.out
grep '% of reads mapped to too many loci' *Log.final.out
grep '% of reads unmapped: too many mismatches' *Log.final.out
grep '% of reads unmapped: too short' *Log.final.out
grep '% of reads unmapped: other' *Log.final.out
grep '% of chimeric reads' *Log.final.out
```

We can also look at information related to specific genes. 
```
grep 'Prupe.6G364900' *ReadsPerGene.out.tab
grep 'Prupe.1G531100' *ReadsPerGene.out.tab
grep 'Prupe.1G531400' *ReadsPerGene.out.tab
grep 'Prupe.1G549600' *ReadsPerGene.out.tab
```

Results of these commands can be found in Step 2. 

