---
layout: post
title: "Segmentação ultra-rápida e acurada de filamentos e membranas em tomogramas via arquitetura Transformer com TARDIS-EM"
date: 2026-12-22 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["deep-learning", "transformer", "electron-tomography", "computational-biology", "open-source"]
journal: "Nature methods"
doi: "10.1038/s41592-026-03390-6"
original_url: "https://doi.org/10.1038/s41592-026-03390-6"
original_title: "Accurate and fast segmentation of filaments and membranes in micrographs and tomograms with TARDIS-EM"
authors: "Kiewisz R, Fabig G, Conway W, Johnston JD, Meyer-Lee G, et al."
year: 2026
---

A reconstrução e a segmentação tridimensional de estruturas macromoleculares a partir de micrografias e tomografias eletrônicas representam um dos maiores gargalos computacionais na biologia estrutural e celular, demandando frequentemente meses de esforço manual minucioso. Para suprir essa lacuna metodológica no processamento em larga escala de dados de imagem, o desenvolvimento de arcabouços de aprendizado profundo capazes de automatizar a anotação com alta precisão tornou-se indispensável para a viabilização de análises biofísicas quantitativas. 

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo apresenta o TARDIS-EM (*Transformer-based rapid dimensionless instance segmentation*), um arcabouço inovador de *deep learning* projetado especificamente para a anotação automatizada e acurada de membranas e filamentos biológicos. O algoritmo implementa uma nova arquitetura de *transformer* geométrico, destacando-se como a única abordagem computacional capaz de fornecer segmentações de instâncias precisas tanto em reconstruções de tomografia eletrônica tridimensional quanto em micrografias bidimensionais, abrangendo amostras criogênicas e embebidas em resina. A validação em larga escala demonstrou a capacidade de processar mais de 13.000 tomogramas do *Chan Zuckerberg Imaging Institute Data Portal*, reduzindo o tempo de anotação de meses para minutos. A ferramenta de código aberto está disponível no GitHub, integrando-se perfeitamente aos fluxos de trabalho computacionais para mineração de dados estruturais.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa **5. Biologia Computacional e IA (desenvolvimento de algoritmos e ferramentas, machine learning, deep learning, AlphaFold, modelos de linguagem de proteínas)**. Ao introduzir uma arquitetura baseada em *transformers* para resolver um problema clássico de visão computacional e biologia estrutural, o estudo exemplifica o poder do desenvolvimento de algoritmos avançados e modelos de aprendizado profundo para superar gargalos de processamento de dados em larga escala, reforçando o compromisso do LaBiOmicS com a vanguarda da inteligência artificial aplicada às ciências ômicas e biológicas.
