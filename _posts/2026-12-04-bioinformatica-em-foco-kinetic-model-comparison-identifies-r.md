---
layout: post
title: "Bioinformática em Foco: Kinetic model comparison identifies RNA trajectories consistent with post-export proc..."
date: 2026-12-04 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag833"
original_url: "https://doi.org/10.1093/bioinformatics/btag833"
original_title: "Kinetic model comparison identifies RNA trajectories consistent with post-export processing"
authors: "Faretra L, Napolitano F, Pancione M, Cerulo L"
year: 2026
---

O periódico **Bioinformatics (Oxford, England)** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"Kinetic model comparison identifies RNA trajectories consistent with post-export processing"*, por Faretra L, Napolitano F, Pancione M, Cerulo L.

### O Desafio e o Contexto Computacional
MOTIVATION: RNA processing is commonly modeled as occurring before nuclear export, yet compartment-resolved transcriptomic measurements can exhibit temporal patterns that are not fully explained by nuclear processing alone. Time-resolved RNA sequencing combined with subcellular fractioning provides an opportunity to test for such patterns, but statistical inference is challenging because kinetic parameters are constrained, measurements are noisy, and sparse time courses can lead to practical non-identifiability. RESULTS: We present a compartment-resolved kinetic framework that jointly models nuclear processing, export, post-export conversion, and RNA decay. The parameter σc represents a phenomenological conversion from cytoplasmic unprocessed to processed RNA, so evidence for σc>0 indicates kinetic patterns consistent with an additional post-export component rather than a specific molecular mechanism. Inference combines non-negative least squares with a replicate-level generative bootstrap accounting for measurement uncertainty and the boundary constraint σc≥0. Extensive simulations characterize calibration, power, practical identifiability, and robustness to experimental misspecification. Across four public compartment-resolved RNA-seq time courses, 16 retained-intron events reached nominal q<0.05 and are reported as prioritized candidates for an additional post-export conversion component under pharmacological transcriptional shutoff. AVAILABILITY: The complete analysis code and workflows used to reproduce the results are permanently archived on Zenodo at https://doi.org/10.5281/zenodo.22944109 and an R implementation is available at https://github.com/bioinformatics-sannio/postexportKinetics.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
