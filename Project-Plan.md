# **Aim**

"Transcriptomic and epigenomic characterization of the developing bat wing" is a detailed analysis of bat wing development keeping in mind that the only mammals with the ability of flight are bats so it is pivotal to understand the the underlying molecular changes going on at embryonic stages of bat wing which entails its ability to flight that is not in any other living being of the same group. The analysis of pathways in the given paper depicts differential regulation of signaling pathway so limb patterns and multiple ribosomal proteins. An analysis of over 7000 genes that were being differentialy expressed among forelimb and hind limb at numerous stages. As described by the author himself which perfectly depicts what this paper is about "genomic blueprint of this morphological innovation".

## Workflow

A) Subset of Data (DNA)                                    Subset of Data (RNA)
B) Read Illumina Data (FASTQC) 
C) Preprocessing (Trimmomatic)                                  
D) DNA Assembly (Spades)                                 Assembly (Trinity) 
E) Assembly Assesment (MUMerplot and BCFtools)                                   Alignment (BWA)
F) Annotation via Maker 2 
G) Analysis of differential expression (Htseq) 
H) Visualization using Artemis 


### Basic Analysis 
1) Collection of subset of data (DNA and RNA both)
2) Reads quality control FASTQC (~3 min)
3) Reads preprocessing: trimming + quality check (~ 1- 10 min per file [2 cores])
4) DNA Assembly using Spades (~ 1-7 days depending on scaffolds [6 cores])
5) RNA Assembly using Trinity (~ 1.5 hours [2 cores])
6) Assembly evaluation using MUMerplot (< 5 min [1 core])
7) Assembly evaluation using BCF tools (~ 1 hr [1 core])
8) Annotation using Maker2 (First round ~ 3.5h [4cores]. Following rounds~ 30 - 60min[4 cores])
9) Aligner BWA using WGS (1.5 hr [2 cores]) , using chIP (1 - 2 min per file [2 cores])
10) Differential Expression using HtSeq (< 5 min [1 core])


#### Extra Analysis
1) Calculating the hetrozygosity of the genome
2) Analysis of non-coding long RNA's