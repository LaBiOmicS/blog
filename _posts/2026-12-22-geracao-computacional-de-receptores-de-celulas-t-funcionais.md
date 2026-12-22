---
layout: post
title: "Geração Computacional de Receptores de Células T Funcionais Condicionados por Transcriptômica de Célula Única via Modelos Generativos Baseados em Attention"
date: 2026-12-22 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["single-cell", "scrna-seq", "deep-learning", "machine-learning", "biomarcadores"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag950"
original_url: "https://doi.org/10.1093/bioinformatics/btag950"
original_title: "Generating Antigen-specific and Functional T-cell Receptors Conditioned on Single-cell Transcriptome"
authors: "Gao L, Zhang Y, Song J, Yu DJ"
year: 2026
---

A integração de dados de sequenciamento de RNA de célula única (scRNA-seq) com o perfil de receptores de células T (TCR) em resolução celular tem revelado paisagens clonais complexas e estados transcricionais associados à citotoxicidade e exaustão. Contudo, a modelagem preditiva e o design racional de novos TCRs funcionais condicionados a perfis de expressão gênica específicos ainda representavam um desafio computacional crítico devido ao hiato semântico entre dados contínuos de expressão e sequências discretas de aminoácidos.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar esse gargalo, o estudo introduz o **TCR-GACGen**, um modelo generativo baseado em arquitetura de *gated attention* (atenção com portões). O algoritmo utiliza o mecanismo de atenção para conectar o espaço vetorial de perfis de expressão gênica (GEX) e a especificidade de antígenos às sequências de TCR. O pipeline computacional emprega uma arquitetura de decodificador bidirecional para iniciar a geração da região CDR3 a partir de regiões flanqueadas conservadas, otimizando o custo computacional e de iteração. Adicionalmente, foi adaptada uma técnica de suavização sintática (proveniente de tarefas de geração em processamento de linguagem natural - PLN) para mitigar vieses na distribuição gerada de TCRs. Validado em conjuntos de dados públicos, o código-fonte e os scripts de implementação encontram-se disponíveis em repositório de código aberto no GitHub (https://github.com/gaol00034/TCR-GACGen), promovendo a reprodutibilidade analítica.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço metodológico dialoga diretamente com duas linhas estratégicas do LaBiOmicS: a **Linha 2 (Transcriptômica e Expressão Gênica)** e a **Linha 5 (Biologia Computacional e IA)**. Ao aplicar aprendizado profundo (*deep learning*) e modelagem generativa no processamento em larga escala de dados ômicos de célula única, o trabalho fornece algoritmos inovadores que alinham-se perfeitamente com a missão do laboratório de desenvolver e aplicar abordagens computacionais avançadas para decodificar redes regulatórias, perfis de expressão e biomarcadores em resolução unicelular.
