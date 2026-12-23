---
layout: post
title: "Modelagem Computacional de Dependências Temporais em Redes Neurais Baseada em Plasticidade Sináptica Local"
date: 2026-12-23 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["deep-learning", "computational-neuroscience", "machine-learning", "neural-networks", "algorithm-development"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1014545"
original_url: "https://doi.org/10.1371/journal.pcbi.1014545"
original_title: "Learning complex temporal dependencies via local synaptic plasticity"
authors: "Ng-Kee-Kwong J, Tang M, Akam T, Bogacz R"
year: 2026
---

A modelagem computacional de processos cognitivos e comportamentais tem sido tradicionalmente dominada por redes neurais recorrentes (RNNs) treinadas por retropropagação no tempo (BPTT). No entanto, o algoritmo BPTT apresenta baixa plausibilidade biológica, criando um gargalo computacional e conceitual para a compreensão de como sistemas biológicos reais extraem e exploram estruturas temporais complexas. A lacuna central reside na ausência de princípios computacionais eficientes baseados em regras de atualização estritamente locais, capazes de explicar o aprendizado temporal sem depender de gradientes globais.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo investiga e expande o framework de codificação preditiva temporal (tPC), uma abordagem que estende a codificação preditiva clássica para o domínio temporal, preservando regras de atualização hebbianas locais. Através de análises teóricas e simulações computacionais, os autores demonstraram equivalências estruturais nas regras de atualização de pesos entre a tPC e a tBPTT1 (uma variante onde os gradientes são propagados apenas um passo no tempo). O pipeline computacional implementa:
1. **Dinâmica de Reservatório:** A tPC explora a dinâmica de reservatórios para codificar contexto temporal de curto alcance enquanto remodela trajetórias neurais no espaço de estados.
2. **Arquiteturas Hierárquicas Recorrentes:** Modelos multicamadas que facilitam o aprendizado de dependências temporais complexas e conferem robustez contra distratores.
3. **Rastros de Elegibilidade:** Aumento das redes tPC com rastros de elegibilidade de inspiração biológica para resolver tarefas estendidas dependentes de contexto.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a linha de pesquisa **Biologia Computacional e IA (desenvolvimento de algoritmos e ferramentas, machine learning, deep learning)** do LaBiOmicS. Embora o foco original do estudo esteja na neurociência computacional, os algoritmos de aprendizado baseados em plasticidade local e arquiteturas recorrentes hierárquicas desenvolvidos aqui compartilham paralelos fundamentais com o design de novos modelos de inteligência artificial aplicados à bioinformática. A capacidade de processar dependências temporais em larga escala e com eficiência computacional é altamente relevante para o desenvolvimento de ferramentas preditivas em ômicas, como modelos de linguagem de proteínas e redes de regulação gênica.
