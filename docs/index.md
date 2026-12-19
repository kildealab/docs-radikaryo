# RadiKaryo Web Documentation

Click on the [RadiKaryo](https://radikaryo.kildealab.com)<sup><a id="cite-1" href="#ref-1">[1]</a></sup> 'How to use' section for a quick start guide, otherwise read the full documentation here.

## Input SDD or SDR files

#### 1. Choose data file type 

- **Standard for DNA Damage (SDD) file<sup><a id="cite-2" href="#ref-2">[2]</a></sup>**: an SDD file, with the DNA damage before repair. 
- **Standard for DNA Repair (SDR) file<sup><a id="cite-3" href="#ref-3">[3]</a></sup>**: an SDR file, with the mutations left after DNA repair, modeled using mechanistic DNA repair packages such as MEDRAS-MC<sup><a id="cite-4" href="#ref-4">[4]</a></sup>.

#### 2. Select file
From your file explorer or drag and drop an SDD/SDR data file into the dashed data box. 

#### 3. Use Demos
If you do not have data files of your own but would like to see how the program works, **Choose Demo SDD / Choose Demo SDR**: draws an example file at once, with the genome chosen under **2. Genome**, or **Human T2T-CHM13v2.0** by default if no other option is chosen.

#### 4. Clear fields 
Removes SDD/SDR files chosen, including demos, or pasted data.

#### 5. Warnings
If an SDD/SDR file type is chosen but the opposite is specified, a warning will appear to ask the user to ensure the correct file type is chosen.

#### 6. Text box
Optionally, you can paste your SDD/SDR data in the text box/ If the text box data from the selected SDD/SDR file is edited, the text box data will be used by RadiKaryo to generate karyograms and the file summary.

<p align = "center">
<img src="img/data_section.svg" alt="RadiKaryo Data section options"><br>
<em> How to use the different options in the Input SDD or SDR files section.</em>
</p>

## Choose Genome Build

#### 1. Human genome files
Centromere and cytoband ranges for each human chromosome can be specified using the following human genome builds: T2T-CHM13v2.0 (hs1) (2022), GRCh38 (hg38) (2013), GRCh37 (hg19) (2009), obtained from the [USCS Genome Browser](https://genome.ucsc.edu/cgi-bin/hgTables)<sup><a id="cite-5" href="#ref-5">[5]</a></sup>. The cytobands are shown in the zoomed view of a chromosome, not the overall karyogram image.

#### 2. Metacentric genome
If the user is unsure of their genome, or their genome model does not resemble any realistic genome, this options allows all chromosomes to be drawn with centromeres at 50% of their lengths, with no additional cytoband information in the detailed chromosome view.

#### 3. User-defined genome files
Specify your own cytoband file (centromeres + cytobands) or centromere file (centromeres only), obtained from [USCS Genome Browser](https://genome.ucsc.edu/cgi-bin/hgTables), **unzipped**.
Give **one** file, and say which kind it is:

- **Cytoband file**: draws the centromeres (from its `acen` bands) and the cytobands in the detailed chromosome view.
- **Centromere file**: draws only the centromeres, at their positions in base pairs. No cytobands are drawn in the detailed chromosome view.

#### 4. Warnings 
If you specify one file type but input another, a warning will appear above the paste box asking you to switch the specified file type or the input file. 

#### 5. Text Box
You can also paste a genome file's contents into the paste box

<p align = "center">
<img src="img/genome_section.svg" alt="RadiKaryo Genome section options"><br>
<em> How to use the different options in the Choose Genome Build section.</em>
</p>

### How to download from the [UCSC Genome Browser](https://genome.ucsc.edu/cgi-bin/hgTables): 
1. Choose your genome and assembly. 
2. Choose group **Mapping and Sequencing**. 
3. Choose track **Chromosome Band** (table `cytoBand`) or **Centromeres** (table `centromeres`).
4. Define region of interest as **Genome**.
5. Choose output format **All fields from selected table**.
6. Click **Get output**. The same tables are also in each assembly's download folder (for example `cytoBand.txt.gz`): unzip these first.

<p align = "center">
<img src="img/uscs_fields.svg" alt="USCS Genome Table Browser fields"><br>
<em> How to use the USCS Genome Browser to obtain cytoband and centromere data tables for a given genome build.</em>
</p>

The file must be plain text, separated by tabs or commas (.txt, .tsv or .csv). Zipped (.gz) files are not read.
A cytoband file looks like this (chromosome, start, end, band name, Giemsa stain; rows from GRCh38/hg38):

```
chr1    0           2300000     p36.33  gneg
chr1    2300000     5300000     p36.32  gpos25
...
chr1    121700000   123400000   p11.1   acen
chr1    123400000   125100000   q11     acen
```

A centromere file has one or more rows per chromosome (chromosome, start, end); for each chromosome, the
centromere spans from its first start to its last end. Extra columns, such as UCSC's first `bin` column, are fine:

```
chr1    122026459   124932724
chr2    92188145    94090557
```

- Only rows for `chr1`, `chr2`, ..., `chrX` and `chrY` are used; other rows (such as `chrM`, `chrUn_...` or `..._random`)
  are skipped. `chr1` applies to both homologs of chromosome 1.
- Cytobands are stretched to the size of each chromosome in your SDD/SDR file. Your data is never changed.
  RadiKaryo notes which chromosomes differ in size by more than 1%.
- A chromosome missing from your centromere file gets its centromere at 50% of its length.
- Centromeres are taken from the `acen` bands as given in the cytoband file: RadiKaryo does not check them.

### Submit 
Sends the data to the server and runs RadiKaryo. Large files can take a minute or two.

### Open Karyogram Viewer
Opens an overlay with two tabs, one with the karyogram and one with the summary file for quick checking. See below for more details of how to use the Karyogram web viewer. 

#### Using Karyogram Web Viewer
1. Two tabs at the very top, one for the karyograms for all cells, and one for the .txt summary file to both be available at a quick glance. The option to open the web viewer in a new tab is also available at the click of a button on the top right next to the 'X' exit button.
2. RadiKaryo version number and SDD/SDR file name in the top of the tab.
3. Previous/Next buttons to change karyograms for each cell, as well as a scroll wheel to choose a particular cell karyogram.
4. Zoom buttons in the upper right, -/+, Fit, 100%.
5. Karyogram image download options PNG/SVG for a given cell, or download all cells as a .zip file.
6. Summary box at the top of the karyogram providing relevant simulation parameters and a summary of the total number and type of damage/mutations across all chromosomes in that specific cell. 
7. Clickable chromosome labels that show the counts of the number and type of each damage/mutation for both homologs of a given chromosome.
8. Hint at the bottom of the viewer letting the user know they can click a chromosome to see a detailed view, or click on a chromosome label to see the number and type of damage/mutation per chromosome for both homologs. 

<p align = "center">
<img src="img/karyogram_parts.svg" alt="Different information stored on the karyogram viewer"><br>
<em> How to use the different sections of the karyogram viewer.</em>
</p>


#### Detailed Chromosome View 
1. After clicking one of the chromosomes, the SDD/SDR file name is in the upper left. 
2. Previous/Next buttons allow the user to view each chromosome sequentially without leaving the detailed viewer. 
3. Zoom -/+/Whole Homolog options available to zoom in to different regions along the chromosome, as well as scroll/pinch capabilities.
4. Detailed chromosome view image download options as either a PNG/SVG.
5. A title describing the cell, chromosome, homolog, and genome build used to generate the detailed chromosome image with corresponding centromere and cytoband ranges.
6. On the left, a legend of symbols and a summary of the number and type of each damage/mutation on that specific homolog.
7. Hovering over different regions of the chromosome show the different fragment origins (for DNA mutations) or different damages at a given base pair distance from the start of the chromosome's p arm (DNA damages).
8. Beside the cairo-based chromosome drawing are the cytobands for the given genome, which is defined in the title of the detailed karyogram image. 
9. In the bottom right, a search bar to specify a given genomic region (in base pairs) to zoom in to.
10. At the bottom, hints on how to use the detailed chromosome viewer. 

<p align = "center">
<img src="img/detailed_parts.svg" alt="Different information stored on the detailed chromosome viewer"><br>
<em> How to use the different sections of the detailed chromosome viewer after clicking a chromosome in the karyogram web viewer.</em>
</p>

### Download summary file 
Quickly download .txt summary file of the SDD/SDR files, summarizing the simulation parameters as well as the number and type of damage/mutation across each chromosome per cell, for each cell, as well as across all cells in a simulation.  


## Limits and privacy
- Files can be up to 50 MB. For bigger files, use the RadiKaryo program on your own computer.
- A run that takes longer than 5 minutes is stopped.
- Your data and results are kept on the server only to show them to you, and are deleted after 60 minutes.

## Common problems
**"RadiKaryo could not process this data"**: the messages under it come from RadiKaryo and say what it could not read.

  - **"Expected an SDR file, but the file given is an SDD file"** (or the other way round): choose the other button under **1. Data**.
  - **"Expected a cytoband file, but the file given is a centromere file"** (or the other way round): choose the other kind of file under **2. Genome**.
  - **"... is gzip-compressed"**: unzip the file first and give the .txt file.

**"The server is busy"**: other people are drawing karyograms. Try again in a minute.

**"Results no longer available"**: results are deleted after 60 minutes. Run your data again.

## Citations

[1] <span id="ref-4"></span>https://github.com/kildealab/RadiKaryo

[2] <span id="ref-1"></span>Schuemann, J., McNamara, A. L., Warmenhoven, J. W., Henthorn, N. T., Kirkby, K. J., Merchant, M. J., Ingram, S., Paganetti, H., Held, K. D., Ramos-Mendez, J., Faddegon, B., Perl, J., Goodhead, D. T., Plante, I., Rabus, H., Nettelbeck, H., Friedland, W., Kundrát, P., Ottolenghi, A., Baiocco, G., … McMahon, S. J. (2019). A New Standard DNA Damage (SDD) Data Format. Radiation research, 191(1), 76–92. https://doi.org/10.1667/RR15209.1

[3] <span id="ref-2"></span>https://github.com/Zhenlun/generate-standard-DNA-repair-with-medras-mc

[4] <span id="ref-3"></span>https://github.com/sjmcmahon/Medras-MC.git

[5] <span id="ref-5"></span>Casper, J., Speir, M. L., Raney, B. J., … (2026). The UCSC Genome Browser database: 2026 update. Nucleic Acids Research, 54(D1), D1331–D1335. https://doi.org/10.1093/nar/gkaf1250
