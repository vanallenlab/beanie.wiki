To create a new BEANIE object, the following parameters should be specified: `counts_path`, `metad_path`, `sig_path`, `normalised`, and `output_dir`. For example:

```
import beanie as bn
bobj = bn.Beanie(counts_path = "./data/adata_subset.h5ad",
             	     metad_path = "./data/metad.csv",
             	     sig_path = "./data/signatures.gmt",
             	     normalised = True,
                     output_dir = "./beanie_out/")

```

Additional parameters that can be tuned according to the user’s preferences are - 
* `min_cells` - QC parameter to remove samples that have less than the minimum cells specified here. Default value is 50, and it is recommended to set this value equal to or higher than this.
* `bins` - bool parameter to set whether binning by signature size should be done for generating background gene signatures. Default value is **False**. If set = True, `bin_size` can be used for tuning the bin size.  
