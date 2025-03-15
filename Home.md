# Repetitive Elements Pipeline Design Document 

Hillary Dapsauski, Kimia Boreiri, and Joshua Melnick 

This wiki represents the initial design and proposed implementation for our COMP BIO pipeline project. 
Here you will find all necessary background information, context, our proposed workflow, and our proposed timeline/schedule/individual responsibilities weekly. 

Last Updated: 3/15/2025 


## Overview 

## Context 

## Goals 
### Goals: 

- Develop pipeline instructions for easy reproducibility and modification 
- Develop a pipeline that is applicable for any 4 unique bacterial genomes 
- Develop a simulation algorithm which creates and introduces repetitive elements of varying length and repetitions into a genome 
- Select the best, most applicable publicly available short-read simulator to generate short read sequence data for the simulated bacterial genomes 
- Provide in-depth results and sequence assembly statistics for each simulated condition for each assembler 
- Provide an in-depth analysis of which assembler performs best under which conditions 

** Our overarching goal is to determine if SPAdes or Unicycler does better under each of the conditions, comparing what SPAdes and Unicycler produce from the simulated short-read sets to the “true” complete assembly. 

### Non-goals: 
- Do not need to sequence whole bacterial genomes - using publicly available information from NCBI (see the 4 selected phylogenetically distinct complete genomes each with differing GC contents of 25%, 45%, 60%, and 75%.
- Do not need to write/create a short-read simulator to generate short-read sequence data 
- Do not need to write/create our own assembly software 


## Proposed Solution 

### Workflow 
<img width="360" alt="Screenshot 2025-03-13 at 3 02 00 PM" src="https://github.com/user-attachments/assets/0fa4c5b2-204d-4e4c-9572-b8dd1dcd0a71" />

The pipeline will automatically run through a series of programs. 
1. Use "datasets downloads" to obtain the genomes, then unzip them
2. Generate and insert motifs of length 100, 200, 300, 400, and 500 bp
   - Generate versions of the genomes with the motifs inserted 2, 3, 4, and 5 times each
   - Repeat multiple times to test consistency
3. Feed each generated genome into ART to simulate short read assembly
   - Obtain error models for 151 bp paired end reads
   - Repeat 9 times, increasing simulated read depth from 10-100 by 10 each time
4. Assemble reads with SPAdes and Unicycler
5. Compare assemblies to original assembly

### Task Importance

1. Choose genome inputs based on phylum and GC content
2. Choose simulation tool
3. Create general wrapper for pipeline to flow through each tool, using genomes without repeats at first to make sure outputs correctly flow into inputs
4. Determine where to insert motifs and whether motifs should be random or predetermined
5. Troubleshoot and test pipeline

## Milestones 

<img width="471" alt="Screenshot 2025-03-15 at 3 04 41 PM" src="https://github.com/user-attachments/assets/d74cc7e4-bec4-47d9-aa25-7403961ad34f" />
<img width="472" alt="Screenshot 2025-03-15 at 3 04 51 PM" src="https://github.com/user-attachments/assets/f20cfd49-86a8-4f43-996f-b09c852b34a1" />
