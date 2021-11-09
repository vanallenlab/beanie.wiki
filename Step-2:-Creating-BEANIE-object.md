For creating a new BEANIE object - 

```
import beanie.beanie as bn
bobj = bn.Beanie(counts_path = "./sample_files/adata_subset.h5ad", 
                 metad_path = "./sample_files/metad.csv",
                 sig_path = "./sample_files/signatures.gmt",
                 normalised = False, min_cells=50, bin_size=10)

```
`min_cells` - QC parameter to remove samples which have less than the minimum cells specified here. Default value is 50, and it is recommended to set this value equal or higher than this.

`bin_size` - parameter to determine the granularity of correction with background distribution. Higher values will lead to lower run time and lesser granularity. This parameter has been not been found to have a large effect on the final results.