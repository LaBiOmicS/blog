---
layout: post
title: "Bioinformática em Foco: Rawk: Metabolic pathway local enrichment analysis via random walks on metabolic react..."
date: 2026-12-18 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1014973"
original_url: "https://doi.org/10.1371/journal.pcbi.1014973"
original_title: "Rawk: Metabolic pathway local enrichment analysis via random walks on metabolic reaction network"
authors: "Zhang Y, Stear BJ, Keith K, Mitchell DV, Lahiri A, et al."
year: 2026
---

O periódico **PLoS computational biology** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"Rawk: Metabolic pathway local enrichment analysis via random walks on metabolic reaction network"*, por Zhang Y, Stear BJ, Keith K, Mitchell DV, Lahiri A, et al..

### O Desafio e o Contexto Computacional
BACKGROUND: In metabolic reaction networks (MRNs), the local enrichment of a biologically regulated property, such as gene transcription level, within a metabolic pathway indicates that the pathway is preferentially regulated over its neighboring pathways. However, present pathway enrichment analysis methods generally compare a pathway of genes to a background distribution constructed by resampling all genes and therefore lack the sensitivity and specificity to identify locally enriched pathways. To improve the performance for analyzing local enrichment, we present Rawk. METHODS: Rawk compares a pathway to a background, constructed via biased random walks, that represents the local neighborhood of the pathway in an MRN, to test whether the pathway is locally enriched. We constructed mouse and human MRNs from publicly available genome-scale metabolic models (GEMs). We applied Rawk to three previously published datasets of gene transcription levels profiled using bulk RNA-seq, single-cell RNA-seq, or L1000 assay. Additionally, we evaluated Rawk on two simulated datasets, which include synthetic samples with predefined significant or non-significant local enrichment generated via stratified gene-label permutation of the empirical data. We also conducted a parameter sweep for Rawk. RESULTS: We show that Rawk has higher sensitivity and specificity to identify locally enriched metabolic pathways in the simulated datasets than commonly used methods. From the empirical datasets, Rawk identified locally enriched metabolic pathways with both biologically validated and relatively less well-characterized links to the studied perturbations. The local enrichments based on gene transcription levels could be interpreted as metabolic capacities, considering that actual metabolic activities are regulated by various other factors, such as metabolite concentrations. The parameter sweep confirmed that Rawk is robust yet adaptable to parameter variations. CONCLUSION: Rawk is a new method for analyzing metabolic pathway local enrichment, which can facilitate the functional characterizations of metabolic variations using genomics data. Rawk is available as a Python software package at https://github.com/TaylorResearchLab/Rawk.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
