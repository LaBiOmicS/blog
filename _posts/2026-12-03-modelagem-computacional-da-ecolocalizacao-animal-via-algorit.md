---
layout: post
title: "Modelagem Computacional da Ecolocalização Animal via Algoritmos de Infotaxia Aplicados à Busca Ativa e Sensoriamento Sonar"
date: 2026-12-03 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["machine-learning", "algoritmo", "modelagem-computacional", "biologia-teorica", "processamento-de-sinais"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1014983"
original_url: "https://doi.org/10.1371/journal.pcbi.1014983"
original_title: "Modeling echolocation as an active pursuit of information via infotaxis"
authors: "Lee WJ, Buck JR, Tyack PL"
year: 2026
---

A ecolocalização representa uma modalidade complexa de sensoriamento ativo em malha fechada, na qual animais não apenas determinam suas trajetórias de movimento para aquisição de dados, mas também modulam ativamente os sinais acústicos emitidos com o intuito de moldar as informações sensoriais de eco recebidas do ambiente. Embora diversos modelos descrevam a reatividade de animais ecolocalizadores a ecos prévios por meio de ajustes comportamentais subsequentes, há uma lacuna significativa na modelagem computacional expl的 de como esses organismos realizam o raciocínio cognitivo sobre a informação embutida nos ecos para planejar ações futuras sob incerteza sensorial estocástica.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para solucionar esse gargalo computacional e comportamental, o estudo estendeu a 'infotaxia' — um algoritmo guloso em informação originalmente concebido para buscas olfativas — para o sensoriamento por sonar. A abordagem formula um agente ecolocalizador em busca de um alvo único sob incerteza sensorial modelada por probabilidades de falso alarme e perda de sinal. Por meio de análises analíticas intensivas e simulações computacionais em larga escala, os autores demonstraram que o equilíbrio característico entre exploração e explotação da infotaxia emerge naturalmente na ecolocalização. O pipeline computacional compara o desempenho de um agente infotáxico com um agente de máxima a posteriori (MAP), que direciona o feixe sonoro estritamente para a localização de maior probabilidade. Os resultados computacionais provam que o agente infotáxico conclui as buscas consistentemente utilizando um número menor de picos (*pings*) de sonar e demonstra maior robustez frente à incerteza sensorial.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa 5 (Biologia Computacional e IA) do LaBiOmicS, que enfatiza o desenvolvimento de algoritmos avançados, modelagem estatística e abordagens inspiradas em aprendizado de máquina e tomada de decisão autônoma. A tradução de princípios de busca baseados em algoritmos gulosos de informação para sistemas biológicos e engenharia de sistemas autônomos reforça a missão fundamental do laboratório: consolidar a computação e a modelagem matemática como os elos centrais na decodificação de sistemas biológicos complexos, abrindo caminhos para novas arquiteturas de IA inspiradas em biologia.
