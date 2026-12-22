# BF528 Genomics Pipelines

Three reproducible Nextflow pipelines I built for BF528 at Boston University. Each one takes raw sequencing reads through quality control, analysis, and interpretation on the BU Shared Computing Cluster.

| Project | What it does | Tools | Repo |
|---------|--------------|-------|------|
| Hybrid Genome Assembly | Assembles a bacterial genome from Nanopore long reads and polishes it with Illumina short reads, then evaluates and annotates it | Filtlong, Flye, Bowtie2, Pilon, QUAST, BUSCO, Prokka | [hybrid-genome-assembly-pipeline](https://github.com/kennethho193/hybrid-genome-assembly-pipeline) |
| RNA-seq | Takes paired-end reads from FASTQ to a gene-level counts matrix, then runs differential expression and pathway enrichment | FastQC, STAR, VERSE, MultiQC, DESeq2, fgsea | [rnaseq-analysis-pipeline](https://github.com/kennethho193/rnaseq-analysis-pipeline) |
| ChIP-seq | Trims and aligns reads, calls reproducible peaks, finds enriched motifs, and annotates binding sites | Trimmomatic, Bowtie2, deepTools, HOMER, bedtools | [chipseq-analysis-pipeline](https://github.com/kennethho193/chipseq-analysis-pipeline) |

**Shared practices across all three:**
- Modular Nextflow processes, one per tool, with parameters set in `nextflow.config`
- Each tool run in its own Singularity container or conda environment
- Jobs submitted to an SGE cluster, with stub runs for testing workflow logic
- Automated QC reports and downstream analysis in Python and R

Each repo has its own README with methods, figures, and instructions for running it.
