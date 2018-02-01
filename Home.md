# NOTE: This wiki is still undergoing development

## RUFUS: Reference free K-mer based variant caller

  ![logo](http://resources.richardsw.com/RUFUS-small.png)

Author: John Andrew Reiser Farrell

Lab: [Marth Lab](http://marthlab.org)

Contact: JAndrewRFarrell@gmail.com

## Why Use RUFUS?

RUFUS offers completely reference free variant detection with the ability to
detect all of the variation that mapping based methods are currently capable of.
RUFUS analyzes the k-mer count distribution between two samples to create an
accurate model of read coverage across the genome. This model can then be
leveraged to detect SNVs, Insertions and deletions, and copy number variants
between a pair of Illumina sequenced samples. RUFUS does not require the massive
computing power, or multiple sequencing libraries, which are required by whole
genome assembly methods. This makes RUFUS particularly useful for
researchers working on organisms for which there is no reference or a very poor
reference. Additionally by removing the reference from mutation detection,
reference bias is eliminated improving detection in 3 ways; Variations that occur in DNA that is either missing from the reference or is unmappable can now be discovered, improved the detection of INDELLs as well as improving the detection of rare variations due to the lack of bias, and a massive improvement in specificity as mapping error has been completely eliminated which contributes the majority of false positive calls in mapping based method.


### [Current applications](https://github.com/jandrewrfarrell/RUFUS/wiki/Current-Applications)

### [External Dependencies](https://github.com/jandrewrfarrell/RUFUS/wiki/External-Dependencies)

### [Future Applications](https://github.com/jandrewrfarrell/RUFUS/wiki/Future-Applications)

### [Literature](https://github.com/jandrewrfarrell/RUFUS/wiki/Literature/)

### [Methodology](https://github.com/jandrewrfarrell/RUFUS/wiki/Methodology)

### [User Manual](https://github.com/jandrewrfarrell/RUFUS/wiki/User-Manual)

### [Why isn't RUFUS working???](https://github.com/jandrewrfarrell/RUFUS/wiki/Why-Isn't-RUFUS-working%3F%3F%3F)

### [Workflow](https://github.com/jandrewrfarrell/RUFUS/wiki/Workflow)
