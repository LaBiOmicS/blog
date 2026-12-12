---
layout: post
title: "Bioinformática em Foco: CyclicBoltz1, structural prediction and design model of cyclic peptides and complexes..."
date: 2026-12-12 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag910"
original_url: "https://doi.org/10.1093/bioinformatics/btag910"
original_title: "CyclicBoltz1, structural prediction and design model of cyclic peptides and complexes containing non-canonical amino acids using AlphaFold 3 Framework"
authors: "Xie X, Li CZ, Lee JS, Jagannathan D, Kim PM"
year: 2026
---

O periódico **Bioinformatics (Oxford, England)** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"CyclicBoltz1, structural prediction and design model of cyclic peptides and complexes containing non-canonical amino acids using AlphaFold 3 Framework"*, por Xie X, Li CZ, Lee JS, Jagannathan D, Kim PM.

### O Desafio e o Contexto Computacional
MOTIVATION: Cyclic peptides are promising candidates as therapeutics. While the design and modeling of peptides in general have seen rapid advances since the advent of modern machine learning methods, existing deep learning models cannot effectively predict cyclic peptide structures containing non-canonical amino acids (ncAAs), which are often crucial for peptide therapeutics. RESULTS: To address this limitation, we extend the AlphaFold3-style model Boltz1 to cyclic peptides with ncAAs. In this paper, we modify the positional offset encoding, using a simple yet effective extension of the cyclic offset encoding based on AlphaFold3's tokenization scheme that allows the modeling of cyclic peptides with modified residues. On a benchmark of 17 ncAA-containing cyclic peptides, CyclicBoltz1 achieved the lowest mean Cα-RMSD of 2.132 Å and the best Cα-RMSD in 9 of 17 cases, while substantially improving upon the original Boltz1 across Cα, backbone, and all-atom RMSD metrics. Furthermore, by integrating the protein language model ProteinMPNN, we develop a cyclic peptide binder design pipeline capable of incorporating ncAAs. In benchmarking against Evobind2, our method achieves lower ligand RMSD in 4 out of 6 test cases. Molecular dynamics simulations of MDM2-targeting designs suggest that the generated cyclic peptides are structurally stable and compatible with known binding interfaces. Together, these results establish CyclicBoltz1 as an effective framework for structure prediction and structure-guided design of cyclic peptides with non-canonical amino acids, providing a foundation for future integration with optimization strategies. AVAILABILITY: The source code is available at github (https://github.com/xxiexuezhi/CyclicBoltz1). SUPPLEMENTARY INFORMATION: Supplementary data are available at Bioinformatics online.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
