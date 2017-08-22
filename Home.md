Welcome to the Unifam wiki!
# UniFam
## Full sequence protein annotation with UniProt-based Families
UniFam includes a database of protein families generated based on UniProt, and provides a pipeline to annotate either a genome or a set of proteins. UniFam also provides users an option to run other bioinformatics tools to extract genomic information and reconstruct metabolic pathways. Go to http://unifam.omicsbio.org to submit your annotation jobs with Unifam! See our paper in BMC Evolutionary Biology for a phylogenomic study of prokaryotes based on UniFam annotation, and comparison benchmark with other protein annotation programs.

## Envirionment Requirement
Required:

Python 2.7.2 or above, and "argparse" module to run the Python scripts

HMMER 3.1 for protein annotation

Pipeline was tested on Linux and MacOS systems, not Windows.

Optional:

MPI library for distributed computing on multiple computer nodes

Prodigal v3.0 for prokaryotic gene calling

RNAmmer for predicting RNAs

tRNAscan for predicting tRNAs

Pathway-Tools for pathway reconstruction

## Instructions

### Run unifam on a single node computer
Download the package, and extract the files from the archive.

Provide the configuration file. An easier way to do this is to copy the sample configuration file and edit it according to the provided direction. Start from section "UniFam" at the bottom. Please make sure to change the names of directories, check the input format, and decide if any of the modules should be executed. If a particular module is needed, go to the corresponding section in the configuration file and configure the path to its executable, and parameters.

Run the main script in the src directory.

``python UniFam.py -c configFile -i inputfile``

configFile is as described in step 2; inputfile should be in fasta format, either of genome sequence (DNA), or proteins in a genome; outputfile is the output annotation file for the provided genome (proteins)

### Run unifam on super computers

use aprun or mpirun

``aprun -n12800 -d1 -N16 -m 2G command``

command:

``unifam_mm -ih hmm_model_folder -ip protein_folder -fh hmm_model_summary_file -fp protein_list_summary_file -od mm_output_dir``

``unifam_mma -hd mm_output_dir -fd protein_folder -data Annotation_database -dtype all/prok -od mma_output_dir``

Concatinate result:

``cat mma_output_dir/*.annot > allresult.annot``

``cat mma_output_dir/*_annot.faa > allannotated.faa``