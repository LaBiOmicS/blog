---
layout: post
title: "DIGEX-Curve: Modelagem por Curvas de Dose-Resposta Contínuas e Deep Learning para Predição de Perfis de Expressão Gênica Induzida por Drogas"
date: 2026-12-03 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["deep-learning", "transcriptomica", "drug-repurposing", "linres-l1000", "modelagem-estatistica"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag897"
original_url: "https://doi.org/10.1093/bioinformatics/btag897"
original_title: "DIGEX-Curve: Predicting Drug-Induced Gene Expression Profiles through Continuous Dose-Response Curve Modelling"
authors: "Schmuhalek M, Jin I, Nam H"
year: 2026
---

A mensuração experimental exaustiva dos perfis de expressão gênica induzida por drogas (DIGEX) através de vastas combinatórias de compostos químicos, linhagens celulares e concentrações farmacológicas representa um gargalo intransponível na farmacogenômica e descoberta de fármacos. A lacuna metodológica reside na incapacidade dos modelos anteriores de interpolar dinamicamente os efeitos moleculares em dosagens arbitrárias, tratando a concentração de forma estática. Para superar essa limitação, o estudo apresenta o **DIGEX-Curve**, uma abordagem inovadora de aprendizado profundo (deep learning) desenvolvida para prever perfis DIGEX contínuos em múltiplos cenários experimentais.

### O Pipeline, Algoritmo ou Abordagem Computacional
O núcleo algorítmico do DIGEX-Curve inova ao integrar a predição de perfis DIGEX diretamente no arcabouço matemático da equação de Hill (Hill-slope equation). Em vez de utilizar a concentração da droga como um mero input fixo, o modelo modela a resposta transcricional como uma função contínua da dose. Treinado e validado em larga escala utilizando o banco de dados LINCS L1000, o pipeline computacional processa dados ômicos complexos demonstrando alta capacidade de generalização para fármacos e linhagens celulares inéditas (*unseen*). A robustez do algoritmo foi validada por meio de análises de redes moleculares e Gene Set Enrichment Analysis (GSEA), confirmando a preservação de sinais biológicos específicos de mecanismo de ação de drogas. O código-fonte está disponível em repositório público de código aberto para garantir a reprodutibilidade dos resultados.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha 5 de Pesquisa do LaBiOmicS (**Biologia Computacional e IA**), focada no desenvolvimento de algoritmos avançados, modelos de *machine learning* e *deep learning* aplicados à biologia molecular. Além disso, estabelece uma ponte sólida com a Linha 2 (**Transcriptômica e Expressão Gênica**), ao utilizar modelagem computacional para decodificar a dinâmica transcricional e gerar biomarcadores preditivos de resposta a drogas em larga escala.
