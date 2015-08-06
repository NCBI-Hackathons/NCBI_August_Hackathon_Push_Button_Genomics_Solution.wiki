#Authors
Carlos Borroto, Octavio Juares-Espinosa, Segun Jung, Vincent Laufer, Hua Ling, Christopher Owen, Nicolas Vince, Erin Wagner, Eric Weitz, and Martine Zilversmit

# Summary
The central purpose of Phenotypic Impact Estimator for Genomic Variants (PIE-GV) tool is to use molecular predictions combined with published validated functional information to identify likely variants from mapping Next-Generation Sequencing (NGS) data.   This program integrates standard and novel tools for NGS sequence mapping and annotation and allows for the analysis of FASTQ, BAM, VCF and SRA accessions as input formats.

Reference Genome: GRCh38.p2, accession number:GCF_000001405.28

# Modules
Note: Pipeline assumes FASTQ files have been QC'd  

1) Alignment: Maps PE-FASTQ files to the reference genome  
BWA 0.7.12 (http://bio-bwa.sourceforge.net/) 
* Default parameters for paired-end reads as suggested in BWA documentation
* `bwa mem`
	
2) Variant Calling: Calls variants in BAM file from alignment module  
Samtools 0.1.19 (https://github.com/samtools/samtools)  
* `samtools rmdup`  
		
freebayes v9.9.2-27 (https://github.com/ekg/freebayes)  
* Default parameters
	
vcflib  (https://github.com/ekg/vcflib)  
* `vcffilter`  
* Default parameters except `-f "QUAL >30"`
	
3) Variant Annotation: Annotates .vcf file produced from the variant calling module  
SnpEff 4.1g (http://snpeff.sourceforge.net/index.html)
* [-c config?]
* parameter 1
* parameter 2
* parameter 3

SnpSift (http://snpeff.sourceforge.net/index.html)
* `annotate -dbsnp -clinvar`

4) Reference Liftover: Remap variant coordinates in the annotated .vcf file from one reference build to another  
NCBI remap [API accessed August 5 2015] (http://www.ncbi.nlm.nih.gov/genome/tools/remap/docs/api)  
* Converts GRCh37.5 (accession number:GCF_000001405.17) to GRCh38.p2 (number:GCF_000001405.28)
* `remap_api.pl --mode asm-asm --from GCF_000001405.17 --dest GCF_000001405.28 --annotation {name}.vcf --in_format vcf --out_format vcf --annot_out {name}.GRCh38.vcf`

5) Gene Parser
* 
* 
* 