Comparing multiple genomic scores at multiple regions sets
==========================================================

Description of the tool
-----------------------

**dsCompareCurves** assesses if multiple genomics signals (ChIP-seq, ATAC-seq, etc as .bigwig files) are significantly different or not for multiple region sets (.bed files), and specifically on which bins. ``dsCompareCurves`` two methods to do so: bootstraps and per-bin corrected Wilcoxon Rank-sum tests. The input for ``dsCompareCurves`` comes from deepTools ``computeMatrix --outFileNameMatrix``, that thus must be used prior to ``dsCompareCurves``. 

In a nutshell, ``dsCompareCurves`` is replacing deepTools ``plotProfile``, but with customisable, scalable and publication ready plots, in addition to providing statistical analyses.

``dsCompareCurves`` compares regions for each signal (``--comparison regions``), or compares all signals for each region set (``--comparison scores``).

Concerning the plots and as the other deepStats tools, a lot of parameters can be customized: plot colors (although the basic color scale is color-blind friendly), fonts, plot size and size ratio.

Example usage
-------------
Below you can find an example of regions comparison.
We consider two set of regions, conserved genes, and unconserved genes in Drosophila melanogaster. We want to know which histone marks from modENCODE are differentially enriched between these two regions sets.
Prior to ``dsCompareCurves``, we used **deepTools** ``computeMatrix scale-regions`` with the two bed files as regions, and the three histone marks bigwig tracks as scores. We also added the optional parameter ``outFileNameMatrix`` in order to get the output as a tab-delimited file (.txt).

```
computeMatrix -R conserved_genes.bed unconserved_genes.bed \
-S H3K4me3_modENCORE.bw H3K36me3_modENCORE.bw HP1a_modENCODE.bw \
-a 1000 -b 1000 -m 3000 -o deeptools_computeMatrix_output.npz \
--outFileNameMatrix deeptools_computeMatrix_output.txt 
```

For more information about deepTools computeMatrix: https://deeptools.readthedocs.io/en/develop/content/tools/computeMatrix.html

The latter file `deeptools_computeMatrix_output.txt ` is then used as input for the present tool in "regions" mode, in order to compare the conserved and unconserved genes for each one of the three histone marks scores.

```
dsCompareCurves -i dt_matrix.txt -o output \
--signalName "ChIP-seq normalized Log2ratio" \
--scoreLabel "H3K4me3;H3K36me3;HP1a" \
--regionLabel "Conserved genes;Unconserved genes" \
--comparison regions -b 1000 -p 20
```

You can find an image describing the outputs below using the said data set and the parameters used for the same analysis on Galaxy:

Example parameters for Galaxy
-----------------------------

<img src="https://raw.githubusercontent.com/gtrichard/deepStats/master/docs/images/dsCompareCurves_galaxy.png" height="900px">


Example Output description
--------------------------

![output_explanation](https://raw.githubusercontent.com/gtrichard/deepStats/master/docs/images/dsCompareCurves_doc.png)