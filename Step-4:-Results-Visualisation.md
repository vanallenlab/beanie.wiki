

## Bar Plot

All signatures which have significant p values are shown in this plot, with the height of the bar being the log(p). Robustness and directionality are also shown in the plot.
```
beanie_obj_melanoma.BarPlot()
```
![](https://github.com/sjohri20/beanie/blob/main/figs/barplot.png)

## Dropout Plot 

This plot is specially for visualising the non-robust signatures in detail. It shows which patients led to the non-robustness of a particular signature, and also how many signatures became non-robust because of one particular patient. This is important to find patient outliers whose biology is very different from the other samples in the dataset.
```
beanie_obj_melanoma.PatientDropoutPlot()
```
![](https://github.com/sjohri20/beanie/blob/main/figs/dropoutplot.png)
## Heatmap 

This plot shows the top genes for each signature. By default it plots for 5 signatures which have lowest corrected p-values, but it is recommended that the user uses this plot to visualise for other signatures too. A list of signature names to be plotted can be passed as a parameter to this function.
```
bobj.HeatmapDriverGenes(signature_names = ["signature_1", "signature_2", "signature_3", "signature_4", "signature_5"])
```
<p align="center">
   <img src = "https://github.com/sjohri20/beanie/blob/main/figs/heatmap.png" width="400" height="500">
</p>

## Upset Plots 

This plot is used for visualising the overlap between the top 10 ranked genes across different signatures. A list of signature names can be provided. If no list is provided, by default, the top 5 signatures with lowest p values are used for plotting.
```
bobj.UpsetPlotDriverGenes(signature_names=["signature_1", "signature_2", "signature_3", "signature_4", "signature_5"])
```

Similarly, overlap between the all genes for signatures can also be seen. A list of signature names can be provided. If no list is provided, by default, the top 5 signatures with lowest p values are used for plotting.
```
bobj.UpsetPlotSignatureGenes(signature_names=["signature_1", "signature_2", "signature_3", "signature_4", "signature_5"])
```