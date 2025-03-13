# Repetitive Elements Pipeline Design Document 

Hillary Dapsauski, Kimia Boreiri, and Joshua Melnick 

This wiki represents the initial design and proposed implementation for our COMP BIO pipeline project. 
Here you will find all necessary background information, context, our proposed workflow, and our proposed timeline/schedule/individual responsibilities weekly. 

Last Updated: 3/13/2025 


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

## Milestones 
