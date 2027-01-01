---
layout: post
title: "circIRESMap: Modelagem Contextual Sensível à Distância para a Localização de Sítios de Entrada de Ribossomo Internos em RNAs Circulares a Nível de Nucleotídeo"
date: 2027-01-01 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["deep-learning", "circrna", "machine-learning", "transcriptomics", "bioinformatics"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015042"
original_url: "https://doi.org/10.1371/journal.pcbi.1015042"
original_title: "circIRESMap: Distance-aware contextual modeling for nucleotide-resolution localization of internal ribosome entry sites in circular RNAs"
authors: "Wang Z, Liu L, Lei X"
year: 2026
---

A tradução independente de cap em RNAs circulares (circRNAs) mediada por sítios de entrada de ribossomo internos (IRESs) representa um campo fascinante e em rápida expansão na biologia molecular. No entanto, a identificação e a localização precisa desses elementos funcionais enfrentam um grave gargalo computacional: a grande maioria dos preditores existentes realiza apenas a classificação a nível de fragmentos, falhando em fornecer perfis preditivos de alta resolução espacial. Para superar essa lacuna metodológica, o estudo recente introduziu o **circIRESMap**, uma nova estrutura de aprendizado profundo desenhada para mapear IRESs em circRNAs com resolução de nucleotídeo.

### O Pipeline, Algoritmo ou Abordagem Computacional
O pipeline computacional do **circIRESMap** baseia-se em uma arquitetura de aprendizado profundo altamente especializada que integra a extração de características por convolução unidimensional a uma estrutura de ramificação dupla (*dual-branch*). Na primeira ramificação, o modelo emprega um módulo de retenção multi-escala sensível à distância (*distance-aware multi-scale retention module*), projetado especificamente para modelar relações posicionais locais complexas ao longo da molécula de RNA. Paralelamente, a segunda ramificação utiliza uma unidade recorrente com portas bidirecionais (*BiGRU*) para capturar o contexto sequencial de longo alcance.

Para lidar com o severo desbalanço de classes inerente aos dados genômicos de IRESs, a ferramenta adota uma estratégia de ensemble baseada em partições. O fluxo de processamento computacional converte as probabilidades brutas obtidas por nucleotídeo em regiões candidatas contínuas através da aplicação de suavização gaussiana circular combinada com binarização por histerese de limite duplo (*dual-threshold hysteresis binarization*). Essa abordagem algorítmica rigorosa permite a geração de perfis preditivos robustos e diretamente alinhados a anotações curadas experimentalmente.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço dialoga diretamente com a Linha de Pesquisa **2. Transcriptômica e Expressão Gênica (RNA-Seq, redes de co-expressão, splicing alternativo, lncRNAs, biomarcadores)** e com a Linha **5. Biologia Computacional e IA (desenvolvimento de algoritmos e ferramentas, machine learning, deep learning, AlphaFold, modelos de linguagem de proteínas)** do LaBiOmicS. A bioinformática e a biologia computacional atuam aqui como o elo principal para decodificar o potencial traducional do transcriptoma escuro, fornecendo algoritmos avançados de deep learning que expandem a capacidade do laboratório na mineração de novos biomarcadores e na compreensão funcional de RNAs não-codificantes e circulares em larga escala.
