---
layout: post
title: "Recuperação Avançada de Genomas Eucariontes em Metagenômica Utilizando Aprendizado Auto-Supervisionado Não-Contrastivo e Redes Siamese"
date: 2026-12-02 08:00:00 -0300
categories: ["bioinformatica", "metagenomica", "ia-em-biologia"]
tags: ["mags", "metagenomics", "deep-learning", "genomics", "eukaryotic-bins"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag901"
original_url: "https://doi.org/10.1093/bioinformatics/btag901"
original_title: "REMAG: recovery of eukaryotic genomes from metagenomic data using non-contrastive self-supervised learning"
authors: "Gómez-Pérez D, Raguideau S, Warring S, James R, Doré H, et al."
year: 2026
---

A exploração de comunidades microbianas complexas tem sido historicamente dominada pela recuperação de genomas montados a partir de metagenomas (MAGs) procarióticos. No entanto, o ecossistema microbiano abriga protistas, fungos e outros eucariontes de fundamental importância ecológica cujos genomas frequentemente permanecem inexplorados. O principal gargalo metodológico reside no fato de que os pipelines tradicionais de binning dependem exclusivamente de bancos de dados de referência de genes coringa de cópia única específicos para procariotes, além de serem otimizados para genomas menores. Para superar essa lacuna computacional, o estudo apresenta o REMAG (Recovery of Eukaryotic MAGs), uma ferramenta computacional inovadora projetada para recuperar genomas eucariontes de alta qualidade a partir de dados metagenômicos de leitura longa.

### O Pipeline, Algoritmo ou Abordagem Computacional
O REMAG inova ao integrar modelos de linguagem de fundação genômica e aprendizado de máquina profundo no processamento de dados ômicos em larga escala. Inicialmente, a ferramenta emprega o modelo de fundação genômica HyenaDNA, finamente ajustado para filtrar contigs eucarióticos de forma altamente eficiente. Em seguida, utiliza uma rede Siamese de codificador duplo treinada por meio da função de perda não-contrastiva Barlow Twins. Essa abordagem permite aprender um espaço de incorporação (*embedding space*) compartilhado, integrando de maneira sinérgica a composição de nucleotídeos dos contigs e a cobertura diferencial entre amostras. Na etapa final de agrupamento (*binning*), o REMAG aplica um algoritmo de clustering de Leiden iterativo e guloso, otimizado estritamente com restrições baseadas em genes coringa de cópia única eucarióticos. Benchmarks extensivos em comunidades mistas simuladas e conjuntos de dados reais demonstraram que o REMAG supera as ferramentas de estado da arte, mitigando a fragmentação excessiva e maximizando a recuperação de genomas eucariontes quase completos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com duas importantes frentes de atuação do LaBiOmicS. Primeiramente, conecta-se à linha de **Metagenômica e Resistoma**, ao propor avanços fundamentais na mineração de genomas complexos e na reconstrução de MAGs eucarióticos a partir de sequenciamento metagenômico. Em segundo lugar, alinha-se estritamente à linha de **Biologia Computacional e IA**, destacando o desenvolvimento e a aplicação de modelos de aprendizado profundo (*deep learning*), arquiteturas de redes neurais e algoritmos otimizados de agrupamento para resolver desafios críticos na análise de grandes volumes de dados ômicos.
