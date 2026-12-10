---
layout: post
title: "Modelagem Computacional de Redes Neurais Espiculadas do Cerebelo com Alta Fidelidade Sináptica para Simulações em Larga Escala"
date: 2026-12-10 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["biologia-computacional", "modelagem-neural", "algoritmos", "machine-learning", "processamento-em-larga-escala"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1014984"
original_url: "https://doi.org/10.1371/journal.pcbi.1014984"
original_title: "A biologically-grounded cerebellar spiking network model with realistic synaptic transmission captures complex circuit dynamics"
authors: "De Grazia M, Benozzo D, Rodarie D, Mapelli L, Marchetti F, et al."
year: 2026
---

A compreensão dos mecanismos dinâmicos em circuitos neurais complexos representa um dos grandes desafios da neurociência computacional moderna, esbarrando frequentemente na limitação de modelos que equilibram o realismo biológico com a eficiência de processamento em larga escala. A lacuna central reside na dificuldade de integrar propriedades cinéticas detalhadas de receptores e plasticidade sináptica de curto prazo em arquiteturas de redes neurais sem comprometer o desempenho computacional necessário para simulações prolongadas.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar este gargalo, o estudo desenvolveu e validou uma rede neural espiculada (*spiking neural network*) do córtex cerebelar biologicamente fundamentada. O pipeline computacional empregou procedimentos de ajuste automático (*automatic tuning procedures*) para calibrar funções de entrada-saída neuronal, plasticidade sináptica de curto prazo, cinética específica de receptores e o bloqueio dependente de voltagem em canais NMDA, utilizando como referência modelos multicompartimentais detalhados. A arquitetura computacional permitiu simular potenciais de campo local e padrões de disparo neuronal com precisão de milissegundos sob estimulação de fibras musgosas. Além disso, algoritmos de chaveamento seletivo de receptores foram aplicados para isolar computacionalmente a contribuição específica de receptores NMDA, GABA e AMPA na função de transferência da camada granular e das células de Purkinje, unindo dados empíricos a mecanismos biofísicos precisos em simulações de alto desempenho.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha 5 do LaBiOmicS — **Biologia Computacional e IA**, focada no desenvolvimento de algoritmos, modelos preditivos e processamento computacional avançado. A abordagem de modelagem biofísica e o uso de procedimentos automatizados de calibração em larga escala exemplificam como a computação de alto desempenho e a modelagem matemática são essenciais para decodificar sistemas biológicos complexos, fornecendo arcabouços computacionais robustos aplicados à análise preditiva de redes biológicas.
