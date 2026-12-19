---
layout: post
title: "EnhancerAtlas 3.0: Mineração em Larga Escala e Machine Learning para Anotação de Intensificadores e Previsão de Genes Alvo"
date: 2026-12-19 08:00:00 -0300
categories: ["bioinformatica", "genomica", "ia-em-biologia"]
tags: ["machine-learning", "genomic-annotation", "lightgbm", "functional-genomics", "databases"]
journal: "Nucleic acids research"
doi: "10.1093/nar/gkag1277"
original_url: "https://doi.org/10.1093/nar/gkag1277"
original_title: "EnhancerAtlas 3.0: an expanded resource for enhancer annotation and target gene prediction across 1627 tissue/cell types in 26 species"
authors: "Xian Y, Xia Z, Li Y, Wu J, Zheng Z, et al."
year: 2026
---

A identificação sistemática de elementos reguladores em escala genômica — em especial os intensificadores (*enhancers*) — continua sendo um desafio computacional crítico na biologia molecular, limitado pela fragmentação de dados gerados por diversas tecnologias de alto rendimento e pela escassez de recursos integrativos que abranjam múltiplos organismos. Para superar esse gargalo no processamento de dados ômicos de alta complexidade, o estudo recente publicado no *Nucleic Acids Research* apresenta o **EnhancerAtlas 3.0**, uma plataforma computacional expansiva que redefine o mapeamento de elementos cis-regulatórios e a predição de interações com genes-alvo.

### O Pipeline, Algoritmo ou Abordagem Computacional
O ecossistema computacional do EnhancerAtlas 3.0 foi construído sobre uma arquitetura robusta de integração de dados em larga escala. Os autores desenvolveram um algoritmo baseado no **coeficiente de Dice** para a integração ponderada de evidências de intensificadores a partir de múltiplas trilhas de dados, alcançando uma métrica de desempenho impressionante (AUROC de 0.8078 para o prosencéfalo de camundongo e 0.8922 para o coração fetal humano). O pipeline integrou 45.664 conjuntos de dados provenientes de 26 espécies e 1.627 tipos celulares, processando 23 tecnologias de alto rendimento para gerar mais de 40 milhões de *enhancers* consensuais. Para a predição de interações entre *enhancers* e genes-alvo, o estudo realizou um *benchmarking* exaustivo avaliando 17 algoritmos de aprendizado de máquina (*machine learning*), resultando na seleção do **LightGBM** (para humanos e camundongos) e do **Random Forest** (para *Drosophila*) como os modelos de melhor desempenho preditivo em validação cruzada. Todo esse fluxo analítico foi disponibilizado em um banco de dados web interativo com módulos avançados de busca, análise e visualização.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com as linhas de pesquisa **1. Genômica Estrutural e Funcional & Mitogenômica** e **5. Biologia Computacional e IA** do LaBiOmicS. A bioinformática e a biologia computacional atuam aqui como o elo principal na extração de sinal biológico a partir de ruídos experimentais massivos. O desenvolvimento de pipelines de integração baseados em modelos estatísticos avançados, a aplicação de algoritmos de aprendizado de máquina supervisionado baseados em árvores de decisão (LightGBM/Random Forest) e a criação de recursos computacionais de código aberto para a anotação genómica funcional refletem perfeitamente o escopo metodológico investigado em nosso laboratório no processamento e interpretação de dados ômicos em larga escala.
