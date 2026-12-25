---
layout: post
title: "CNNreg: Uma Abordagem Baseada em Redes Neurais Convolucionais para Desconvolução de RNA-Seq em Larga Escala"
date: 2026-12-25 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["deep-learning", "rna-seq", "machine-learning", "bulk-rna-seq", "biomarcadores"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag955"
original_url: "https://doi.org/10.1093/bioinformatics/btag955"
original_title: "CNNreg: a convolutional neural network-based regression framework for bulk RNA-seq deconvolution"
authors: "Wang X, Chen D, Liu Y, Chen X, Tsai W, et al."
year: 2026
---

A análise de perfis de expressão gênica em tecidos heterogêneos enfrenta um gargalo computacional crítico: a deconvolução de dados de RNA-Seq em massa (*bulk RNA-Seq*) para estimar a proporção de tipos celulares específicos. Modelos estatísticos tradicionais frequentemente encontram limitações ao lidar com ruídos técnicos e a complexidade biológica de microambientes tumorais, como o glioblastoma. A motivação central para o desenvolvimento de novas abordagens computacionais reside na necessidade de superar modelos de regressão lineares ou abordagens de aprendizado de máquina tradicionais que operam como caixas-pretas, exigindo arquiteturas de redes neurais mais robustas, interpretáveis e flexíveis para mapear a proporção exata de células em tecidos complexos.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo apresenta o **CNNreg**, um framework de regressão baseado em redes neurais convolucionais (CNN) projetado especificamente para estimar proporções de tipos celulares a partir de dados de *bulk* RNA-Seq. O pipeline metodológico envolveu a construção e o benchmarking rigoroso utilizando conjuntos de dados de *pseudo-bulk* com proporções celulares conhecidas e níveis variados de ruído randômico, extraídos de cérebros humanos normais, glioblastoma multiforme (GBM), células mononucleares do sangue periférico (PBMC) e do protozoário *Plasmodium falciparum*. O desempenho do CNNreg foi comparado a quatro métodos estabelecidos na literatura — BayesPrism, CIBERSORTx, dtangle e Scaden. Os autores demonstraram que, embora nenhum método domine isoladamente todos os cenários, o CNNreg alcançou o melhor desempenho em múltiplas simulações e posicionou-se consistentemente entre os melhores em termos de correlação de Pearson e erro quadrático médio normalizado (NRMSE). Além disso, a ferramenta foi implementada como código aberto e disponibilizada em repositório no GitHub, acompanhada de um pacote dedicado em R (`CNNregR`), garantindo reprodutibilidadade e integração com fluxos de trabalho bioinformáticos existentes.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa **2 (Transcriptômica e Expressão Gênica)** e a Linha **5 (Biologia Computacional e IA)** do LaBiOmicS. A aplicação de arquiteturas de aprendizado profundo, como as redes neurais convolucionais, para resolver problemas complexos de desmistificação de dados ômicos em larga escala reflete o compromisso do laboratório com o avanço de algoritmos preditivos e modelos de inteligência artificial. A capacidade de extrair assinaturas celulares de dados de expressão gênica e correlacioná-las com prognósticos clínicos — como a associação entre células neoplásicas do tipo mesenquimal e menor intervalo livre de progressão em pacientes com GBM do The Cancer Genome Atlas (TCGA) — evidencia o impacto direto da bioinformática no descubrimiento de novos biomarcadores e na compreensão molecular de doenças complexas.
