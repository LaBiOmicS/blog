---
layout: post
title: "Desvendando a Citometria Digital: Benchmarking Computacional de Métodos de Deconvolução em Dados de Transcriptômica Bulk"
date: 2026-12-20 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "reprodutibilidade"]
tags: ["digital-cytometry", "rna-seq", "benchmarking", "deconvolution", "gene-expression"]
journal: "BMC genomics"
doi: "10.1186/s12864-026-13708-5"
original_url: "https://doi.org/10.1186/s12864-026-13708-5"
original_title: "Digital cytometry across biological use-case scenarios and downstream analyses based on controlled in vitro bulk mixtures"
authors: "Alonso-Rueda E, Hermeling S, Danko B, Mersdorf-Weber E, Schick JA, et al."
year: 2026
---

A estimativa precisa da composição celular e a recuperação de perfis de expressão gênica específicos a partir de dados de transcriptômica *bulk* representam um desafio central na biologia computacional. Embora diversos algoritmos de citometria digital baseados em referência tenham sido propostos, a capacidade real dessas abordagens em isolar sinais biologicamente relevantes em cenários complexos ainda carece de validação sistemática. O gargalo metodológico reside no impacto de variáveis como a similaridade transcricional entre tipos celulares, ruídos técnicos e matrizes de referência imperfeitas sobre a acurácia dos modelos estatísticos de deconvolução.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para avaliar o desempenho preditivo e analítico, o estudo implementou um rigoroso framework computacional de *benchmarking* comparando quatro algoritmos propostos na literatura: dois baseados em regressão e dois fundamentados em abordagens bayesianas. Utilizando um recurso controlado de 100 amostras de RNA-Seq *bulk* derivadas de misturas *in vitro* com proporções celulares rigorosamente definidas, o fluxo de trabalho computacional modelou cenários de estresse analítico, incluindo variações extremas de abundância celular e vieses biológicos introduzidos. Além de mensurar a precisão na predição de proporções celulares, o pipeline estendeu a avaliação para análises a jusante (*downstream*), computando a eficácia na recuperação de perfis de expressão gênica por meio de testes de expressão diferencial e análise de enriquecimento de conjuntos gênicos (*Gene Set Enrichment Analysis* - GSEA), evidenciando o impacto direto da qualidade do design da matriz de referência sobre os resultados biológicos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa 2: **Transcriptômica e Expressão Gênica**, focada na mineração avançada de dados de RNA-Seq e identificação de biomarcadores, e conecta-se fortemente à Linha 6: **Reprodutibilidade e Replicabilidade**, cujo escopo valoriza o *benchmarking* rigoroso e a criação de recursos reutilizáveis para validação de ferramentas computacionais. A compreensão dos limites algorítmicos dos métodos de deconvolução celular fortalece o desenvolvimento de pipelines mais robustos para a interpretação de tecidos complexos no laboratório.
