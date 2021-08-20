### Explore genome-wide short-fragmented cfDNA
First we define the short fragment as fragments having size (by default) between 100 - 150 base and 151 - 250 as the long fragment. Providing a SampleBam object to the function **get_fragment_profile** will return a SampleFragment object.
```
sample_fragment = 
      get_fragment_profile(sample_bins,
                           sample_id = "Patient.1")
sample_fragment$sample_profile  ### Get a table containing sequencing information
```
This SampleFragment contains a dataframe named **sample_profile**. This table contains information about the BAM file and the ratio number of Short/Long fragments. The table below describes important variables.
| Variable            | Description                                                   |
|---------------------|---------------------------------------------------------------|
| Total.Fragments     | Number of fragments (not the number of reads)                 |
| Read.Pairs.in.range | Number of fragments within the defined range (short and long) |
| Mode                | Fragment length of the majority                               |
| short               | Number of short fragments                                     |
| long                | Number of long fragments                                      |
| S.L.Ratio           | short/long; Ratio of short fragment over long fragment        |

Variables with "\_*corrected" are the GC-bias and mappability corrected value. For example, S.L.Ratio*\_*corrected is the result of short.corrected / long.corrected; These value are the value to be used for further analysis.*

### Plot Genome-wide Short-fragmented Ratio
Not only sample-wise quantification is provided by the function but also the information per genomic window. SampleFragment contains **per_bin_profile** having the similar variable as previously described. We can visualize S.L.Ratio extensively by function **plot_sl_ratio**.
```
plot_sl_ratio(sample_fragment,ylim = c(0,2.1))
```
The range of S.L.Ratio is broad. It could be as high as 2 or more in sample with high contribution of ctDNA. Adjusting the plot is possible with parameter **ylim** or with other ggplot functions.