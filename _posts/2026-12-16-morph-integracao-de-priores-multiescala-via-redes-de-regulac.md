---
layout: post
title: "MORPH: Integração de Priores Multiescala via Redes de Regulação Gênica e Crosstalk de Vias para Prognóstico Oncológico Baseado em Aprendizado Profundo"
date: 2026-12-16 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia", "transcriptomica"]
tags: ["deep-learning", "multi-omics", "biomarkers", "pathway-analysis", "gene-regulation"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015000"
original_url: "https://doi.org/10.1371/journal.pcbi.1015000"
original_title: "MORPH: Integrating multi-scale priors from driver-centric targeted regulation to pathway crosstalk for interpretable cancer prognosis"
authors: "Zhang P, Song J, Deng L, Yang Q, Pei X, et al."
year: 2026
---

A predição precisa de prognósticos oncológicos a partir de dados multi-ômicos enfrenta um gargalo computacional crítico: a descontinuidade estrutural entre abordagens puramente orientadas por dados e modelos biologicamente informados. Enquanto redes neurais profundas convencionais frequentemente ignoram a topologia molecular subjacente, métodos baseados em conhecimento prévio costumam incorporar informações biológicas de forma isolada, seja no nível molecular ou no nível de vias metabólicas e de sinalização, sem conectar explicitamente as relações regulatórias de granularidade fina com a organização funcional em larga escala. Essa lacuna limita a capacidade dos modelos de aprendizado de representação de integrar coerentemente a regulação centrada em genes driver ao *crosstalk* de vias, motivando o desenvolvimento de novas arquiteturas computacionais capazes de propagar priores relacionais entre diferentes escalas biológicas.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar essas limitações, os autores desenvolveram o framework MORPH, uma arquitetura de aprendizado profundo biologicamente informada baseada na propagação de priores relacionais multiescala. No nível molecular, o algoritmo constrói um subespaço regulatório focado em genes *driver*, combinando adaptativamente pesos de atenção aprendidos diretamente dos dados ômicos com mecanismos de atenção guiados por priores de regulação gênica e de microRNAs (miRNAs). Em seguida, o pipeline projeta essa topologia molecular utilizando mapeamentos estruturados de gene-para-via e miRNA-para-via, derivando um prior estrutural no nível de vias. Nesse nível superior, a atenção guiada por conhecimento prévio e a atenção baseada em dados são integradas novamente por meio de camadas de atenção cruzada. O treinamento e a validação do modelo envolveram o processamento em larga escala de múltiplos coortes do The Cancer Genome Atlas (TCGA) para predição de estágio tumoral, classificação de status vital e análise de sobrevivência baseada em tempo de evento e censura, além de avaliações de transferência cross-cancer no coorte independente CPTAC-CCRCC.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha 5 (Biologia Computacional e IA) e com a Linha 2 (Transcriptômica e Expressão Gênica) do LaBiOmicS. Ao propor uma arquitetura de aprendizado profundo que integra redes de regulação gênica, miRNAs e transcriptômica para a descoberta de biomarcadores e modelagem prognóstica, o estudo reforça o compromisso do laboratório com o desenvolvimento de algoritmos interpretáveis e modelos de IA que respeitam a arquitetura biológica subjacente. A abordagem computacional do MORPH serve como base metodológica para futuras implementações em fluxos de trabalho de bioinformática voltados à integração de dados ômicos complexos e à inferência de redes de co-expressão e regulação.
