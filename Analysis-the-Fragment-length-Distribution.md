Majority of studies in cfDNA would like to explore the characteristic fragmentation pattern. This package can extract the length of DNA fragment inferred from mapping location of a paired-read. The overall fragment length in the sample can be extracted and visualized in a distribution plot.

### Plot fragment-length distribution with **plot_fragment_dist** function by providing a list of SampleBam object.
```
plot_fragment_dist(list("Patient.1"=sample_bins))
```
This plot shows distribution of fragment length. In general, fragments having 167 bases are the majority of cfDNA in plasma, whereas other source (e.g. CSF or urine) are more fragmented into less than 147 base. However, tumor-derived cfDNA are observed to be shorter than cfDNA of non-tumor origin.

We can compare a set of sample together with **plot_fragment_dist** function.

