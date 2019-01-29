# SMRT Analysis Pipeline

## Prerequirement

- python >= 3.6.0
- R >= 3.4.0

## How to use?

```bash
snakemake
```

---

## SMRT seqeuencing (PabBio®) and SMRT Libray design

### Why SMRT?

Comparison among the different DNA seqeuencing platform

| Method         | Accuracy | Reads per run | Base per Read | Time per run | Cost(\$) per base(M) | repeat |
| -------------- | -------- | ------------- | ------------- | ------------ | -------------------- | ------ |
| Sanger         | 99.99%   | 96            | 1k            | ~3h          | 2000                 | Yes    |
| Ilumina(X10)   | 99.9%    | 3T            | 300bp         | <3d          | 0.05                 | No     |
| PacBio(Sequel) | 85%      | 0.5M          | ~30kb         | ~24h         | 0.5                  | No     |

Sanger sequencing can achieve very high accuracy (Q≥50) and long read (L≥800).
Cause each read is amplified before loading into the chip,
sequencing runs can be perform on the same read repeatly to accomplish any length,
which preverse the linkage information of the whole read.
The only flaw is the cost and thoughput.

Illumina sequencing has the highest thoughput and lowest cost among all sequencing platform.
But the constraints on read length and on-chip amplification technique make it difficult to adapt long reads sample.

PacBio (**Single Molecule Real-Time, SMRT**) sequencing can reach a medium length of ~30kb,
which is more than enough for any amlicon sample.
And the cost is acceptable for high-thoughput application.
The the short board of this platform is the high error rate.

### Why/How to Barcode the sample?

The SMRT sequencing library is in circular form and seperated into different wells (**ZMWs**).
For a given sequencing length <img src="https://latex.codecogs.com/gif.latex?L_{sequencing}" title="L_{sequencing}"/> (eg. 30kb) over a certain read length <img src="https://latex.codecogs.com/gif.latex?L_{read}" title="L_{read}"/> (eg. 3kb),
there are <img src="https://latex.codecogs.com/gif.latex?\frac{L_{sequencing}}{L_{read}}" title="\frac{L_{sequencing}}{L_{read}}"/> (30kb/3kb=10) passes for this molecule.
Sequencing data can be calibrated by the passes of same molecule.

However, even though **within ZMW calibration**, the accuracy just reach ...
**among ZMW calibration** ...

### Where is the sequencing error?

![pacbio platform](img/smrt_platform.jpg)
_Fai etc._

> Considered this two features first

- The SMRT Sequencing is also base on fluorescence of incorporating oligonucleotides.
  Singnal is emitted from a single molecule, which leads to a much higher error rate than cluster fluorescence (Illumina).
  Also because the each signal is not infered from the singal mixture in cluster,
  there is **no canonical quality score** for each seperated base.

- It is expected that only one template molecule in one single well on chip,
  thus the ploymerase jumping effect is unneglectable, and huge amount of false InDel (Insertion and deletion) will observed.
  Meanwhile, there is no synchronized or controled cyle for each molecular,
  so it is different to disect the sequencing signal of polynucleotide repeat region,
  and signal is always splitted in incorrectly (eg: AAA -> AA).

These effects are what we need to control in the following analysis.

---

## How to generate consensus read from SMRT sequencing data?

...

[1] Fai, Rhoads Kin. "PacBio Sequencing and Its Applications." Genomics, proteomics & bioinformatics (2015).
