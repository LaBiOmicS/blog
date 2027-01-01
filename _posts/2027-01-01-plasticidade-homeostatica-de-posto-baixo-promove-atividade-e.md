---
layout: post
title: "Plasticidade homeostática de posto baixo promove atividade estável em redes neurais recorrentes através de modelagem computacional"
date: 2027-01-01 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["modelagem-computacional", "redes-neurais", "machine-learning", "biologia-sistemas", "algoritmos"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015035"
original_url: "https://doi.org/10.1371/journal.pcbi.1015035"
original_title: "Low-rank homeostatic plasticity promotes stable activity in recurrent neural networks"
authors: "Godin C, Thivierge JP"
year: 2026
---

A neurociência computacional enfrenta um desafio central: explicar como circuitos corticais mantêm respostas estáveis a entradas externas enquanto preservam a variabilidade interna necessária para comportamentos flexíveis. Embora a plasticidade homeostática seja amplamente estudada para estabilizar taxas de disparo por meio do ajuste sináptico, formulações convencionais tratam esses pontos de ajuste de forma independente entre os neurônios. Essa abordagem falha em capturar a estrutura de baixa dimensionalidade consistentemente observada na atividade populacional in vivo. Para preencher essa lacuna metodológica, Godin e Thivierge (2026) introduzem uma extensão a nível populacional da plasticidade homeostática, onde os pontos de ajuste da taxa de disparo são restringidos a um subespaço compartilhado de baixa dimensionalidade, permitindo modelar a dinâmica de redes complexas com maior fidelidade biológica.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo emprega simulações computacionais avançadas baseadas em Redes Neurais Recorrentes (RNNs) para investigar os impactos dinâmicos da imposição de estrutura nos pontos de ajuste homeostático. Sem assumir origens biológicas específicas para esses pontos, os autores isolaram as consequências dinâmicas da restrição de posto baixo (*low-rank*) utilizando modelagem matemática e simulações numéricas de alta performance. O pipeline analítico avaliou a conectividade sináptica resultante, a estabilidade das respostas da rede sob entradas fortes e a preservação da variabilidade interna sob estímulos fracos. Os algoritmos desenvolvidos demonstraram que a dimensionalidade do subespaço de pontos de ajuste governa diretamente o regime computacional da rede, controlando a transição entre dinâmicas irregulares e dinâmicas estáveis capazes de reter a ordenação dependente de estímulos transitórios.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa 5 (Biologia Computacional e IA) do LaBiOmicS, que abrange o desenvolvimento de algoritmos, modelos matemáticos e abordagens de aprendizado de máquina para decodificar sistemas biológicos complexos. A utilização de redes neurais recorrentes e restrições de posto baixo reflete perfeitamente o escopo do laboratório em criar modelos computacionais preditivos e robustos, capazes de desvendar princípios arquiteturais e dinâmicos subjacentes tanto a redes neurais biológicas quanto a arquiteturas de inteligência artificial inspiradas na biologia.
