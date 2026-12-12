---
layout: post
title: "CAFT: Um Modelo Estatístico Log-Linear para Análise de Abundância Diferencial em Dados de Microbioma com Células Zero"
date: 2026-12-12 08:00:00 -0300
categories: ["bioinformatica", "microbioma"]
tags: ["microbiome", "differential-abundance", "statistical-models", "compositional-data", "r-package"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag933"
original_url: "https://doi.org/10.1093/bioinformatics/btag933"
original_title: "CAFT: A Compositional Log-Linear Model for Microbiome Data with Zero Cells"
authors: "Satten GA, Li M, Zhao N"
year: 2026
---

A análise de abundância diferencial é um dos pilares fundamentais na pesquisa de microbiomas, permitindo elucidar interações complexas entre o hospedeiro e suas comunidades microbianas. No entanto, os dados de sequenciamento de metabarcoding e metagenômica apresentam desafios computacionais severos: são inerentemente composicionais, altamente esparsos — exibindo uma infinidade de contagens zero — e suscetíveis a vieses experimentais diferenciais entre táxons. Ferramentas estatísticas convencionais frequentemente ignoram essas propriedades estruturais, recorrendo a pseudocontagens ou negligenciando a natureza composicional, o que resulta invariavelmente em associações espúrias e em um controle inadequado da taxa de falsas descobertas (FDR).

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar esses gargalos estatísticos e computacionais, os autores desenvolveram o framework CAFT (*Compositional Accelerated Failure Time*), um modelo log-linear composicional inovador. O grande diferencial algorítmico do CAFT reside no tratamento computacional das contagens zero: elas são modeladas matematicamente como observações censuradas situadas abaixo de um limite de detecção estipulado. Essa formulação torna o algoritmo intrinsecamente resistente a vieses técnicos multiplicativos e elimina por completo a necessidade de inserção arbitrária de pseudocontagens. Além disso, o pipeline mitiga o viés composicional por meio do estabelecimento de procedimentos rigorosos de testes de escore (*score tests*). Implementado como um pacote em linguagem R e integrado aos repositórios do CRAN e GitHub, o CAFT demonstrou em extensas simulações computacionais uma superioridade estatística evidente frente a ferramentas consolidadas como LOCOM, MaAsLin3, LinDA, ANCOM-BC2 e LDM-clr, garantindo controle robusto da taxa de erro por comparação e da FDR.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço metodológico dialoga diretamente com a linha de pesquisa de **Microbioma e Viroma** e **Biologia Computacional e IA** do LaBiOmicS (Menegidio Lab). Na investigação ecológica de comunidades microbianas, a precisão matemática na identificação de biomarcadores microbianos associados a estados patológicos — como demonstrado na aplicação do CAFT em coortes de Doença Inflamatória Intestinal (DII) e em estudos populacionais de migrantes — depende de pipelines bioinformáticos robustos que compreendam a esparsidade e a composicionalidade dos dados ômicos. A disponibilização de ferramentas estatísticas de código aberto rigorosamente testadas por simulação computacional reforça o compromisso do laboratório com o desenvolvimento e a aplicação de modelos matemáticos de alta fidelidade no processamento em larga escala de dados biológicos.
