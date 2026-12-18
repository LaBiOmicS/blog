---
layout: post
title: "Bioinformática em Foco: TEDlm: domain-centric protein language models for homology, contact, and function pre..."
date: 2026-12-18 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag948"
original_url: "https://doi.org/10.1093/bioinformatics/btag948"
original_title: "TEDlm: domain-centric protein language models for homology, contact, and function prediction"
authors: "Wei T, Kandathil SM, Buchan DWA, Jones DT"
year: 2026
---

O periódico **Bioinformatics (Oxford, England)** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"TEDlm: domain-centric protein language models for homology, contact, and function prediction"*, por Wei T, Kandathil SM, Buchan DWA, Jones DT.

### O Desafio e o Contexto Computacional
MOTIVATION: Protein domains are the structural and evolutionary units of the proteome, the level at which fold and molecular function are most naturally realised. Conventional protein language models pretrain on full-length sequences that interleave domains with non-domain regions such as linkers and disordered segments, potentially diluting the domain-level signals in the representations. RESULTS: We present TEDlm, pretrained on domain segments with a masked-language training objective, and TEDlm3D, which adds a Cα distance-guided contact loss obtained from the AlphaFold models. On CATH S40 remote-homology detection, a 650M parameter TEDlm model reaches AUROC1 0.28, exceeding the larger ESM2 3B model. For this same task, TEDlm3D 1.3B reaches 0.50 at the final layer and, after cross-validated layer selection, exceeds Foldseek (0.61 vs 0.52) using sequence alone. Intermediate-layer embeddings carry the richest structural signal across the zero-shot pLMs. Attention-map and categorical Jacobian probes confirm that contacts are encoded in the representations themselves. TEDlm also improves zero-shot molecular function prediction over ESM2. Together, these results establish domain-centric pretraining as a route to compact protein language models that capture fold and function. AVAILABILITY AND IMPLEMENTATION: Python code for model inference and benchmarking is available at https://github.com/psipred/tedlm under the Apache-2.0 licence. The weights plus a versioned snapshot of the repository corresponding to this publication are at https://zenodo.org/records/20814105. SUPPLEMENTARY INFORMATION: Supplementary data are available at Bioinformatics online.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
