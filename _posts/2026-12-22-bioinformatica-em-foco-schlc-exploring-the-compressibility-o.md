---
layout: post
title: "Bioinformática em Foco: scHLC: Exploring the compressibility of single-cell foundation models with heterogene..."
date: 2026-12-22 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015027"
original_url: "https://doi.org/10.1371/journal.pcbi.1015027"
original_title: "scHLC: Exploring the compressibility of single-cell foundation models with heterogeneous low-rank compression"
authors: "Shi E, Xie Y, Sun J, Qin X, Qiao G, et al."
year: 2026
---

O periódico **PLoS computational biology** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"scHLC: Exploring the compressibility of single-cell foundation models with heterogeneous low-rank compression"*, por Shi E, Xie Y, Sun J, Qin X, Qiao G, et al..

### O Desafio e o Contexto Computacional
Single-cell foundation models achieve strong transfer across downstream tasks, but it is still unclear whether their large parameter spaces are necessary for preserving biologically meaningful information. We propose scHLC, a heterogeneous low-rank compression framework for single-cell foundation models. scHLC combines component-specific low-rank factorization, activation-aware preservation, adaptive rank allocation, and selective dense retention to account for differences in compressibility across model components. scHLC reduces scGPT and scFoundation to 24.20% and 21.28% of their original parameter counts, respectively. Each compressed model was evaluated on four downstream tasks, with the two models collectively covering five distinct tasks: cell-type annotation, multi-batch integration, drug response prediction, multi-omics integration, and gene perturbation prediction. Across all tasks, primary metrics retained at least 94.13% and 96.50% of uncompressed baselines for scGPT and scFoundation, with some metrics even improving after compression. Compared with existing compression baselines, scHLC achieved competitive or superior performance on representative cell-type annotation benchmarks, supporting component-specific compression strategies. Cell identity and population structure are largely preserved after compression, whereas fine-grained perturbation responses and drug-specific signals are more sensitive to rank reduction. These results reveal structured parameter redundancy in single-cell foundation models and provide a practical strategy for lightweight deployment and efficient downstream adaptation.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
