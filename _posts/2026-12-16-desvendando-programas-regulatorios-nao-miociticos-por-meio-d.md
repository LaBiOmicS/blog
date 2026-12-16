---
layout: post
title: "Desvendando Programas Regulatórios Não-Miocíticos por meio de Aprendizado Profundo Não Supervisionado em Imagens Cardíacas 4D e GWAS de Larga Escala"
date: 2026-12-16 08:00:00 -0300
categories: ["bioinformatica", "genomica", "ia-em-biologia"]
tags: ["deep-learning", "gwas", "single-cell", "machine-learning", "cardiac-genomics"]
journal: "Nature communications"
doi: "10.1038/s41467-026-79587-2"
original_url: "https://doi.org/10.1038/s41467-026-79587-2"
original_title: "Population genomics of four-dimensional cardiac motion reveals non-myocyte regulatory programmes"
authors: "Kalaie S, Vadgama N, Zheng J, Curran L, McGurk KA, et al."
year: 2026
---

A transição de métricas globais de imagem para a quantificação de alta resolução da morfologia e função orgânica representa um dos maiores gargalos na biômica integrativa atual. Estudos de associação genômica ampla (GWAS) tradicionais baseados em índices cardíacos estáticos falham em capturar a complexidade espaciotemporal do comportamento miocárdico, obscurecendo a arquitetura genética e ambiental subjacente ao movimento dinâmico. Para superar essa lacuna, o avanço computacional recente empregou modelos de aprendizado profundo não supervisionado aplicados a imagens cardíacas tridimensionais acrescidas do fator temporal (4D) de mais de 78.000 participantes do UK Biobank, demonstrando como a fusão entre visão computacional e bioinformática estatística é essencial para extrair representações latentes profundas de fenótipos complexos.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo implementou uma arquitetura robusta de aprendizado profundo não supervisionado para processar e comprimir dados volumétricos e dinâmicos de ressonância magnética cardiovascular em representações latentes de baixo dimensionalismo do ventrículo esquerdo. A partir desses vetores de características aprendidos por inteligência artificial, conduziu-se uma varredura de associação genômica ampla (GWAS) em larga escala utilizando o pipeline computacional otimizado para lidar com a esparsidade e a alta dimensionalidade dos traços latentes derivados. Para validar a robustez biológica dos loci identificados, a equipe cruzou os dados genômicos com atlas de expressão gênica de célula única (*single-cell RNA-seq*) do coração humano, realizando o mapeamento de enriquecimento de tipos celulares. Adicionalmente, a replicação locus a locus foi corroborada utilizando coortes populacionais independentes e massivas, incluindo os bancos de dados *All of Us*, *FinnGen* e *GPMap*, garantindo a reprodutibilidade estatística e a mitigação de vieses populacionais através de modelos preditivos e algoritmos de controle de falso positivo rigorosos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com as linhas de pesquisa do LaBiOmicS, com forte ênfase na **Biologia Computacional e IA (Linha 5)**, ao demonstrar a aplicação de redes neurais profundas não supervisionadas no processamento em larga escala de dados fenotípicos complexos. Além disso, conecta-se profundamente à **Transcriptômica e Expressão Gênica (Linha 2)** e à **Genômica Estrutural e Funcional (Linha 1)**, uma vez que a integração de variantes genéticas de GWAS com dados de transcriptômica de célula única permitiu decodificar programas regulatórios específicos de compartimentos não-miocíticos (como fibroblastos, células endoteliais, neurônios autonômicos e o endocárdio). A abordagem computacional reforça o compromisso do laboratório com o desenvolvimento e a aplicação de modelos estatísticos e de aprendizado de máquina capazes de extrair significado biológico de grandes volumes de dados ômicos e clínicos integrados.
