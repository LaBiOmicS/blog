---
layout: post
title: "Bioinformática em Foco: Mutation-informed sequence learning reveals a proteome-scale grammar of molecular int..."
date: 2026-12-16 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015003"
original_url: "https://doi.org/10.1371/journal.pcbi.1015003"
original_title: "Mutation-informed sequence learning reveals a proteome-scale grammar of molecular interactions"
authors: "Lombardi G, Carbone A"
year: 2026
---

O periódico **PLoS computational biology** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"Mutation-informed sequence learning reveals a proteome-scale grammar of molecular interactions"*, por Lombardi G, Carbone A.

### O Desafio e o Contexto Computacional
Understanding how mutations reshape protein interactions is essential for uncovering the evolutionary logic of molecular recognition, yet experimental characterization of binding effects remains limited. We present MuLAN, a mutation-informed deep learning framework trained on binding affinity changes (ΔΔG). Crucially, MuLAN is supervised on one task-predicting mutation-induced binding-affinity changes-but its attention mechanism provides a residue-level signal for a distinct task: identifying molecular interaction sites directly from sequence. Across 224,888 protein chains from bacteria, archaea, eukaryotes, and viruses, MuLAN achieves stable interface-prediction accuracy over vast evolutionary distances, including rapidly evolving viral proteomes, indicating that the learned interaction signal reflects deeply conserved rules of molecular recognition. Although trained exclusively on protein-protein complexes, MuLAN identifies protein residues involved in nucleic-acid and small-molecule recognition, indicating that mutation-informed learning captures transferable sequence-encoded determinants shared across molecular recognition contexts. The model further highlights functional interface residues beyond classical conservation signals, including residues within flexible and intrinsically disordered regions. Unlike structure- or alignment-dependent approaches, MuLAN operates on single protein sequences at proteome scale within minutes to under an hour, while also enabling prediction of binding affinity changes and reconstruction of partner-specific mutational landscapes. We release MuLAN analyses of the human proteome and all chains in the Protein Data Bank, establishing MuLAN as a post-genomic framework for converting protein sequence variation into proteome-scale annotations of molecular interaction determinants, including structured domains, intrinsically disordered regions, isoforms, and small-molecule binding sites.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
