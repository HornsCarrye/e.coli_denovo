# 🦠 E. coli Outbreak Investigation: De Novo Assembly & Comparative Genomics

## 📖 Overview
This repository contains a complete bioinformatics pipeline for the investigation of the 2011 German *E. coli* outbreak (strain *E. coli X*). The project includes *de novo* genome assembly using short (Illumina) and long (PacBio) reads, gene annotation, phylogenetic analysis, and comparative genomics to uncover the mechanisms of pathogenicity and antibiotic resistance.

## 🧬 Pipeline Steps & Key Results

### 1. Genome Assembly & Quality Assessment 🧩
*   **Tools:** SPAdes, QUAST
*   **Result:** We successfully assembled the genome in two modes. 
    *   **Short-read assembly:** 504 contigs, N50 = 105,346 bp.
    *   **Hybrid assembly (Illumina + PacBio):** 71 contigs, **N50 = 968,098 bp**. 
    *   *Conclusion:* The addition of long PacBio reads significantly improved the assembly, resolving repetitive regions and drastically increasing the N50.

### 2. Phylogenetic Analysis (Closest Relative) 🌍
*   **Tools:** Barrnap, NCBI BLAST
*   **Result:** 16S rRNA was extracted from the assembly. BLAST analysis (restricted to pre-2011 genomes) identified **_Escherichia coli_ strain 55989** (Accession: `NC_011748.1`) as the closest known relative to *E. coli X* prior to the outbreak.

### 3. Genome Annotation 🏷️
*   **Tools:** Prokka, RAST
*   **Result:** Initial annotation with Prokka identified the core genome but failed to recognize highly divergent prophage sequences (annotating them as hypothetical proteins). To accurately resolve the genomic context, a pre-computed RAST annotation was used.

### 4. Comparative Genomics & Virulence Factors 🔍
*   **Tools:** Mauve
*   **Result:** Whole-genome alignment revealed unique insertions in *E. coli X* absent in strain 55989. 
    *   The Shiga toxin genes (**`stxA`** and **`stxB`**) were identified.
    *   **Mechanism of HGT:** The toxins are located directly adjacent to a `tRNA-Met` gene and are flanked by phage-related genes (e.g., *Phage DNA adenine methylase*, *prophage CP-933V*). This confirms that *E. coli X* acquired the deadly toxin via **Horizontal Gene Transfer (HGT)** mediated by a bacteriophage.

### 5. Antibiotic Resistance 💊
*   **Tools:** Mauve / ResFinder database
*   **Result:** Multiple beta-lactamase genes (**`bla`**) were identified in *E. coli X*, which are completely absent in the reference strain 55989.

## 🩺 Clinical Recommendations
The presence of beta-lactamase genes means the strain is resistant to beta-lactam antibiotics (like penicillin). Furthermore, because certain antibiotics (e.g., ciprofloxacin) can trigger phage activation and increase Shiga toxin production, treatment must be chosen carefully. 
*   **Recommendation:** Alternative antibiotics such as **Fluoroquinolones** (if susceptible) or **Carbapenems** should be considered based on antimicrobial susceptibility testing (AST).

## 📂 Repository Structure
*   `data/` — Input files and reference genomes (ignored by Git due to size).
*   `scripts/` — Bash scripts to run the pipeline.
*   `results/` — Output directories (QUAST reports, Prokka annotations).
*   `README.md` — Lab report and project description.

## 🛠️ Tools Used
*   FastQC, Trimmomatic
*   SPAdes (v3.15)
*   QUAST (v5.2)
*   Prokka (v1.14)
*   Barrnap
*   Mauve (progressiveMauve)
*   NCBI BLAST

## 🚀 Reproducibility
To reproduce the hybrid assembly and analysis:
```bash
# 1. Assemble the genome
spades.py -1 R1.fastq.gz -2 R2.fastq.gz --pacbio pacbio.fastq -o spades_hybrid -t 8

# 2. Assess quality
quast spades_hybrid/scaffolds.fasta -o quast_report

# 3. Annotate genes
prokka spades_hybrid/scaffolds.fasta --outdir prokka_out --prefix ecoli_X

# 4. Find 16S rRNA
barrnap --outseq rrna_sequences.fasta spades_hybrid/scaffolds.fasta > rrna.gff

# 5. Comparative genomics
# (Run Mauve visually using prokka_out/ecoli_X.gbk and reference_55989.fasta)
