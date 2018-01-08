 ## How to use RUFUS:

RUFUS is used by running different scripts on generator files

### Generator files:
 A generator file is a one liner script calling samtools to output fastq data

 In the generator file is where you specify the path of your bam file and the desired [samtools flags](https://broadinstitute.github.io/picard/explain-flags.html)

## Scripts

### RunRUFUS.Trio.sh
This runs RUFUS on two parents, and a child.  It calls De Novo variants only seen in the child.  This script is run using the following command line arguments:


```
bash RunRUFUS.Trio.sh Father.generator Mother.generator Child.generator k-mer_size num_threads 
```

where the first two arguments are the names of the parent generator files, the third argument is the name of the child generator file, the fourth argument is an integer corresponding to desired k-mer size to use, and the final argument is an integer corresponding to the number of threads to use.


### RunRUFUS.Quad.sh

This Runs RUFUS on two parents and two children.  It calls De Novo variants seen only in the subject child. This script is run using the following command line arguments:


```
bash RunRUFUS.Quad.sh Father.generator Mother.generator ControlChild.generator SubjectChild.generator k-mer_size num_threads 
```