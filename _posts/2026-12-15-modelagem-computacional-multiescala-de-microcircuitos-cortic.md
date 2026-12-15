---
layout: post
title: "Modelagem Computacional Multiescala de Microcircuitos Corticais Desvenda o Acoplamento Dinâmico entre Sinais EEG e BOLD"
date: 2026-12-15 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["biologia-computacional", "modelagem-matematica", "redes-neurais", "neuroinformatica", "algoritmos"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015011"
original_url: "https://doi.org/10.1371/journal.pcbi.1015011"
original_title: "Long-range input to cortical microcircuits shapes EEG-BOLD correlation"
authors: "Chien VSC, Jiříček S, Knösche TR, Hlinka J, Schmidt H"
year: 2026
---

A compreensão dos mecanismos biofísicos e computacionais que subjazem à correlação entre sinais de eletroencefalografia (EEG) e respostas dependentes do nível de oxigenação sanguínea (BOLD) permanece como um dos grandes desafios da neurociência quantitativa. Embora a variação dessa correlação entre diferentes bandas de frequência do EEG e regiões cerebrais seja empiricamente estabelecida, faltava até o momento uma estrutura analítica capaz de conectar os microcircuitos neurais aos sinais macroscópicos. A lacuna central reside na dificuldade de traduzir a dinâmica de populações celulares em simulações integradas que repliquem com fidelidade a variabilidade inter-regional e interindividual observada in vivo.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar este gargalo, os autores desenvolveram um modelo matemático e orientado por dados de um microcircuito cortical completo, englobando todos os principais tipos neuronais distribuídos ao longo das camadas corticais. O pipeline computacional implementa equações diferenciais estocásticas para simular a dinâmica de populações sinápticas e disparos neuronais, convertendo a atividade bioelétrica resultante em espectros de EEG e sinais BOLD simulados sob múltiplas condições de estímulo externo. O algoritmo incorpora parâmetros de variabilidade temporal de entradas de longo alcance, otimizando o fluxo de processamento para mapear correlações cruzadas entre potenciais de campo local (LFPs), bandas alfa e gama, e hemodinâmica vascular. A validação do modelo foi conduzida comparando os outputs sintéticos com conjuntos de dados experimentais robustos, evidenciando a capacidade da ferramenta em reproduzir correlações negativas em alfa e positivas em gama.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a linha de pesquisa em **Biologia Computacional e IA** do LaBiOmicS, evidenciando o poder da modelagem matemática e de sistemas complexos na exploração de dados biológicos em larga escala. A abordagem computacional desenvolvida reflete a missão primordial do laboratório de utilizar algoritmos avançados e simulações estocásticas para decodificar sistemas biológicos complexos, abrindo caminhos para o desenvolvimento de arcabouços preditivos aplicados à neuroinformática e à integração de fenótipos ômicos multiescala.
