---
layout: post
title: "OvFilter: Aprimorando a Contiguidade Genômica em Regiões Repetitivas com uma Estratégia Computacional de Verificação de Overlaps por k-mers Únicos"
date: 2026-11-30 08:00:00 -0300
categories: ["bioinformatica", "genomica"]
tags: ["long-read-assembly", "k-mers", "repetitive-dna", "genome-assembly", "bioinformatics-tool"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag886"
original_url: "https://doi.org/10.1093/bioinformatics/btag886"
original_title: "OvFilter: Unique k-mer guided overlap verification for long-read assembly in repetitive genomic regions"
authors: "Ding Y, Nie F, Wang J"
year: 2026
---

A montagem de genomas completos e de alta qualidade permanece um desafio central na genômica, especialmente devido à presença de regiões genômicas altamente repetitivas. Essas regiões são uma fonte primária de ambiguidade em dados de sequenciamento de longas leituras, comprometendo o mapeamento preciso de reads a referências e gerando overlaps falso-positivos em comparações read-to-read. Tais erros não apenas emaranham os grafos de montagem, mas também degradam a contiguidade final dos contigs. As estratégias de filtragem existentes, embora tentem mitigar esses problemas, frequentemente enfrentam um trade-off desfavorável entre recall e eficiência computacional, e muitas vezes não oferecem suporte adequado para a crucial verificação de overlaps read-to-read. Essa lacuna computacional impede a reconstrução acurada de genomas complexos, motivando o desenvolvimento de abordagens mais robustas e eficientes.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para enfrentar os desafios impostos pelas regiões genômicas repetitivas na montagem de longas leituras, foi desenvolvido o OvFilter, um método inovador de verificação de overlaps guiado por k-mers únicos. A metodologia central do OvFilter baseia-se em duas características principais: o cadeamento de k-mers únicos compartilhados (shared unique k-mer chaining) e a avaliação de um score de penalidade de repetição (Repeat Penalty Score - RPS).

No modo read-to-reference, o OvFilter demonstrou desempenho superior ao RAfilter em dados centroméricos simulados de cromossomos humanos (Chr1 e Chr8), tanto para conjuntos de dados HiFi quanto ONT. O algoritmo alcançou F1 scores significativamente mais altos (e.g., HiFi: 0.9798 vs. 0.8887 no Chr1; ONT: 0.7709 vs. 0.2880 no Chr1), ao mesmo tempo em que reduziu drasticamente o tempo de execução (de 27.6-51.5 segundos para 7.7-10.0 segundos).

Estendendo sua aplicabilidade, o OvFilter foi testado no modo read-to-read em conjuntos de dados reais PacBio HiFi de regiões centroméricas (CHM13 Chr1, Chr8, Chr21 e ChrX). Nesta aplicação, o método se mostrou altamente eficaz na redução de conexões errôneas no grafo de montagem e na simplificação de ramos complexos, resultando em uma melhoria notável nas métricas de contiguidade da montagem downstream. O código-fonte, documentação e scripts de avaliação do OvFilter estão livremente disponíveis em https://github.com/CaptainLuvy/OvFilter, promovendo a transparência e a reprodutibilidade.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
O desenvolvimento e a aplicação do OvFilter se alinham diretamente com múltiplas linhas de pesquisa do LaBiOmicS. Primeiramente, o foco na *montagem de genomas nucleares* e na resolução de desafios em *regiões repetitivas* o conecta intrinsecamente à linha de **Genômica Estrutural e Funcional & Mitogenômica**. A capacidade de aprimorar a contiguidade e a precisão da montagem é crucial para a caracterização completa da estrutura genômica e para a identificação de variações em regiões complexas.

Em segundo lugar, como um *algoritmo* e *ferramenta computacional* inovadora que emprega k-mers e estratégias de filtragem avançadas, o OvFilter exemplifica a linha de **Biologia Computacional e IA**. Ele representa o desenvolvimento de soluções computacionais sofisticadas para problemas biológicos complexos, um pilar fundamental do nosso laboratório.

Finalmente, a disponibilização do código-fonte, a documentação completa e o rigoroso *benchmarking* contra métodos existentes demonstram um forte compromisso com os princípios de **Reprodutibilidade e Replicabilidade**. Essa abordagem garante que a pesquisa seja transparente, verificável e acessível à comunidade científica, reforçando a missão do LaBiOmicS de promover a ciência aberta e workflows robustos.
