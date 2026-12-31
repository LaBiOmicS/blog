---
layout: post
title: "Bioinformática em Foco: SPIC: Spatial reconstruction of scRNA-seq data via cross-modal manifold alignment..."
date: 2026-12-31 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015026"
original_url: "https://doi.org/10.1371/journal.pcbi.1015026"
original_title: "SPIC: Spatial reconstruction of scRNA-seq data via cross-modal manifold alignment"
authors: "Fan H, Wang S, Zhou G, Liu Q, Zhou Y, et al."
year: 2026
---

O periódico **PLoS computational biology** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"SPIC: Spatial reconstruction of scRNA-seq data via cross-modal manifold alignment"*, por Fan H, Wang S, Zhou G, Liu Q, Zhou Y, et al..

### O Desafio e o Contexto Computacional
Single-cell RNA sequencing (scRNA-seq) enables high-resolution dissection of cellular heterogeneity by capturing transcriptomic variation at the level of individual cells, facilitating the systematic identification of diverse cell types, states, and transitional phenotypes. However, tissue dissociation inherently disrupts spatial context, making it impossible to analyze cellular organization and microenvironment structure. Emerging spatial transcriptomics (ST) technologies introduce positional information, yet many platforms still face practical trade-offs between gene throughput and spatial resolution. These limitations motivate computational strategies that integrate dissociated scRNA-seq data with ST references to infer spatial coordinates for individual cells. Reconstructing cellular spatial organization from dissociated scRNA-seq data via integration with ST data remains a critical computational challenge. Here, we present SPIC, a deep learning framework designed to recover spatial context of single cells within scRNA-seq datasets. SPIC leverages Riemannian geometry and algebraic topology to construct a shared nonlinear manifold for integrating scRNA-seq and ST data, followed by a position prediction neural network that directly infers precise spatial coordinates from the learned low-dimensional embeddings. Systematic benchmarking across simulated and real-world datasets indicates that SPIC outperforms state-of-the-art methods in reconstruction accuracy and robustness. Notably, SPIC effectively preserves complex cross-modal geometric structures, enabling the reliable recovery of tissue architecture and the deciphering of spatially organized cellular states.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
