---
layout: post
title: "Desvendando o Splicing Improdutivo com LeafCutter2: Uma Abordagem Algorítmica Avançada para Dados de RNA-Seq"
date: 2026-12-16 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["rna-seq", "splicing-alternativo", "nmd", "algoritmo", "biomarcadores"]
journal: "Nature genetics"
doi: "10.1038/s41588-026-02874-7"
original_url: "https://doi.org/10.1038/s41588-026-02874-7"
original_title: "Genetic and functional analysis of unproductive splicing using LeafCutter2"
authors: "Buen Abad Najar CF, Feng R, Dai C, Fair B, Hauck Q, et al."
year: 2026
---

O processamento alternativo do RNA mensageiro frequentemente gera transcritos improdutivos que contêm códons de parada prematuros, direcionando-os para a degradação mediada por nonsense (NMD). Embora esses eventos desempenhem um papel crítico na regulação gênica e em mecanismos patológicos, a sua identificação precisa e em larga escala a partir de dados de sequenciamento de nova geração (RNA-Seq) tem enfrentado gargalos metodológicos, especialmente devido à dependência de anotações gênicas completas e complexas. Para superar essa lacuna computacional, o desenvolvimento de ferramentas estatísticas e algorítmicas robustas torna-se imperativo para mapear com acurácia o impacto funcional do splicing improdutivo na expressão gênica e em doenças complexas.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo apresenta o **LeafCutter2**, um algoritmo inovador desenvolvido para identificar e quantificar eventos de splicing improdutivo diretamente a partir de dados de RNA-Seq de leitura curta (*short-read*). O grande diferencial metodológico do LeafCutter2 reside na sua exigência mínima de anotações gênicas — necessitando apenas de coordenadas de códons de início e parada para classificar eventos que induzem NMD. Utilizando abordagens baseadas em agrupamento de junções de *splicing*, o software permite detectar variações diferenciais de splicing improdutivo entre grupos biológicos. Além disso, o pipeline computacional viabiliza o mapeamento de *splicing quantitative trait loci* (sQTLs improdutivos), integrando perfeitamente análises de eQTLs e dados de associação genômica ampla (GWAS). A aplicação dessa ferramenta em larga escala em humanos e em outras seis espécies demonstra a robustez de seu modelo estatístico no processamento computacional de perfis transcriptômicos complexos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço metodológico dialoga diretamente com a Linha de Pesquisa 2 do LaBiOmicS: **Transcriptômica e Expressão Gênica**. A capacidade do LeafCutter2 de refinar a análise de RNA-Seq e decifrar os mecanismos regulatórios do splicing alternativo e do NMD amplia o escopo analítico do laboratório na busca por novos biomarcadores moleculares e na compreensão de redes regulatórias complexas. Ao conectar a variação de splicing improdutivo a doenças neurodegenerativas — como a identificação de eventos em 17 genes de risco para a Doença de Alzheimer (incluindo TSPAN14, PICALM e CASS4) —, a ferramenta reforça o compromisso do laboratório com o desenvolvimento e a aplicação de modelos computacionais de ponta para a des-coberta de alvos terapêuticos e biomarcadores em grandes volumes de dados ômicos.
