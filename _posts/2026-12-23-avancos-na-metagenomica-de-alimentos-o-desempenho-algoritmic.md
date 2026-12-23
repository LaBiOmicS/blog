---
layout: post
title: "Avanços na Metagenômica de Alimentos: O Desempenho Algorítmico e Otimização de Memória do AFS-MetaCache2 na Biossurveillance Ômica"
date: 2026-12-23 08:00:00 -0300
categories: ["bioinformatica", "metagenomica"]
tags: ["metagenomics", "bioinformatics-pipeline", "taxonomic-classification", "benchmarking", "next-generation-sequencing"]
journal: "BMC bioinformatics"
doi: "10.1186/s12859-026-06798-1"
original_url: "https://doi.org/10.1186/s12859-026-06798-1"
original_title: "Improved metagenomic analysis for all-food-sequencing with AFS-MetaCache2: Illumina vs. Nanopore"
authors: "Müller A, Wichmann A, Kallenborn F, Hellmann SL, Hankeln T, et al."
year: 2026
---

A análise metagenômica não direcionada de matrizes complexas, como em abordagens de *All-Food-Sequencing* (AFS), representa um desafio computacional significativo, especialmente quando o objetivo é a detecção e quantificação acurada de componentes de origem animal e microbiana sem os vieses inerentes a métodos baseados em PCR. A principal lacuna neste campo reside na eficiência dos algoritmos de classificação taxonômica e na escalabilidade dos bancos de dados de referência frente a genomas eucarióticos complexos. O gargalo computacional tradicional envolve o alto consumo de memória RAM e o tempo excessivo de construção de índices para grandes coleções de sequências, limitando a aplicação em larga escala na biossegurança e rastreabilidade alimentar.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo apresenta o **AFS-MetaCache2**, uma evolução metodológica voltada para a otimização do processamento de dados metagenômicos em larga escala. O algoritmo introduz um esquema aprimorado de construção de bancos de dados de referência que reduz drasticamente o pico de consumo de memória e acelera o tempo de indexação. Os autores realizaram um rigoroso *benchmarking* comparando o desempenho analítico entre dados gerados por sequenciamento de curta leitura (Illumina) e de longa leitura (Oxford Nanopore Technologies), processados a partir de amostras compostas por carnes de mamíferos e aves. O fluxo de trabalho computacional foi avaliado frente a classificadores taxonômicos amplamente estabelecidos na literatura — incluindo Kraken2+Bracken, KrakenUniq e a versão anterior AFS-MetaCache1. Os resultados demonstraram que o AFS-MetaCache2 não apenas alcançou a maior acurácia na abundância taxonômica e menores taxas de leituras órfãs (especialmente quando acoplado a sequenciadores de terceira geração), mas também otimizou drasticamente os recursos computacionais, garantindo escalabilidade para grandes coleções de genomas eucarióticos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa **4. Metagenômica e Resistoma** e a Linha **6. Reprodutibilidade e Replicabilidade** do LaBiOmicS (Menegidio Lab). Ao focar no desenvolvimento de algoritmos de classificação taxonômica otimizados, mineração de grandes conjuntos de dados metagenômicos e na avaliação comparativa (*benchmarking*) de ferramentas computacionais de código aberto, o estudo reforça o compromisso do laboratório com a excelência em bioinformática e processamento de alto desempenho (HPC) para a análise de dados ômicos complexos.
