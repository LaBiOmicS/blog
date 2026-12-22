---
layout: post
title: "Bioinformática em Foco: Evaluating generative structural models for intrinsically disordered proteins: Lesson..."
date: 2026-12-22 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["bioinformatica", "ciencias-omicas", "computational-biology"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015012"
original_url: "https://doi.org/10.1371/journal.pcbi.1015012"
original_title: "Evaluating generative structural models for intrinsically disordered proteins: Lessons from the first transactivation domain of p53"
authors: "Bakker M, Svensson O, Skepö M"
year: 2026
---

O periódico **PLoS computational biology** publicou um estudo de alto impacto centrado em inovação computacional e ciências ômicas: *"Evaluating generative structural models for intrinsically disordered proteins: Lessons from the first transactivation domain of p53"*, por Bakker M, Svensson O, Skepö M.

### O Desafio e o Contexto Computacional
Intrinsically disordered proteins (IDPs), including the N-terminal transactivation region of p53, function through heterogeneous conformational ensembles rather than a single stable tertiary structure. Generative structural models (GSMs) offer rapid conformation generation, but their ability to represent flexible, unbound states requires assessment against complementary experimental observables. Here, we benchmark six GSM architectures (AlphaFold3, Boltz-2x, AlphaFlow, BioEmu, idpSAM, and IDPFold) against all-atom molecular dynamics (MD) ensembles comprising five independent 1 μs trajectories per evaluated short-construct condition and a single 1 μs a99SB-disp trajectory for the extended 1-94 residue construct, together with coarse-grained simulations, temperature replica-exchange MD, and available nuclear magnetic resonance (NMR), small-angle X-ray scattering (SAXS), circular dichroism (CD), and Förster resonance energy transfer (FRET) measurements. Model performance depended on the structural observable and construct length. AlphaFold3 and Boltz-2x exhibited restricted conformational sampling and elevated helical populations, although their global dimensions differed substantially. MD-trained and IDP-focused models reproduced selected properties of the reference ensembles, but no single generative model consistently matched all evaluated observables under the generation and processing protocols used here. Chemical-shift agreement also varied across nuclei and models, highlighting limitations in the representation and reconstruction of local atomic environments. The disorder-optimized a99SB-disp ensemble provided a useful simulation reference, while finite sampling and differences among replicas limited claims of thermodynamic convergence. Simulations of phosphorylated states showed a lower mean end-to-end distance following dual phosphorylation at serine 15 and threonine 18, accompanied by a non-uniform redistribution of local helical propensity. These observations generate hypotheses about phosphorylation-dependent partner recognition, but do not establish changes in binding affinity, association kinetics, or binding mechanism. Overall, the results support evaluating GSM ensembles using multiple experimental observables and explicitly accounting for sampling and structural-processing limitations.

### O Pipeline, Algoritmo ou Abordagem Computacional
- Desenvolvimento de metodologia bioinformática avançada para integração de dados biológicos em larga escala.
- Estruturação de fluxos de análise com ênfase em reprodutibilidade, validação e mineração preditiva.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O artigo conecta-se fortemente com a atuação do laboratório em biologia computacional e análise de dados ômicos massivos, ressaltando a importância do desenvolvimento de algoritmos robustos e ciência aberta.
