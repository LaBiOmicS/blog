---
layout: post
title: "CancerText: Um Framework Hipergráfico Aumentado por Aprendizado de Representação Semântica para Predição de Subtipos de Câncer em Dados Multi-Ômicos"
date: 2027-01-01 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia", "transcriptomica"]
tags: ["deep-learning", "multi-omics", "hypergraph", "precision-oncology", "representation-learning"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1014988"
original_url: "https://doi.org/10.1371/journal.pcbi.1014988"
original_title: "CancerText: A hypergraph enhanced framework for cancer subtyping prediction via semantic representation learning"
authors: "Qiu T, Tang S, Deng J, Tang J, Liu X"
year: 2026
---

A predição acurada de subtipos de câncer baseada em dados multi-ômicos permanece um desafio crítico na oncologia de precisão, principalmente devido à incapacidade dos métodos tradicionais de aprendizado profundo em modelar interações complexas de alta ordem entre diferentes camadas moleculares. A heterogeneidade inerente aos dados biológicos — englobando perfis de mRNA, miRNA, metilação do DNA e variação no número de cópias (CNV) — exige abordagens computacionais avançadas capazes de integrar essas fontes sem perder a resolução das dependências cruzadas. Para solucionar esse gargalo metodológico, o presente estudo propõe o **CancerText**, um framework multimodal inovador que utiliza hipergrafos aprimorados por aprendizado de representação semântica para otimizar a classificação de subtipos tumorais.

### O Pipeline, Algoritmo ou Abordagem Computacional
O pipeline computacional do CancerText foi desenhado para converter características ômicas complexas em sequências textuais contextualizadas, permitindo a exploração de dependências multimodais por meio de modelos de linguagem e representação semântica. Inicialmente, dados heterogêneos de expressão gênica (mRNA), regulação (miRNA), epigenética (metilação) e genômica estrutural (CNV) são vetorizados e mapeados em espaços semânticos comuns. Em seguida, o algoritmo constrói simultaneamente grafos e hipergrafos específicos para cada paciente, uma estratégia matemática robusta que supera os grafos tradicionais ao modelar não apenas relações binárias (par a par), mas também correlações de alta ordem envolvendo múltiplos biomarcadores simultaneamente. Para otimizar a contribuição de cada modalidade biológica, a arquitetura do hipergrafo incorpora um mecanismo de *gate* adaptativo (*adaptive gating mechanism*), ponderando dinamicamente os fluxos de informação ômica. A validação extensiva em benchmarks de câncer de mama demonstrou que o CancerText supera o estado da arte atual, alcançando uma melhoria relativa de 12,44% no escore Macro F1 para a subtipagem em quatro classes, além de manter estabilidade em tarefas binárias complexas com subtipos fenotipicamente semelhantes.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este estudo dialoga diretamente com a Linha de Pesquisa **5 (Biologia Computacional e IA)** e com a Linha **2 (Transcriptômica e Expressão Gênica)** do LaBiOmicS. Ao propor uma arquitetura baseada em hipergrafos, redes neurais profundas e mecanismos de atenção/gating adaptativo para integrar dados de expressão (mRNA/miRNA) e epigenômica, o trabalho exemplifica o desenvolvimento de algoritmos de ponta em aprendizado de máquina (*machine learning*) e inteligência artificial aplicados à biomedicina. A capacidade de minerar interações de alta ordem em larga escala reforça o compromisso do laboratório com a vanguarda do processamento computacional de dados ômicos para a descoberta de biomarcadores e desvendamento da complexidade molecular.
