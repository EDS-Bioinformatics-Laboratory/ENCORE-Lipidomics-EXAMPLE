# DEV-EncoreBarth: online example project of the ENCORE Lipidomics Template

**[Open the ENCORE example project](https://eds-bioinformatics-laboratory.github.io/ENCORE-Lipidomics-EXAMPLE/0_PROJECT.html)**

This repository holds the HTML pages of DEV-EncoreBarth, a complete, filled-in
project of the
[ENCORE Lipidomics Template (ELT)](https://github.com/EDS-Bioinformatics-Laboratory/ENCORE-Lipidomics-TEMPLATE),
version v2.1, so that the project can be browsed online. The link above opens
the start page of the project (`0_PROJECT.html`); every folder has a
`0_README.html` page that describes its contents and links to the results.
The folder structure is that of the project itself.

## The example project

Untargeted LC-MS lipidomics of human cardiac tissue: 5 non-failing donors
(Group_01_Control) and 5 individuals with Barth syndrome (Group_02_Barth),
with pooled QC samples and blanks, measured in four modes (normal phase and
reversed phase, each in negative and positive ionisation) on a Thermo
Scientific Q Exactive Plus. The samples come from Schomakers et al.,
EMBO Mol Med 2025 (doi:[10.1038/s44321-025-00320-5](https://doi.org/10.1038/s44321-025-00320-5)).
It is the example in the Quick start guide of the ELT manual.

## What the pages show

- **Data**: the sample lists, sample filters and internal standards, and the
  measurements of each mode.
- **Preprocessing** (xcms): the settings, and per mode the total ion
  chromatograms (all injections together and one per injection) and the
  internal standard plots.
- **Annotation**: the annotated data (`MS_data.xlsx`) and the internal
  standard plots after annotation.
- **Statistics**: the reports (PDF) of the comparison of the two groups and of
  all groups, with PCA, PLS-DA, heatmap and volcano plots, and extracted ion
  chromatograms of the top 10 lipids of the comparison.
- **Pipeline and software environment**: the code and settings of each step,
  and the versions of the software used.

## Left out of the online demo

The mzML files, the intermediate results of R (`.Rdata`), the peak group lists
and the statistical output that the pages do not link to are not in this
repository. Links to them, the links to the vendor RAW files in the internal
archive, to the (private) development repository of the statistics pipeline
and the e-mail links open a page that explains why the link does not work in
the demo and where the file can be found.

## Download the complete project

The complete project, including the mzML files, is in the Zenodo record
doi:[10.5281/zenodo.24783006](https://doi.org/10.5281/zenodo.24783006).
This DOI is reserved: the record will be available once it is published.
The Apptainer image used for the preprocessing is
doi:[10.5281/zenodo.24717796](https://doi.org/10.5281/zenodo.24717796).

## License

See [LICENSE.md](LICENSE.md): CC BY-NC-SA 4.0, as the template and the Zenodo
record.
