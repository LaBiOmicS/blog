---
layout: post
title: "Mapeamento espacial multi-ômico em resolução celular com a estrutura computacional STEP"
date: 2026-12-03 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["spatial-omics", "deep-learning", "single-cell", "probabilistic-inference", "multi-modal"]
journal: "Nature genetics"
doi: "10.1038/s41588-026-02846-x"
original_url: "https://doi.org/10.1038/s41588-026-02846-x"
original_title: "Mapping whole-tissue spatial multi-omics at single-cell resolution with STEP"
authors: "Hu Z, Zhu Z, Cai L, Zhan Y, Yan X, et al."
year: 2026
---

A cartografia molecular de tecidos tem sido revolucionada pelas tecnologias ômicas espaciais; contudo, persistia um gargalo computacional crítico: a ausência de uma estrutura unificada capaz de realizar o mapeamento completo de fatias teciduais em áreas mensuradas e não mensuradas, em resolução de célula única, integrando camadas ômicas adicionais sem depender exclusivamente de abordagens limitadas de agrupamento (clustering).

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar essa lacuna, o estudo apresenta o STEP, um framework computacional inovador que funde inferência probabilística com redes de aprendizado profundo (deep learning). O algoritmo foi desenhado para promover a integração flexível entre dados histológicos, transcriptômica espacialmente resolvida (SRT) e dados de célula única ou multi-ômicos. Na prática computacional, o STEP emprega modelos probabilísticos para alinhar perfis moleculares e visuais, permitindo a integração tri-modal de plataformas como Xenium, CITE-seq e citometria de massa por imagem (IMC) para inferir a expressão gênica em nível de transcriptoma completo a partir de painéis gênicos reduzidos. Além disso, a arquitetura suporta integração quadra-modal, combinando SRT, histologia, RNA-seq de núcleos individuais e inCITE-seq para a reconstrução tridimensional de atlas celulares cerebrais complexos a partir de seções de baixa resolução.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço dialoga diretamente com a Linha 5 (Biologia Computacional e IA) e a Linha 2 (Transcriptômica e Expressão Gênica) do LaBiOmicS. O desenvolvimento de algoritmos híbridos que unem aprendizado profundo e inferência estatística para processamento em larga escala de dados ômicos espaciais exemplifica o papel central da computação na biologia moderna, permitindo modelar redes complexas de expressão gênica e interações teciduais com altíssima resolução espacial.
