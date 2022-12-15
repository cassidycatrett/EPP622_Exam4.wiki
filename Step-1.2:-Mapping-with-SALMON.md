Now that we are in our own directory, let's make a SALMON directory for our analyses. 
```
mkdir salmon
cd salmon
```

Now we need to soft link over the files we need for our analysis and we'll check that they all linked over with an `ls` command.
```
ln -s ../../../raw_data/*fastq .
ln -s ../../../../rnaseq/raw_data/*fa .
ls -lt
```

We should now have all the files we need. 

## Indexing the Genome with SALMON
Normally, we would need to index the genome. However, we already have access to an indexed genome so we can skip this step. Here's the code for if we needed to index it. Indexing a genome with SALMON is a bit more complex but still not too bad. Here's the code on how to do it. 

Concatenating the genome to the end of the transcriptome we are trying to index.
```
cat Ppersica_298_v2.1.transcript.fa Ppersica_298_v2.0.fa > Ppersica_298_v2.1.transcript.DECOY.fa
```
Then we need to populate the decoys.txt file with the chromosome names. 
```
grep '^>' Ppersica_298_v2.0.fa | sed 's/>//' > decoys.txt
```
Now we can write our `sbatch` script for indexing with Salmon.
```
#!/bin/bash
#SBATCH -J index
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:00:00
#SBATCH --mem-per-cpu=16G

time /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
        index \
        -t Ppersica_298_v2.1.transcript.DECOY.fa \
        -i salmon_transcripts_index \
        --decoys decoys.txt \
        -k 31
```


## Mapping with SALMON
To map our files with SALMON, we will first need to create a script for our job.
```
vi salmonmap.sh
```
This will take us to a new empty file where we can go into insert mode and paste our job information. 
```
#!/bin/bash
#SBATCH -J salmon
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ccatrett@vols.utk.edu

time \
for file in *fastq
do
sample=$(basename $file ".fastq")
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i /lustre/isaac/proj/UTK0208/rnaseq/raw_data/salmon_transcripts_index \
-l A \
-r ${file} \
--validateMappings \
-o ${sample} \
--threads 4
done
```
To close this file and save the information, press `escape` and then `:wq` and enter. This will save the changes made to the file. 

Once our file has been made, we can submit our job to ISAAC with an `sbatch` command
```
sbatch salmonmap.sh
```

Once our job has finished running, we can use an `ls` command to see that this returned several new directories. Within each of these directories, there is a log directory we can navigate into to see information about how well our reads mapped and other information about our reads

## Pulling information from output files
Using a grep command, we can pull out information about all of our reads.
```
for fq in *fastq
do
sample=$(basename $fq ".fastq")
echo "COMPLETED ${sample}"
grep 'Number of mappings discarded because of alignment score' ${sample}/logs/salmon_quant.log
grep 'Number of fragments entirely discarded because of alignment score' ${sample}/logs/salmon_quant.log
grep 'Number of fragments discarded because they are best-mapped to decoys' ${sample}/logs/salmon_quant.log
grep 'Number of fragments discarded because they have only dovetail (discordant) mappings to valid targets' ${sample}/logs/salmon_quant.log
grep 'Mapping rate' ${sample}/logs/salmon_quant.log
done
```

Again, we can also pull information related to specific genes.

```
for fq in *fastq
do
sample=$(basename $fq ".fastq")
echo "COMPLETED ${sample}"
grep 'Prupe.6G364900.1' ${sample}/quant.sf
grep 'Prupe.1G531100.1' ${sample}/quant.sf
grep 'Prupe.1G531100.2' ${sample}/quant.sf
grep 'Prupe.1G531400.1' ${sample}/quant.sf
grep 'Prupe.1G549600.1' ${sample}/quant.sf
grep 'Prupe.1G549600.2' ${sample}/quant.sf
grep 'Prupe.1G549600.3' ${sample}/quant.sf
done
```

Information from these commands can be found in Step 2. 



