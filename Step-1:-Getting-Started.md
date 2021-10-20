# Prepare Input files

It is recommended to use BEANIE after cell type annotations. Therefore, the counts matrix and the metadata file should be prepared only for the subset of cells belonging to the cell type being tested.

For extracting a subset of cells -
```
# For a Seurat object sobj
sobj_subset = subset(sobj, idents=c("Malignant"))

# For an AnnData object adata
adata_subset = adata[adata.obs.cell_type=="Malignant",:]
```

## Counts Matrix
BEANIE uses the (genes x cells) counts matrix as input. `.csv`, `.tsv`, `.h5ad` file formats are acceptable. It should also be specified whether the input counts matrix is normalised, by setting the parameter `normalised = True` in BEANIE's object definition (by default, it is **False**)

### Preparing Counts Matrix from a Seurat Object

For a Seurat object `sobj_subset` containing cells from the particular cell type to be tested - 

```
# For .csv format
write.csv(sobj_subset@assays$RNA@counts, "counts.csv", quote=F)
```
Counts matrix prepared in this way is usually already normalised if the Seurat workflow is followed. So `normalised = True` must be set.

### Preparing Counts Matrix from an Anndata Object

For an Anndata object `adata_subset` containing cells from the particular cell type to be tested - 

```
# For .csv format
counts_df = pd.DataFrame(adata_subset.raw.X, index = adata_subset.raw.var_names, columns=adata_subset.raw.obs_names)
counts_df.T.to_csv("counts.csv")
```
Counts matrix prepared in this way is usually already normalised if the Scanpy workflow is followed. So `normalised = True` must be set.


It is also possible to use the Anndata object directly as input - in this case, BEANIE first looks at the `.raw` layer, and if it is not present then looks at the default layer. It is important that the data in this layer is only normalised and **NOT** scaled.

```
# For .h5ad format
adata_subset.write_h5ad("adata_subset.h5ad")

```

## Metadata File

This file should contain two columns, `patient_id` and `group_id`, corresponding to each cell present in the counts matrix. Presently, the method only supports comparisons between two treatment groups. `.csv` and `.tsv` formats are accepted.

### Preparing metadata file from a Seurat object 

For a seurat object `sobj_subset` containing cells from the particular cell type to be tested -
```
write.csv(sobj_subset@meta.data, "metad.csv", quote=F)
```

### Preparing metadata files from an Anndata object 

For an Anndata object `adata_subset` containing cells from the particular cell type to be tested -
```
adata_subset.obs.to_csv("metad.csv")
```

## Test Signatures File

This file should contain the list of genes belonging to the corresponding test signatures. The acceptable formats are as follows -
* `.gmt` - each row containing the gene names of particular signature; row names corresponding to test signature.
* `.csv`/`.tsv` - every column containing the gene names of particular signature; column names corresponding to test signature.

