---
layout: post
title: "PanVariants: Um Framework Computacional Baseado em Pan-genômica para a Chamada de Variantes de Alta Precisão"
date: 2026-12-14 08:00:00 -0300
categories: ["bioinformatica", "genomica"]
tags: ["pangenome", "variant-calling", "structural-variants", "nextflow", "benchmarking"]
journal: "GigaScience"
doi: "10.1093/gigascience/giag105"
original_url: "https://doi.org/10.1093/gigascience/giag105"
original_title: "PanVariants: Best Practice for Pangenome-based Variant Calling Pipeline and Framework"
authors: "Yi H, Wang L, Chen X, Ding Y, Carroll A, et al."
year: 2026
---

A transição das referências genômicas lineares tradicionais para referências baseadas em pan-genomas representa uma revolução na genômica comparativa e populacional, mitigando o viés de ancestralidade inerente a um único genoma de referência. No entanto, um gargalo computacional persistente limitava os chamadores de variantes baseados em pan-grafos à detecção exclusiva de variações previamente catalogadas na estrutura do grafo. Para superar essa lacuna metodológica e permitir a descoberta sensível de variantes tanto conhecidas quanto novel, o estudo recente publicado na *GigaScience* apresentou o **PanVariants**, um pipeline integrativo de ponta para a chamada de variantes (SNVs, indels e variantes estruturais - SVs).

### O Pipeline, Algoritmo ou Abordagem Computacional
O PanVariants supera as limitações dos métodos existentes ao fundir estrategicamente abordagens baseadas em *k-mers* e baseadas em alinhamento a grafos. O fluxo computacional do pipeline é projetado para processamento em larga escala, incorporando etapas rigorosas de indexação e mapeamento em pan-grafos. Além disso, o framework integra a re-otimização e o retreinamento do modelo de aprendizado profundo do *DeepVariant* utilizando dados de alta qualidade (como DNBSEQ), o que refinou drasticamente a acurácia estatística e reduziu a taxa de falsos positivos e falsos negativos. Na avaliação de benchmarking contra o pipeline linear padrão (BWA + GATK/Manta) e ferramentas *pangenome-aware* (como DRAGEN e PanGenie) utilizando o conjunto de verdade *Genome in a Bottle* (T2T Q100), o PanVariants demonstrou uma redução impressionante de 73% nos erros de variantes para SNVs em comparação ao BWA+GATK. Para variantes estruturais, o algoritmo alcançou um F1-score de 89.39%, superando marcante e computacionalmente as abordagens tradicionais e aproximando-se do desempenho de sequenciamento de leitura longa (long-reads).

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço metodológico dialoga diretamente com a **Linha 1 (Genômica Estrutural e Funcional & Mitogenômica)** e com a **Linha 6 (Reprodutibilidade e Replicabilidade)** do LaBiOmicS. A capacidade de processar dados populacionais em larga escala (*cohort-based joint calling*) com menor taxa de erros de herança mendeliana destaca a robustez estatística e computacional do PanVariants. No contexto do nosso laboratório, a adoção de abordagens baseadas em pan-genomas e *workflows* otimizados é fundamental para superar os limites da anotação e detecção de variantes complexas, reforçando nosso compromisso com a vanguarda do desenvolvimento de algoritmos e biologia computacional.
