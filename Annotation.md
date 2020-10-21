PIPprofileR is able to use an annotation file to allow :
- the specific search of a PIP profile for a given feature ([documentation](https://github.com/IFB-ElixirFr/PIPprofileR/wiki/Feature-filters)) ;
- Enrich the exploration of the PIP profile over the complete sequence ([documentation](https://github.com/IFB-ElixirFr/PIPprofileR/wiki/PIP-profile-exploration)). 

## Import an annotation file

### Type files

The application is able to import several types of annotation files: 
- GFF3, GFF2/GTF (more information about the format: [here](https://www.ensembl.org/info/website/upload/gff.html)) 
- bed (more information about the format: [here](https://www.ensembl.org/info/website/upload/bed.html)). 

<p align="center">
<figure>
    <img src="https://github.com/IFB-ElixirFr/PIPprofileR/blob/main/wiki/annotation/import.png" alt="Figure 1"/><br>
    <figcaption><b>Figure 1 </b>| Screenshot of the annotation file import </figcaption>
</figure>
</p>

### Preview
When you import an annotation file as a GGF3 file (available [here](https://github.com/IFB-ElixirFr/PIPprofileR/blob/main/dataExample/GCF_009858895.2_ASM985889v3_genomic.gff)), a preview of the import is offered (Figure 2). 

<p align="center">
<figure>
    <img src="https://github.com/IFB-ElixirFr/PIPprofileR/blob/main/wiki/annotation/importPreview.png" alt="Figure 2"/><br>
    <figcaption><b>Figure 2 </b>| Preview of GFF3 file </figcaption>
</figure>
</p>

### Import error

This preview represents exactly how the application will read the file and therefore allows to anticipate possible reading problems. An example is shown in figure 3 with the reading of a file containing sequences in fasta format. You can get more help by clicking on "more" (scroll down figure 3). To test this functionality, you have at your disposal an error file: [here](https://github.com/IFB-ElixirFr/PIPprofileR/blob/main/dataExample/error.gff). 

<p align="center">
<figure>
    <img src="https://github.com/IFB-ElixirFr/PIPprofileR/blob/main/wiki/annotation/importError.png" alt="Figure 3"/><br>
    <figcaption><b>Figure 3 </b>| Import error </figcaption>
</figure>
</p>

## Explore annotation 

When the annotation file has been imported, a new tab appears in the sidebar: `Annotation`.

A table is available with several functionalities (Figure 4) :
- Column filtering ;
- Content search ;
- Link to reference databases (such as NCBI).

<p align="center">
<figure>
    <img src="https://github.com/IFB-ElixirFr/PIPprofileR/blob/main/wiki/annotation/explore.png" alt="Figure 4"/><br>
    <figcaption><b>Figure 4 </b>| Example of annotation exploration </figcaption>
</figure>
</p>


