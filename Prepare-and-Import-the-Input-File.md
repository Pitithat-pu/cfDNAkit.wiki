A sequencing coordination-sorted BAM file of cfDNA from any liquid biopsy source (e.g. blood-plasma, CSF, urine) should be application. Please make sure that the sequence were mapped onto the correct reference genome and examine sequencing coverage before further analysis. 
cfdnakit supports the human reference genome GRCh37(hg19) and the mouse reference genome GRCm38 (mm10).

### Read the BAM file with **read_bamfile**
```
library(cfdnakit)    ### load cfdnakit package
sample_bins = read_bamfile(bamfile_path = "Patient1.bam", binsize = 1000)
```
This function uses Rsamtools::scanBam to read the BAM. It will create an index file (.bai) if the file doesn't exist. Only mapped reads having mate mapped onto minus strand are considered. The function excludes reads with duplicate-flag (Markduplicated) or have mapping quality (mapq) less than 20 by default. The function also filter out reads mapped onto the blacklist regions including regions in the ENCODE DAC blacklisted  and the centromere. Lastly, cfdnakit will extract fragment length (TLEN) per equal-sized non-overlapping bin. The parameter binsize control the bin size. The function will return an object named as SampleBam object.

### Mouse cfDNA
By default, cfdnakit will consider the sample as human cfDNA and apply the human blacklist regions. For mouse cfDNA, cfdnakit doesn't filter the blacklist region. 
```
sample_bins = read_bamfile(bamfile_path = "mouse1.bam", binsize = 1000,genome="mm10")
```


