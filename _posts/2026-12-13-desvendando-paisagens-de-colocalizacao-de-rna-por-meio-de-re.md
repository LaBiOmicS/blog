---
layout: post
title: "Desvendando Paisagens de Colocalização de RNA por meio de Redes Espaciais e Biologia Computacional"
date: 2026-12-13 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["spatial-transcriptomics", "rna-networks", "computational-framework", "gene-expression"]
journal: "Nature methods"
doi: "10.1038/s41592-026-03366-6"
original_url: "https://doi.org/10.1038/s41592-026-03366-6"
original_title: "Dissection of context-dependent RNA colocalization landscapes from subcellular spatial transcriptomics data"
authors: "Chen X, Li R, Zeng Y, Yang X"
year: 2026
---

A organização espacial das moléculas de RNA no ambiente subcelular é um fator determinante para a regulação de processos fundamentais como tradução, degradação e modificações pós-transcricionais. Contudo, a ausência de abordagens computacionais robustas para mapear e quantificar interações baseadas em coordenadas espaciais de alta resolução representava um gargalo metodológico significativo na biologia molecular moderna, limitando a compreensão de como o transcriptoma se estrutura além do nível proteico.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar essa lacuna, o estudo desenvolveu a análise SCRIN (*subcellular colocalized RNA interaction network*), um framework computacional inovador que emprega testes hipergeométricos para quantificar o enriquecimento local de diferentes espécies de RNA a partir de dados de transcriptômica espacial. O algoritmo processa dados de alta resolução para reconstruir redes de colocalização de RNA específicas para cada tipo celular e tecido com elevada precisão estatística. A implementação computacional permite modelar a reorganização dinâmica dessas redes durante o desenvolvimento embrionário e sob perturbações fisiológicas, estabelecendo um pipeline estatístico escalável para a mineração de arquiteturas espaciais complexas no transcriptoma.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço metodológico dialoga diretamente com a **Linha 2: Transcriptômica e Expressão Gênica (RNA-Seq, redes de co-expressão, splicing alternativo, lncRNAs, biomarcadores)** do LaBiOmicS. Ao introduzir algoritmos voltados para a construção de redes de interação espacial de ácidos nucleicos, o trabalho expande os horizontes da bioinformática analítica, complementando as abordagens tradicionais de redes de co-expressão com uma camada espacial inédita. Além disso, o framework computacional alinha-se à **Linha 5: Biologia Computacional e IA**, demonstrando a necessidade contínua de desenvolver ferramentas de código aberto capazes de processar dados ômicos multidimensionais em larga escala.
